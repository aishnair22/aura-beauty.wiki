## HTML
  * `GET /` `StaticPagesController#root`

## API Endpoints
### `users`
  *  NB: will access the user's profile through state.currentUser
  * `POST /api/users` - sign up

### `session`
  * `POST /api/session` - log in
  * `DELETE /api/session` - log out

### `products`
  * `GET /api/products` - returns all products
  * `GET /api/products/:product_id` - returns specific product

### `categories`
  * `GET /api/categories/:category_id/products` - returns all products from a specific category (nested route)

### `cart_items` (can only be accessed for the logged in user)
  *  NB: will return all the cart_items through user.cart.cart_items
  * `POST /api/cart_items` - adds item to cart
  * `PATCH /api/cart_items/:cart_item_id` - edit item in cart (ex: when a user edits the quantity)
  * `DELETE /api/cart_items/:cart_item_id` - remove a cart item

### `reviews`
  * `GET /api/products/:product_id/reviews` - returns all reviews for a product
  * `POST /api/products/:product_id/reviews/new` - new review form
  * `PATCH /api/reviews/:id/edit` - edit a review
  * `DELETE /api/reviews/:id` - delete a review