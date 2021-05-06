## Socket.IO Events

### Search Keyword

- description: given a keyword, grep the file system for it
- on event: `searchByKeyword`
  - keyword: (string) word to search for
- emits events:
  - `searchResult`
    - payload: (object)
      - matches: [(object)] a list of search results
  - `backendError`
    - errorMessage: (string) error message

---

[SSH Service](https://github.com/felixjchen/calcifer/wiki/SSH-Service)

[Table of Contents](https://github.com/felixjchen/calcifer/wiki/Home)
