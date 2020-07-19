## Postgres Database Schema

#### `users`
|  column name     |   data type   | details                 |
| -----------------| ------------- | ------------------------|
| id               | integer       |not null, primary key    |
| email            | string        |not null, indexed, unique|
| password_digest  | string        |not null, indexed, unique|
| session_token    | string        |not null                 |
| created_at       | datetime      |not null                 |
| updated_at       | datetime      |not null                 |

#### `stocks_crypto`
|  column name     |   data type   | details                 |
| -----------------| ------------- | ------------------------|
| id               | integer       |not null, primary key    |
| ticker           | string        |not null, indexed, unique|
| company_name     | string        |not null, indexed, unique|
| price            | integer       |not null                 |
| created_at       | datetime      |not null                 |
| updated_at       | datetime      |not null                 |

#### `watches/follows`
(should be a polymorphic joins table as watchable?)
|  column name     |   data type   | details                 |
| -----------------| ------------- | ------------------------|
| id               | integer       |not null, primary key    |
| user_id          | integer       |not null, indexed        |
| stock_id         | integer       |not null, indexed        |
| created_at       | datetime      |not null                 |
| updated_at       | datetime      |not null                 |
