*** conver to camelCase, change to better reflect App state
```javascript
entities: {
  users: {
    1: {
        id: 1,
        first_name: "Theodore",
        last_name: "Roosevelt",
        email: "ruffrider@usa.gov",
        birthday: "10/27/1858",
        gender: "M"
    }
    2: {
        id: 2,
        first_name: "Dwight",
        last_name: "Eisenhower",
        email: "ilikeike@usa.gov",
        birthday: "10/14/1890",
        gender: "M"
    }
  }
  posts: {
    1: {
        id: 1,
        body: "I heard Cuba is beautiful this time of year!",
        author_id: 1,
        host_id: 1
    }
    2: {
        id: 2,
        body: "Do you remember that guy Franky?",
        author_id: 2,
        host_id: 2
    }
  }
  comments: {
    1: {
        id: 1,
        body: "I'll always remember San Juan!",
        author_id: 1,
        post_id: 1,
    }
    2: {
        id: 2,
        body: "I don't remember him",
        author_id: 1,
        post_id: 2
    }
    3: {
        id: 3,
        body: "Aren't you two related?",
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


     
        