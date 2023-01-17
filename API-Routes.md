## Our Homecooked web application uses the following list of API routes to dynamically update web pages

## Product

- A logged in user can view all of the meals that are being offered 
  * GET **api/products**
- A user will see get a product info by id
  * GET **api/products/:id**
- User can create a meal to be sold
  * POST **api/products**
- User can update a specific meal 
  * PUT **api/products/:id**
- User can delete a specific meal 
  * DELETE **api/products/:id**
- User can retrieve all comments for a specific meal
  * GET **api/products/:id/reviews**
- User can post a comment on a food item
  * POST **api/products/:id/reviews**


## Reviews/Comments

- User can update a comment that they created
  * PUT **api/reviews/:id**
- User can delete a comment that they posted
  * DELETE **api/reviews/:id**


## Payment

- Logged in user can view their saved payment info 
  * GET **api/payments/:id**
- User can create payment info
  * POST **api/payments**
- User can update their payment
  * PUT **api/payments/:id**
- User can delete their existing payment information
  * DELETE **api/payments/:id**

## Orders

- Logged in user can view all their previous orders
  * GET **api/users/:id/orders**
- Logged in user can add a order
  * POST **api/users/orders**

## User

- Logged in user can edit a user based on User id
 * PUT **api/users/:id**
- Logged in user can edit their profile based on id
 * PUT **api/users/profile**
