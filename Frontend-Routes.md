List of frontend routes that a user can access and interact with

## / (Homepage)
 - Information about our website
 - Search Bar that renders the food item based on what user inputs
 - List of meals available sorted by distance
   * Can add a selected meal to the cart

## /login
 - This page displays a login form

## /signup
 - Displays a signup form

## /user/:id
 - Displays a user's profile information
    * Basic information about the seller
    * Store name, list of goods they offer, pictures

## /user/:id/meals
 - This page will show a form that will allow you to create a new meal

## /meals/:id
 - Page will display information about a meals price, description, and other details. A logged in user can update/delete if they are the owner of the meal
 - Has option to add item to cart
 - Will also display the specific meals comments
   * Can create comments on product
   * Can edit, and delete comment only if they originally posted it
