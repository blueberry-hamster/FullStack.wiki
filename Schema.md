# Database Schema
## `users`
| column name       | data type | details                   |
|-------------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `first_name`      | string    |                           |
| `last_name`       | string    |                           |
| `email`           | string    | not null, indexed, unique |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |
* index on `email, unique: true`
* index on `session_token, unique: true`

___


##  `product-frames`
| column name    | data type | details                   |
|----------------|-----------|---------------------------|
| `id`           | integer   | not null, primary key     |
| `name`         | string    | not null, indexed, unique |
| `tagline`      | text      | not null                  |
| `created_at`   | datetime  | not null                  |
| `updated_at`   | datetime  | not null                  |
* index on `name, unique: true`
* index on `category, unique: true`

##  `products`
| column name    | data type | details                   |
|----------------|-----------|---------------------------|
| `id`           | integer   | not null, primary key     |
|`product_frame_id`| string    | not null, indexed, unique, foreign_key|
|`variation-type`| string    | not null                  |
| `name`         | string    | not null                  |
| `description`  | text      | not null                  |
| `variations`   | blob      | not null                  |
| `created_at`   | datetime  | not null                  |
| `updated_at`   | datetime  | not null                  |
* index on `product_frame_id, unique: true`
* index on `category, unique: true`
* `product_frame_id` references `product_frames`

___


## `product-sizes`
| column name       | data type | details                   |
|-------------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `product_id`      | string    | not null, indexed, unique, foreign_key|
| `imperial`        | string    | not null, indexed, unique |
| `metric`          | string    | not null                  |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |
* index on `product_id, unique: true`
* index on `imperial, unique: true`
* `product_id` references `products`

## `product-categories`
| column name       | data type | details                   |
|-------------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `product_id`      | string    | not null, indexed, unique, foreign_key|
| `name`            | string    | not null                  |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |
* index on `product_id, unique: true`
* `product_id` references `products`

## `product-tags`
| column name       | data type | details                   |
|-------------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `product_id`      | string    | not null, indexed, foreign_key|
| `description`     | string    | not null                  |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |
* index on `product_id`
* `product_id` references `products`

## `product-promotions`
| column name       | data type | details                   |
|-------------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `product_id`      | string    | not null, indexed, foreign_key|
| `description`     | string    | not null                  |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |
* index on `product_id`

## `product-descriptions`
| column name       | data type | details                   |
|-------------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `product_id`      | string    | not null, indexed, unique, foreign_key|
| `title`           | string    | not null                  |
| `body`            | string    | not null                  |
| `notes`           | string    | not null                  |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |
* index on `product_id, unique: true`
* `product_id` references `products`

## `product-ingredients`
| column name       | data type | details                   |
|-------------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `product_id`      | string    | not null, indexed, foreign_key|
| `title`           | string    | not null                  |
| `body`            | string    | not null                  |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |
* index on `product_id, unique: true`
* `product_id` references `products`

## `product-directions`
| column name       | data type | details                   |
|-------------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `product_id`      | string    | not null, indexed, foreign_key|
| `body`            | string    | not null                  |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |
* index on `product_id, unique: true`
* `product_id` references `products`

___


## `product-sizes-join`
| column name        | data type | details                                |
|--------------------|-----------|----------------------------------------|
| `id`               | integer   | not null, primary key                  |
| `product_id`       | string    | not null, indexed, unique, foreign_key |
| `product_sizes_id` | string    | not null, indexed, foreign_key         |
| `created_at`       | datetime  | not null                               |
| `updated_at`       | datetime  | not null                               |
* index on `product_id`
* index on `product_sizes_id`
* `product_id` references `products, unique: true`
* `product_sizes_id` references `product_sizes`

## `product-categories-join`
| column name        | data type | details                                |
|--------------------|-----------|----------------------------------------|
| `id`               | integer   | not null, primary key                  |
| `product_id`       | string    | not null, indexed, unique, foreign_key |
| `product_categories_id` | string    | not null, indexed, foreign_key         |
| `created_at`       | datetime  | not null                               |
| `updated_at`       | datetime  | not null                               |
* index on `product_id`
* index on `product_categories_id`
* `product_id` references `products, unique: true`
* `product_categories_id` references `product_categories`

## `product-tags-join`
| column name        | data type | details                                |
|--------------------|-----------|----------------------------------------|
| `id`               | integer   | not null, primary key                  |
| `product_id`       | string    | not null, indexed, unique, foreign_key |
| `product_tags_id`  | string    | not null, indexed, foreign_key         |
| `created_at`       | datetime  | not null                               |
| `updated_at`       | datetime  | not null                               |
* index on `product_id`
* index on `product_tags_id`
* `product_id` references `products, unique: true`
* `product_tags_id` references `product_tags`

