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

* has_many :watchlists, primary_key: :id, foreign_key: :user_id, class_name: :Watchlist
* has_many :portfolios, primary_key: :id, foreign_key: :user_id, class_name :Portfolio
* has_many :transactions, through: :portfolios, source: :transactions

# Company

| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| id            | integer   | not_null, indexed, primary key |
| name          | string    | not null, indexed              |
| ticker_symbol | string    | not null, indexed              |
| created_at    | timedate  | not null                       |
| updated_at    | timedate  | not null                       |

* has_many :watchlists, primary_key: :id, foreign_key: :company_id, class_name: :Watchlist
* has_many :transactions, primary_key: :id, foreign_key: :company_id, class_name: :Transaction

# Watchlist

| column name | data type | details           |
|-------------|-----------|-------------------|
| id          | integer   | not null, indexed |
| user_id     | integer   | not null, indexed |
| company_id  | string    | not null, indexed |
| created_at  | timedate  | not null          |
| updated_at  | timedate  | not null          |

* belongs_to :user, primary_key: :id, foreign_key :user_id, class_name :User
* belongs_to :company, primary_key: :id, foreign_key :company_id, class_name :Company

# Transactions

| column name        | data type | details                        |
|--------------------|-----------|--------------------------------|
| id                 | integer   | not null, indexed              |
| portfolio_id       | integer   | not null, indexed              |
| company_id         | integer   | not null, indexed              |
| transaction_amount | float     | not null                       |
| stock_count        | integer   | not null                       |
| transaction_type   | string    | not null, can only be buy/sell |
| created_at         | timedate  | not null                       |
| updated_at         | timedate  | not null                       |

* belongs_to :portfolio, primary_key: :id, foreign_key: :portfolio_id, class_name :Portfolio
* belongs_to :company, primary_key: :id, foreign_key: :company_id, class_name :Company

# Portfolio

| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, indexed         |
| name        | string    | not null, unique, indexed |
| user_id     | integer   | not null, indexed         |
| value       | float     | not null                  |
| created_at  | timedate  | not null                  |
| updated_at  | timedate  | not null                  |

* has_many :transactions, primary_key: :id, foreign_key: :portfolio_id, class_name :Transaction
* has_many :companies, through: :transactions, source: :company 
* belongs_to :user, primary_key: :id, foreign_key: :user_id, class_name: :User 