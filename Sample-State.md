```javascript
{
  entities: {
    stocks: {
      1: {
        id: 1,
        avgPurchasePrice: 10,
        currentPrice: 11,
      },
      2: {
        id: 2,
        avgPurchasePrice: 20,
        currentPrice: 15,
      },
      3: {
        id: 3,
        avgPurchasePrice: 4,
        currentPrice: 5,
      }
    trades: {
      1: {
        id: 1,
        stockId: 1,
        buyPrice: 52.00
        numShares: 30
      },
      2: {
        id: 2,
        stockId: 3,
        buyPrice: 31.96,
        numShares: 200
      },
      3: {
        id: 3,
        stockId: 2,
        buyPrice: 106.43,
        numShares: 10
      }
    },
    watchlist: {
      1: {
        id: 1,
        stockId: 3,
      },
      2: {
        id: 2,
        stockId: 1,
      },
    user: {
       username: 'ElDoctore',
       bank: 36.78
      }
    },

  errors: {
    login: ["Incorrect username/password combination"],
  },
  session: { currentUserId: 1 }
}