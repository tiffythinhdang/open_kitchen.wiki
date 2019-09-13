```
{
  entities: {
    users: {
      11: {
        id: 11,
        firstName: Andy,
        lastName: Mok,
        email: amok@gmail.com,
        location: "San Francisco"
      }
    },

    reservations: {
      45: {
        id: 45,
        user_id: 11,
        kitchen_id: 97,
        timeslot_id: 3,
        date: "11/23/2019",
        state: "upcoming",
        party_size: 2
      },
      23: {
        id: 23,
        user_id: 11,
        kitchen_id: 101,
        timeslot_id: 13,
        date: "12/28/2018",
        state: "fulfilled",
        party_size: 2
      },
    },
      
    kitchens: {
      1: {
        id: 1,
        name: "Dumpling Time",
        cuisine: "asian",
        cost: 56,
        average_rating: 4.2,
        number_reviews: 230,
        city: "San Francisco",
        country: Taiwan,
        phone number:45678945,
        address: 45 Weiwei Str
      },
      2: {
        id: 2,
        name: "Homemade Pasta",
        cuisine: "italian",
        cost: 80,
        average_rating: 4.1,
        number_reviews: 56,
        city: "San Francisco"
      }
    },
      
    reviews: {
      11: {
        id: 11,
        body: "excellent food and service!",
        rating: 5,
        user_id: 23,
        kitchen_id: 3
      },
      27: {
        id: 27,
        body: "mediocre food...",
        rating: 3.2,
        user_id: 67,
        kitchen_id: 5
      }
    },

    favorites: {
      1: {
        user_id: 11,
        kitchen_id: 3,
      },
      2: {
        user_id: 11,
        kitchen_id: 34,
      }
    },
  },

  ui: {
    loading: true/false,
    modal: {
      open: true/false,
      showSignUp: true/false,
      showLogIn: true/false
    },
    filters: {
      price: 2,
      city: San Francisco,
      cuisine: Chinese,
    }
  },

  errors: {
    session: ["Incorrect username/password combination"],
    reviews: ["Body cannot be blank", "Rating cannot be blank"],
  },

  session: { currentUserId: 11 }
}
```