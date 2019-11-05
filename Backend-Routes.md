### HTML
***
* ` GET /` `StaticPagesController#root`

### API Endpoints
***
#### `users`
* `GET /api/users` - returns user info 
* `POST /api/users/` - Sign up
#### `session`
* `POST /api/session` - Log in
* `DELETE /api/session` - Log out
#### `posts`
* `GET /api/feeds/:userId` - Returns posts made by/posted onto a single user
* `GET /api/walls/:userId` - Returns posts posted onto a single user's page
* `CREATE /api/walls` - Create post
* `PATCH /api/posts/:id` - Edit post
* `DELETE /api/posts/:id` - Remove post
#### `comments`
* `CREATE /api/comments` - Create comment
* `PATCH /api/comments/:id` - Edit comment
* `DELETE /api/comments/:id` - Remove comment
#### `likes`
* `CREATE /api/likes` - Add like
* `PATCH /api/likes/:id` - Edit like
* `DELETE /api/likes/:id` - Remove like
#### `friends`
* `CREATE /api/friends` - Add friend
* `PATCH /api/friends/:id` - Accept/reject friend request
* `DELETE /api/friends/:id` - Remove friend
#### `albums`
* `GET /api/users/:userId/albums` - Return all albums created by user
* `GET /api/albums/:id` - Return album
* `CREATE /api/albums/:id` - Add album
* `PATCH /api/albums/:id` - Edit album
* `Delete /api/albums/:id` - Remove album
