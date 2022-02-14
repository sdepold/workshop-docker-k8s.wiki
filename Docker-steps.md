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

```

```

## Dockerizing the backend