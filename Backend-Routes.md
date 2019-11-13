### HTML
***
* ` GET /` `StaticPagesController#root`

### API Endpoints
***
#### `users`
* `GET /api/users/:user_id` - Returns user info 
* `GET /api/users` - Returns all user info
* `POST /api/users/` - Sign up
* `PATCH /api/users/:user_id` - Edit user info
#### `session`
* `POST /api/session` - Log in
* `DELETE /api/session` - Log out
#### `posts`
* `GET /api/feeds/:user_id` - Returns posts made by/posted onto a single user
* `GET /api/walls/:user_id` - Returns posts posted onto a single user's page
* `POST /api/walls` - Create post
* `PATCH /api/posts/:id` - Edit post
* `DELETE /api/posts/:id` - Remove post
#### `comments`
* `GET /api/comments` - Returns all comments associated with a `:post_id`
* `GET /api/comments/:id` - Returns single comment
* `POST /api/comments` - Create comment
* `PATCH /api/comments/:id` - Edit comment
* `DELETE /api/comments/:id` - Remove comment
#### `likes`
* `POST /api/likes` - Add like
* `PATCH /api/likes/:id` - Edit like
* `DELETE /api/likes/:id` - Remove like
#### `friends`
* `GET /api/friends/find` - Finds id of a friend row with a given `:request_id` and `:receive_id`
* `POST /api/friends` - Add friend
* `PATCH /api/friends/:id` - Accept/reject friend request
* `DELETE /api/friends/:id` - Remove friend

