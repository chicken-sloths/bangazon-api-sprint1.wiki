## Properties
- `product_key`: primary key
- `price`
- `title`
- `description`
- `product_type_id`: foreign key for `Product_Type`
- `creator_id`: foreign key for `Customer`

## Endpoints
|Endpoint|Method|Purpose|
|-|-|-|
|`/products`|`GET`|Get all products|
|`/products`|`POST`|Create new product|
|`/products/:id`|`GET`|Get one product by ID|
|`/products/:id`|`PUT`|Edit existing product|
|`/products/:id`|`DELETE`|Delete existing product|

### `POST /products/`
Expected request body:
```json
{
  "price": "199999999.99",
  "title": "The Red Jewel",
  "description": "A red jewel",
  "product_type_id": "1",
  "creator_id": "1"
}
```
Returns `id` of new `Product`.

### `PUT /products/:id`
Expected request body:
```json
{
  "price": "199999999.99",
  "title": "The Blue Jewel",
  "description": "A bluejewel",
  "product_type_id": "1",
  "creator_id": "1"
}
```
Returns `id` of `Product`.

### `DELETE /products/:id`
Returns `amount` of `rows` deleted.