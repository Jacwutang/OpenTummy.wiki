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
    * GET `/api/reservations` - returns reservation (currentUser only)
    * POST `/api/reservations `- create reservation
    * DELETE  `/api/reservations/:reservationId` - delete reservation

 ## Restaurants
    * GET `/api/restaurants` - returns restaurant
    * POST `/api/restaurants` - create restaurant
    * DELETE` /api/restaurants/:restaurantId` - delete restaurant

 ## Reviews
    * GET` /api/review/` - returns Review
    * POST `/api/reviews/` - create review 
    * DELETE `/api/reviews/:reviewId` - delete review
 
 ## Favorites
    * POST   ` /api/favorites` - favorite a restaurant
    * DELETE `/api/favorites/:favoriteId` - unfavorite a restaurant
    

    