# `users`
| **column name**   | **data type** | **details**               |
|-------------------|---------------|---------------------------|
| `id`              | integer       | not null, primary key     |
| `email`           | string        | not null, unique, indexed |
| `name`            | string        | not null                  |
| `password_digest` | string        | not null                  |
| `session_token`   | string        | not null, unique, indexed |
| `created_at`      | datetime      | not null                  |
| `modified_at`     | datetime      | not null                  |
* index on `email`, `unique: true`
* index on `session_token`, `unique: true`
* `has_one` `cart`
* `has_many` `reviews`


# `products`
| **column name** | **data type** | **details**           |
|------------------|---------------|-----------------------|
| `id`             | integer       | not null, primary key |
| `name`           | string        | not null              |
| `product_preview`| string        | not null, indexed     |
| `description`    | text          | not null              |
| `category`       | string        | not null, indexed     |
| `color`          | string        | not null, indexed     |
| `size`           | integer       | not null, indexed     |
| `price`          | float         | not null              |
| `created_at`     | datetime      | not null              |
| `modified_at`    | datetime      | not null              |
* `has_many` `reviews`


# `cart_items`
| **column name** | **data type** | **details**               |
|-----------------|---------------|---------------------------|
| `id`            | integer       | not null, primary key     |
| `user_id`       | bigint        | not null, unique, indexed |
| `product_id`    | bigint        | not null, indexed         |
| `quantity`      | integer       | not null                  |
| `created_at`    | datetime      | not null                  |
| `modified_at`   | datetime      | not null                  |
* `belongs_to` `user`
* `has_many` `products`
* `foreign_key`: `user_id`
* `foreign_key`: `product_id`


# `reviews`
| **column name** | **data type** | **details**               |
|-----------------|---------------|---------------------------|
| `id`            | integer       | not null, primary key     |
| `user_id`       | bigint        | not null, unique, indexed |
| `product_id`    | bigint        | not null, indexed         |
| `body`          | text          | not null                  |
| `rating`        | integer       | not null                  |
| `created_at`    | datetime      | not null                  |
| `modified_at`   | datetime      | not null                  |
* `belongs_to` `user`
* `has_many` `products`
* `foreign_key`: `user_id`
* `foreign_key`: `product_id`