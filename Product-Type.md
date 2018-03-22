## Properties
- `product_type_id`: primary key
- `title`: title of the product_type

## Endpoints
|Endpoint|Method|Purpose|
|-|-|-|
|`/product-type`|`GET`|Get all product types|
|`/product-type`|`POST`|Create new product type|
|`/product-type/:id`|`GET`|Get one product type by ID|
|`/product-type/:id`|`PUT/PATCH`|Edit existing product type|
|`/product-type/:id`|`DELETE`|Delete existing product type|

### `GET /product-type/21`

Sample response:

```json
{
   "product_type_id": 21,
   "title": "Jewelry"
}
```