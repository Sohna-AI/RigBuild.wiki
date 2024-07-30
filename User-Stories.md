-    ## Feature: Application Header
     -   As a site visitor or authenticated user, I want to see the logo in the upper left corner of every page
     -   As a site visitor or authenticated user, when I click the logo, I want to return to the home page.
     -   As a site visitor or authenticated user, I want to see the name of the website in the browser tab for quick navigation
     -   As a site visitor, I want quick access to the Log In and Sign Up buttons in the upper right corner of every page
     -   As an authenticated user, I want quick access to a button that opens the User Menu
     -   As an authenticated user, I want quick access to a button that takes me to my orders

-   ## Feature: Application Footer
    -   As a site visitor or authenticated user, I want to see the logo in the bottom left page in the footer
    -   As a site visitor or authenticated user, I want to see 'About' button
    -   As a site visitor or authenticated user, I want to see 'Github' button
    -   As a site visitor or authenticated user, I want to see 'Contact Us' button

-    ## Feature: Log In
     -   As a site visitor, I want to be able to sign in from any page.
     -   As an authenticated user, I want to refresh any page I'm on and stay signed in.

-    ## Feature: User Menu / Logout
     -   As an authenticated user, I want to be able to sign out from any page
     -   As an authenticated user, I want to be able to view my account information from any page

-    ## Feature: Sign up
     -   As a site visitor, I want to quickly create an account from any page
     -   As a new user, I want to be able to automatically sign in when I create a new account
     -   As a site visitor, if I make a mistake while creating my account, I want to be able to see messages notifying me of what is wrong (could be one or more errors)

-    ## Feature: Landing Page
     -   As a site visitor, I want to see a landing page with intro of the site and button to redirect to products page

-    ## Feature: Product List
     -   As a site visitor or authenticated user, I want to see a list of products with product name, price, rating and add to cart button
     -   As a site visitor or authenticated user, I want to see max of 10 products on each page
     -   As a site visitor or authenticated user, I want to see button to add a product
     -   if authenticated, I want to be taken to a form to add a product
     -   if not authenticated, I want to be taken to the Login page
  
-    ## Feature: Product Details
     -   As a site visitor or authenticated user, I want to see product details; name, description, rating, price and add to cart button
     -   As a site visitor or authenticated user, I want to see reviews of the product
     -   As an authenticated user, I want to see Edit button which will take me to the form to update details of the product
     -   As an authenticated user, I want to see Delete button which will delete the listing for the product

-    ## Feature: Create Product
     -   As an authenticated user, I want to see a form to input name, description, price, stock quantity, uploading an image and category drop down list which includes: CPU, RAM, Motherboard, Storage, Monitor, Power Supply, GPU, Cooling, Case
     -   I want to see any errors under the corrosponding field
     -   I want to be navigated to product details after successful creation of the listing

-   ## Feature: Update Product
    -   As an authenticated AND authorized user, I want to see a form that populated with existing details of product such as name, description, price, stock quantity, product image, and selected category name
    -   I want to see any errors under the corrosponding field

-   ## Feature: Delete Product
    -   As an authenticated AND authorized user, I want to be able to delete the listing of the product

-   ## Feature: Review a Product
    -   As a site visitor, I want to see a login or sign up button to leave a review
    -   As an authenticated user, I want to see a modal to include inputs for star rating and review text
    -   I want to see any errors under the corresponding field

-   ## Feature: Update Review
    -   As an authenticated AND authorized user, I want to see a modal with populated inputs with existing data for star rating and review text
    -   I want to see any errors under the corresponding field

-   ## Feature: Delete Review
    -   As an authenticated AND authorized user, I want to be able to delete a review

-   ## Feature: Address List
    - As an authenticated user, I want to see list of addresses that I have added before.

-   ## Feature: Create Address
    -   As an authenticated user, I want to see a form to fill out inputs for my address which include: street, city, state, postal code and country
    -   I want to see any errors under the corresponding field

-   ## Feature: Update Address
    -   As an authenticated AND authorized user, I want to see a form with populated inputs with existing data
    -   I want to see any errors under the corresponding field

-   ## Feature: Delete Address
    -   As an authenticated and authorized user, I want to be able to delete an address

-   ## Feature: Favorites List
    -   As an authenticated user, I want to see a list of favorite products

-   ## Feature: Add Favorite
    -   As an authenticated user, I want to be able to add a product to my favorites

-   ## Feature: Delete Favorite
    -   As an authenticated AND authorized user, I want to be remove a product from my favorites

-   ## Feature: Shopping Cart
    -   As a site visitor, I want to see a login and signup buttons
    -   As an authenticated user, I want to see the products that are in my cart

-   ## Feature: Add Product to Cart
    -   As a site visitor, I want to be navigated to login page when clicking Add to cart
    -   As an authenticated user, when clicking Add to Cart button, that product should be added to the cart

-   ## Feature: Remove Product from Cart
    -   As an authenticated AND authorized user, I want to be able to remove a product from my cart

-   ## Feature: Update Cart Item Quantity
    -   As an authenticated AND authorized user, I want to be able to update the quantity of an item in my cart

-   ##  Feature: Checkout
    -   As an authenticated user, I want to be able to perform a transaction
    -   [Bonus] As an authenticated user, after placing an order, I want to see the order in my past orders


# `Bonus`

-   ## Feature: Search
    -   As a site visitor or authenticated user, I want to be able to search for a product by name
    -   Should a show list products with same names

-   ## Feature: View Past Orders
    -   As an authenticated user, I want to view all my past orders

-   ## Feature: View Details of Past Order
    -   As an authenticated user, I want to view details of a specific order

-   ## Feature: Reorder Past Order
    -   As an authenticated AND authorized user, I should be able to reorder a past order
