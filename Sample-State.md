{
  entities: {
    posts: {
      1:{
        id: 1,
        body: "blue rabbit is cool",
        authorId: 2,
        comment_ids: [1,2]
      },
      2: {
        id: 2,
        body: "pink id fun",
        authorId: 1
      },
      3: {
        id: 3,
        body: "yellow is my fav color",
        authorId: 4
      },
    },
    comments: {
    1: {
      id: 1 ,
      author_id: 2 ,
      body: "yesss!!"
     },
    2: {
      id: 2 ,
      author_id: 3 ,
      body: "I love pink !!"
     },
    },
    friends: {
     2: {
        id: 2,
        fname: "blue",
        lname: "rabbit",
        email: "blue_rabbit@123.com"
        profileImgUrl: "some_url"
      }
      3: {
        id: 3,
        fname: "yellow",
        lname: "duck",
        email: "yellow_duck@123.com"
        profileImgUrl: "some_url"
      },
      4: {
        id: 4,
        fname: "green",
        lname: "frog",
        email: "green_frog@123.com"
        profileImgUrl: "some_url"
      },
    }
  },
  ui: {
    loading: {},
  },
  errors: {
    login: ["Invalid credentials"]
  },
  session: {
    currentUser: {
      id: 1,
      fname: "pink",
      lname: "flamingo",
      email: "pink_flamingo@123.com"
      bio: "FLAMINGO",
      profileImgUrl: "some_url",
      coverImgUrl: "some_url",
      friend_ids: [2, 3, 4]
    }
  }
}