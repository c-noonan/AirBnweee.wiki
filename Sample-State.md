    {
      entities: {
        users: {
          2: {
            email: katie@email.com,
          },
         94: {
            email: nathan@email.com,
          }
        },
        reviews: {
          3: {
            user_id: 11,
            spot_id: 4
            body: "this place was great!",
            rating: 4 stars
          }
         17: {
            user_id: 2,
            spot_id: 8
            body: "this place was terrible",
            rating: 1 star,
          }
        },
         spots: {
         63: {
            user_id: 11,
            body: "this place was great!",
            rating: 4 stars
            reviews: { 1, 6, 13 }
            bookings: { 3, 7, 15, 90, 250 }
          }
        910: {
            user_id: 2,
            body: "this place was terrible",
            rating: 1 star,
            reviews: { }
            bookings: { 63 }
          }
        }
         bookings: {
         11: {
            user_id: 11,
            spot_id: 4
            dates: '12/26/18' - '12/31/18'
          }
         2: {
            user_id: 2,
            spot_id: 8
            dates: '01/02/18' - '03/14/18'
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