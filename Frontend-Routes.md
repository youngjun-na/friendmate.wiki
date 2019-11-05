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
  *  `ProfilComponent`
  *  `WallIndex`
    * `WallIndexItem` (PostComponent)
      * `CommentComponent
        * `Likes`
* `/groups/:groupId`
* `/events/:groupId`