** Routes **

# HTML
 * GET / StaticPagesController#root

# API Endpoints
 ## users
    * POST` /api/users` -sign up
 ## session
    * POST `/api/session` - login
    * DELETE `/api/session` - logout

 ## Reservations
    * POST `/api/reservations/new `- create reservation
    * DELETE  `/api/reservations/:reservationId` - delete reservation

 ## Restaurants
    * POST `/api/restaurants/new` - create restaurant
    * DELETE` /api/restaurants/:restaurantId` - delete restaurant

 ## Reviews
    * POST /api/reviews/new  - create review 
    * DELETE /api/reviews/:reviewId - delete review
 
 ## Favorites
    * POST    /api/favorites/new
    * DELETE /api/favorites/:favoriteId

    