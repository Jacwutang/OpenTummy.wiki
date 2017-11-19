# React Component Hierarchy
<hr/>

# Functional Component Hierarchy
* Root
  * App
    * NavBar
    * Reservation
    * Footer
    * SessionForm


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
  * Route `/#/profile`
  * State: `restaurants`
  * Components:
    * RestaurantsIndexItem
      * State: `restaurants[:id]` `users[:id]`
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



   
 

