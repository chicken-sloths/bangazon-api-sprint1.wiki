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
|`/departments/:id`|`PUT/PATCH`|Edit existing department|