``` javascript
{
 entities: {
  users: {
    1: {
      id: 1,
      username: 'bob'
      img_url: 'google.com'
    },
   reservations:{
   1: {
     id: 1,
     user_id: 1,
     restaurant_id: 1,
     time_slot: 5
     }

   },
   restaurants:{
    1: {
    id: 1,
    name: 'Mcdonalds'
    city: 'SF'
    country: 'USA'
    state: 'CA'
    image_url: 'google.com/images'
    },
    reviews: {
    1:{
     id: 1,
     user_id: 1,
     restaurant_id: 1,
     body: 'good place'
    }
   },
   
   favorites: {
   1: {
     id: 1,
     user_id: 1
     restaurant_id: 1
   }
  },
  session: {
    currentUser:{
     id: 1,
     username: 1,
     img_url: 'www.com'
    }
  },
  errors: {
    login: ["Incorrect username/password combo"] 
    reviewForm: ["Review body can't be blank"],
    restaurantForm: ["Please fill in all required fields"]
  }


}
```
