*** conver to camelCase, change to better reflect App state
```javascript
entities: {
  users: {
    1: {
        id: 1,
        firstName: "Ron",
        lastName: "Swanson",
        email: "rswanson@pawnee.gov",
        birthday: "4/21/1962",
        gender: "Male",
        friendslists: [2, 3, 5, 7],
        pending: [4, 6],
    }
    2: {
        id: 2,
        firstName: "Leslie",
        lastName: "Knope",
        email: "lknope@pawnee.gov",
        birthday: "1/18/1975",
        gender: "Female"
        friendslists: [1, 3, 5, 9],
        pending: [4,10],
    }
  }
  posts: {
    1: {
        id: 1,
        body: "That's all it should take to open a business in this country.",
        authorId: 1,
        hostId: 1,
        commentIds: [1]
        likeIds: [1]
    }
    2: {
        id: 2,
        body: "What I hear when I'm being yelled at is people caring really loudly at me",
        authorId: 2,
        hostId: 2,
    }
  }
  comments: {
    1: {
        id: 1,
        body: “When I eat, it is the food that is scared.”,
        author_id: 1,
        post_id: 1,
    }
    2: {
        id: 2,
        body: “Fishing relaxes me.",
        author_id: 1,
        post_id: 2
    }
    3: {
        id: 3,
        body: " You're a beautiful, talented, brilliant, powerful musk ox.",
        author_id: 2,
        post_id: 2,
        parent_comment_id: 2
    }
  }
  likes: {
   1: {
        id: 1,
        likable_type: "comment",
        likable_id: 1,
        user_id: 1
    }
   2: {
       id: 2,
       likable_type: "post",
       likable_id: 1,
       user_id: 2,
   }
  }
  friends: {
   1: {
        id: 1,
        request_id: 1,
        received_id: 2,
        pending: false,
        updated_at: <Date>
      }
   2: {
        id: 2,
        request_id: 3,
        received_id: 1,
        pending: true,
        updated_at: <Date>
      }
    }
  ```


     
        