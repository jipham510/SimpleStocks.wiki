```{
  entities: {
    users: {
      1: {
        id: 1,
        username: "WelshPidgeon",
        email: "bestanimal@gmail.com",
        first_name: "Mr.",
        last_name: "Pidgeon"
        balance: 100000
      },
    },
    stocks: {
      1: {
        stock_name: "FB",
        description: "Facebook, Inc. engages in the development of social media applications for people to connect through mobile devices, personal computers, and other surfaces.",
        price: 185.21,
        number_of_shares: 1000
      }
    },
    orders {
      1: {
         user_id: 1,
         stock_id: 1,
         date_bought: // date object,
         price_bought: 100.00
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