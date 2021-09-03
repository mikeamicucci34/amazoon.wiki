# Backend Routes

## HTML
- `GET /StaticPagesController#root`

## API Endpoints

### `users`
- `GET /api/users` : shows user info including what is in their cart as part of their profile
- `POST /api/users` : creates new user 

### `session`
- `POST /api/session` : log in 
- `DELETE /api/session` : log out

### `products`
- `GET /api/categories/products` : returns all products listed on site
- `GET /api/categories/products/:id` : return a specific product, this will be the product landing page information (ex. specs)

### `categories`
- `GET /api/categories` : returns list of categories

### `reviews`
- `GET /api/reviews` : shows all reviews for a specific product
- `POST /api/reviews` : create new review for a product
- `PATCH /api/reviews/:id` : edit existing review for a product (only do so if you are the poster)
- `DELETE /api/reviews/:id` : create new review for a product (only do so if you are the poster)

### `helpful`
- `POST /api/helpful/:id` : mark a product review as helpful
- `DELETE /api/helpful/:id` : unmark a product review as helpful

## Bonus Routes

## API Endpoints

### `questions`
- `POST /api/questions` : create question for a specific product
- `GET /api/questions/:id` : returns questions for a specific product
- `PATCH /api/questions/:id` : Edit questions for a specific product (only do so if you are the poster)

### `response`
- `POST /api/response` : create a new response for a specific question
- `GET /api/response/:id` : return a response for a specific question
- `PATCH /api/response/:id` : edit a response on a question (only do so if you are the poster)
- `DELETE /api/response/:id` : delete a response on a question (only do so if you are the poster)