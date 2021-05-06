## Description

Calcifer is a microservice application defined with docker-compose.

## Roles

### Nginx

We use a [fork of Jwilder's Nginx](https://github.com/felixjchen/nginx-proxy), with VIRTUAL_PATH and increased timeout for our api service.

### Client service

The client service is an Angular build behind an Nginx web server.

### API service + MongoDB

The api service is responsible for CRUD operations on playground containers, it tracks the lifecycle of containers in MongoDB. Since it needs to create playground containers at the host level, the api service has access to the host's docker socket. It also helps with setting up K8 clusters by copying the kubeconfig over and setting the appropriate environment variables.

### SSH service + Redis

The ssh service is responsible for terminal and file system connectivity, it takes ssh and sftp actions against the playground container. Socket.io is used to broadcast shell changes and Redis is used to store the shell history, this gives the impression of a persistent shared terminal session.

### Docsync service

The docsync service uses WebSockets and ShareDB to sync client's file editors. We have custom logic to override the current document, if the client's document is different. This is inplace because the file may get changed by the OS or terminal, and the client will have a new copy of the latest document.

---

[Table of Contents](https://github.com/felixjchen/calcifer/wiki/Home)
