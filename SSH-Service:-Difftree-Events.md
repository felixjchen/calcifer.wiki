## Socket.IO Events

### Directory List (only /root)

- description: `ls` at `/root`
- event: `getDirectoryList`
- emits:
  - `directoryList`
    - list: ([object]) a list of files
  - `backendError`
    - errorMessage: (string) error message

### Directory List (at requested path)

- description: `ls` at requested path
- event: `getDirectoryChildren`
  - directoryPaths: (string) requested path
- emits:
  - `directoryChildren`
    - directoryFiles: ([object]) list of files at path
  - `backendError`
    - errorMessage: (string) error message

### Directory List (at requested paths)

- description: `ls` at requested paths
- event: `getVisibleDirectoryLists`
  - directoryPaths: ([string]) requested paths
- emits:
  - `visibleDirectoryLists`
    - directoryFiles: ([object]) list of directories and their files
  - `backendError`
    - errorMessage: (string) error message

---

[SSH Service](https://github.com/felixjchen/calcifer/wiki/SSH-Service)

[Table of Contents](https://github.com/felixjchen/calcifer/wiki/Home)
