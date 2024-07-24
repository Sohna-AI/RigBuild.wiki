## Auth Management
### Signup
- endpoint: `/api/auth/signup`
- method: `POST`
- body: `True`

### Login
- endpoint: `/api/auth/login`
- method: `POST`
- body: `True`

### Logout
- endpoint: `/api/auth/logout`
- method: `GET`
- body: `False`

## User Management

### Get all Users
- endpoint: `/api/users/`
- method: `GET`
- body: `False`

### Get a User by Id
- endpoint: `/api/users/<int:id>`
- method: `GET`
- body: `False`

## Categories Management
### Get a list of categories
- endpoint: `/api/categories`
- method: `GET`
- body: `False`

### Get a list of products by category ID
- endpoint: `/api/categories/<int:category_id>/products`
- method: `GET`
- body: `False`

## Products Management
### Get all products
- endpoint: `/api/products`
- method: `GET`
- body: `False`

### Get product by ID
- endpoint: `/api/products/<int:product_id>`
- method: `GET`
- body: `False`

### Create a new product
- endpoint: `/api/products`
- method: `POST`
- body: `True`

### Update a product by ID
- endpoint: `/api/products/<int:product_id>`
- method: `PUT`
- body: `True`

### Delete a product by ID
- endpoint: `/api/products/<int:product_id>`
- method: `DELETE`
- body: `False`

### Create new product image by Product ID
- endpoint: `/api/products/<int:product_id>/images`
- method: `POST`
- body: `True`

## Product Images
### Update a product image by ID
- endpoint: `/api/productImages/<int:productImage_id>`
- method: `PUT`
- body: `True`

### Delete a product image by ID
- endpoint: `/api/productImages/<int:productImage_id>`
- method: `DELETE`
- body: `False`

## Reviews Management

### Get reviews for product
- endpoint: `/api/products/<int:product_id>/reviews`
- method: `GET`
- body: `False`

### Create a review for product
- endpoint: `/api/products/<int:product_id>/reviews`
- method: `POST`
- body: `True`

### Update a review
- endpoint: `/api/reviews/<int:review_id>`
- method: `PUT`
- body: `True`

### Delete a review
- endpoint: `/api/reviews/<int:review_id>`
- method: `DELETE`
- body: `False`

## S