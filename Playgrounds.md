## Description

Each playground is a container that backs the terminal, file system, and code editor for each IDE.

## Specification

Playgrounds are alpine images with openssh (for ssh and sftp).

## Security

Playground containers are run using the [sysbox runtime](https://github.com/nestybox/sysbox#:~:text=Sysbox%20is%20an%20open%2Dsource,easily%20and%20with%20proper%20isolation.) for container-host isolation. Docker in Docker typically requires the `privileged` flag, which gives containers [full host machine](https://www.trendmicro.com/en_ca/research/19/l/why-running-a-privileged-container-in-docker-is-a-bad-idea.html) access. Sysbox allows us to run [system's level processes](https://github.com/nestybox/sysbox/blob/master/docs/user-guide/concepts.md#system-container) (like Docker) inside our containers, and therefore avoid the `privileged` flag. This strategy improves our container-host isolation.

## Networking

Each playground has a reverse proxy from https://`ID`.playground-calcifer.ml to port 80 of the playground's container, this can be used to demo web services.

## Flavors

### Container Technologies

- Kuberenetes (3 nodes, 1 master, 1 kubectl playground in ~2mins)
- Docker

### Programming Languages

- Python
- Node.js
- C
- Go
- Rust

### Frontend Frameworks

- React
- Vue.js
- Angular

---

[Table of Contents](https://github.com/felixjchen/calcifer/wiki/Home)
