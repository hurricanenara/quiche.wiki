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

#### `watchlist`
* `GET` `/api/watchlist`- returns a list of stocks and cryptos user is following (?)
* `POST` `/api/stocks/:stock_id/watchlist` - adds to watchlist
* `DELETE` `/api/stocks/:stock_id/watchlist` - removes from watchlist


