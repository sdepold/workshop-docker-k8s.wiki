During the workshop, we are running a series of Docker commands. Here is an overview of the commands and what they are doing:

## Dockerizing the frontend

Inside of the directory `todo-app` create a file `Dockerfile` with the following content:

```dockerfile
# base image
FROM node:16

# expose the port of the app
EXPOSE 3000

# define the directory in which commands are executed
WORKDIR /srv/todo-app

# copy the current directory to the working directory
ADD . /srv/todo-app

# install dependencies via yarn
RUN yarn

# define that app is running production mode
ENV NODE_ENV production

# this is the command that will be executed when container runs
CMD ["yarn", "start"]
```

Afterwards run the following commands:

```sh
# Create a new docker image called todo-app with version 1.0.0
# Mind the dot at the end :)
docker build -t todo-app:1.0.0 .

# Get an overview of your local docker image
docker image ls

# Run the image locally
# Will bind the port 3000 from the container to the host (via the -p argument)
# Will define an environment variable which tells the frontend where to find the API
docker run -p 3000:3000 -e API_BASE_PATH=http://host.docker.internal:5000 todo-app:1.0.0

# If you are using Linux, you just have to execute
docker run -p 3000:3000 todo-app:1.0.0
```

You should be able to open http://localhost:3000 now. Since the API is not started yet, the container will crash however.

## Dockerizing the backend