##  `users`

| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `name`            | string    | not null, indexed, unique |
| `lastname`        | string    | not null, indexed, unique |
| `email`           | string    | not null, indexed, unique |
| `password_digest` | password  | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `is_admin`        | boolean   | not null                  |
| `created_at`      | datetime  | not null                  |
| `udpated_at`      | datetime  | not null                  |


* index on email, unique: true
* index on session_token, unique: true


## `events`

| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `title`           | string    | not null                  |
| `start_date`      | string    | not null,                 |
| `end_date`        | string    | not null,                 |
| `code`            | string    | not null, unique, indexed |
| `is_ended`        | boolean   | not null.                 |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

* index on code, unique: true

## `questions`

| column name | data type | details               |
|-------------|-----------|-----------------------|
| `id`          | integer   | not null, primary key.         |
| `body`        | text      | not null, foreign key          |
| `user_id`     | integer   | not null, indexed, foreign key |
| `event_id`    | integer   | not null, indexed, foreign key |
| `answered`    | boolean   | not null, indexed              |
| `created_at`  | datetime  | not null                       |


* index on user_id
* index on event_id
* index on answered

## `votes`

| column name | data type | details           |
|-------------|-----------|-------------------|
| `user_id`     | integer   | not null, foreign key           |
| `question_id` | integer   | not null, indexed, foreign key  |
| `upvote`      | integer   |                                 |
 
* index on [:question_id, :user_id], unique true
* index on [:question_id, :upvote]
