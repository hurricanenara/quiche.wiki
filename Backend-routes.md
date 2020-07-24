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

#### `assets`
* `GET` `/api/assets` - returns specific assets catered to user's interests and clicks
* `GET` `/api/assets/:id` - returns an asset page
* `POST` `/api/assets` - buys an asset
* `DELETE` `/api/assets/:id` - sells an asset

#### `transactions`
* `GET` `/api/transactions` - returns trader's asset transaction history
* `GET` `/api/transactions/:id` - returns a specific asset transaction
* `POST` `/api/transactions` - adds/creates/initiates an asset transaction
* `PATCH` `/api/transactions/:id` - edits an asset transaction
* `DELETE` `/api/transactions/:id` - deletes/cancels an asset transaction

#### `watchlist`
* `GET` `/api/watchlist`- returns a list of assets user is following (?)
* `POST` `/api/assets/:asset_id/watchlist` - adds to watchlist
* `DELETE` `/api/watchlist/:asset_id` - removes from watchlist


