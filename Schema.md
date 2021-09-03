# Users

| Column Name     | Data Type | Details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| username        | string    | not null, indexed         |
| email           | string    | not null, indexed, unique |
| password_digest | string    | not null                  |
| session_token   | string    | not null, indexed, unique |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |

- Users have many items in their cart
- Users have many reviews given / comments produced
- Users have many questions asked
- Users have many questions answered

# Products

| Column Name | Data Type | Details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| title       | string    | not null, indexed     |
| description | text      | not null              |
| price       | integer   | not null              |
| category_id | string    | not null, foreign key |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |
  
- Products have many reviews
- Products have many questions
- Products belong to a category

# Questions

| Column Name | Data Type | Details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| body        | string    | not null              |
| user_id     | integer   | not null, foreign key |
| product_id  | integer   | not null, foreign key |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |

- Questions have many responses
- Questions belong to a User
- Questions belong to a Product

# Response

| Column Name | Data Type | Details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| body        | string    | not null              |
| questions_id| integer   | not null, foreign key |
| user_id     | integer   | not null, foreign key |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |

- Responses belong to a question
- Response belong to a User

# Categories

| Column Name | Data Type | Details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| type        | string    | not null              |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |

- Category has many products

# Shopping Cart

| Column Name | Data Type | Details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| user_id     | integer   | not null, foreign key |
| product_id  | integer   | not null, foreign key |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |

- Join table which links user to the products he or she has in cart

# Reviews

| Column Name | Data Type | Details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| title       | string    | not null              |
| description | text      | not null              |
| rating      | integer   | not null              |
| user_id     | integer   | not null, foreign key |
| product_id  | integer   | not null, foreign key |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |

- Reviews belongs to a User
- Reviews have many helpful indications
- Reviews belong to a Product

# Helpful

| Column Name | Data Type | Details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| helpful     | boolean   | not null              |
| review_id   | integer   | not null, foreign key |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |

- Helpful belongs to a review