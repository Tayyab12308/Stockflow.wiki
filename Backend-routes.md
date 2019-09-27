## HTML
* `GET /StaticPagesController/#root`

## API endpoints

### Users
* `POST /api/users` -sign up
* `GET /api/users` -return user information

### Session
* `POST /api/session` - login
* `DELETE /api/session` -logout

### Company
* `POST /api/company` -create new company
* `GET /api/company/:id` -returns company information
* `PATCH /api/company/:id` -edit company information
* `DELETE /api/compnay/:id` - delete company

### Watchlist
* `POST /api/watchlist` -create a new watchlist
* `GET /api/watchlist/:id` -gets watchlist information
* `DELETE /api/watchlist/:id` -delete watchlist

### Transaction
* `POST /api/transaction` -create new transaction
* `GET /api/transaction` -gets all user transactions
* `GET /api/transaction/:id` -gets information for single transaction

### Portfolio
* `POST /api/portfolio` -create new portfolio
* `GET /api/portfolio` -gets all user portfolios
* `GET /api/portoflio/:id` -gets all information for single portfolio

 