## `product-promotions-join`
| column name        | data type | details                                |
|--------------------|-----------|----------------------------------------|
| `id`               | integer   | not null, primary key                  |
| `product_id`       | string    | not null, indexed, unique, foreign_key |
| `product_promotions_id` | string    | not null, indexed, foreign_key         |
| `created_at`       | datetime  | not null                               |
| `updated_at`       | datetime  | not null                               |
* index on `product_id`
* index on `product_promotions_id`
* `product_id` references `products, unique: true`
* `product_promotions_id` references `product_promotions`

## `product-descriptions-join`
| column name        | data type | details                                |
|--------------------|-----------|----------------------------------------|
| `id`               | integer   | not null, primary key                  |
| `product_id`       | string    | not null, indexed, unique, foreign_key |
| `product_descriptions_id` | string    | not null, indexed, foreign_key         |
| `created_at`       | datetime  | not null                               |
| `updated_at`       | datetime  | not null                               |
* index on `product_id`
* index on `product_descriptions_id`
* `product_id` references `products, unique: true`
* `product_descriptions_id` references `product_descriptions`

## `product-ingredients-join`
| column name        | data type | details                                |
|--------------------|-----------|----------------------------------------|
| `id`               | integer   | not null, primary key                  |
| `product_id`       | string    | not null, indexed, unique, foreign_key |
| `product_ingredients_id` | string    | not null, indexed, foreign_key         |
| `created_at`       | datetime  | not null                               |
| `updated_at`       | datetime  | not null                               |
* index on `product_id`
* index on `product_ingredients_id`
* `product_id` references `products, unique: true`
* `product_ingredients_id` references `product_ingredients`

## `product-directions-join`
| column name        | data type | details                                |
|--------------------|-----------|----------------------------------------|
| `id`               | integer   | not null, primary key                  |
| `product_id`       | string    | not null, indexed, unique, foreign_key |
| `product_directions_id` | string    | not null, indexed, foreign_key         |
| `created_at`       | datetime  | not null                               |
| `updated_at`       | datetime  | not null                               |
* index on `product_id`
* index on `product_directions_id`
* `product_id` references `products, unique: true`
* `product_directions_id` references `product_directions`

___


## `carts`
| column name       | data type | details                   |
|-------------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `user_id`         | string    | not null, indexed, unique, foreign_key|
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |
* index on `user_id, unique: true`
* `author_id` references `users`

## `carts-products-join`
| column name       | data type | details                   |
|-------------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `user_id`         | string    | not null, indexed, foreign_key|
| `cart_id`         | string    | not null, indexed, foreign_key|
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |
* index on `user_id`
* index on `cart_id`
* `user_id` references `user`
* `cart_id` references `carts`
* `product_id` references `products`


___


## `orders`
| column name       | data type | details                   |
|-------------------|-----------|---------------------------|
| `order_number`    | integer   | not null, primary key     |
| `user_id`         | string    | not null, indexed, foreign_key|
| `total`           | integer   | not null                  |
| `tracking_number` | string    | not null, unique, indexed |
| `status`          | string    | not null                  |
| `address`         | string    | not null                  |
| `billing`         | blob      | not null                  |
| `products`        | blob      | not null                  |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |
* index on `user_id`
* index on `tracking_number, unique: true`

___


## `payments`
| column name       | data type | details                   |
|-------------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `user_id`         | string    | not null, indexed, foreign_key     |
| `type`            | string    | not null                  |
| `number`          | integer   | not null, unique, indexed |
| `expiration_date` | datetime  | not null                  |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |
* index on `user_id`
* index on `expiration_date, unique: true`
* `author_id` references `users`

___


## `reviews`
| column name   | data type | details               |
|---------------|-----------|-----------------------|
| `id`          | integer   | not null, primary key |
| `user_id`     | string    | not null, indexed, foreign_key |
| `title`       | string    | not null              |
| `body`        | string    | not null              |
| `product_id`  | string    | not null, indexed, foreign_key |
| `description` | text      | not null              |
| `skin_type`   | string    |                       |
| `skin_shade`  | string    |                       |
| `age_range`   | string    |                       |
| `recommend`   | boolean   |                       |
| `created_at`  | datetime  | not null              |
| `updated_at`  | datetime  | not null              |
* index on `user_id`
* index on `product)id`
* `author_id` references `users`
* `product_id` references `products`

