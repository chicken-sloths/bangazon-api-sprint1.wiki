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
Returns an array of `Product`s.
```json
[
  {
    "product_id": 0,
    "price": "19.00",
    "title": "Rustic Concrete Bacon",
    "description": "Intelligent",
    "product_type_id": 4,
    "creator_id": 24
  },
  {
    "product_id": 1,
    "price": "474.00",
    "title": "Fantastic Metal Bike",
    "description": "Sleek",
    "product_type_id": 0,
    "creator_id": 6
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