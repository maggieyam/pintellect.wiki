```{
 entities: {
    pin: {
      1: {
        id: 1,
        link: "www.spaceX.com",
        authorId: 11,
        boardId:5
      },
      2: {
        id: 2,
        link: "www.moma.com",
        authorId: 25,
        boardId:15
      },
      3: {
        id: 3,
        link: "www.archute.com",
        authorId: 11,
        boardId:5
      }
    },
    followers: {
      1: {
        id: 1,
        authorId: 23,
      },
      2: {
        id: 2,
        authorId: 12,
      },

    users: {
      11: {
        id: 11,
        email: "einstein@spaceX.com",      
      },
      25: {
        id: 25,
        email: "picasso@moma.com",
      }
    },
  },
  ui: {
    loading: true/false,
    modal: true/false
  },
  errors: {
    login: ["Incorrect email/password combination"],
    chirpForm: ["original link cannot be blank"],
  },
  session: { currentUserId: 25 }
}
