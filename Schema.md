# Users

| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| first_name      | string    | not null, indexed         |
| last_name       | string    | not null, indexed         |
| email_address   | string    | not null, indexed, unique |
| password_digest | string    | not null                  |
| session_token   | string    | not null, indexed, unique |
| funds           | float     | not null                  |
| created_at      | timedate  | not null                  |
| updated_at      | timedate  | not null                  |


# Company

| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| id            | integer   | not_null, indexed, primary key |
| name          | string    | not null, indexed              |
| ticker_symbol | string    | not null, indexed              |
| created_at    | timedate  | not null                       |
| updated_at    | timedate  | not null                       |

# Watchlist

| column name | data type | details           |
|-------------|-----------|-------------------|
| id          | integer   | not null, indexed |
| user_id     | integer   | not null, indexed |
| company_id  | string    | not null, indexed |
| created_at  | timedate  | not null          |
| updated_at  | timedate  | not null          |

# Transactions

| column name        | data type | details                        |
|--------------------|-----------|--------------------------------|
| id                 | integer   | not null, indexed              |
| user_id            | string    | not null, indexed              |
| company_id         | string    | not null, indexed              |
| transaction_amount | float     | not null                       |
| stock_count        | integer   | not null                       |
| transaction_type   | string    | not null, can only be buy/sell |
| portfolio_value    | float     | not null                       |
| created_at         | timedate  | not null                       |
| updated_at         | timedate  | not null                       |

# Portfolio

| column name | data type | details           |
|-------------|-----------|-------------------|
| id          | integer   | not null, indexed |
| user_id     | integer   | not null, indexed |
| company_id  | integer   | not null, indexed |
| value       | float     | not null          |
| created_at  | timedate  | not null          |
| updated_at  | timedate  | not null          |