# `users`
| **column name**   | **data type** | **details**               |
|-------------------|---------------|---------------------------|
| `id`              | bigint        | not null, primary key     |
| `email`           | string        | not null, unique, indexed |
| `name`            | string        | not null                  |
| `password_digest` | string        | not null                  |
| `session_token`   | string        | not null, unique, indexed |
| `created_at`      | timestamp     | not null                  |
| `modified_at`     | timestamp     | not null                  |

* index on `email`, `unique: true`
* index on `session_token`, `unique: true`
* `has_one` `cart`
* `has_many` `reviews`
