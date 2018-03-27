## Properties
- `customer_id`: primary key
- `first_name`, `last_name`
- `account_creation_date`
- `street_address`, `city`, `state`, `postal_code`
- `phone_number`

## Endpoints

|Endpoint|Method|Purpose|
|-|-|-|
|`/customers`|`GET`|Get all customers|
|`/customers`|`POST`|Create new customer|
|`/customers/:id`|`GET`|Get one customer by ID|
|`/customers/:id`|`PUT`|Edit existing customer|
|`/customers?active=false`|`GET`|Get customers who haven't placed any orders yet|

### `GET/customers/`
Expected content `returned`:
JSON Object of all customers in our database

### `POST /customers/`, `PUT /customers/:id`
Expected request body:
```json
{
	"first_name": "Skriz",
	"last_name": "Chupsman",
	"account_creation_date": "2001-10-22T15:52:23.254Z",
	"street_address": "1999 Very Real Road",
	"city": "Yupsville",
	"state": "Ca",
	"postal_code": "83920",
	"phone_number": "(555) 555-3454"
}
```
Returns `id` of new `Customer`.

### `PUT /customers/:id`
Expected request body:
```json
{
	"first_name": "Skriz",
	"last_name": "Chupsman",
	"account_creation_date": "2001-10-22T15:52:23.254Z",
	"street_address": "1999 Very Real Road",
	"city": "Yupsville",
	"state": "Ca",
	"postal_code": "83920",
	"phone_number": "(555) 555-3454"
}
```
Returns `id` of new `Customer`.