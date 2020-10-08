## HTML
  * `GET /` `StaticPagesController#root`

## API Endpoints
### `users`
  * `GET /api/users/:user_id` - returns the user's profile
  * `POST /api/users` - sign up

### `session`
  * `POST /api/session` - log in
  * `DELETE /api/session` - log out

### `products`
  * `GET /api/products` - returns all products (filtered by category)
  * `GET /api/products/:product_id` - returns specific product

### `categories`
  * `GET /api/categories/category_id` - returns all products from a specific category (Do I need both this and the `get` to all products?)

### `cart_items` (Should I nest the cart_items under each user or under each individual cart?)
  * `GET /api/:user_id/cart_items` - returns all of a user's cart items
  * `POST /api/:user_id/cart_items` - adds item to cart
  * `PATCH /api/:user_id/cart_items/:product_id` - edit item in cart (ex: when a user edits the quantity)
  * `DELETE /api/:user_id/cart_items/:product_id` - remove a cart item

### `carts`
  * `GET /api/:user_id/cart/cart_id` - returns a user's cart (Don't know if I need this or the `get` for all cart_items)

### `reviews`
  * `GET /api/products/:product_id/reviews` - returns all reviews for a product
  * `POST /api/products/:product_id/reviews/new` - new review form
  * `PATCH /api/products/:product_id/reviews/:id/edit` - edit a review
  * `DELETE /api/products/:product_id/reviews/:id` - delete a review