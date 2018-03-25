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

### `GET /product-type/21`

Sample response:

```json
{
   "product_type_id": 21,
   "title": "Jewelry"
}
```