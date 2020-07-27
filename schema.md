## Postgres Database Schema

#### `users`
|  column name     |   data type   | details                 |
| -----------------| ------------- | ------------------------|
| id               | integer       |not null, primary key    |
| password_digest  | string        |not null                 |
| session_token    | string        |not null, indexed, unique|
| email            | string        |not null, indexed, unique|
| firstName        | string        |not null                 |
| lastName         | string        |not null                 |
| created_at       | datetime      |not null                 |
| updated_at       | datetime      |not null                 |
* indexed on `email, unique: true`
* indexed on `session_token, unique: true`

#### `assets`
|  column name     |   data type   | details                 |
| -----------------| ------------- | ------------------------|
| id               | integer       |not null, primary key    |
| ticker           | string        |not null, indexed, unique|
| asset_name       | string        |not null, indexed, unique|
| created_at       | datetime      |not null                 |
| updated_at       | datetime      |not null                 |
* indexed on `ticker, unique: true`
* indexed on `asset_name, unique: true`

#### `watchlists`

|  column name     |   data type   | details                      |
| -----------------| ------------- | -----------------------------|
| id               | integer       |not null, primary key         |
| user_id          | integer       |not null, indexed, foreign key|
| asset_id         | integer       |not null, indexed, foreign key|
| created_at       | datetime      |not null                      |
| updated_at       | datetime      |not null                      |
* `user_id` references `users`
* `asset_id` references `assets`
* indexed on `user_id`
* indexed on `asset_id`

#### `transactions`

|  column name     |   data type   | details                      |
| -----------------| ------------- | -----------------------------|
| id               | integer       |not null, primary key         |
| user_id          | integer       |not null, indexed, foreign key|
| asset_id         | integer       |not null, indexed, foreign key|
| transaction_price| float         |not null                      |
| transaction_type | string        |not null                      |
| quantity         | integer       |not null                      |
| created_at       | datetime      |not null                      |
| updated_at       | datetime      |not null                      |
* `user_id` references `users`
* `asset_id` references `assets`

#### `deposits`

|  column name     |   data type   | details                      |
| -----------------| ------------- | -----------------------------|
| id               | integer       |not null, primary key         |
| user_id          | integer       |not null, indexed, foreign key|
| amount           | integer       |not null                      |
| created_at       | datetime      |not null                      |
| updated_at       | datetime      |not null                      |
* `user_id` references `users`