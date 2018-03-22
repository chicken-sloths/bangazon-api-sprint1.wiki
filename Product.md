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
|`/products/:id`|`PUT/PATCH`|Edit existing product|
|`/products/:id`|`DELETE`|Delete existing product|