```js{
  entities: {
    boards: {
      1: {
        id: 1,
        title: "Christmas Crafts",
        description: "To do with kids"
        creator: 17
      },
      2: {
        id: 2,
        title: "Embroidery",
        description:,
        creator: 17
      },
    },
    users: {
      17: {
        id: 17,
        username: "Erica",
        imgUrl: "https://sitewithprofilepic.jpg"
      },
      25: {
        id: 25,
        username: "Blake",
        imgUrl: "https://someotherpic.jpg"
      }
    }
    pins: {
      56: {
        id: 56,
        title: "Fairy Light Twine Balls",
        body: "lorem ipsum and such",
        link: ,
        imgUrl: "https://sitewithpinpic.jpg"
      },
      35: {
        id: 35,
        title: "Hot Chocolate Recipe",
        body: "lorem ipsum and such",
        link: "www.putalinkhere.com",
        imgUrl: "https://someotherpic.jpg"
      }
    }
    boardFollows: {
      22: {
        id: 22,
        boardId: 12,
        user_id: 1
      },
      23: {
        id: 23,
        boardId: 12,
        userId: 2
      }
    }
    userFollows: {
      22: {
        id: 22,
        followerId: 1,
        userId: 2
      },
      23: {
        id: 23,
        followerId: 2,
        userId: 1
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    pinForm: ["Pin must have image and title"],
    boardForm: ["Board must have title"]

  },
  session: { currentUserId: 25 }
}