## Frontend Routes
`/(mainpage)`  
`/signup`  
`/login`  
`/:userId`  
`/spots`  
`/spot/:spotId`  
`/spot/:spotId/reviews`  
`/spot/:spotId/reviews/new`  
`/spot/:spotId/booking`  
`/spot/:spotId/booking/new`  

## Backend Routes
### Users
`GET /api/user/:id - user mainpage`    
`POST /api/users - user signup`  

### Session
`POST /api/session - login`  
`DELETE /api/session - logout`  

### Spots
`GET /api/spots/:id - spot show page`  
`POST /api/:id/spots - create new spot if current user`  
`DELETE /api/spots/:id - delete spot`  

### Bookings
`GET /api/:id/bookings - gets booking for current user`  
`POST /api/:id/bookings - create a new booking`  
`DELETE /api/:id/bookings/:id - remove a current users booking`  

### Reviews
`GET /api/users/:id/reviews - get all reviews for a user`  
`POST /api/:spot_id/reviews - create a review`  
`PATCH /api/:id/reviews/:id - edit a current users review`  
`DELETE /api/:id/reviews/:id - remove a current user review`  
