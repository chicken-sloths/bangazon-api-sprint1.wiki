## Properties
- `computer_id`: primary key
- `purchase_date`, `decommission_date`

## Endpoints

|Endpoint|Method|Purpose|
|-|-|-|
|`/computers`|`GET`|Get all computers|
|`/computers`|`POST`|Create new computer|
|`/computers/:id`|`GET`|Get one computer by ID|
|`/computers/:id`|`PUT/PATCH`|Edit existing computer|