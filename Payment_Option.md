## Properties
- `payment_option_id`: primary key
- `type`
- `account_number`
- `customer_id`: foreign key for `Customer`

## Endpoints
|Endpoint|Method|Purpose|
|-|-|-|
|`/payment_types`|`GET`|Get all payment types|
|`/payment_types`|`POST`|Create new payment type|
|`/payment_types/:id`|`GET`|Get one payment type by ID|
|`/payment_types/:id`|`PUT/PATCH`|Edit existing payment type|
|`/payment_types/:id`|`DELETE`|Delete existing payment type|