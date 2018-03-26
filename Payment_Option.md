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

### `GET /payment-options`
Returns an array of `Payment Option`s:
```json
[
  {
    "payment_option_id": 0,
    "type": "withdrawal",
    "account_number": "12556622",
    "customer_id": 1
  },
  {
    "payment_option_id": 1,
    "type": "invoice",
    "account_number": "79276766",
    "customer_id": 9
  }
]
```
### `GET /payment-options/:id`
Returns a `Payment Option` object:
```json
{
  "payment_option_id": 1,
  "type": "invoice",
  "account_number": "79276766",
  "customer_id": 9
}
```

### `POST /payment-options`
Expected request body:
```json
{
  "payment_option_id": 1,
  "type": "invoice",
  "account_number": "79276766",
  "customer_id": 9
}
```

### `PUT /payment-options/:id`
Expected request body:
```json
{
  "payment_option_id": 1,
  "type": "invoice",
  "account_number": "79276766",
  "customer_id": 9
}
```

### `DELETE /payment-options/:id`
Returns the number of rows deleted.