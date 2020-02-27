 **`user`**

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

**`organization`**

| column name | data type | details               |
|-------------|-----------|-----------------------|
| `id`          | integer   | not null, primary key |
| `name`        | string    | not null              |
| `created_at`  | datetime  | not null              |
| `updated_at`  | datetime  | not null              |

**`event`**

| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `title`           | string    | not null                  |
| `details`         | string    |                           |
| `code`            | string    | not null, unique, indexed |
| `organization_id` | integer   | not null, indexed         |
| `ended`           | boolean   | not null, indexed         |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

* index on code, unique: true
* index on organization_id
* index on ended

**`question`**

| column name | data type | details               |
|-------------|-----------|-----------------------|
| `id`          | integer   | not null, primary key |
| `body`        | text      | not null              |
| `user_id`     | integer   | not null, indexed     |
| `event_id`    | integer   | not null, indexed     |
| `created_at`  | datetime  | not null              |
| `answered`    | boolean   | not null, indexed     |

* index on user_id
* index on event_id
* index on answered

**`vote`**

| column name | data type | details           |
|-------------|-----------|-------------------|
| `user_id`     | integer   | not null          |
| `question_id` | integer   | not null, indexed |
| `is_upvote`   | boolean   | not null          |

* index on [:question_id, :user_id], unique true
* index on [:question_id, :is_upvote]
