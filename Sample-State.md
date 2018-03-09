    {
      entities: {
        books: {
          1: {
            id: 1,
            author: 'Charles Bukowski',
            title: 'Post Office',
            img_url: 'https://images.gr-assets.com/books/1424999238l/51504.jpg',
            description: 'The first and perhaps most underappreciated novel by Charles Bukowski...'
            review_ids: [1, 2, 3, 5, 8]
          },
          2: {
            id: 2,
            author: 'Karl Marx',
            title: 'The Communist Manifesto',
            img_url: 'https://images.gr-assets.com/books/1420003664l/30474.jpg',
            description: 'An aptly named book by an esteemed German politico-philosopher...'
            review_ids: [13, 21, 34, 55]
          }
        },
        users: {
          1: {
            id: 1,
            username: 'bobsyouruncle',
            email: 'yourunclebob@yahoo.com',
            img_url: 'http://weknowmemes.com/wp-content/uploads/2012/03/how-to-pose-like-this.jpg'
          }
        }
        reviews: {
          1: {
            id: 1,
            rating: 5,
            body: 'Oh my gosh, i read sooooo many books and all of them suck compared to this one because feels!!'
            user_id: 14
          }
        }
      },
      ui: {
        // loading: true/false
      },
      errors: {
        login: ["Invalid username / password"],
        // reviewForm: ["Review body cannot be blank"],
      },
      session: {
        // currentUser: {}
      }
    }
