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
### `GET /products/:id`
Returns `a` `Product`.
```
{
  "product_id": 4,
  "price": "9.00",
  "title": "Fantastic Wooden Pants",
  "description": "Handcrafted",
  "product_type_id": 4,
  "creator_id": 3
}
```
### `GET /products/`
Returns `array` of `Product`.
```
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

### `POST /products/`, `PUT /products/:id`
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
Returns `id` of new/edited `Product`.

### `DELETE /products/:id`
Returns `amount` of `rows` deleted.