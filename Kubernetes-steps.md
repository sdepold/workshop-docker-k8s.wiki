During the Kubernetes part of the workshop, we are running a series of `kubectl` commands. Here is an overview of the commands and what they are doing:


## Warm-up
A few safe commands to try out:
```
kubectl get nodes
kubectl get pods
kubectl get namespaces
```

## Creating your first pod
Create the pod for FE:
```
kubectl run todo-app \
--image=todo-app:1.0.0 \
--labels=app=todo-app \
--port=3000 \
--env=http://host.docker.internal:5000
```

Check pods:
```
kubectl get pods
```

Inspec our FE pod:
```
kubectl describe pod todo-app
```

## A better way to create pods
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
