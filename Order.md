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
|`/orders/:id`|`PUT/PATCH`|Edit existing order|
|`/orders/:id`|`DELETE`|Delete existing order|

### `GET /orders/:id`

Sample response:

```json
{
   "order_id": 21,
   "customer_id": 16,
   "payment_type_id": 83,
   "products": [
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