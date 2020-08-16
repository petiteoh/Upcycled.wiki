<pre><code>{
  entities: {
    users: {
      1: {
        id: 1,
        email: "chocolate@croissant.com",
        handle: "chocolatecroissant",
        totalHeroPoints: 178,
        postIds: [1, 2, 3],
        badgeIds: [1, 5], 
        commentIds: [5, 8],
        upcycledPost: [1, 3, 5, 7]
      },
      2: {
        id: 2,
        email: "watermelon@juice.com",
        handle: "watermelonjuice",
        totalHeroPoints: 348,
        postIds: [3, 5, 6],
        badgeIds: [1, 5],
        commentIds: [5, 8],
        upcycledPost: [1, 3, 5, 7]
      },
    },
    posts: {
      1: {
        id: 1,
        zeroHeroId: 1,
        title: "Hanger art",
        description: "placeholder",
        heroPoints: 32,
        categoryId: 3,
        materialIds: [2, 6],
        locationId: 1
      }
    }
  },
  errors: {
    login: ["Incorrect username or password."]
  },
  session: { currentUserId: 2 }
}</code></pre>


next state 