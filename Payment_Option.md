## Properties
- `payment_option_id`: primary key
- `type`
- `account_number`
- `customer_id`: foreign key for `Customer`

## Endpoints
|Endpoint|Method|Purpose|
|-|-|-|
|`/payment-types`|`GET`|Get all payment types|
|`/payment-types`|`POST`|Create new payment type|
|`/payment-types/:id`|`GET`|Get one payment type by ID|
|`/payment-types/:id`|`PUT`|Edit existing payment type|
|`/payment-types/:id`|`DELETE`|Delete existing payment type|