## `user`

| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `username`        | string    | not null, indexed, unique |
| `email`           | string    | not null, indexed, unique |
| `password_digest` | password  | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `organization_id` | integer   | not null, indexed         |
| `is_admin`        | boolean   | not null                  |
| `created_at`      | datetime  | not null                  |
| `udpated_at`      | datetime  | not null                  |

* index on username, unique: true
* index on email, unique: true
* index on session_token, unique: true
* index on organization_id

## `organization`

| column name | data type | details               |
|-------------|-----------|-----------------------|
| `id`          | integer   | not null, primary key |
| `name`        | string    | not null              |
| `created_at`  | datetime  | not null              |
| `updated_at`  | datetime  | not null              |

## `event`

| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `title`           | string    | not null                  |
| `details`         | string    |                           |
| `code`            | string    | not null, unique, indexed |
| `organization_id` | integer   | not null, indexed         |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

* index on code, unique: true
* index on organization_id

## `question`

| column name | data type | details               |
|-------------|-----------|-----------------------|
| `id`          | integer   | not null, primary key |
| `body`        | text      | not null              |
| `user_id`     | integer   | not null, indexed     |
| `event_id`    | integer   | not null, indexed     |
| `created_at`  | datetime  | not null              |

* index on user_id
* index on event_id

## Vote
* user_id
* event_id
* up (bool)


