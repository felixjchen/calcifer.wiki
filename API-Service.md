## REST API

### Create playground

- description: create a playground
- request: `POST /api/playgrounds`
  - content-type: `application/json`
  - body: (object)
    - type: (string) playground type (kind, dind, c, go, rust, python, node, react, vue or angular)
- response: 500
  - content-type: `application/json`
  - body: (object)
    - failure: (string) description of internal error
- response: 400
  - content-type: `application/json`
  - body: (object)
    - failure: (string) missing or bad req.body.type
- response: 200
  - content-type: `application/json`
  - body: (object)
    - \_id: (string) playground ID

```
curl --location --request POST 'https://project-calcifer.ml/api/playgrounds' \
--header 'Content-Type: application/json' \
--data-raw '{
    "type":"dind"
}'
```

### Read playground

- description: Get a playground
- request: `GET /api/playgrounds/{id}`
- response: 500
  - content-type: `application/json`
  - body: (object)
    - failure: (string) description of internal error
- response: 404
  - content-type: `application/json`
  - body: (object)
    - failure: (string) no playground with such id
- response: 200
  - content-type: `application/json`
  - body: (object)
    - type: (string) type of playground
    - createdAt: (string) playground creation date
    - updatedAt: (string) playground last modified date

```
curl --location --request GET 'https://project-calcifer.ml/api/playgrounds/linear-sparrow'
```

### Update playground

- description: Bump a playground's last modifiedAt time
- request: `PUT /api/playgrounds/{id}/bump`
- response: 500
  - content-type: `application/json`
  - body: (object)
    - failure: (string) description of internal error
- response: 404
  - content-type: `application/json`
  - body: (object)
    - failure: (string) no playground with such id
- response: 200
  - content-type: `application/json`
  - body: (object)
    - success: (string) true

```
curl --location --request PUT 'https://project-calcifer.ml/api/playgrounds/linear-sparrow/bump'
```

### Delete playground

- description: Delete a playground
- request: `Delete /api/playgrounds/{id}`
- response: 500
  - content-type: `application/json`
  - body: (object)
    - failure: (string) description of internal error
- response: 404
  - content-type: `application/json`
  - body: (object)
    - failure: (string) no playground with such id
- response: 200
  - content-type: `application/json`
  - body: (object)
    - success: (string) true

```
curl --location --request DELETE 'https://project-calcifer.ml/api/playgrounds/linear-sparrow'
```

### Delete stale playgrounds

- description: Delete all stale (modified more then a day ago) playgrounds
- request: `DELETE /api/playgrounds`
- response: 500
  - content-type: `application/json`
  - body: (object)
    - failure: (string) description of internal error
- response: 200
  - content-type: `application/json`
  - body: (object)
    - success: (string) true
    - nDeleted: (number) number of delete playgrounds

```
curl --location --request DELETE 'https://project-calcifer.ml/api/playgrounds'
```

---

[Table of Contents](https://github.com/felixjchen/calcifer/wiki/Home)
