```{
 entities: {
    pins: {
      1: {
        id: 1,
        link: "www.spaceX.com",
        image: "http://sialeic.com",
        authorId: 11,
        boardId:5,
        saved: false,
        
      },
      2: {
        id: 2,
        link: "www.moma.com",
        image: "http://sia1y2ic.com",
        authorId: 25,
        boardId:15,
        saved: false,


      },
      3: {
        id: 3,
        link: "www.archute.com",
        image: "http://12ywaleic.com",
        authorId: 11,
        boardId:5,
        saved: true,
      }
    },

    boards: {
      1: {
         id: 1
         authorIds: [2, 3, 4]
         title: "Space"
         description: "The is a board for black hole ideas"
         private: false
         startDate: null
         endDate: null
      }
    }

    users: {
      11: {
        id: 11,
        createdBoardIds: [1,23,14],
        createdPinIds: [2, 3, 4],
        followerIds: [22, 33, 44],
        followedUserIds: [22,34,12]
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
    processForm: ["original link cannot be blank"],
  },
  session: { currentUserId: 25 }
}
