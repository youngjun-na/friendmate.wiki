### `users`
| column name       | data type | details                   |
|-------------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `first_name`      | string    | not null, indexed         |
| `last_name`       | string    | not null, indexed         |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `email`           | string    | not null, indexed, unique |
| `birthday`        | date      | not null                  |
| `gender`          | string    | not null, inclusion       |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |
* index on `first_name, last_name`
* index on `session_token, email, unique: true`

### `posts`
| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `body`        | text      | not null                       |
| `author_id`   | integer   | not null, indexed, foreign key |
| `host_id`     | integer   | not null, indexed, foreign key |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |

* `author_id` references `users`, indicates author of post
* `host_id` references `users`, indicates whose wall post was made
* index on `author_id, host_id`

### `comments`
| column name         | data type | details                        |
|---------------------|-----------|--------------------------------|
| `id`                | integer   | not null, primary key          |
| `body`              | text      | not null                       |
| `author_id`         | integer   | not null, indexed, foreign key |
| `post_id`           | integer   | not null, indexed, foreign key |
| `parent_comment_id` | integer   | foreign key                    |
| `created_at`        | datetime  | not null                       |
| `updated_at`        | datetime  | not null                       |
* `author_id` references `users`, indicates author of comment
* `post_id` references `posts`, indicates which post comment was made under
* `parent_comment_id` references `comments`, indicates (if any) comment the comment was a reply to
* index on `author_id, post_id`

### `friends`
| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `request_id`  | integer   | not null, indexed, foreign key |
| `received_id` | integer   | not null, indexed, foreign key |
| `pending`     | boolean   | not null, inclusion            |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |
* `request_id` references `users`, indicates who sent friend request
* `received_id` references `users`, indicates who received request
* index on `[:request_id, :received_id], unique: true`

### `likes`
| column name    | data type | details                        |
|----------------|-----------|--------------------------------|
| `id`           | integer   | not null, primary key          |
| `user_id`      | integer   | not null, indexed, foreign_key |
| `likable_id`   | integer   | not null, indexed, foreign_key |
| `likable_type` | string    | not null                       |
* `user_id` references `users`, indicates the liker
* index on `[user_id, likable_id, likable_type], unique: true`

### `albums`
| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `user_id`     | integer   | not null, indexed, foreign_key |
| `description` | string    | not null                       |
* `user_id` references `users`, indicates the creator of album
* index on `id, user_id`