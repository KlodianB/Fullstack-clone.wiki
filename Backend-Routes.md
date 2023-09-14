# Backend Routes

## HTML
 + `GET /` - `StaticPagesController#FrontendIndex`

## API Endpoints
### `users`
   + `GET /api/users` return all users
   + `GET /api/users/:id` return a single user
   + `POST /api/users` create a user
   + `PATCH /api/users/:id` update a user
   + `DELETE /api/users/:id` delete a user

### `session`
   + `POST /api/session` log-in
   + `DELETE /api/session` log-out

### `posts`
   + `GET /api/posts` return all posts
   + `GET /api/posts/:id` return a single post
   + `POST /api/posts` create a post
   + `PATCH /api/posts/:id` update a post
   + `DELETE /api/posts/:id` delete a post

### `comments`
   + `POST /api/comments` create a comment
   + `PATCH /api/comments/:id` update a comment
   + `DELETE /api/comments/:id` delete a comment

### `likes`
   + `POST /api/likes/new` create a like
   + `DELETE /api/likes/:id` remove a like

### `friends`
   + `POST /api/friendships/new` create a pair of friends
   + `DELETE /api/friendship/:id` delete a pair of friends