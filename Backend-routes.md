## Backend Routes

## HTML
* `GET /` `StaticPagesController#root`

## API Endpoints

#### `users`
* `GET` `/api/users` - returns the user information of portfolio, watchlist, etc
* `POST` `/api/users` - registration

#### `session`
* `POST` /api/session - log in
* `DELETE` /api/session - log out

#### `stocks`
* `GET` `/api/stocks` - returns specific stocks catered to user's interests and clicks
* `GET` `/api/stocks/:id` - returns a stock page
* `POST` `/api/stocks` - buys a stock
* `DELETE` `/api/stocks/:id` - sells a stock

#### `cryptocurrency`
* `GET` `/api/cryptocurrencies` - returns specific cryptocurrencies catered to user's interests and clicks
* `GET` `/api/cryptocurrencies/:id` - returns a cryptocurrency page
* `POST` `/api/cryptocurrencies` - buys a cryptocurrency
* `DELETE` `/api/cryptocurrencies/:id` - sells a cryptocurrency

#### `stock_transactions`
* `GET` `/api/stock_transactions` - returns trader's stock transaction history
* `GET` `/api/stock_transactions/:id` - returns a specific stock transaction
* `POST` `/api/stock_transactions` - adds/creates/initiates a stock transaction
* `PATCH` `/api/stock_transactions/:id` - edits a stock transaction
* `DELETE` `/api/stock_transactions/:id` - deletes/cancels a stock transaction

#### `bank_transactions`
* `GET` `/api/bank_transactions` - returns trader's bank transaction history
* `GET` `/api/bank_transactions/:id` - returns a specific bank transaction
* `POST` `/api/bank_transactions` - adds/creates/initiates a bank transaction
* `PATCH` `/api/bank_transactions/:id` - edits a bank transaction
* `DELETE` `/api/bank_transactions/:id` - deletes/cancels a bank transaction

#### `watchlist`
* `GET` `/api/watchlist`- returns a list of stocks and cryptos user is following (?)
* `POST` `/api/stocks/:stock_id/watchlist` - adds to watchlist
* `DELETE` `/api/watchlist/:stock_id` - removes from watchlist


