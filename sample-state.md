```{
  entities: {
    users: {
      1: {
        id: 1,
        username: "WelshPidgeon",
        email: "bestanimal@gmail.com",
        firstName: "Mr.",
        lastName: "Pidgeon"
        balance: 100000
      },
    },
    stocks: {
      1: {
        stockName: "FB",
        description: "Facebook, Inc. engages in the development of social media applications for people to connect through mobile devices, personal computers, and other surfaces.",
        price: 185.21,
        number_of_shares: 1000
      }
    },
    orders {
      1: {
         userId: 1,
         stockId: 1,
         dateBought: // date object,
         priceBought: 100.00
      }
    }, 
    deposits {
      1: {
         userId: 2,
         depositMoney: "100.00",
      }
    }, 
    watches: {
       userId: 1,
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