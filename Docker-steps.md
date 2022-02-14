During the workshop, we are running a series of Docker commands. Here is an overview of the commands and what they are doing:

## Dockerizing the frontend

Inside of the directory `todo-app` create a file `Dockerfile` with the following content:

```dockerfile
FROM node:16            # base image
EXPOSE 3000             # expose the port of the app
WORKDIR /srv/todo-app   # define the directory in which commands are executed
ADD . /srv/todo-app     # copy the current directory to the working directory
RUN yarn                # install dependencies via yarn
ENV NODE_ENV production # define that app is running production mode
CMD ["yarn", "start"]   # this is the command that will be executed when container runs
```

Afterwards run the following commands:

```

```

## Dockerizing the backend