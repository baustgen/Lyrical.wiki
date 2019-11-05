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
  * `SessionFromContainer`
    * `SessionForm`

* `/signup`
  * `SessionFromContainer`
    * `SessionForm`

* `/artists`
  * `ArtistsIndex`
    * `ArtistsIndexItem`

* `/artists/:artistId`
  * `ArtistShow`
    * `ArtistForm`
    * `TracksIndex`
      * `TrackIndexItem`

* `/tracks`
  * `TracksIndex`
    * `TrackIndexItem`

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