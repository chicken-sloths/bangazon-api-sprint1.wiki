## Properties
- `order_id`: primary key
- `customer_id`: foreign key for `Customer`
- `payment_option_id`: foreign key for `Payment_Option`

## Endpoints
|Endpoint|Method|Purpose|
|-|-|-|
|`/orders`|`GET`|Get all orders|
|`/orders`|`POST`|Create new order|
|`/orders/:id`|`GET`|Get one order by ID|
|`/orders/:id`|`PUT`|Edit existing order|
|`/orders/:id`|`DELETE`|Delete existing order|

### `GET /orders/:id`

Sample response:

```json
{
   "order_id": 21,
   "customer_id": 16,
   "payment_type_id": 83,
   "Products": [
      {
         "product_id": 156,
         "name": "Kite",
         "price": 14.25,
         "quantity": 1
      },
      {
         "product_id": 212,
         "name": "Roller blades",
         "price": 88.99,
         "quantity": 1
      }
   ]
}
```



```
### `GET /orders/`
Returns `array` of `Orders`.
```
[
  {
   "order_id": 1,
   "customer_id": 16,
   "payment_type_id": 83
  },
  {
   "order_id": 2,
   "customer_id": 40,
   "payment_type_id": 3
  },
  {
    "order_id": 3,
    "customer_id": 2,
    "payment_type_id": 9
  }
]
```

### `POST /products/`
Expected request body:
```json
{
   "customer_id": 16,
   "payment_type_id": 83
}
```
Returns `id` of new `Product`.

### `PUT /products/:id`
Expected request body:
```json
{
   "customer_id": 16,
   "payment_type_id": 83
}
```
Returns `id` of new/edited `Product`.

### `DELETE /products/:id`
Returns `amount` of `rows` deleted.