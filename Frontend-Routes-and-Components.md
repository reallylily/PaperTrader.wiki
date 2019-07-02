# Frontend Routes and Components
Components are organized as follows:

* `Root`
  * `App`
  * `NavBar`
  * (main)
  * `Footer`

The following routes will render components between NavBar and Footer.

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
