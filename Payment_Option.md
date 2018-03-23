## Properties
- `payment_option_id`: primary key
- `type`
- `account_number`
- `customer_id`: foreign key for `Customer`

## Endpoints
|Endpoint|Method|Purpose|
|-|-|-|
|`/payment-options`|`GET`|Get all payment types|
|`/payment-options`|`POST`|Create new payment type|
|`/payment-options/:id`|`GET`|Get one payment type by ID|
|`/payment-options/:id`|`PUT`|Edit existing payment type|
|`/payment-options/:id`|`DELETE`|Delete existing payment type|