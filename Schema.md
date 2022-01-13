# Database Schema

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


