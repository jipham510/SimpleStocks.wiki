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
      FB: {
        id: 1,
        stockName: "Facebook",
        ticker: "FB",
        description: "Facebook, Inc. engages in the development of social media applications for people to connect through mobile devices, personal computers, and other surfaces.",
        price: 185.21,
        number_of_shares: 1000,
        intradayData: [185.21, 185.00, 184.80, 185.40, 185.60, ... ], //data points capturing stock price of whole day in 5 minute interval
        historicalData: [185.21, 185.00, 184.80, 185.40, 185.60, ... ] //data points capturing stock price from daily snapshots
      }
    },
    orders {
      1: {
         id: 1,
         userId: 1,
         stockId: 1,
         orderType: "buy",
         priceBought: 100.00
      }
    }, 
    deposits {
      1: {
         id: 1,
         userId: 2,
         depositMoney: 100.00,
      }
    }, 
    watches: {
       id: 1,
       userId: 1,
       stock: 1
    }, 
    portfolio_snapshot: {
       id: 1,
       userId: 1,
       balance: 50.00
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