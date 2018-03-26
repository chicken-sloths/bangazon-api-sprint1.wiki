## Properties
- `product_type_id`: primary key
- `title`: title of the product_type

## Endpoints
|Endpoint|Method|Purpose|
|-|-|-|
|`/product-types`|`GET`|Get all product types|
|`/product-types`|`POST`|Create new product type|
|`/product-types/:id`|`GET`|Get one product type by ID|
|`/product-types/:id`|`PUT`|Edit existing product type|
|`/product-types/:id`|`DELETE`|Delete existing product type|

### `GET /product-types`
Returns a list of `Product Type`s:
```json
[
  {
    "product_type_id": 0,
    "title": "Garden"
  },
  {
    "product_type_id": 1,
    "title": "Movies"
  }
]
```

### `GET /product-types/21`

Returns a `Product Type`:
```json
{
   "product_type_id": 21,
   "title": "Jewelry"
}
```

### `POST `/product-types`, `PUT /product-types/:id`
Expected request body:
```json
{
  "product_type_id": 1,
  "title": "Movies"
}
```
Returns the `id` of the new/edited `Product Type`.

### `DELETE /product-types`
Returns the number of rows deleted.