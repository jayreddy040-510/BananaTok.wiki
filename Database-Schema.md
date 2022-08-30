# PSQL-based DB Schema - work in progress


### 1) `users`
| column name     | data type | details                                |
|-----------------|:---------:|----------------------------------------|
| `id`              |   bigint  | null: false, primary key               |
| `username`        |   string  | null: false, unique: true, index: true |
| `email`           |   string  | null: false, unique: true, index: true |
| `password_digest` |   string  | null: false                            |
| `session_token`   |   string  | null: false, unique: true, index: true |
| `created_at`      |  datetime | null: false                            |
| `updated_at`      |  datetime | null: false                            |
* `has_many videos`
* `has_many likes`
* `has_many follows`




### 2) `videos`
| column name | data type | details                               |
|-------------|:---------:|---------------------------------------|
| `id`          |   bigint  | null: false, primary key              |
| `caption`     |   string  | null: false                           |
| `likes_count` |   bigint  | null: false, default: 0               |
| `author_id`   |   bigint  | null: false, index: true, foreign key |
| `created_at`  |  datetime | null: false                           |
| `updated_at`  | datetime  | null: false                           |
* `has_many comments`
* `has_many likes`

### 3) `follows`


