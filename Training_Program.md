## Properties
- `training_program_id`: primary key
- `start_date`, `end_date`
- `max_capacity`
- `name`

## Endpoints
|Endpoint|Method|Purpose|
|-|-|-|
|`/training-programs`|`GET`|Get all training programs|
|`/training-programs`|`POST`|Create new training program|
|`/training-programs/:id`|`GET`|Get one training program by ID|
|`/training-programs/:id`|`PUT`|Edit existing training program|
|`/training-programs/:id`|`DELETE`|Delete existing training program|