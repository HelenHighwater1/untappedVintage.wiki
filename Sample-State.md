```js
{
  entities: {
    reviews: {
      1: {
        id: 1,
        userId: 27,
        beerId: 11,
        vintage: 2015,
        rating: 5,
        review: 'This is the best beer on earth!',
        imageUrl: "https://westvleteren12.jpg"        
      },
      2: {
        id: 2,
        userId: 12,
        beerId: 51,
        vintage: 2018,
        rating: 2,
        review: "Its already losing its effervescence and the taste hasn't improved from earlier years" 
      },
      3: {
        id: 3,
        userId: 12,
        beerId: 51,
        vintage: 2021, 
        rating: 4
      }
    },
    users: {
      11: {
        id: 1,
        username: "G_Porter",
        firstName: "Gregory",
        lastName: "Porter"
      },
      25: {
        id: 25,
        username: "Hans_Gruber",
        firstName: "Hans",
        lastName: "Gruber",
        country: "Germany",
        email: "Hans4Ever@gmail.de",
        imgUrl: "https://hansGrueber.jpg"
      }
    },
    beers: {
        1: {
           id: 1, 
           name: "St. Bernardus 12",
           servingStyle: "serve between 46°F - 57°F in a tulip glass",
           breweryId: 12
        }
    },
    breweries: {
        12: {
           id: 12, 
           name: "Brouwerij St. Bernardus",
           country: "Belgium"
        }
    },
    flavorProfiles: {
        1: {
           id: 1, 
           adjective: "nutty"
        }
        2: {
           id: 2, 
           adjective: "hoppy"
        }
    },
    beerFlavorProfiles: {
        1: {
           id: 1, 
           flavorPofileId: 2,
           beerId: 2
        }
        2: {
           id: 1, 
           flavorPofileId: 3,
           beerId: 2
        }
    }
  },
  ui: {
    loading: true/false,
    modal: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    reviewForm: ["Rating cannot be blank"]
  },
  session: { currentUserId: 25 }
}
```