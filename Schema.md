# Database Schema

## `users`

| column name       | data type | details                   |
|-------------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `username`        | string    | not null, indexed, unique |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

* index on `username, unique: true`
* index on `session_token, unique: true`

## `tracks`

| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| `id`            | integer   | not null, primary key     |
| `title`         | string    | not null, indexed         |
| `album`         | string    | not null                  |
| `lyrics`        | text      | not null                  |
| `artist_id`     | integer   | not null, indexed, foreign key |
| `created_at`    | datetime  | not null                  |
| `updated_at`    | datetime  | not null                  |

* `artist_id` references `artists`
* index on `title`
* index on `artist_id`

## `artists`

| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| `id`            | integer   | not null, primary key     |
| `name`          | string    | not null, indexed, unique |
| `bio`           | text      | not null                  |
| `created_at`    | datetime  | not null                  |
| `updated_at`    | datetime  | not null                  |

* index on `name, unique: true`


## `annotations`

| column name   | data type | details                            |
|---------------|-----------|------------------------------------|
| `id`          | integer   | not null, primary key              |
| `body`        | text      | not null                           |
| `start_index` | integer   | not null                           |
| `end_index`   | integer   | not null                           |
| `user_id`     | integer   | not null, indexed, foreign_key     |
| `track_id`    | integer   | not null, indexed, foreign_key     |
| `created_at`  | datetime  | not null                           |
| `updated_at`  | datetime  | not null                           |

* `user_id` references `users`
* `track_id` references `tracks`
* index on `user_id`
* index on `track_id`

## `comments`

| column name     | data type | details                            |
|-----------------|-----------|------------------------------------|
| `id`            | integer   | not null, primary key              |
| `body`          | text      | not null                           |
| `annotation_id` | integer   | indexed, foreign_key               |
| `track_id`      | integer   | not null, indexed, foreign_key     |
| `user_id`       | integer   | not null, indexed, foreign_key     |
| `created_at`    | datetime  | not null                           |
| `updated_at`    | datetime  | not null                           |

* `user_id` references `users`
* `track_id` references `tracks`
* `annotation_id` references an optional parent Annotation
* * comments without parent Annotations are "Song Comments"
* index on `user_id`
* index on `track_id`

## `upvotes`

| column name     | data type | details               |
|-----------------|-----------|-----------------------|
| `id`            | integer   | not null, primary key |
| `user_id`       | integer   | not null, indexed, foreign_key |
| `annotation_id` | integer   | not null, indexed, foreign_key |
| `created_at`    | datetime  | not null                       |
| `updated_at`    | datetime  | not null                       |

* `user_id` references `users`
* `annotation_id` references `annotations`
* index on `[:annotation_id, :user_id], unique: true`

