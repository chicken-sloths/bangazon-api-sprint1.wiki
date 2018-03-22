## Properties
- `training_program_id`: primary key
- `start_date`, `end_date`
- `max_capacity`
- `name`

## Endpoints
|Endpoint|Method|Purpose|
|-|-|-|
|`/training_programs`|`GET`|Get all training programs|
|`/training_programs`|`POST`|Create new training program|
|`/training_programs/:id`|`GET`|Get one training program by ID|
|`/training_programs/:id`|`PUT/PATCH`|Edit existing training program|
|`/training_programs/:id`|`DELETE`|Delete existing training program|