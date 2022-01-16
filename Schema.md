# Database Schema

## Users

|   Column Name   | Data Type |              Details             |
|:---------------:|:---------:|:--------------------------------:|
| id              | integer   | null: false, primary key         |
| username        | string    | null: false, index, unique: true |
| email           | string    | null: false, index, unique: true |
| password_digest | string    | null: false                      |
| session_token   | string    | null: false, index, unique: true |
| first_name      | string    | null: false                      |
| last_name       | string    | null: false                      |
| country         | string    |                                  |
| image_url       | string    |                                  |
| created_at      | datetime  | null: false                      |
| updated_at      | datetime  | null: false                      |

## Beer

|  Column Name  | Data Type |          Details         |
|:-------------:|:---------:|:------------------------:|
| id            | integer   | null: false, primary key |
| name          | string    | null: false, index       |
| serving_style | string    |                          |
| brewery_id    | integer   | null: false, index       |
| created_at    | datetime  | null: false              |
| updated_at    | datetime  | null: false              |


## Breweries

| column name  | data type | details                              |
|--------------|-----------|--------------------------------------|
| id           | integer   | null: false, primary key             |
| name         | string    | null: false, index, uniqueness: true |
| country      | string    |                                      |
| created_at   | datetime  | null: false                          |
| updated_at   | datetime  | null: false                          |


## Review 

| column name | data type | details                  |
|-------------|-----------|--------------------------|
| id          | integer   | null: false, primary key |
| user_id     | integer   | null: false, index       |
| beer_id     | integer   | null: false, index       |
| image_url   | string    |                          |
| vintage/ yr | integer   |                          |
| review      | text      |                          |
| rating      | integer   | null: false              |
| created_at  | datetime  | null: false              |
| updated_at  | datetime  | null: false              |


## Flavor Profile

| Column Name | Data Type |          Details         |
|:-----------:|:---------:|:------------------------:|
| id          | integer   | null: false, primary key |
| adjective   | string    | null: false, index       |
| created_at  | datetime  | null: false              |
| updated_at  | datetime  | null: false              |

## Beer's Flavor Profiles

|  Column Name  | Data Type |          Details         |
|:-------------:|:---------:|:------------------------:|
| id            | integer   | null: false, primary key |
| flavor_adj_id | integer   |                          |
| beer_id       | integer   |                          |