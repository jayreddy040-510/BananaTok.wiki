## HTML

* `GET /` - `StaticPagesController#root`

## API Endpoints

### `users`

* `GET /api/users/:id` - User Show Page
* `POST /api/users` - User Sign Up

### `session`

* `POST /api/session` - Log In
* `DELETE /api/session` - Log Out

### `videos`

* `GET /api/videos` - Gets Videos for Feed
* `GET /api/:user_id/videos` - Gets Videos for User Show Page

### `comments`

* `POST /api/:video_id/comments` - Post Comment on Video
* `DELETE /api/comments/:id` - Delete Comment

### `bananas`

* `POST /api/:banana_type/:id` - 'Banana' a Comment or Video
* `DELETE /api/bananas/:id` - 'Un-banana' a 'Banana-ed' Comment or Video
