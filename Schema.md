## `users`

| Column Name   | Data Type   |Details                |
| ------------- |-------------| ----------------------|
| `id`          | integer     | not null, primary key |
| `username`    | string      | not null, index unique|
| `email`       | string      | not null, index unique|
| `name`        | string      |  optional             |
| `bio`         | string      |  optional             |
| `password_digest`| string   | not null              |
| `session_token`| string     | not null, index unique|
| `created_at`  | datetime    | not null              |
| `updated_at`  | datetime    | not null              |



## `posts`

| Column Name      | Data Type   | Details               |
|------------------|-------------|-----------------------|
| `id`             |integer      | not null, primary key |
| `location`       |string       | not null              |
| `body`           |string       | not null              |
| `author_id`      |integer      | not null, index, foreign key |
| `created_at`     | datetime    | not null              |
| `updated_at`     | datetime    | not null              |


## `likes`
| Column Name      | Data Type   | Details               |
|------------------|-------------|-----------------------|
| `id`             |integer      | not null, primary key |
| `user_id`        | integer     | not null, index, foreign key |
| `post_id`        |integer      | not null, index, foreign key |
| `comment_id`     |integer      | not null, index, foreign key |
| `likeable_type ` |string       | not null              |
| `likeable_id `   |string       | not null, index, foreign key |
| `created_at`     | datetime    | not null              |
| `updated_at`     | datetime    | not null              |


## `comments`
| Column Name      | Data Type   | Details               |
|------------------|-------------|-----------------------|
| `id`             |integer      | not null, primary key |
| `comment_body`   | string      | not null              |
| `user_id `       |integer      | not null, index, foreign key |
| `post_id`        |integer      | not null, index, foreign key |
| `created_at`     | datetime    | not null              |
| `updated_at`     | datetime    | not null              |


## `follows`
| Column Name      | Data Type   | Details               |
|------------------|-------------|-----------------------|
| `id`             |integer      | not null, primary key |
| `follower_id `        | integer     | not null, index, foreign key |
| `followee_id `   |integer      | not null, index, foreign key |
| `created_at`     | datetime    | not null              |
| `updated_at`     | datetime    | not null              |
