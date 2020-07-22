Components for the Robinhood clone:

* `Root`
  * `App`
    * `NavBar`
    * root/main div
    * `Footer` (disclaimers and others)

* `/`
  * `StaticRootPage`
* `/login`
  * `SessionForm`
* `/signup`
  * `UserForm`
* `/dashboard`
  * `PortfolioIndex`
    * `PortfolioIndexItem`
* `/users/:userId`
  * `PortfolioComponent`
  * `WatchlistIndex`
    * `WatchlistIndexItem`
* `/stocks/new`
  * `StockForm`
* `/stocks/:stockId`
  * `StockShow`