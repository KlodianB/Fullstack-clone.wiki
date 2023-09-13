# Database Schema
Here's an overview of the database schema for my Facebook clone project:
### Users Table

| Column Name     | Data-Type | Details                  |
|-----------------|-----------|--------------------------|
| ID              | integer   | not null, primary key    |
| Email           | string    | not null, indexed, unique|
| First Name      | string    | not null                 |
| Last Name       | string    | not null                 |
| Gender          | string    | not null                 |
| Birthday        | date      | not null
| Password_digest | string    | not null                 |
| Session_token   | string    | not null, unique         |
| Created_at      | datetime  | not null                 |
| Updated_at      | datetime  | not null                 |

+ index on: `email, unique: true`
+ unique `session_token`
+ `has_many :posts`
+ `has_many :likes`
+ `has_many :comments`
+ `has_many :friends`

### Posts Table
| Column Name | Data-Type | Details                        |
|-------------|-----------|--------------------------------|
| post_id     | integer   | not null, primary key          |
| author_id   | integer   | not null, indexed, foreign key |
| content     | string    | not null                       |
| Created_at  | datetime  | not null                       |
| Updated_at  | datetime  | not null                       |

+ index on `user_id`
+ `author_id` references `users`
+ `belongs_to :user`
+ `has_many :likes`
+ `has_many :comments`


### Comments Table

| Column Name | Data-Type | Details               |
|-------------|-----------|-----------------------|
| comment_id  | integer   | not null, primary key |
| author_id   | integer   | not null, foreign key |
| post_id     | integer   | not null, foreign key |
| content     | string    | not null              |
| Created_at  | datetime  | not null              |
| Updated_at  | datetime  | not null              |

+ index on `author_id`
+ index on `post_id`
+ `user_id` references `users`
+ `post_id` references `posts`
+ `belongs_to :author`
+ `belongs_to :post`
+ `has_many :likes` 


### Like Table

| Column Name | Data-Type | Details                        |
|-------------|-----------|--------------------------------|
| like_id     | integer   | not null, primary key          |
| user_id     | integer   | not null, indexed, foreign key |
| post_id     | integer   | not null, indexed, foreign key |
| comment_id  | integer   | not null, indexed, foreign key |
| Created_at  | datetime  | not null                       |
| Updated_at  | datetime  | not null                       |

+ indexed on `[:user_id`, :post_id, :comment_id]`
+ `user_id` references `users`
+ `post_id` references `posts`
+ `comment_id` references `comments`
+ `belongs_to :liker`
+ `belongs_to :comment`
+ `belongs_to :post`


### Friends Table

| Column Name    | Data-Type | Details                        |
|----------------|-----------|--------------------------------|
| friendship_id  | integer   | not null, primary key          |
| user_id        | integer   | not null, indexed, foreign key |
| friend_user_id | integer   | not null, indexed, foreign key |
| Status         | string    | not null                       |
| Created_at     | datetime  | not null                       |
| Updated_at     | datetime  | not null                       |

+ `user_id` references `users` 
+ `friend_user_id` references `users`
+ `belongs_to :user`
+ `belongs_to :friend_user`