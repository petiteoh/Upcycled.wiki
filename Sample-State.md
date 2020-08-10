<pre><code>{
  entities: {
    users: {
      1: {
        id: 1,
        email: "chocolate@croissant.com",
        handle: "chocolatecroissant",
        totalHeroPoints: 178,
        postIds: [1, 2, 3],
        badgeId: [1, 5]
      },
      2: {
        id: 2,
        email: "watermelon@juice.com",
        handle: "watermelonjuice",
        totalHeroPoints: 348,
        postIds: [3, 5, 6],
        badgeId: [1, 5]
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
    login: ["Incorrect username or password."],
    reviewForm: ["Your review is too short and leaves us hungry for more. We require at least 20 characters."]
  },
  session: { currentUserId: 2 }
}</code></pre>