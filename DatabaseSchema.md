# Database Schema
Here's an overview of the database schema for my Facebook clone project:
### User Table

| Column Name     | Data-Type | Details               |
|-----------------|-----------|-----------------------|
| User ID         | integer   | not null, primary key |
| Username        | string    | not null              |
| Email           | string    | not null              |
| Password_digest | string    | not null              |
| Session_token   | string    | not null              |
| Created_at      | datetime  | not null              |
| Updated_at      | datetime  | not null              |

+ `user_id` (Primary Key)
+ username
+ email
+ password_hash
+ session_token
+ profile_picture 


### Post Table
| Column Name | Data-Type | Details               |
|-------------|-----------|-----------------------|
| post_id     | integer   | not null, primary key |
| user_id     | integer   | not null, foreign key |
| content     | string    | not null              |
| Created_at  | datetime  | not null              |
| Updated_at  | datetime  | not null              |

+ `post_id` (Primary Key)
+ `user_id` (Foreign Key to User)
+ content
+ timestamp

### Comment Table

| Column Name | Data-Type | Details               |
|-------------|-----------|-----------------------|
| comment_id  | integer   | not null, primary key |
| user_id     | integer   | not null, foreign key |
| post_id     | integer   | not null, foreign key |
| content     | string    | not null              |
| Created_at  | datetime  | not null              |
| Updated_at  | datetime  | not null              |

+ `comment_id` (Primary Key)
+ `user_id` (Foreign Key to User)
+ `post_id` (Foreign Key to Post)
+ content
+ timestamp

### Like Table

| Column Name | Data-Type | Details               |
|-------------|-----------|-----------------------|
| like_id     | integer   | not null, primary key |
| user_id     | integer   | not null, foreign key |
| post_id     | integer   | not null, foreign key |
| Created_at  | datetime  | not null              |
| Updated_at  | datetime  | not null              |

+ `like_id` (Primary Key)
+ `user_id` (Foreign Key to User)
+ `post_id` (Foreign Key to Post)
+ `comment_id` (Foreign Key to Comment, Nullable)

### Friend Table

| Column Name    | Data-Type | Details               |
|----------------|-----------|-----------------------|
| friendship_id  | integer   | not null, primary key |
| user_id        | integer   | not null, foreign key |
| friend_user_id | integer   | not null, foreign key |
| Status         | string    | not null              |
| Created_at     | datetime  | not null              |
| Updated_at     | datetime  | not null              |

+ `friendship_id` (Primary Key)
+ `user_id` (Foreign Key to User)
+ `friend_user_id` (Foreign Key to User)
+ `status` (e.g., Pending, Accepted)
