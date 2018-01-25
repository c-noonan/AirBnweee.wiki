    {
      entities: {
        users: {
          2: {
            booking_id: { 3, 4, 8, 13, ... }
            review_id: { 11, 13, 67, 98, ... }
            host_id: { 6, 14 }
            password_digest: y8q49iuglbgerivf89gpuqiblj34greavy8h9puibqj3g4reavy98houbigjq3egr7iuablvhj,
            email: @katie.com
          },
          94: {
            booking_id: { 184 }
            review_id: { 1993, 18736 }
            host_id: { }
            password_digest: y8q49iuglbgerivf89gpuqiblj34greavy8h9puibqj3g4reavy98houbigjq3egr7iuablvhj,
            email: @nathan.com
          }
        },
        reviews: {
          9: {
            user_id: 11,
            body: "this place was great!",
            rating: 4 stars
          }
          17: {
            user_id: 2,
            body: "this place was terrible",
            rating: 1 star,
          }
        },
         spots: {
           user_id: 2,
           review_id: { 2, 7, 14 }
           booking_id: { 4, 876, 1983, ... }
        }
       }
      },
      errors: {
        login: ["Incorrect username/password combination"],
        bookingForm: {["Booking dates cannot be blank"], ["Booking is already taken!]}
      },
      session: {
        id: 57,
        email: @nathan.com,
      }
    }