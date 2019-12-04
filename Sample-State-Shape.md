```javascript
{
  entities: {
    users: {
      1: {
        id: 1,
        username: "jeanyang0519",
        name: "Jean",
      },
      2: {
        id: 2,
        username: "_patt_",
        name: "Patrick",
      },
      3: {
        id: 3,
        username: "timyyyy",
        name: "Timmy",
      }
    },
    posts: {
      1: {
        id: 1,
        authorId: "1"
        location: "New York",
        body: "Chilling in the sunshine"       
      },
      2: {
        id: 2,
        authorId: "2"
        location: "Canada",
        body: "beer pong!!!"
      },
      3: {
        id: 3,
        authorId: "3"
        location: "Chicago",
        body: "Can we go back inside?"
      }
    },
    likes: {
      1: {
        userId: 1,
        postId: 1,
      },
      2: {
        userId: 2,
        postId: 1,
      },
      3: {
        userId: 2,
        postId: 3,
      },
    },
    comments: {
      1: {
        commentBody: "Lol Happy for you:)"
        userId: 1,
        postId: 2,
      },
      2: {
        commentBody: "classic Timmy"
        userId: 2,
        postId: 3,
      },
      3: {
        commentBody: "That's so Jean"
        userId: 3,
        postId: 1,
      },
    },
    followings: {
      1: {
        userId: 1,
        followingId: 1,
      },
      2: {
        userId: 2,
        followingId: 1,
      },
      3: {
        userId: 2,
        followingId: 3,
      },
    },

  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    post: ["Post cannot be blank"],
    comment: ["Comment cannot be blank"],
  },
  session: { currentUserId: 1 }
}
