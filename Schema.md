# **`Users`**

| column_name     | datatype | detail                |
|-----------------|----------|-----------------------|
| id              | integer  | not null, primary key |
| fname           | string   | not null              |
| lname           | string   | not null              |
| email           | string   | not null              |
| zipcode         | integer  | not null              |
| prof_pic_id     | integer  | not null              |
| password_digest | string   | not null              |
| session_token   | string   | not null              |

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
| price_range | string   | not null              |


# **`Reviews`**
| column_name | datatype | detail                |
|-------------|----------|-----------------------|
| id          | integer  | not null, primary key |
| author_id   | integer  | not null              |
| business_id | integer  | not null              |
| body        | text     | not null              |
| rating      | integer  | not null              |


# **`Category`**
| column_name | datatype | detail                |
|-------------|----------|-----------------------|
| id          | integer  | not null, primary key |
| category    | string   | not null              |
| business_id | integer  | not null              |

# **`Mark`**
| column_name | datatype | detail                |
|-------------|----------|-----------------------|
| id          | integer  | not null, primary key |
| review_id   | integer  | not null              |
| user_id     | integer  | not null              |
| mark_type   | string   | not null              |

# **`Images`**
| column_name | datatype | detail                |
|-------------|----------|-----------------------|
| id          | integer  | not null, primary key |
| business_id | integer  | not null              |
| img_url     | string   | not null              |
| user_id     | integer  | not null              |

# **`Profile_Pics`**
| column_name | datatype | detail                |
|-------------|----------|-----------------------|
| id          | integer  | not null, primary key |
| img_url     | string   | not null              |
