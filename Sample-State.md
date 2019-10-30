`{
  entities: {
    posts: {
      1: {
        id: 1,
        title: "the trick to the best chicken parm sandwich, starts with great chicken parm!",
        authorId: 11,
      },
      2: {
        id: 2,
        title: "Let's take a modern look at these classic Thanksgiving dishes",
        authorId: 25,
      },
      3: {
        id: 3,
        title: "anchovies, the secret umami flavor that, will add that extra kick to all your dishes",
        authorId: 11,
      }
    },
    users: {
      11: {
        id: 11,
        name: "J Kenji Lopez Alt",
        authoredPosts: [1, 3],
        authoredComments: [1, 3, 6]
      
      },
      25: {
        id: 25,
        name: "Jeremy Rosenberg",
        authoredComments: [2],
      }
    },
    : 
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    chirpForm: ["Chirp body cannot be blank"],
  },
  session: { currentUserId: 25 }
}`