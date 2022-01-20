# Database Schema

## `users`

|    Column Name    | Data Type |              Details             |
|:-----------------:|:---------:|:--------------------------------:|
| `id`              | integer   | null: false, primary key         |
| `username`        | string    | null: false, index, unique: true |
| `email`           | string    | null: false, index, unique: true |
| `password_digest` | string    | null: false                      |
| `session_token`   | string    | null: false, index, unique: true |
| `first_name`      | string    | null: false                      |
| `last_name`       | string    | null: false                      |
| `country`         | string    |                                  |
| `image_url`       | string    |                                  |
| `created_at`      | datetime  | null: false                      |
| `updated_at`      | datetime  | null: false                      |

* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`
* `has_many reviews`
* `has_many beers` 
* `has_many breweries` 

## `beers`

|  Column Name  | Data Type |          Details         |
|:-------------:|:---------:|:------------------------:|
| `id`            | integer   | null: false, primary key |
| `name`          | string    | null: false, index       |
| `serving_style` | string    |                          |
| `brewery_id`    | integer   | null: false, index       |
| `created_at`    | datetime  | null: false              |
| `updated_at`    | datetime  | null: false              |

* `brewery_id` references `breweries`
* index on `name`
* index on `brewery_id`
* `has_many beers` 
* `has_many vintages`
* `has_many flavor_profiles` (not sure about this one...)


## `breweries`

| column name  | data type | details                              |
|--------------|-----------|--------------------------------------|
| `id`           | integer   | null: false, primary key             |
| `name`         | string    | null: false, index, uniqueness: true |
| `country`      | string    |                                      |
| `created_at`   | datetime  | null: false                          |
| `updated_at`   | datetime  | null: false                          |

* index on `name, uniqueness: true`
* `has_many beers` 

## `review`

| column name   | data type | details                  |
|---------------|-----------|--------------------------|
| `id`            | integer   | null: false, primary key |
| `user_id`       | integer   | null: false, index       |
| `beer_id`       | integer   | null: false, index       |
| `image_url`     | string    |                          |
| `vintage/ yr`   | integer   |                          |
| `review`        | text      |                          |
| `rating`        | integer   | null: false              |
| `flavor_profile`| array     |                          |
| `created_at`    | datetime  | null: false              |
| `updated_at`    | datetime  | null: false              |

* `user_id` references `users`
* `beer_id` references `beers`
* index on `vintage`
* `belongs_to user`
* `belongs_to beer` 


## `flavor_profile`

| Column Name | Data Type |          Details         |
|:-----------:|:---------:|:------------------------:|
| `id`          | integer   | null: false, primary key |
| `adjective`   | string    | null: false, index       |
| `created_at`  | datetime  | null: false              |
| `updated_at`  | datetime  | null: false              |

* index on `adjective`
* `has_many beers`


## `beer_flavor_profiles`

|    Column Name    | Data Type |          Details         |
|:-----------------:|:---------:|:------------------------:|
| id                | integer   | null: false, primary key |
| beer_id           | integer   | foreign key              |
| flavor_profile_id | integer   | foreign key              |
| created_at        | datetime  | null: false              |
| updated_at        | datetime  | null: false              |


* `beer_id` references `beers`
* `flavor_profile_id` references `flavor_profiles`
* `has_many beers`
* `has_many flavor_profiles`
