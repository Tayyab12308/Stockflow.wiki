```js
{
  entities: {
    users: {
      1: {
        id: 1,
        first_name: "John",
        last_name: "Doe",
        email_address: "johndoe@email.com",
        funds: 10205.50
      },
      2: {
        id: 2,
        first_name: "Jane",
        last_name: "Doe",
        email_address: "janedoe@email.com",
        funds: 50800.01
      }
    },
    companies: {
      1: {
        id: 1,
        name: "Google",
        ticker_symbol: "GOOG"
      },
      2: {
        id: 1,
        name: "Apple",
        ticker_symbol: "AAPL"
      },
      3: {
        id: 3,
        name: "Amazon",
        ticker_symbol: "AMZN"
      },
    },
    watchlist: {
      1: {
        id: 1,
        user_id: 1,
        company_id: 2
      },
      2: {
        id: 2,
        user_id: 1,
        company_id: 3
      }
    },
    transactions: {
      1: {
        id: 1,
        user_id: 1,
        company_id: 3,
        transaction_amount: 5000.00,
        stock_count: 3,
        transaction_type: "buy",
        portfolio_value: 5205.50,
        created_at: 9/24/2019 10:07 am EST
      },
      2: {
        id: 2,
        user_id: 1,
        company_id: 2,
        transaction_amount: 2500.00,
        stock_count: 2,
        transaction_type: "sell",
        portfolio_value: 7705.50,
        created_at: 9/24/2019 11:30 am EST
      },
      3: {
        id: 3,
        user_id: 2,
        company_id: 1,
        transaction_amount: 20000.00,
        stock_count: 16,
        transaction_type: "sell",
        portfolio_value: 70800.01,
        created_at: 9/26/2019 2:17 pm EST
      }
    },
    portfolio: {
      1: {
        id: 1,
        user_id: 1,
        company_id: 2,
        value: 5500.00
      }
      2: {
        id: 2,
        user_id: 1,
        company_id: 3,
        value: 5500.00
      },
      3: {
        id: 3,
        user_id: 2,
        company_id: 1
        value: 50500.00
      },
      4: {
        id: 4,
        user_id: 2,
        company_id: 2
        value: 20300.01
      }
    }
  }
}
```