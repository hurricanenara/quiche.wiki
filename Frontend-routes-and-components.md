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
* `/dashboard` - same as root?
  * `PortfolioIndex`
    * `PortfolioIndexItem`
  * `WatchlistIndex`
    *WatchlistIndexItem
* `/users/:userId` - same as dashboard?
  * `PortfolioComponent`
  * `WatchlistIndex`
    * `WatchlistIndexItem`
* `/stocks/new` - it is visible at all times on stock's show page
  * `StockForm`
* `/stocks/:ticker`
  * `StockShow`