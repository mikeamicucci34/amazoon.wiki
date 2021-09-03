# Postgres Database Schema
## `users`

| Column Name     | Data Type | Details                   |
|-----------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `username`        | string    | not null, indexed         |
| `email`           | string    | not null, indexed, unique |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`     | datetime  | not null                  |
| `updated_at`     | datetime  | not null                  |

- Users have many items in their cart
- Users have many reviews given / comments produced
- Users have many questions asked
- Users have many questions answered
- Index on username
- Index on email, unique: true
- Index on session_token, unique: true

## `products`

| Column Name | Data Type | Details               |
|-------------|-----------|-----------------------|
| `id `         | integer   | not null, primary key |
|` title  `     | string    | not null, indexed     |
| `description` | text      | not null              |
| `price `      | float     | not null              |
|` category_id `| string    | not null, foreign key, indexed |
| `created_at ` | datetime  | not null              |
| `updated_at ` | datetime  | not null              |
  
- Products have many reviews
- Products have many questions
- Products belong to a category
- Index on title
- Index on category_id

## `categories`

| Column Name | Data Type | Details               |
|-------------|-----------|-----------------------|
| `id  `        | integer   | not null, primary key |
| `type  `      | string    | not null              |
| `created_at`  | datetime  | not null              |
| `updated_at`  | datetime  | not null              |

- Category has many products

## `shopping_cart`

| Column Name | Data Type | Details               |
|-------------|-----------|-----------------------|
| `id `         | integer   | not null, primary key |
| `user_id  `   | integer   | not null, foreign key, indexed |
|` product_id  `| integer   | not null, foreign key, indexed |
| `created_at`  | datetime  | not null              |
| `updated_at ` | datetime  | not null              |

- Join table which links user to the products he or she has in cart
- Index on user_id
- Index on product_id

## `reviews`

| Column Name | Data Type | Details               |
|-------------|-----------|-----------------------|
| `id  `        | integer   | not null, primary key |
| `title  `     | string    | not null              |
| `description` | text      | not null              |
| `rating `     | integer   | not null              |
| `user_id `    | integer   | not null, foreign key, indexed, unique |
| `product_id`  | integer   | not null, foreign key, indexed |
| `created_at`  | datetime  | not null              |
| `updated_at`  | datetime  | not null              |

- Reviews belongs to a User
- Reviews have many helpful indications
- Reviews belong to a Product
- Index on user_id, unique: true 
- Index on product_id

## `helpful`

| Column Name | Data Type | Details               |
|-------------|-----------|-----------------------|
| `id `         | integer   | not null, primary key |
| `helpful `    | boolean   | not null              |
| `review_id`   | integer   | not null, foreign key, indexed, unique |
| `created_at`  | datetime  | not null              |
| `updated_at`  | datetime  | not null              |

- Helpful belongs to a review
- Index on review_id, unique: true

# Bonus 

## `questions`

| Column Name | Data Type | Details               |
|-------------|-----------|-----------------------|
| `id  `        | integer   | not null, primary key |
| `body `       | string    | not null              |
|` user_id`     | integer   | not null, foreign key, indexed |
| `product_id`  | integer   | not null, foreign key, indexed |
| `created_at ` | datetime  | not null              |
| `updated_at`  | datetime  | not null              |

- Questions have many responses
- Questions belong to a User
- Questions belong to a Product
- Index on user_id
- Index on product_id

## `response`

| Column Name | Data Type | Details               |
|-------------|-----------|-----------------------|
| `id`          | integer   | not null, primary key |
| `body  `      | string    | not null              |
| `questions_id`| integer   | not null, foreign key, indexed |
| `user_id`     | integer   | not null, foreign key, indexed |
| `created_at`  | datetime  | not null              |
| `updated_at`  | datetime  | not null              |

- Responses belong to a question
- Response belong to a User
- Index on questions_id
- Index on user_id