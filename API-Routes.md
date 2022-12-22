Our Homecooked web application uses the following list of API routes to dynamically update web pages

## Meals

- A logged in user can view all of the meals that are being offered 
  * GET **api/meals**
- A user will see all the meals for the specific vendor dependent on userId
  * GET **api/meals/:userId
- User can create a meal to be sold
  * POST **api/meals**
- User can see all the specific details of a meal based on id
  * GET **api/meals/:id**
- User can update a specific meal 
  * PUT **api/meals/:id**
- User can delete a specific meal 
  * DELETE **api/meals/:id**
- User can retrieve all comments for a specific meal
  * GET **api/meals/:id/reviews**
- User can post a comment on a food item
  * POST **api/meals/:id/reviews**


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
  * GET **api/users/:id/orders
(current user)

## 