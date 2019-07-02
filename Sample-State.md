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
        stock_id: 1,
        buy_price: 52.00
        num_shares: 30
      },
      2: {
        id: 2,
        stock_id: 3,
        buy_price: 31.96,
        num_shares: 200
      },
      3: {
        id: 3,
        stock_id: 2,
        buy_price: 106.43,
        num_shares: 10
      }
    },
    watchlist: {
      1: {
        id: 1,
        stock_id: 3,
      },
      2: {
        id: 2,
        stock_id: 1,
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