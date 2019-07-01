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
## `trades`
| column name | data type |details |
| :--- | :--- | :--- |
`id` |	integer |	not null, primary key
`user_id` |	string	|not null, indexed, unique
`stock_id` | integer | not null
`shares`	| integer |	not null
`price`	| integer |	not null
`buy/sell` |	boolean |	default true
`created_at` |	datetime |	not null
`updated_at` |	datetime |	not null
* belongs to `user`
* index on `user_id`
* index on `stock_id`
## `stocks`
Stock data comes from external api calls