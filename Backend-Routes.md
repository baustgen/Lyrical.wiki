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
* `GET /api/tracks/:id` - returns track, an array of annotation ids, and an array of comment ids
* `POST /api/tracks` - creates a track
* `PATCH /api/tracks/:id` - edit a track
* `DELETE /api/tracks/:id` - remove a track

### `artists`
* `GET /api/artists` - returns relevant artists (filtered by data/params)
* `GET /api/artists/:id` - returns artist and an array of track ids
* `POST /api/tracks` - creates an artist
* `PATCH /api/tracks/:id` - edit an artist

### `annotations`
* `GET /api/annotations/:id` - returns annotation and a count of upvotes on that annotation
* `POST /api/annotations` - creates an annotation
* `DELETE /api/annotations/:id` - remove an annotation

### `comments`
* `GET /api/comments/:id` - returns comment
* `POST /api/comments` - creates a comment
* `DELETE /api/comments/:id` - remove a comment

### `upvotes`
* `POST /api/annotations/:annotation_id/upvotes` - upvote an annotation
* `DELETE /api/annotations/:annotation_id/upvotes` - remove upvote from an annotation