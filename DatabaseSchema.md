# Database Schema
Here's an overview of the database schema for our Facebook clone project:
### User Table
+ `user_id` (Primary Key)
+ username
+ email
+ password_hash
+ session_token
+ profile_picture 

| Column Name     | Data-Type | Details               |
|-----------------|-----------|-----------------------|
| User ID         | string    | not null, primary key |
| Username        | string    | not null              |
| Email           | string    | not null              |
| Password_digest | string    | not null              |
| Session_token   | string    | not null              |
| Created_at      | datetime  | not null              |
| Updated_at      | datetime  | not null              |

### Post Table
+ `post_id` (Primary Key)
+ `user_id` (Foreign Key to User)
+ content
+ timestamp

### Comment Table
+ `comment_id` (Primary Key)
+ `user_id` (Foreign Key to User)
+ `post_id` (Foreign Key to Post)
+ content
+ timestamp

### Like Table
+ `like_id` (Primary Key)
+ `user_id` (Foreign Key to User)
+ `post_id` (Foreign Key to Post)
+ `comment_id` (Foreign Key to Comment, Nullable)

### Friend Table
+ `friendship_id` (Primary Key)
+ `user_id` (Foreign Key to User)
+ `friend_user_id` (Foreign Key to User)
+ `status` (e.g., Pending, Accepted)
