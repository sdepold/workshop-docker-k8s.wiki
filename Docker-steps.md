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

## Preparing the backend dependencies

The backend will need a PostgreSQL database running. We will achieve this using Docker by running the following command:

```sh
# Will expose the standard PostgreSQL port 5432 to the host
# Will define the password of the db user postgres
# The result will be a database called "postgres" that is accessible by the user "postgres" with the password "postgres"
docker run -p 5432:5432 -e POSTGRES_PASSWORD=postgres postgres
```

## Dockerizing the backend

Once the database was spawned, we can focus on Dockerizing our backend.
Inside of the directory `todo-api` create a file `Dockerfile` with the following content:

```dockerfile
FROM node:16
EXPOSE 5000
WORKDIR /srv/todo-api
ADD . /srv/todo-api
RUN yarn
ENV NODE_ENV production
CMD ["yarn", "start:db"]
```

Afterwards run the following commands:

```sh
# Create a new docker image called todo-api with version 1.0.0
# Mind the dot at the end :)
docker build -t todo-api:1.0.0 .

# Run the image locally
# Will bind the port 5000 from the container to the host (via the -p argument)
# Will define an environment variable which tells the backend where to find the database
docker run -p 5000:5000 -e DATABASE_URL=postgres://postgres:postgres@host.docker.internal:5432/postgres todo-api:1.0.0

# If you are using Linux, you just have to execute
docker run -p 5000:5000 todo-api:1.0.0

# If that doesn't work, try this (to be confirmed)
docker run -p 5000:5000 -e DATABASE_URL=postgres://postgres:postgres@localhost:5432/postgres todo-api:1.0.0
```

## Using our ToDo app

Assuming all the three docker containers have been properly spawned (please make sure to start the frontend again in case, it crashed earlier), you should be able to open http://localhost:3000 and start adding todo items.

Please note that the data will remain available as long as you don't delete the postgres container. You can stop it and restart later but the container must not be deleted.

Have fun!