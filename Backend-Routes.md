## HTML
* `GET /` `StaticPagesController#root`

## API Endpoints

### `users`
* `POST /api/users` - sign up

### `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out

### `tracks`
* `GET /api/tracks` - returns relevant tracks (filtered by data/params)
* `GET /api/tracks/:id` - returns track

### `artists`
* `GET /api/artists` - returns relevant artists (filtered by data/params)
* `GET /api/artists/:id` - returns artist

### `annotations`
* `POST /api/annotations` - creates an annotation
* `PATCH /api/annotations/:id` - updates an annotation
* `DELETE /api/annotations/:id` - remove an annotation

### `comments`
* `POST /api/comments` - creates a comment
* `PATCH /api/comments` - updates a comment
* `DELETE /api/comments/:id` - remove a comment

### `upvotes`
* `POST /api/annotations/:annotation_id/upvotes` - upvote an annotation
* `DELETE /api/annotations/:annotation_id/upvotes` - remove upvote from an annotation