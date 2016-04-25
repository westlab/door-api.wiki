
| method | endpoint            | description                  | 
|--------|---------------------|------------------------------| 
| GET    | /meta               | Return all meta |         
| GET    | /meta/:name               | Return a meta |
| PUT    | /meta/:name               | Return update meta |
|POST     | /meta                 | Create meta   |
|DELETE| /meta/:name           | Delete a meta           |


## GET /meta

#### Params
None

#### Example

```
GET /v1/meta

[
  {
    "name": "door-last-update",
    "value": "2016/04/01 00:00:00",
    "created_at":"2016/04/01 00:00:00"
  },
  {
    "name": "door-version",
    "value": "1.0",
    "created_at":"2016/04/01 00:00:00"
  }
]
```


## GET /meta/:name

#### Params
None


#### Example

```
GET /meta/doo-version

  {
    "name": "door-version",
    "value": "1.0",
     "created_at":"2016/04/01 00:00:00"
  }
```

## POST /meta/:name

#### Params
None


#### Example

```
POST /meta

Request:
  {
    "name": "door-version-new",
    "value": "2.0"
  }

Response:
  {
    "name": "door-version-new",
    "value": "2.0",
    "created_at":"2016/04/01 00:00:00"
  }
```

## PUT /meta/:name

#### Params
None


#### Example

```
PUT /meta/doo-version

Request:
  {
    "name": "door-version",
    "value": "2.0"
  }

Response:
  {
    "name": "door-version",
    "value": "2.0",
     "created_at":"2016/04/01 00:00:00"
  }
```


## DELETE /meta/:name

#### Params
None


#### Example

```
DELETE /meta/doo-version

```