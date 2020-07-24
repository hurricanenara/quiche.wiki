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

#### `assets`
|  column name     |   data type   | details                 |
| -----------------| ------------- | ------------------------|
| id               | integer       |not null, primary key    |
| ticker           | string        |not null, indexed, unique|
| asset_name       | string        |not null, indexed, unique|
| created_at       | datetime      |not null                 |
| updated_at       | datetime      |not null                 |

#### `watchlists`

|  column name     |   data type   | details                 |
| -----------------| ------------- | ------------------------|
| id               | integer       |not null, primary key    |
| user_id          | integer       |not null, indexed        |
| asset_id         | integer       |not null, indexed        |
| created_at       | datetime      |not null                 |
| updated_at       | datetime      |not null                 |

#### `transactions`

|  column name     |   data type   | details                 |
| -----------------| ------------- | ------------------------|
| id               | integer       |not null, primary key    |
| user_id          | integer       |not null, indexed        |
| asset_id         | integer       |not null, indexed        |
| transaction_price| float         |not null                 |
| transaction_type | string        |not null                 |
| quantity         | integer       |not null                 |
| created_at       | datetime      |not null                 |
| updated_at       | datetime      |not null                 |