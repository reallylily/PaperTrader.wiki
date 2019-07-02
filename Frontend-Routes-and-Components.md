# Frontend Routes and Components
Our components are organized as follows:

* `Root`
  * `App`
  * `NavBar`
  * (main)
  * `Footer`

The following routes, defined in App, will render components between NavBar and Footer.

* `/` (not logged in)
  * Splash

* `/` (logged in)
  * `StockIndex`
    * `StockIndexItem`

* `/login`
  * `SessionForm`

* `/signup`
  * `SessionForm`

* `/stocks/:stockTicker`
  * `StockShow`
