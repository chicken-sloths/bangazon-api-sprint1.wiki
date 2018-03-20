|Endpoint|Method|Purpose|
|-|-|-|
|`/customers`|`GET`|Get all customers|
|`/customers`|`POST`|Create new customer|
|`/customers/:id`|`GET`|Get one customer by ID|
|`/customers/:id`|`PUT/PATCH`|Edit existing customer|

### `GET /customers?active=false`
Should only return customers who haven't placed any orders yet.