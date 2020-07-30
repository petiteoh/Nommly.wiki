<pre><code>{
  entities: {
    users: {
      1: {
        id: 1,
        email: "chocolate@croissant.com",
        iconUrl: "https://www.thecookierookie.com/wp-content/uploads/2017/05/sheet-pan-chocolate-croissants-3-of-10-1.jpg",
        recipesIds: [1]
      },
      2: {
        id: 2,
        email: "watermelon@juice.com",
        iconUrl: "https://www.thedeliciouscrescent.com/wp-content/uploads/2019/05/Watermelon-Juice-Square.jpg",
        recipesIds: [1]
      },
      3: {
        id: 3,
        email: "french@fries.com",
        iconUrl: "https://www.seriouseats.com/2018/04/20180309-french-fries-vicky-wasik-15-1500x1125.jpg",
        recipesIds: [1]
      }
    },
    recipes: {
      1: {
        id: 1,
        creator: "NUMMLY",
        title: "Pretzels",
        description: "30 minute soft pretzels",
        calories: 400,
        total_time: "00:30:00"
        directions: "https://sallysbakingaddiction.com/30-minute-whole-wheat-pretzels/",
        ingredientIds: [1,4,5,6,1],
        tags: [fruit, summer, juice, watermelon, drink],
        rating: 4.7,
        yumms: 512,
        reviewsId: [2,3],
        bloggerId: 1
      }
    }
    reviews: {
      1: {
        id: 1,
        rating: 5,
        review: "So refreshing!",
        recipeId: 1
      },
      2: {
        id: 2,
        rating: 4,
        review: "A little sweet",
        recipeId: 1
      },
      3: {
        id: 3,
        rating: 5,
        review: "Loved it!",
        recipeId: 1
      }
    },
  },
  errors: {
    login: ["Incorrect username or password."],
    reviewForm: ["Your review is too short and leaves us hungry for more. We require at least 20 characters."],
  },
  session: { currentUserId: 2 }
}</code></pre>