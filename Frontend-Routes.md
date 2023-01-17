List of frontend routes that a user can access and interact with

## / (Homepage)
 - Information about our website
 - Search Bar that renders the food item based on what user inputs
 - List of vendors available
   * Each vendor will have a category attached to their store
  

## /login
 - This page displays a login form

## /signup
 - Displays a signup form

## /users/:id
 - Displays a user's profile information
    * Basic information about the seller
    * Store name and reviews they have made can be seen here

## /store/:id
 - Store page with meal and reviews information
 - Vendor can edit their products and store information here
 - Reviews are shown at the bottom on any products that the vendor sells
 - User that is not the vendor can add/edit/delete their reviews. Also can add items to a cart

## /cart
 - Page will display information about a meals price, description, and other details
 - Has option to add or remove items from the cart
 - User can add or use existing payment which will direct them to the orders page

## /orders/:id
 - User can add or delete items from their cart
 - Has option to edit payment
 - Selecting payment will open a modal to submit an order. Once order is submitted, an order is created in the backend and the cart is emptied
