# Database Schema
## `users`
| column name | data type |details |
| :--- | :--- | :--- |
`id` |	integer |	not null, primary key
`username` |	string	|not null, indexed, unique
`bank` | integer | not null
`password_digest`	| string |	not null
`session_token` |	string |	not null, indexed, unique
`created_at` |	datetime |	not null
`updated_at` |	datetime |	not null
* index on `username`, `unique: true`
* index on `session_token`, `unique: true`
## `stocks`
| column name | data type |details |
| :--- | :--- | :--- |
`id` |	integer	| not null, primary key
`name` |	string |	not null
`ticker`	 | string |	not null, indexed, unique
`created_at` |	datetime |	not null
`updated_at` |	datetime |	not null
* index on `ticker`, `unique: true`
## `trades`
| column name | data type |details |
| :--- | :--- | :--- |
`id` |	integer |	not null, primary key
`user_id` |	string	|not null, indexed, unique, foreign key
`stock_id` | integer | not null, indexed, foreign key
`shares`	| integer |	not null
`buy_price`	| integer |	not null
`trade_type` |	string | notnull
`created_at` |	datetime |	not null
`updated_at` |	datetime |	not null
* belongs to `user`
* index on `user_id`
* index on `stock_id`
## `watchlists`
| column name | data type |details |
| :--- | :--- | :--- |
`id` |	integer |	not null, primary key
`user_id` |	string	|not null, indexed, unique, foreign key
`stock_id` | integer | not null, indexed, foreign key
`created_at` |	datetime |	not null
`updated_at` |	datetime |	not null
* belongs to `user`
* index on `user_id`
* index on `stock_id`
## `portfolios`
| column name | data type |details |
| :--- | :--- | :--- |
`id` |	integer |	not null, primary key
`user_id` |	string	|not null, indexed, unique, foreign key
`stock_id` | integer | not null, indexed, foreign key
`shares`	| integer |	not null
`avg_price`	| integer |	not null
`created_at` |	datetime |	not null
`updated_at` |	datetime |	not null
* belongs to `user`
* index on `user_id`
* index on `stock_id`