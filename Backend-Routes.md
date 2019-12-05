## HTML
* `GET/` `StaticPagesController#root`

## API Endpoints 
#### `users`
* `GET /api/users` 
* `POST /api/users` 
#### `session`
* `POST /api/session`
* `DELETE /api/session` 
#### `posts`
* `GET /api/posts`
* `GET /api/posts/:id`
* `POST /api/posts`
* `PATCH /api/posts/:id`
* `DELETE /api/posts/:id`
#### `likes`
* `POST /api/posts/:user_id/likes` 
* `DELETE /api/posts/:user_id/likes` 
#### `comments`
* `GET /api/comments`
* `GET /api/comments/:id`
* `POST /api/comments`
* `PATCH /api/comments/:id`
* `DELETE /api/comments/:id`
#### `followings`
* `POST /api/posts/:user_id/followings`
* `DELETE /api/posts/:user_id/followings` 