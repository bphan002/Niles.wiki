# HTML

GET `/` StaticPagesController#root

# API Endpoints

### `users`
`GET /api/users/:id` - returns the user information
<br>
`POST /api/users` - sign Up


### `categories`
`GET /api/categories/` - returns all categories
<br>
`GET /api/categories/:id` -returns a specific category page

### `products`
`GET /api/products/` - returns all products
<br>
`GET /api/products/searchresult` - returns search result
<br>
`GET /api/products/:id` - returns a specific product and review

### `cart_items`
`GET /api/cart_items/` - view a cart
<br>
`POST /api/cart_items/` - add item to cart
<br>
`PATCH /api/cart_items/:id` - update item to cart
<br>
`DELETE /api/cart_items/:id` - remove item from cart

### `reviews`
`POST /api/reviews/:id` - submit a review
<br>
`PATCH /api/reviews/:id` - update a review
<br>
`DELETE /api/reviews/:id` - edit a review


### `sessions`
`POST /api/session/` logs in user
<br>
`DELETE /api/session/` logs out user
