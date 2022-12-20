# MVP List

## Hosting on Render

##  Account Login/Logout/Signup/Demo
- Users can sign up, log in, and log out.
- Users can use a demo login
  * Create/edit/delete food products
  * Access the cart
  * Create/edit/delete reviews on food products
- Logged in users are redirected to home page
- Logged out users can only access the home page and other store pages.


##  Product Listings
- Logged in users can create/edit/delete food products in their store/profile page
- Products are sorted(relative by distance to logged in user) on the home page

##  Comments / Reviews
- Logged in users can create reviews on individual products
- Only the owner of the review can edit and delete their reviews

##  Shopping Cart
- User can add/update/remove items from a cart
  * Descriptions and quantity is shown for each individual item
  * When reviewing the order, a payment component is included for the user to fill out
  * Order is finalized once the submit button is clicked
  * When order is submitted the payment info is saved for the user to edit or delete.

##  Search Bar

- Search through all products on the app and filter out by product name or category
- Home page renders the product/s by users input in the search bar.

##  Bonus: Categories
- Every product can have belong to multiple categories and categories can have multiple products
- The search function can find a product by category or name

## Bonus: Favorites
- User can favorite or unfavorite a product on the sellers store/profile page
- List of favorite products renders on the users store/profile page