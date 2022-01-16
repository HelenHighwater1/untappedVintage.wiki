```js
{
  entities: {
    reviews: {
      1: {
        id: 1,
        user_id: 27,
        beer_id: 11,
        vintage: 2015,
        rating: 5,
        review: 'This is the best beer on earth!',
        flavor_profile: [1, 3, 5],
        imageUrl: "https://westvleteren12.jpg"        
      },
      2: {
        id: 2,
        user_id: 12,
        beer_id: 51,
        vintage: 2018,
        rating: 2,
        review: "Its already losing its effervescence and the taste hasn't improved from earlier years" 
      },
      3: {
        id: 3,
        user_id: 12,
        beer_id: 51,
        vintage: 2021, 
        rating: 4
      }
    },
    users: {
      11: {
        id: 1,
        username: "G_Porter",
        first_name: "Gregory",
        last_name: "Porter"
      },
      25: {
        id: 25,
        username: "Hans_Gruber",
        first_name: "Hans",
        last_name: "Gruber",
        country: "Germany",
        email: "Hans4Ever@gmail.de",
        imgUrl: "https://hansGrueber.jpg"
      }
    },
    beer: {
        1: {
           id: 1, 
           name: "St. Bernardus 12",
           serving_style: "serve between 46°F - 57°F in a tulip glass",
           brewery_id: 12
        }
    }
    brewery: {
        12: {
           id: 12, 
           name: "Brouwerij St. Bernardus",
           country: "Belgium"
        }
    }
    flavor_profiles: {
        1: {
           id: 1, 
           adjective: "nutty"
        }
        2: {
           id: 2, 
           adjective: "hoppy"
        }
    }
  },
  ui: {
    loading: true/false,
    modal: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    chirpForm: ["Rating cannot be blank"],
  },
  session: { currentUserId: 25 }
}
```