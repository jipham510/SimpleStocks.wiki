```{
  entities: {
    users: {
      1: {
        id: 1,
        username: "WelshPidgeon",
        balance: 100000
      },
      2: {
        id: 2,
        username: "ScandinavianPidgeon",
        balance: 1000
      }
    },
    stocks: {
      FB: {
        description: "Facebook, Inc. engages in the development of social media applications for people to connect through mobile devices, personal computers, and other surfaces.",
        price: 185.21
      }
    },
    UserBuysStocks {
      1: {
         user_id: 1,
         stock: "FB",
         time_bought: // date object
      }
    }, 
    UserSellsStocks {
      1: {
         user_id: 2,
         stock: "GOOGL",
         time_sold: // date object
      }
    }, 
    deposits {
      1: {
         user_id: 2,
         deposit_money: "100.00",
      }
    }, 
    watches: {
       user_id: 1,
       stock: "FB"
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"]
  },
  session: { currentUserId: 2 }
}```