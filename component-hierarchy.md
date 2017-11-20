# React Component Hierarchy
<hr/>

# Functional Component Hierarchy
* Root
  * App
    * SessionForm
    * NavBar
    * MainPage
    * Footer
    


# NavBar
  * Components:
      * SessionButtonsContainer + SessionButtons
        * State: `session`
# MainPage
  
   
 
# UserProfile
 * Components:
   * UserProfileContainer
   * State: `restaurants[:user_id], reservations[:user_id], reviews[:user_id]`

# Reservations
 * ReservationsFormContainer + ReservationForm
   * Route `/#/restaurants/:restaurantId`
   * Route exact `/#`
   * State: `errors.reservationForm`
  
# Restaurants
 * `RestaurantsIndexContainer + RestaurantIndex`
   * Route `/#/restaurants/index`
   * Components
     * State: `restaurants`

* `RestaurantsShowContainer + RestaurantShow`
   * Route `/#/restaurants/:restaurantId`
   * State: `restaurants`
   * Components:
     * RestaurantsShowItem
       * State: `restaurants[:id]`, `restaurants[:num_times_booked]`
     * ReservationsFormContainer
       * State: `errors.reservationForm`
  


* `RestaurantFormContainer + RestaurantForm `
     * Route `/#/restaurants/new`
     * State: `errors.restaurantForm`

      

# Favorites
  * Route `/#/profile`
  * State: `favorites`
  * Components:
    * FavoritesIndexItem
      * State: `favorites[:id]` `users[:id]`

# Reviews
  * Route `/#/profile`
  * State: `reviews`
  * Components:
    * ReservationIndexItem
      * State: `reviews[:id]` `users[:id]`
  * ReviewForm
    * Route` /#/restaurants/:restaurantId/review`
    * Components: 
      * ReviewForm
        * State: `users[:id] and restaurants[:id]`
     



# Session
* SessionFormContainer + SessionForm
  * Route: `/#/login` and `/#/signup`
  * State: `errors`



   
 

