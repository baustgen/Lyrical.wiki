# Database Schema

## `users`

| column name       | data type | details                   |
|-------------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `username`        | string    | not null, indexed, unique |
| `email`           | string    | not null, indexed, unique |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

* index on `username, unique: true`
*index on `email, unique: true`
*index on `session_token, unique: true`

## `Tracks`

| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| `id`            | integer   | not null, primary key     |
| `title`         | string    | not null, indexed         |
| `artist`        | string    | not null                  |
| `album`         | string    | not null                  |
| `created_at`    | datetime  | not null                  |
| `updated_at`    | datetime  | not null                  |

* index on title

## `Annotations`

| column name   | data type | details                            |
|---------------|-----------|------------------------------------|
| `id`          | integer   | not null, primary key              |
| `body`        | text      | not null                           |
| `start_index` | integer   | not null                           |
| `end_index`   | integer   | not null                           |
| `user_id`     | integer   | not null, indexed, foreign_key     |
| `track_id`    | string    | not null, indexed, foreign_key     |

