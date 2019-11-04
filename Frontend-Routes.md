Our components are organized as follows:

* `Root`
  * `App`
    * `NavBar`
    * (main component goes here)
    * `Footer`

The following routes, defined in `App`, will render components between `NavBar` and `Footer`.

* `/`
  * `Splash`

* `/login`
  * `SessionForm`

* `/signup`
  * `SessionForm`

* `/artists`
  * `ArtistsIndex`
    * `ArtistsIndexItem`

* `/artists/:artistId`
  * `ArtistShow`
    * `ArtistForm`
    * `TracksIndex`
      * `TrackIndexItem`

* `artists/new`
  * `ArtistForm

* `/tracks`
  * `TracksIndex`
    * `TrackIndexItem`

* `/tracks/new`
  * `TrackForm`

* `/tracks/:trackId`
  * `TrackShow`
    * `CommentIndex`
      * `CommentIndexItem`
    * `CommentForm`
  * `AnnotationForm`
  * `AnnotationShow`
    * `CommentIndex`
      * `CommentIndexItem`
    * `CommentForm`

* `/tracks/:trackId/edit`
  * `TrackForm`