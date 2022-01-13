# Database Schema
This is a mess- I knowwwwwwww....
## Users

| Column Name     | Data Type | Details                          |
|-----------------|-----------|----------------------------------|
| id              | integer   | null: false, primary key         |
| username        | string    | null: false, index, unique: true |
| email           | string    | null: false, index, unique: true |
| password_digest | string    | null: false                      |
| session_token   | string    | null: false, index, unique: true |
| first_name      | string    | null: false                      |
| last_name       | string    | null: false                      |
| location        | string    |                                  |
| country         | string    |                                  |
| created_at      | datetime  | null: false                      |
| updated_at      | datetime  | null: false                      |


## Beer

| Column Name    | Data Type | Details                  |
|----------------|-----------|--------------------------|
| id             | integer   | null: false, primary key |
| name           | string    | null: false, index       |
| brewery_id     | integer   | null: false, index       |
| serving_style  | string    |                          |
| flavor_profile | string    |                          |
| vintage        | integer   | null: false              |
| rating         | integer   |                          |
| review         | string    |                          |
| created_at     | datetime  | null: false              |
| updated_at     | datetime  | null: false              |


## Breweries

| column name  | data type | details                              |
|--------------|-----------|--------------------------------------|
| id           | integer   | null: false, primary key             |
| name         | string    | null: false, index, uniqueness: true |
| country      | string    |                                      |
| brewery_type | string    | ??                                   |
| created_at   | datetime  | null: false                          |
| updated_at   | datetime  | null: false                          |


## Venues

| column name | data type | details                              |
|-------------|-----------|--------------------------------------|
| id          | integer   | null: false, primary key             |
| name        | string    | null: false, index                   |
| type        | string    |                                      |
| location    |           | ??                                   |
| updated_at  | datetime  | null: false                          |

## Check in

| id         | integer  | null: false, primary key |
|------------|----------|--------------------------|
| user_id    | integer  | null: false, index       |
| beer_id    | integer  | null: false, index       |
| venue_id   | integer  |                          |
| review_id  | integer  |                          |
| created_at | datetime | null: false              |
| updated_at | datetime | null: false              |