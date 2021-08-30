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
                price: 300,
                category_id: 1
            }
            2: {
                id: 2,
                title: 'sony headphones',
                description: 'these are ok noise cancelling headphones!'
                price: 250,
                category_id: 1
            }
            3: {
                id: 3,
                title: 'apple headphones',
                description: 'these are expensive noise cancelling headphones!'
                price: 500,
                category_id: 1
            }
        },
        questions: {
            1: {
                id: 1,
                body: 'Does the product come with an aux cord?',
                user_id: 1,
                product_id: 2
            },
            2: {
                id: 2,
                body: 'how much battery do these headphones have?',
                user_id: 2,
                product_id: 3
            }
        },
        response: {
            1: {
                id: 1,
                body: 'yes, the product comes with an aux cord',
                user_id: 3,
                questions_id: 1, 
                created_at: "03/20/2021"
            },
            2: {
                id: 2,
                body: 'The battery life is decent; you can listen to ~10 hours of music.',
                user_id: 1,
                questions_id: 2,
                created_at: "03/23/2021"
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
                user_id: 1,
                product_id: 2
            },
            2: {
                id: 2,
                user_id: 2,
                product_id: 2
            }
        },
        reviews: {
            1: {
                id: 1,
                title: 'good sound, resonably priced',
                description: 'good sound right out of the box. Pricepoint is not too bad',
                rating: 4,
                user_id: 1,
                product_id: 2
            },
            2: {
                id: 2,
                title: 'sound is awful. Do not buy',
                description: 'heaphones did not fit on my head and sounded very bad.',
                rating: 1,
                user_id: 2,
                product_id: 2
            }
        },
        helpful: {
            1: {
                id: 1,
                review_id: 1,
                helpful: true
            },
            2: {
                id: 2,
                review_id: 2,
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