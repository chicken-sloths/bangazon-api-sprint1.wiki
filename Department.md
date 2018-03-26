## Properties
- `department_id`: primary key
- `supervisor_id`: foreign key for `Employee`
- `expense_budget`
- `name`

## Endpoints

|Endpoint|Method|Purpose|
|-|-|-|
|`/departments`|`GET`|Get all departments|
|`/departments`|`POST`|Create new department|
|`/departments/:id`|`GET`|Get one department by ID|
|`/departments/:id`|`PUT`|Edit existing department|

### `GET /departments`
Returns a list of `Department`s:
```json
[
  {
    "department_id": 0,
    "supervisor_id": 9,
    "expense_budget": 5000,
    "name": "Kids"
  },
  {
    "department_id": 1,
    "supervisor_id": 2,
    "expense_budget": 10000,
    "name": "Movies"
  }
]
```

### `GET /departments/:id`
Returns a single `Department`.
```json
{
  "department_id": 0,
  "supervisor_id": 9,
  "expense_budget": 5000,
  "name": "Kids"
}
```

### `POST /departments`
Expected request body:

```json
{
  "department_id": 0,
  "supervisor_id": 9,
  "expense_budget": 5000,
  "name": "Kids"
}
```
Returns `id` of new `Department` object.

### `PUT /departments/:id`
Expected request body:

```json
{
  "department_id": 0,
  "supervisor_id": 9,
  "expense_budget": 5000,
  "name": "Kids"
}
```
Returns `id` of updated `Department` object.