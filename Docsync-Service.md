## REST API

### Create / Update a shared doc

- description: Create/Update a shareDB document if needed
- request: `PUT /docsync/doc`
  - content-type: `application/json`
  - body: (object)
    - collection: (string) the playground ID
    - documentID: (string) the file path
    - body: (string) the file content
- response: 500
  - content-type: `application/json`
  - body: (object)
    - failure: (string) description of internal error
- response: 400
  - content-type: `application/json`
  - body: (object)
    - failure: (string) req.body.collection, req.body.documentID and req.body.content must be defined
- response: 200
  - content-type: `application/json`
  - body: (object)
    - success: (string) "created doc" | "recreated doc" | "nothign"

```
curl --location --request PUT 'https://project-calcifer.ml/docsync/doc' \
--header 'Content-Type: application/json' \
--data-raw '{
    "collection":"linear-sparrow",
    "documentID":"/root/readme.txt",
    "content":"sample readme file"
}'
```

## Web Socket Server (listening on `/docsync`)

### Connection

- description: Create a WebSocket stream for ShareDB to listen to
- on event: `connection`

---

[Table of Contents](https://github.com/felixjchen/calcifer/wiki/Home)
