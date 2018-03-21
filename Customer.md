## Properties
- `customer_id`: unique autoincrementing integer id
- `first_name`, `last_name`: strings
- `account_creation_date`
- `street_address`, `city`, `state`, `postal_code`
- `phone_number`

## Endpoints

|Endpoint|Method|Purpose|
|-|-|-|
|`/customers`|`GET`|Get all customers|
|`/customers`|`POST`|Create new customer|
|`/customers/:id`|`GET`|Get one customer by ID|
|`/customers/:id`|`PUT/PATCH`|Edit existing customer|
|`/customers?active=false`|`GET`|Get customers who haven't placed any orders yet|