# Backend Routes

## HTML
- `GET /StaticPagesController#root`

## API Endpoints

### `users`
- `GET /api/users/:id` : shows user profile information (address, email, etc.)
- `PATCH /api/users/:id` : ability to edit the user's profile (address, email, etc.) current user must match user_id.
- `POST /api/users` : creates new user, sign up a new user 

### `session`
- `POST /api/session` : log in 
- `DELETE /api/session` : log out

### `products`
- `GET /api/products` : returns all products listed on site, returns a side bar, which users can click into (shows categories and quick links to user profile), navbar (with best sellers, home improvement, Outdoor Recreation), and search feature
- `GET /api/products/:id` : return a specific product, this will be the product landing page information (ex. product specs, images, price...)
- `GET /api/products` : returns a list of products based on the category a user navigates to (include categories in navbar)
- `GET /api/products/search` : custom search route which returns products based on a user's search. 
- `GET /api/categories/` : category_id/products` displays products for a given category.

### `shopping_cart`
- `GET /api/carts` : returns all items in a users cart
- `POST /api/carts` : users will be able to add items to their cart

### `reviews`
- `GET /api/reviews` : shows all reviews for a specific product
- `PATCH /api/reviews/:id` : edit existing review for a product (only do so if you are the poster)
- `DELETE /api/reviews/:id` : create new review for a product (only do so if you are the poster)

### `helpful`
- `POST /api/helpfuls` : mark a product review as helpful
- `DELETE /api/helpfuls/:id` : unmark a product review as helpful

## Bonus Routes

## API Endpoints

### `questions`
- `POST /api/questions` : create question for a specific product
- `GET /api/questions/` : returns questions for a specific product
- `PATCH /api/questions/:id` : Edit questions for a specific product (only do so if you are the poster)

### `response`
- `POST /api/responses` : create a new response for a specific question
- `GET /api/responses/:id` : return a response for a specific question
- `PATCH /api/responses/:id` : edit a response on a question (only do so if you are the poster)
- `DELETE /api/responses/:id` : delete a response on a question (only do so if you are the poster)