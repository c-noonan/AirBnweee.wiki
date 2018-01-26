## Frontend Routes
`/(mainpage)` - homepage  
`/signup` - popup to sign up  
`/login` - popup to login  
`/:userId` - user main page  
`/spots` - page showing all spots after search  
`/spot/:spotId` - single show page for spot  
`/spot/:spotId/reviews/new` - render dropdown to write new review if logged in  
`/spot/:spotId/booking/new` - component to book a spot  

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
