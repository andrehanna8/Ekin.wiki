# Backend Routes

## HTML

+ `GET /` - `StaticPagesController#FrontendIndex`

## API Endpoints

### `users`
+ `POST /api/users` - sign up
+ `GET /api/users` - profile page

### `session`
+ `POST /api/session` - log in
+ `DELETE /api/session` - log out

### `products`
+ `GET /api/products` - returns relevant products (filtered by `data`/`params`)
+ `GET /api/products/:id` - returns product

### `reviews`
+ `GET /api/products/product/reviews` returns reviews for product
+ `PATCH /api/users/reviews/:id` returns all reviews made by certain user
+ `DELETE /api/reviews/:id` delete's review if owner is the current user

### `favorites`
+ `POST /api/favorites` - favorite a product
+ `DELETE /api/favorites/:id` - unfavorite a product

### `carts`
+ `GET /api/carts/:id` - returns a cart
+ `POST /api/carts` - create a cart
+ `PATCH /api/carts` - update a cart
+ `DELETE /api/carts/:id` - delete a cart