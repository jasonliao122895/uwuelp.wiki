# **`Users`**

| column_name     | datatype | detail                |
|-----------------|----------|-----------------------|
| id              | integer  | not null, primary key |
| fname           | string   | not null              |
| lname           | string   | not null              |
| email           | string   | not null              |
| zipcode         | integer  | not null              |
| prof_pic_id     | integer  |                       |
| password_digest | string   | not null              |
| session_token   | string   | not null              |
* index on `email, session_token, unique: true`
* `users` has_many `reviews, mark, image`
* `user` belongs to `profPic`

# **`Businesses`**
| column_name | datatype | detail                |
|-------------|----------|-----------------------|
| id          | integer  | not null, primary key |
| name        | string   | not null              |
| address     | string   | not null              |
| city        | string   | not null              |
| state       | string   | not null              |
| zipcode     | integer  | not null              |
| latitude    | float    | not null              |
| longitude   | float    | not null              |
| phone       | string   | not null              |
| website     | string   | not null              |
* `businesses` has_many `reviews, categories, images`

# **`Reviews`**
| column_name | datatype | detail                |
|-------------|----------|-----------------------|
| id          | integer  | not null, primary key |
| author_id   | integer  | not null, foreign key |
| business_id | integer  | not null, foreign key |
| body        | text     | not null              |
| rating      | integer  | not null              |
* index on `author_id, business_id`
* `author_id` references `users`
* `business_id` references `businesses`
* `reviews` belongs_to `users` and `businesses`
* `reviews` has_many `marks`

# **`Categories`**
| column_name | datatype | detail                         |
|-------------|----------|--------------------------------|
| id          | integer  | not null, primary key          |
| category    | string   | not null                       |
| price_range | string   | not null                       |
| delivery    | boolean  | not null                       |
| business_id | integer  | not null, indexed, foreign key |
* index on `business_id`
* `business_id` references `businesses`

# **`Mark`**
| column_name | datatype | detail                         |
|-------------|----------|--------------------------------|
| id          | integer  | not null, primary key          |
| review_id   | integer  | not null, indexed, foreign key |
| user_id     | integer  | not null, indexed, foreign key |
| mark_type   | string   | not null                       |
* index in `review_id, user_id`
* `user_id` references `users`
* `review_id` references `reviews`
* `marks` belongs_to `review` and `user`

# **`Images`**
| column_name | datatype | detail                         |
|-------------|----------|--------------------------------|
| id          | integer  | not null, primary key          |
| business_id | integer  | not null, indexed, foreign key |
| img_url     | string   | not null                       |
| user_id     | integer  | not null, indexed, foreign key |
* index in `business_id, user_id`
* `business_id` references businesses
* `user_id` references users
* images belongs_to `business and user`

# **`Profile_Pics`**
| column_name | datatype | detail                |
|-------------|----------|-----------------------|
| id          | integer  | not null, primary key |
| img_url     | string   | not null              |
* `profile_pics` has_many `users`
