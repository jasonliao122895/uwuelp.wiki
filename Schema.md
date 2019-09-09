# **`users`**

| column_name       | datatype | detail                |
|-------------------|----------|-----------------------|
| `id`              | integer  | not null, primary key |
| `fname`           | string   | not null              |
| `lname`           | string   | not null              |
| `uwuelite`        | boolean  | optional              |
| `friends`         | integer  | not null              |
| `photos`          | integer  | not null              |
| `email`           | string   | not null              |
| `zipcode`         | integer  | not null              |
| `birth_month`     | integer  | optional              |
| `birth_day`       | integer  | optional              |
| `birth_year`      | integer  | optional              |
| `password_digest` | string   | not null              |
| `session_token`   | string   | not null              |
* index on `email, session_token, unique: true`
* `users` has_many `reviews, marks`

# **`businesses`**
| column_name   | datatype | detail                |
|---------------|----------|-----------------------|
| `id`          | integer  | not null, primary key |
| `name`        | string   | not null, index       |
| `address`     | string   | not null, unique      |
| `city`        | string   | not null, index       |
| `state`       | string   | not null              |
| `zipcode`     | integer  | not null              |
| `category`    | string   | not null              |
| `sub_category`| string   |                       |
| `description` | text     | not null              |
| `open_hour`   | string   | not null              |
| `closing_hour`| string   | not null              |
| `latitude`    | float    | not null              |
| `longitude`   | float    | not null              |
| `phone`       | string   | not null, unique      |
| `website`     | string   | not null, unique      |
| `price_range` | string   | not null              |
| `parking`     | string   | not null              |
| `takeout`     | string   | not null              |
| `noise_level` | string   | not null              |
| `accept_card` | string   | not null              |
| `cater`       | string   | not null              |
| `wifi`        | string   | not null              |
* `businesses` has_many `reviews`

# **`reviews`**
| column_name   | datatype | detail                |
|---------------|----------|-----------------------|
| `id`          | integer  | not null, primary key |
| `author_id`   | integer  | not null, foreign key |
| `business_id` | integer  | not null, foreign key |
| `body`        | text     | not null              |
| `rating`      | integer  | not null              |
* index on `author_id, business_id`
* `author_id` references `users`
* `business_id` references `businesses`
* `reviews` belongs_to `users` and `businesses`
* `reviews` has_many `marks`


# **`mark`**
| column_name   | datatype | detail                         |
|---------------|----------|--------------------------------|
| `id`          | integer  | not null, primary key          |
| `review_id`   | integer  | not null, indexed, foreign key |
| `user_id`     | integer  | not null, indexed, foreign key |
| `mark_type `  | string   | not null                       |
* index in `review_id, user_id`
* `user_id` references `users`
* `review_id` references `reviews`
* `marks` belongs_to `review` and `user`


