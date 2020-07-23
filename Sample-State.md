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
        title: "Watermelon Juice Recipe",
        description: "Learn how to make watermelon juice with just one ingredient!",
        iconUrl: "https://www.thedeliciouscrescent.com/wp-content/uploads/2019/05/Watermelon-Juice-Square.jpg"
        ingredients: [Watermelon],
        nutrition: {
                     calories: 85,
                     fiber: 15,
                     sugar: 25,
                     carbs: 10,
                     fats: 5,
                     sodium: 0
                   },
        time: {
                hours: 0,
                minutes: 15
              },
        directions: {
                      1: "Cut out watermelon.",
                      2: "Blend it all up.",
                      3: "Consume."
                    },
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