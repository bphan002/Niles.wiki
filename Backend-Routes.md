# HTML

GET `/` StaticPagesController#root

# API Endpoints

### `Users`
`GET /api/users/:id` - returns the user information
<br>
`POST /api/users` - sign Up

### `Products`
`GET /api/products/searchresult` - returns search result
<br>
`GET /api/products/:id` - returns a specific product

### `Cart Items`
`GET /api/cart/` - view a cart
<br>
`POST /api/cart/` - add item to cart
<br>
`PATCH /api/cart/:id` - update item to cart
<br>
`DELETE /api/cart/:id` - remove item from cart

### `Reviews`
`GET /api/products/:id` - view a review
<br>
`POST /api/reviews/:id` - submit a review
<br>
`PATCH /api/reviews/:id` - update a review
<br>
`DELETE /api/reviews/:id` - edit a review


### `Sessions`
`POST /api/session/` logs in user
<br>
`DELETE /api/session/` logs out user
