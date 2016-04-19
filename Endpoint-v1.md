All endpoints has prefix `/v1`.


| method | endpoint            | description                  | 
|--------|---------------------|------------------------------| 
| GET    | /browsings          | Return browsing history      | 
| GET    | /btowsing_histogram | Return histogram of browsing | 
| GET    | /ip_rank            | Return IP ranking            | 
| GET    | /word_rank          | Return Word ranking          | 
| GET    | /domain_rank        | Return domain ranking        | 
| GET    | /stat               | Return statistic information | 


## /word_rank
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