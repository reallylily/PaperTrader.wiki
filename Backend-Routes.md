# Backend Routes
## HTML
* `GET /` `StaticPagesController#root`
## API Endpoints
### `users`
* `POST /api/users` - sign up
### `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out
### `stocks`
* `GET /api/stocks` - returns relevant stocks (filtered by data/params)
* `GET /api/stocks/:ticker` - returns a stock
### `trades`
* `GET /api/trades` - returns all of current user's transactions
* `GET /api/trades/:id` - returns a specific transaction
* `POST /api/trades` - adds transaction
* `PATCH /api/trades/:id` - edits transaction
* `DELETE /api/trades/:id` - removes transaction
### `watchlist`
* `GET /api/watchlist` - returns all stocks watched by a user
* `POST /api/watchlist` - adds stock to user's watchlist
* `DELETE /api/watchlist/:id` - removes stock from user's watchlist