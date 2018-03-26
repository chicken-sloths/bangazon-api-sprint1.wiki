## Properties
- `employee_id`: primary key
- `first_name`, `last_name`
- `department_id`: foreign key for `Department`

## Endpoints
|Endpoint|Method|Purpose|
|-|-|-|
|`/employees`|`GET`|Get all employees|
|`/employees`|`POST`|Create new employee|
|`/employees/:id`|`GET`|Get one employee by ID|
|`/employees/:id`|`PUT`|Edit existing employee|

### `GET /employees`
Returns an array of `Employee`s:
```json
[
  {
    "employee_id": 0,
    "first_name": "Lillie",
    "last_name": "Zulauf",
    "department_id": 4
  },
  {
    "employee_id": 1,
    "first_name": "Carlotta",
    "last_name": "Rice",
    "department_id": 8
  }
]
```

### `GET /employees/:id`
Returns an `Employee`:
```json
{
  "employee_id": 1,
  "first_name": "Carlotta",
  "last_name": "Rice",
  "department_id": 8
}
```

### `POST /employees`, `PUT /employees/:id`
Expected request body:
```json
{
  "employee_id": 1,
  "first_name": "Carlotta",
  "last_name": "Rice",
  "department_id": 8
}
```
Returns the `id` of the new/edited `Employee`.