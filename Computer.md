## Properties
- `computer_id`: primary key
- `purchase_date`, `decommission_date`

## Endpoints

|Endpoint|Method|Purpose|
|-|-|-|
|`/computers`|`GET`|Get all computers|
|`/computers`|`POST`|Create new computer|
|`/computers/:id`|`GET`|Get one computer by ID|
|`/computers/:id`|`PUT`|Edit existing computer|
|`/computers/:id`|`DELETE`|Delete one computer by ID|

### `GET /computers`
Returns an array of `Computer`s.
```json
[
  {
    "computer_id": 0,
    "mac_address": "0e:d8:3e:cc:4f:c1",
    "purchase_date": "2016-10-08T13:17:00.534Z",
    "decommission_date": "2017-06-22T09:18:52.019Z"
  },
  {
    "computer_id": 1,
    "mac_address": "41:09:b5:24:50:f1",
    "purchase_date": "2015-06-10T07:13:51.477Z",
    "decommission_date": "2018-01-31T21:07:43.552Z"
  }
]
```

### `POST /computers`
Expected request body:
```json
{ "mac_address": "be:23:ab:d4:57:4f",
  "purchase_date": "2015-12-04T00:59:32.861Z",
  "decommission_date": "2016-10-06T21:33:09.058Z" }
```
Returns `id` of new `Computer`.

### `PUT /computers/:id`
Expected request body:
```json
{ "mac_address": "be:23:ab:d4:57:4f",
  "purchase_date": "2015-12-04T00:59:32.861Z",
  "decommission_date": "2016-10-06T21:33:09.058Z" }
```
Returns `id` of new `Computer`.