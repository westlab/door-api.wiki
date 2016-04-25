All endpoints have prefix `/v1`.


| method | endpoint            | description                  | 
|--------|---------------------|------------------------------| 
| POST    | /browsings          | Create a browsing histories      | 
| GET    | /browsings          | Return browsing histories      | 
| GET    | /browsings/:id          | Return a browsing history      | 
| PUT    | /browsings/:id          | Update a browsing history      | 
| DELETE    | /browsings/:id          | Delete a browsing history      | 
| GET    | /meta               | Return all meta |         
| GET    | /meta/:name               | Return a meta |
| PUT    | /meta/:name               | Return update meta |
|POST     | /meta                 | Create meta   |
|DELETE| /meta/:name           | Delete a meta           |
| GET    | /btowsing_histogram | Return histogram of browsing | 
| GET    | /ip_rank            | Return IP ranking            | 
| GET    | /word_rank          | Return Word ranking          | 
| GET    | /domain_rank        | Return domain ranking        | 
| GET    | /stat               | Return statistic information | 

## GET /browsings
Return browsing history

#### Params

| name | description                                                     | 
|------|-----------------------------------------------------------------| 
| size | The number of the result of browsing | 
#### Example

```
```

## GET /browsings/:id

### Params
None

### Example

```
```


## PUT /browsings/:id

### Params
None

### Example

```
```

## DELETE /browsings/:id

### Params
None

### Example

```
```

## GET /browsing_histogram
Return browsing histogram

#### Params

#### Example


## GET /word_rank
word ranking

### Params

| name | description                                                     | 
|------|-----------------------------------------------------------------| 
| size | The number of record in word table which generates word ranking | 


### Example
```json

[
  {
    "name": "baz",
    "count": 138
  },
  {
    "name": "foo",
    "count": 15
  },
  {
    "name": "var",
    "count": 4
  },
  {
    "name": "bar",
    "count": 4
  }
]
```



## GET /domain_rank
domain ranking

### Params

| name | description                                                     | 
|------|-----------------------------------------------------------------| 
| size | The number of the result | 


### Example
```json

[
  {
    "name": "google.com",
    "count": 138
  },
  {
    "name": "yahoo.com",
    "count": 15
  },
  {
    "name": "amazon.com",
    "count": 4
  },
  {
    "name": "ifttt.com",
    "count": 4
  }
]
```



## GET /ip_rank
src ip ranking

### Params

| name | description                                                     | 
|------|-----------------------------------------------------------------| 
| size | The number of the result | 


### Example
```json

[
  {
    "name": "1.1.1.1",
    "count": 138
  },
  {
    "name": "22.2.2.2",
    "count": 15
  },
  {
    "name": "12.122.22.2",
    "count": 4
  },
  {
    "name": "3.4.4.4",
    "count": 4
  }
]
```