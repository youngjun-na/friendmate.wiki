Component Organization:

* `Root`
  * `App`
    * `NavBar`
    * `Main Components`
    * `Footer`

Main Component Route Organization:

* `/`
  * `Splash`
* `/feed`
  *  `ProfilComponent`
  *  `FeedIndex`
    * `FeedIndexItem`(PostComponent)
      * `CommentComponent
        * `Likes`
* `/profile/:userId`
  *  `ProfileComponent`
  * `/albums` 
  *  `WallIndex`
    * `WallIndexItem` (PostComponent)
      * `CommentComponent
        * `Likes`
* `/albums/:albumId`