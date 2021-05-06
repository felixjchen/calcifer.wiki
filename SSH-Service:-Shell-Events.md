## Socket.IO Events

### Shell data (client -> server)

- description: incoming shell data from client, input into the playground's backing shell
- on event: `shellData`
  - data: (string) incoming shell data
- emits events:
  - `backendError`
    - errorMessage: (string) error message

### Shell data (server -> client(s))

- description: incoming shell data from server, broadcast across namespace
- emits events:
  - `shellData`
    - data: (string) shell's output data, broadcast across namespace, for everyone viewing this shell

---

[SSH Service](https://github.com/felixjchen/calcifer/wiki/SSH-Service)

[Table of Contents](https://github.com/felixjchen/calcifer/wiki/Home)
