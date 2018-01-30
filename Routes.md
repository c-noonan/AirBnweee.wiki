## Frontend Routes
`/(mainpage)` - homepage  
`/signup` - popup to sign up  
`/login` - popup to login  
`/` - user main page  
`/spots` - page showing all spots after search  
`/spot/:spotId` - single show page for spot  

## Backend Routes
### Users
`GET /api/user/:id` - user mainpage  
`POST /api/users` - user signup  

### Session
`POST /api/session` - login  
`DELETE /api/session` - logout  

### Spots
`GET /api/spots/:id` - spot show page  
`POST /api/spots` - create new spot if current user  
`DELETE /api/spots/:id` - delete spot  

### Bookings
`GET /api/bookings` - gets booking for current user  
`POST /api/bookings` - create a new booking  
`DELETE /api/bookings/:id` - remove a current users booking  

### Reviews
`GET /api/users/:id/reviews` - get all reviews for a user  
`POST /api/reviews` - create a review  
`PATCH /api/reviews/:id` - edit a current users review  
`DELETE /api/reviews/:id` - remove a current user review  
