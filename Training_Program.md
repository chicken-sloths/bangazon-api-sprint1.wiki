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

### `GET /training-programs`
Returns an array of `Training Program`s:
```json
[
  {
    "training_program_id": 0,
    "max_capacity": 17,
    "start_date": "2017-11-23T21:57:41.704Z",
    "end_date": "2018-02-20T02:15:39.657Z",
    "name": "Communications 101"
  },
  {
    "training_program_id": 1,
    "max_capacity": 17,
    "start_date": "2015-03-27T03:45:27.870Z",
    "end_date": "2017-10-10T14:34:03.924Z",
    "name": "Optimization 101"
  }
]
```

### `GET /training-programs/:id`
Returns a single `Training Program`:
```json
{
  "training_program_id": 1,
  "max_capacity": 17,
  "start_date": "2015-03-27T03:45:27.870Z",
  "end_date": "2017-10-10T14:34:03.924Z",
  "name": "Optimization 101"
}
```

### `POST /training-programs`, `PUT /training-programs/:id`
Expected request body:
```json
{
  "training_program_id": 1,
  "max_capacity": 17,
  "start_date": "2015-03-27T03:45:27.870Z",
  "end_date": "2017-10-10T14:34:03.924Z",
  "name": "Optimization 101"
}
```
Returns the `id` of the new/edited `Training Program`.

### `DELETE /training-programs/:id`
Returns the number of deleted rows.