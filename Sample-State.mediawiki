# Work in progress!

{
  entities: {
    videos: {
      1: {
        id: 1,
        caption: "10 tips and tricks to tip and trick while while getting tips, tastefully!",
        authorId: 1337,
      },
      2: {
        id: 2,
        body: "there are no ethical bananas",
        authorId: 13,
      },
      3: {
        id: 3,
        body: "bluebirds are more like fruit",
        authorId: 11,
      }
    },
    users: {
      13: {
        id: 13,
        username: "curious_george",
        follower_count: 1234
      },
      1337: {
        id: 1337,
        username: "grind_leetcode_pls",
        follower_count: 0
      }
    },
    likes: {
        1: {
           id: 3, 
           userId: 4,
           videoId: 5
        }
    }
  },
  ui: {
    loading: true/false,
    modal: true/false
  },
  errors: {
    login: {
      ["That's not your password!"],
      ["Sorry! This username doesn't seem to exist - would you like to create an account?"]
  },
    submitVideoForm: ["Caption cannot be blank!"], ["Please add at least 3 tags to let us know what your video is about!"],
    submitCommentForm: ["Comment cannot be blank!"]
  },
  session: { currentUserId: 13 }
}