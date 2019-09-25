# Database Schema

## `users`
| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| first_name      | string    | not null                  |
| last_name       | string    | not null                  |
| email           | string    | not null, indexed, unique |
| password_digest | string    | not null                  |
| session_token   | string    | not null, indexed, unique |

## `homes`
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| title       | string    | not null              |
| description | text      | not null              |
| price       | float     | not null              |
| location    | string    | not null              |

## `bookings`
| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| user_id     | integer   | not null, foreign key, indexed |
| home_id     | integer   | not null, foreign key, indexed |
| start_date  | date      | not null                       |
| end_date    | date      | not null                       |

## `reviews`
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| home_id     | integer   | not null, indexed     |
| user_id     | integer   | not null, indexed     |
| rating      | integer   | not null              |
| review      | text      | not null              |
