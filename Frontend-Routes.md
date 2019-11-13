Component Organization:

* `Root`
  * `App`
    * `NavBar`
    * `Main Components`

Main Component Route Organization:

* `/`
  * `Splash`
* `/feed`
  *  `ProfileComponent`
  *  `FeedIndex`
    * `FeedIndexItem`(PostComponent)
      * `Likes`
      * `CommentComponent
        * `Likes`
* `/profile/:userId`
  *  `ProfileComponent`
  *  `WallIndex`
    * `WallIndexItem` (PostComponent)
      * `Likes`
      * `CommentComponent
        * `Likes`