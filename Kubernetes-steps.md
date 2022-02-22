During the Kubernetes part of the workshop, we are running a series of `kubectl` commands. Here is an overview of the commands and what they are doing:


## 1. Warm-up
A few safe commands to try out:
```
kubectl get nodes
kubectl get pods
kubectl get namespaces
```

## 2. Creating your first pod
Create the pod for FE:
```
kubectl run todo-app \
kubectl run todo-app \
--image=todo-app:1.0.0 \
--labels=app=todo-app \
--port=3000 \
--env="API_BASE_PATH=http://host.docker.internal:5000"
```

Check pods:
```
kubectl get pods
```

Inspec our FE pod:
```
kubectl describe pod todo-app
```

## 3. A better way to create pods
Inside of the directory todo-api create a file `todo-api.yaml` with the following content:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: todo-api
  labels:
    app: todo-api
spec:
  containers:
  - name: todo-db
    image: postgres:latest
    env:
      - name: POSTGRES_PASSWORD
        value: "postgres postgres"
    ports:
      - containerPort: 5432
  - name: todo-api
    image: todo-api:1.0.0
    # use locally built Docker images for dev
    imagePullPolicy: Never
    env:
      - name: DATABASE_URL
        value: "postgres://postgres:postgres@localhost:5432/postgres"
    ports:
    - containerPort: 5000
```

Tell k8s to create the pods:
```
kubectl apply -f todo-api.yaml
```

Inspec our BE pods:
```
kubectl describe pod todo-api
```

## 4. Exposing pods
Create load balancer for frontend:
```
kubectl expose pod/todo-app --port=80 --target-port=3000 --type=LoadBalancer
```

Create load balancer for backend:
```
kubectl expose pod/todo-api --port=5000 --target-port=5000 --type=LoadBalancer
```

Inspec our services:
```
kubectl get services
```

**Now you should be able to access your todo app via http://localhost 🎉**

![](https://media.giphy.com/media/26DN3lG4mgggdpQxG/giphy.gif)


## 5. Bonus: Scaling deployments
First, remove your old FE pod since we want to recreate it with scaling support:
```
kubectl delete pod todo-app
```

Create the spec file `todo-app-deployment.yaml` with your desired number of pods (the key `replicas`):
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: todo-deployment
spec:
  selector:
    matchLabels:
      app: todo-app
  replicas: 2
  template:
    metadata:
      labels:
        app: todo-app
    spec:
      containers:
      - name: todo-app
        image: todo-app:1.0.0
        # use locally built Docker images for dev
        imagePullPolicy: Never
        env:
          - name: API_BASE_PATH
            value: "http://host.docker.internal:5000"
        ports:
        - containerPort: 3000
```

Tell k8s to create the pods:
```
kubectl apply -f todo-app-deployment.yaml
```

Inspec our FE pods:
```
kubectl describe pod todo-deployment
```

