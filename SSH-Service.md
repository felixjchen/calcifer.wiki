## Socket.IO Server (listening on `/ssh/socket.io`)

Our strategy here was to leverage Socket.IO namespaces, everyone looking at the same playground is within the same namespace. This makes broadcasting to all clients viewing the same playground simple.

### Connection

- description: connect to ssh service, initialize playground's shell, shell events and sftp events
- on event: `connection /ssh/socket.io?host={id}&username=root&password=xxxxxx}`
- emits events:
  - `backendError`
    - errorMessage: (string) error message
  - `ssh_error_connecting`

## Destroy

- description: playground is terminating, broadcast across namespace
- on event: `destroy`
- emits events:
  - `backendError`
    - errorMessage: (string) error message
  - `destroy`

### [Shell Events](https://github.com/felixjchen/calcifer/wiki/SSH-Service:-Shell-Events)

### [Difftree Events](https://github.com/felixjchen/calcifer/wiki/SSH-Service:-Difftree-Events)

### [Search Events](https://github.com/felixjchen/calcifer/wiki/SSH-Service:-Search-Events)

---

[Table of Contents](https://github.com/felixjchen/calcifer/wiki/Home)
