### `users`

| Column Name     | Data Type | Details                   |
|-----------------|-----------|---------------------------|
| `id`            | integer   | not null, primary key     |
| `first_name`    | string    | not null                  |
| `last_name`     | string    | not null                  |
| `email`         | string    | not null, indexed, unique |
|`password_digest`| string    | not null                  |
| `session_token` | string    | not null, indexed, unique |
| `created_at`    | datetime  | not null                  |
| `updated_at`    | datetime  | not null                  |
* index on `email`, unique: true
* index on `session_token`, unique: true
* has_many :cart_items
* has_many :reviews

### `products`
| Column Name   | Data Type | Details               |
|---------------|-----------|-----------------------|
| `id`          | integer   | not null, primary key |
| `name`        | string    | not null, indexed     |
| `shade`       | string    | not null              |
| `description` | text      | not null              |
| `details`     | text      | not null              |
| `ingredients` | text      | not null              |
| `how_to_use`  | text      | not null              |
| `price`       | integer   | not null              |
| `category`    | string    | not null              |
| `created_at`  | datetime  | not null              |
| `updated_at`  | datetime  | not null              |
* index on `name`
* has_many :reviews
* has_many :cart_items?? Note: I'm unsure on how to link it to a cart

### `cart_items`
| Column Name  | Data Type | Details                        |
|--------------|-----------|--------------------------------|
| `id`         | integer   | not null, primary key          |
| `user_id`    | integer   | not null, indexed, foreign key |
| `product_id` | integer   | not null, indexed, foreign key |
| `quantity`   | integer   | not null                       |
| `created_at` | datetime  | not null                       |
| `updated_at` | datetime  | not null                       |
* index on `user_id`, unique: true
* index on `product_id`, unique: true
* belongs_to :user through `user_id`
* belongs_to :product through `product_id`

### `reviews`
| Column Name  | Data Type | Details                        |
|--------------|-----------|--------------------------------|
| `id`         | integer   | not null, primary key          |
| `title`      | string    | not null                       |
| `body`       | text      | not null                       |
| `score`      | integer   | not null                       |
| `author_id`  | integer   | not null, indexed, foreign key |
| `product_id` | integer   | not null, indexed, foreign key |
| `created_at` | datetime  | not null                       |
| `updated_at` | datetime  | not null                       |
* index on `author_id`, unique: true
* index on `product_id`, unique: true
* belongs_to :author through `user_id`
* belongs_to :product through `product_id`