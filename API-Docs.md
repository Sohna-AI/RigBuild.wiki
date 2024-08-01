## Auth Management
### Signup
- endpoint: `/api/auth/signup`
- method: `POST`
- body: `True`
- authentication: `False`
- authorization: `False`
- description: Register a new user

### Login
- endpoint: `/api/auth/login`
- method: `POST`
- body: `True`
- authentication: `False`
- authorization: `False`
- description: Authenticates a user and returns a token

### Logout
- endpoint: `/api/auth/logout`
- method: `GET`
- body: `False`
- authentication: `True`
- authorization: `False`
- description: Logs out authenticated user and removes token

## User Management

### Get User profile
- endpoint: `/api/users/profile`
- method: `GET`
- body: `False`
- authentication: `True`
- authorization: `True`
- description: Retrieves the profile of the authenticated user

### Update User profile
- endpoint: `/api/users/profile`
- method: `PUT`
- body: `True`
- authentication: `True`
- authorization: `True`
- description: Updates the profile of the authenticated user

## Addresses Management
### Get User's Addresses
- endpoint: `/api/users/addresses`
- method: `GET`
- body: `False`
- authentication: `True`
- authorization: `False`
- description: Retrieves all addresses of the authenticated user

### Add User Address
- endpoint: `/api/users/addresses`
- method: `POST`
- body: `True`
- authentication: `True`
- authorization: `False`
- description: Adds a new address for the authenticated user

### Update User Address
- endpoint: `/api/users/addresses/<int:address_id>`
- method: `PUT`
- body: `True`
- authentication: `True`
- authorization: `True`
- description: Updates the address of the authenticated user

### Delete User Address
- endpoint: `/api/users/addresses/<int:address_id>`
- method: `DELETE`
- body: `False`
- authentication: `True`
- authorization: `True`
- description: Deletes an address of the authenticated user

## Categories Management
### Get a list of categories
- endpoint: `/api/categories`
- method: `GET`
- body: `False`
- authentication: `False`
- authorization: `False`
- description: Retrieves a list of categories

### Get a list of products by category ID
- endpoint: `/api/categories/<int:category_id>/products`
- method: `GET`
- body: `False`
- authentication: `False`
- authorization: `False`
- description: Retrieves a list of products in a specific category

## Products Management
### Get All Products
- endpoint: `/api/products`
- method: `GET`
- body: `False`
- authentication: `False`
- authorization: `False`
- description: Retrieves all products

### Get Product Details
- endpoint: `/api/products/<int:product_id>`
- method: `GET`
- body: `False`
- authentication: `False`
- authorization: `False`
- description: Retrieves details of a specific product

### Create Product
- endpoint: `/api/products`
- method: `POST`
- body: `True`
- authentication: `True`
- authorization: `False`
- description: Creates a new product

### Update Product
- endpoint: `/api/products/<int:product_id>`
- method: `PUT`
- body: `True`
- authentication: `True`
- authorization: `True`
- description: Updates a product by id

### Delete Product
- endpoint: `/api/products/<int:product_id>`
- method: `DELETE`
- body: `False`
- authentication: `True`
- authorization: `True`
- description: Deletes a product by id

### Create Product Image
- endpoint: `/api/products/<int:product_id>/images`
- method: `POST`
- body: `True`
- authentication: `True`
- authorization: `True`
- description: Creates a new product image by product id

## Product Images
### Update Product Image
- endpoint: `/api/productImages/<int:product_image_id>`
- method: `PUT`
- body: `True`
- authentication: `True`
- authorization: `True`
- description: Updates a product image by id

### Delete Product Image
- endpoint: `/api/productImages/<int:product_image_id>`
- method: `DELETE`
- body: `False`
- authentication: `True`
- authorization: `True`
- description: Deletes a product image by id

## Reviews Management

### Get Reviews
- endpoint: `/api/products/<int:product_id>/reviews`
- method: `GET`
- body: `False`
- authentication: `False`
- authorization: `False`
- description: Retrieves reviews for a product by id

### Create Review 
- endpoint: `/api/products/<int:product_id>/reviews`
- method: `POST`
- body: `True`
- authentication: `True`
- authorization: `False`
- description: Creates a new review by product id

### Update Review
- endpoint: `/api/reviews/<int:review_id>`
- method: `PUT`
- body: `True`
- authentication: `True`
- authorization: `True`
- description: Updates review by id

### Delete a review
- endpoint: `/api/reviews/<int:review_id>`
- method: `DELETE`
- body: `False`
- authentication: `True`
- authorization: `True`
- description: Deletes review by id

## Shopping Cart Management

### Get Shopping Cart
- endpoint: `/api/cart`
- method: `GET`
- body: `False`
- authentication: `True`
- authorization: `False`
- description: Retrieves the shopping cart of the authenticated user

### Add Product to Cart
- endpoint: `/api/cart`
- method: `POST`
- body: `True`
- authentication: `True`
- authorization: `False`
- description: Adds a product to the shopping cart

### Remove Product from Cart
- endpoint: `/api/cart/<int:cart_item_id>`
- method: `DELETE`
- body: `False`
- authentication: `True`
- authorization: `True`
- description: Removes a product from shopping cart

### Update Cart Item Quantity
- endpoint: `/api/cart/<int:cart_item_id>`
- method: `PUT`
- body: `False`
- authentication: `True`
- authorization: `True`
- description: Updates the quantity of cart item

### Checkout
- endpoint: `/api/cart/checkout`
- method: `POST`
- body: `True`
- authentication: `True`
- authorization: `False`
- description: Performs a transaction to complete the purchase

## Favorites Management

### Get Favorite Products
- endpoint: `/api/favorites`
- method: `GET`
- body: `False`
- authentication: `True`
- authorization: `False`
- description: Retrieves all favorite products of the authenticated user

### Add Product to Favorites
- endpoint: `/api/products/<int:product_id>/favorite`
- method: `POST`
- body: `False`
- authentication: `True`
- authorization: `False`
- description: Add product to favorites by product id

### Remove Product from Favorites
- endpoint: `/api/products/<int:product_id>/favorite`
- method: `DELETE`
- body: `False`
- authentication: `True`
- authorization: `False`
- description: Removes a product from current user's favorites

# `BONUS`

## Search
### Search Products
- endpoint: `/api/products/search`
- method: `GET`
- body: `False`
- authentication: `False`
- authorization: `False`
- description: Searches for products based on query parameters

## Order Management
### Get Past Orders
- endpoint: `/api/orders`
- method: `GET`
- body: `False`
- authentication: `True`
- authorization: `False`
- description: Retrieves past orders of the authenticated user

### Get Order by ID
- endpoint: `/api/orders/<int:order_id>`
- method: `GET`
- body: `False`
- authentication: `True`
- authorization: `True`
- description: Retrieves details of a specific order

### Reorder Past Order
- endpoint: `/api/orders/<int:order_id>/reorder`
- method: `POST`
- body: `True`
- authentication: `True`
- authorization: `True`
- description: Reorders a past order by id