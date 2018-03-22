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
|`/employees/:id`|`PUT/PATCH`|Edit existing employee|