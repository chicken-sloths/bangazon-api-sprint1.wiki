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

### `POST /computers/`, `PUT /compusters/:id`
Expected request body:
```json
{ "mac_address": "be:23:ab:d4:57:4f",
  "purchase_date": "2015-12-04T00:59:32.861Z",
  "decommission_date": "2016-10-06T21:33:09.058Z" }
```
Returns `id` of new `Computer`.