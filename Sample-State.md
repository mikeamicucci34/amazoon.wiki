```js 
{
    entities: {
        users: {
            3: {
              id: 3,
              username: 'Andy12',
              email: 'andy@gmail.com'
              }
            2: {
                id: 2,
                username: 'John32',
                email: 'john@gmail.com'
            },
            1: {
                id: 1,
                username: 'Billy45',
                email: 'billy@gmail.com'
                }
        },
        products: {
            1: {
                id: 1,
                title: 'bose headphones',
                description: 'these are great noise cancelling headphones!'
                price: 299.99,
                categoryId: 1,
                prodImg: "somepath/bose_headphones.png"
            }
            2: {
                id: 2,
                title: 'sony headphones',
                description: 'these are ok noise cancelling headphones!'
                price: 249.99,
                categoryId: 1,
                prodImg: "somepath/sony_headphones.png"
            }
            3: {
                id: 3,
                title: 'apple headphones',
                description: 'these are expensive noise cancelling headphones!'
                price: 499.99,
                categoryId: 1,
                prodImg: "somepath/apple_headphones.png"
            }
        },
        questions: {
            1: {
                id: 1,
                body: 'Does the product come with an aux cord?',
                userId: 1,
                productId: 2,
                createdAt: "2021-04-10T15:13:50.170Z"
            },
            2: {
                id: 2,
                body: 'how much battery do these headphones have?',
                userId: 2,
                productId: 3,
                createdAt: "2021-04-10T15:13:50.170Z"
            }
        },
        response: {
            1: {
                id: 1,
                body: 'yes, the product comes with an aux cord',
                userId: 3,
                questionsId: 1, 
                createdAt: "2021-04-10T15:13:50.170Z"
            },
            2: {
                id: 2,
                body: 'The battery life is decent; you can listen to ~10 hours of music.',
                user_id: 1,
                questions_id: 2,
                createdAt: "2021-04-10T15:13:50.170Z"
            }
        }
        categories: {
            1: {
                id: 1,
                type: "audio"
            },
            2: {
                id: 2,
                type: "television"
            }
        },
        shopping_cart: {
            1: {
                id: 1,
                productId: 2
            },
            2: {
                id: 2,
                productId: 2
            }
        },
        reviews: {
            1: {
                id: 1,
                title: 'good sound, resonably priced',
                description: 'good sound right out of the box. Pricepoint is not too bad',
                rating: 4,
                userId: 1,
                productId: 2,
                createdAt: "2021-04-10T15:13:50.170Z"
            },
            2: {
                id: 2,
                title: 'sound is awful. Do not buy',
                description: 'heaphones did not fit on my head and sounded very bad.',
                rating: 1,
                user_id: 2,
                productId: 2,
                createdAt: "2021-04-10T15:13:50.170Z"
            }
        },
        helpful: {
            1: {
                id: 1,
                reviewId: 1,
                helpful: true
            },
            2: {
                id: 2,
                reviewId: 2,
                helpful: false
            }
        },
    }
    ui: {
      loading: true/false,
      modal: true/false
    },
    errors: {
      login: ["Incorrect username/password combination"],
      checkout: ["Please enter a valid payment method"],
    },
    session: { currentUserId: 1 }
  }