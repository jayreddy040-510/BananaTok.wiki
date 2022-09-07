# PSQL-based DB Schema - work in progress


### 1) `users`
| column name     | data type | details                                |
|-----------------|:---------:|----------------------------------------|
| `id`              |   bigint  | null: false, primary key                           |
| `username`        |   string  | null: false, unique: true, index: true             |
| `about_me`        |   string  | null: false, default: 'About me!'                  |
| `email`           |   string  | null: false, unique: true, index: true             |
| `bananas_count`   |   bigint  | null: false, default: 0 |
| `follows_count`   |   bigint  | null: false, default: 0 |
| `password_digest` |   string  | null: false                                        |
| `session_token`   |   string  | null: false, unique: true, index: true             |
| `created_at`      |  datetime | null: false                                        |
| `updated_at`      |  datetime | null: false                                        |
* `has_many` `posts`
* `has_many` `bananas`
* `has_many` `follows`




### 2) `posts`
| column name | data type | details                               |
|-------------|:---------:|---------------------------------------|
| `id`          |   bigint  | null: false, primary key              |
| `caption`     |   string  | null: false                           |
| `author_id`   |   bigint  | null: false, index: true, foreign key |
| `created_at`  |  datetime | null: false                           |
| `updated_at`  | datetime  | null: false                           |
* `has_many` `comments`
* `has_many` `bananas`
* `author_id` references `users`

### 3) `follows`
| column name | data type | details                  |
|-------------|:---------:|--------------------------|
| `id`          |   bigint  | null: false, primary key |
| `follower_id` |   bigint  | null: false, foreign key |
| `followee_id` |   bigint  | null: false, foreign key |
| created_at         |  datetime | null: false         |
| updated_at         |  datetime | null: false         |
* `belongs_to` `User`
* `follower_id` references `users`
* `followee_id` references `users`

### 4) `bananas`
| column_name        | data_type | details                                           |
|--------------------|-----------|---------------------------------------------------|
| id                 |   bigint  | null: false, primary key                          |
| banana_type        |   string  | null: false, inclusion: {in: ["post", "comment"] |
| banana_giver_id    |   bigint  | null: false, index: true, foreign key             |
| banana_receiver_id |   bigint  | null: false, index: true, foreign key             |
| created_at         |  datetime | null: false                                       |
| updated_at         |  datetime | null: false                                       |
* `banana_giver_id` references `users`
* `banana_receiver_id` references `users`
* `belongs_to` `Post`
* `belongs_to` `Comment`
* `belongs_to` `bananable`, polymorphic: true

### 5) `comments`
| column_name        | data_type | details                                           |
|--------------------|-----------|---------------------------------------------------|
| id                 |   bigint  | null: false, primary key                          |
| body               |   string  | null: false, inclusion: {in: ["video", "comment"] |
| commenter_id       |   bigint  | null: false, index: true, foreign key             |
| post_id           |   bigint  | null: false, index: true, foreign key             |
| created_at         |  datetime | null: false                                       |
| updated_at         |  datetime | null: false                                       |
* `commenter_id` references `users`
* `post_id` references `posts`
* `has_many` `bananas`


