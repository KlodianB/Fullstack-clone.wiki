# Database Schema

## `users`

| Column Name      | Data-Type | Details                  |
|------------------|-----------|--------------------------|
| `id`             | integer   | not null, primary key    |
| `email`          | string    | not null, indexed, unique|
| `first_name`     | string    | not null                 |
| `last_name`      | string    | not null                 |
| `gender`         | string    | not null                 |
| `birthday`       | date      | not null
| `password_digest`| string    | not null                 |
| `session_token`  | string    | not null, unique         |
| `created_at`     | datetime  | not null                 |
| `updated_at`     | datetime  | not null                 |

+ index on: `email, unique: true`
+ unique `session_token`
+ `has_many :posts`
+ `has_many :likes`
+ `has_many :comments`
+ `has_many :friends`

## `posts`
| Column Name | Data-Type | Details                        |
|-------------|-----------|--------------------------------|
| `id`        | integer   | not null, primary key          |
| `author_id` | integer   | not null, indexed, foreign key |
| `content`   | string    | not null                       |
| `created_at`| datetime  | not null                       |
| `updated_at`| datetime  | not null                       |

+ index on `user_id`
+ `author_id` references `users`
+ `belongs_to :user`
+ `has_many :likes`
+ `has_many :comments`


## `comments`

| Column Name | Data-Type | Details               |
|-------------|-----------|-----------------------|
| `id`        | integer   | not null, primary key |
| `author_id` | integer   | not null, foreign key |
| `post_id`   | integer   | not null, foreign key |
| `content`   | string    | not null              |
| `created_at`| datetime  | not null              |
| `updated_at`| datetime  | not null              |

+ index on `author_id`
+ index on `post_id`
+ `user_id` references `users`
+ `post_id` references `posts`
+ `belongs_to :author`
+ `belongs_to :post`
+ `has_many :likes` 


## `likes`

| Column Name  | Data-Type | Details                        |
|--------------|-----------|--------------------------------|
| `id`         | integer   | not null, primary key          |
| `user_id`    | integer   | not null, indexed, foreign key |
| `post_id`    | integer   | not null, indexed, foreign key |
| `comment_id` | integer   | not null, indexed, foreign key |
| `created_at` | datetime  | not null                       |
| `updated_at` | datetime  | not null                       |

+ indexed on `[:user_id, :post_id, :comment_id]`
+ `user_id` references `users`
+ `post_id` references `posts`
+ `comment_id` references `comments`
+ `belongs_to :liker`
+ `belongs_to :comment`
+ `belongs_to :post`


## `friends`

| Column Name     | Data-Type | Details                        |
|-----------------|-----------|--------------------------------|
| `id`            | integer   | not null, primary key          |
| `user_id`       | integer   | not null, indexed, foreign key |
| `friend_user_id`| integer   | not null, indexed, foreign key |
| `status`        | string    | not null                       |
| `created_at`    | datetime  | not null                       |
| `updated_at`    | datetime  | not null                       |

+ `user_id` references `users` 
+ `friend_user_id` references `users`
+ `belongs_to :user`
+ `belongs_to :friend_user`