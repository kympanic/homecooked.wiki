List of frontend routes that a user can access and interact with

## / (Homepage)
 - Information about our website
 - Search Bar that renders the food item based on what user inputs
 - List of vendors available sorted by distance
   * Each vendor will have a category attached to their store
   * Can add a selected meal to the cart

## /login
 - This page displays a login form

## /signup
 - Displays a signup form

## /users/:id
 - Displays a user's profile information
    * Basic information about the seller
    * Store name, list of goods they offer, pictures

## /user/:id/meals
 - This page will show a form that will allow you to create a new meal

## /meals/:id
 - Page will display information about a meals price, description, and other details.
 - Has option to add item to cart
 - Will also display the specific meals comments
   * Can create comments on product
   * Can edit, and delete comment only if they originally posted it

## /meals/:id/edit
 - A form will show to edit or delete an existing meal item based on id
 - Only the owner of the meal can edit or delete

## /user/:id/payments
 - Page displays a list of payment methods for the logged in user

## /user/:id/payments/:id/edit
 - A form will be displayed to edit/delete payment