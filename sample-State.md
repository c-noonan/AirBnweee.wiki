{
  entities: {
    users: {
      2: {
        booking_id: { 3, 4, 8, 13, ... }
        review_id: { 11, 13, 67, 98, ... }
        host_id: { 6, 14 }
        password_digest: y8q49iuglbgerivf89gpuqiblj34greavy8h9puibqj3g4reavy98houbigjq3egr7iuablvhj,
        email_address: @katie.com
      },
      94: {
        booking_id: { 184 }
        review_id: { 1993, 18736 }
        host_id: { }
        password_digest: y8q49iuglbgerivf89gpuqiblj34greavy8h9puibqj3g4reavy98houbigjq3egr7iuablvhj,
        email_address: @nathan.com
      },
    },
    reviews: {
      9: {
        user_id: 11,
        body: "this place was great!",
        rating: 4 stars
      }
      17: {
        user_id: 2,
        username: "this place was terrible",
        rating: 1 star,
      },
    },
    spots: {
   }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    chirpForm: ["Chirp body cannot be blank"],
  },
  session: {
    id: 57,
    username: "blue_hawk",
    img_url: "https://cdn.pixabay.com/photo/2013/12/29/03/47/hawk-234999_960_720.jpg"
  }
}