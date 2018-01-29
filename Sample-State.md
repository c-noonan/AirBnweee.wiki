    {
      entities: {
        users: {
          { id: 2,
            password_digest: y8q49iuglbgerivf89gpuqiblj34greavy8h9puibqj3g4reavy98houbigjq3egr7iuablvhj,
            email: @katie.com,
            session_token: 43yt778gue78rgeugruei
          },
          { id: 94,
            password_digest: y8q49iuglbgerivf89gpuqiblj34greavy8h9puibqj3g4reavy98houbigjq3egr7iuablvhj,
            email: @nathan.com,
            session_token: 43yt778gue78rgeugruei
          }
        },
        reviews: {
          { id: 3,
            user_id: 11,
            spot_id: 4
            body: "this place was great!",
            rating: 4 stars
          }
          { id: 17,
            user_id: 2,
            spot_id: 8
            body: "this place was terrible",
            rating: 1 star,
          }
        },
         spots: {
           user_id: 2,
        }
         bookings: {
           user_id: 2,
           spot_id: 5
           dates: 12302018, 12312018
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