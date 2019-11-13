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
        pending: [4, 10],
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
              commentIds: [2, 3]
      likeIds: [2]
    }
  }
  comments: {
    1: {
      id: 1,
        body: “When I eat, it is the food that is scared.”,
      authorId: 1,
        postId: 1,
          likeIds: []
    }
    2: {
      id: 2,
        body: “Fishing relaxes me.",
      authorId: 1,
        postId: 2,
          likeIds: [3]
    }
    3: {
      id: 3,
        body: " You're a beautiful, talented, brilliant, powerful musk ox.",
          authorId: 2,
            postId: 2,
              likeIds: []
    }
  }
  likes: {
    1: {
      id: 1,
        likableType: "Post",
          likableId: 1,
            userId: 1
    }
    2: {
      id: 2,
        likableType: "Post",
          likableId: 2,
            userId: 2
    }
    3: {
      id: 3,
        likableType: "Comment",
          likableId: 2,
            userId: 2
    }
  }

}
errors: {
  session: []
}
session: {
  id: 1
}
ui: {
  modal: null
}
  ```


     
        