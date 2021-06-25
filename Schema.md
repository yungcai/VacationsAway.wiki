## Users

| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary_key     |
| username        | string    | not null, indexed, unique |
| email           | string    | not null, indexed, unique |
| password_digest | string    | not null                  |
| session_token   | string    | not null, indexed, unique |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |

## User Profile 

| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | primary_key                    |
| user_id     | integer   | not null, indexed, foreign_key |
| intro       | text      |                                |
| star_rating | integer   |                                |
| reviews     | text      |                                |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |

## Stays

| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | primary_key                    |
| user_id     | integer   | not null, indexed, foreign_key |
| price       | decimal   | not null                       |
| location    | string    | not null                       |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |

## Reservations

| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | primary_key                    |
| user_id     | integer   | not null, indexed, foreign_key |
| time_booked | datetime  | not null                       |
| start_date  | date      | not null                       |
| end_date    | date      | not null                       |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |

## Ratings

| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | primary_key                    |
| user_id     | integer   | not null, indexed, foreign_key |
| stay_id     | integer   | not null, indexed, foreign_key |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |

