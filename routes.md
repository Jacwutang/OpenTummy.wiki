** Routes **

# HTML
 * GET / StaticPagesController#root

# API Endpoints
 ## users
    * POST` /api/users` - sign up
    * GET `/api/users/:id` - user's profile
## session
    * POST `/api/session` - login
    * DELETE `/api/session` - logout

 ## reservations
    * POST `/api/reservations `- create reservation
    * PATCH `/api/reservations/:reservationId` - edit reservation 
    * DELETE  `/api/reservations/:reservationId` - delete reservation

 ## restaurants
    * GET `/api/restaurants` - returns restaurant
    * POST `/api/restaurants` - create restaurant
    * PATCH `/api/restaurants/:restaurantId` - edits restaurant 
    * DELETE` /api/restaurants/:restaurantId` - delete restaurant

 ## reviews
    * POST `/api/reviews/` - create review 
    * PATCH `/api/review/:reviewId` - edits Review 
    * DELETE `/api/reviews/:reviewId` - delete review 

 
 ## favorites
    * POST   ` /api/favorites/` - favorite a restaurant  
    * DELETE `/api/favorites/:favoriteId` - unfavorite a restaurant


    

# Frontend Routes
* /login
* /signup
* /users/:userId - user profile

* /restaurants/index/:location - show all restaurants in location
* /restaurants/new - create a restaurant
* /restaurants/:restaurantId - show a restaurant
* /restaurants/:restaurantId/edit  - edit a restaurant



    