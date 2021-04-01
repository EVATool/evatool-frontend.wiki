# Deployment

Just like the backend, the frontend must be deployed. This deployment should occor when the main branch of the repository
receives a push event.

[backend deployment](https://github.com/EVATool/evatool-backend/wiki/DevOps-Delivery)

The frontend will also be deployed onto the UID server with a GitHub Action.

## GitHub Action

The GitHub Action will do several things:
- run tests (if they fail, abort the deployment)
- build the project (creates a dist folder)
- Transfer the docker folder to the server
- Transfer the dist folder to the server
- Run the deploy script (this will create the docker container and also run it)

### The Dockerfile

```
FROM nginx:1.17.1-alpine
EXPOSE 80
COPY default.conf /etc/nginx/conf.d/default.conf
RUN rm -rf /usr/share/nginx/html/*
COPY /dist/evatool-frontend /usr/share/nginx/html

```

The frontend will be accessible on the port 80 (default for websites). The docker container uses nginx to host the website.
We can just copy the output of angular (dist folder) to the html folder in the container.

### The Deploy Script

The most important script snippets are:

```
docker build -t evatoolui_image /home/evauser/evatool/frontend/docker
```

This will create a docker image with the Dockerfile as the construction set.

```
docker stop evatoolui_container
```

Stops the currently running container. This technically creates a downtime of the application. At the moment it takes only a few seconds.

```
docker run --name evatoolui_container -d --rm -p 80:80 evatoolui_image
```

The previously created docker image is used in a new detached (-d) container with the name evatoolapp_container. Option -p forwards the ports. The container will be automatically removed when stopped (--rm).




