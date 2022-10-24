# Backend Routes

## HTML

+ `GET /` - `StaticPagesController#root`

## API Endpoints

### `users`
+ `GET /api/users` - Returns the user information when logging in
+ `POST /api/users` - Create account

### `session`
+ `POST /api/session` - Log in
+ `DELETE /api/session` - Log out

### `collections`
+ `GET /api/collections/womens` - Returns products from women's collections
+ `GET /api/collections/mens` - Returns products from men's collections

### `products`
+ `GET /api/products/:id` - Returns product with corresponsind id
+ `GET /api/products/:searchTerm` - Returns product search results

### `reviews`
+ `GET /api/reviews` - Returns reviews under specified product
+ `POST /api/reviews/:id` - Create a product review under specified product
+ `UPDATE /api/reviews/:id` - Edit a product review
+ `DELETE /api/reviews/:id` - Remove a product review

### `cart_items`
+ `GET /api/cart_items` - Returns user's cart items
+ `POST /api/cart_items` - Add items to current user's cart
+ `DELETE /api/cart_items/:id` - Remove specified item from current user's cart