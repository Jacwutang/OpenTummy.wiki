# React Component Hierarchy
<hr/>

# Functional Component Hierarchy
* Root
  * App
    * NavBar
    * MainPage
    * Footer
    


# NavBar
  * Components:
      * SessionButtonsContainer + SessionButtons + ProfileIndexContainer
        * State: `session`

# Reservations
  * Route `/#/profile`
  * State: `reservations, restaurants`
  * Components:
    * ReservationIndexItem
      * State: `reservations[:id]` `users[:id]`

# Restaurants
 * `RestaurantsIndexContainer + Restaurant`
   * Route `/#/profile`
   * State: `restaurants` `users`
   * Components:
     * RestaurantsIndexItem
       * State: `restaurants[:id]` `users[:id]`
 
  * `RestaurantFormContainer + RestaurantForm `
     * Route `/#/restaurants/new`
     * State: errors
      

# Favorites
  * Route `/#/profile`
  * State: `favorites`
  * Components:
    * FavoritesIndexItem
      * State: `favorites[:id]` `users[:id]``

# Reviews
  * Route `/#/profile`
  * State: `reviews`
  * Components:
    * ReservationIndexItem
      * State: `reviews[:id]` `users[:id]`




# Session
* SessionFormContainer + SessionForm
  * Route: `/#/login` and `/#/signup`
  * State: `errors`



   
 

