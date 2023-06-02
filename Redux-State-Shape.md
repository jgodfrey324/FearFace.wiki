```js
store = {
  session: {
    user: {
         id: 1,
         username: 'Demo-lition',
         first_name: 'Demo',
         last_name: 'Lition',
         email: 'demo@lition.io'
    }
  },

  user_friends: {
    2: {
      id: 2,
      username: 'Example',
      first_name: 'Example',
      last_name: 'Guy'
    },
    6: {
      id: 6,
      username: 'Example2',
      first_name: 'Example2',
      last_name: 'Guy2'
    }
  },

  products: {
    1: {
      id: 1,
      title: 'Example',
      price: 52,
      description: 'Example description...',
      location_city: 'City',
      location_state: 'State',
      product_images: {
        1: {
          id: 1,
          url: 'x.jpg'
        },
        2: {
          id: 2,
          url: 'y.jpg'
        }
      },
      user: {
        id: 1,
        username: 'Demo-lition',
        first_name: 'Demo',
        last_name: 'Lition',
        email: 'demo@lition.io'
      }
  },

  user_products: {
    1: {
      id: 1,
      title: 'Example',
      price: 52,
      description: 'Example description...',
      location_city: 'City',
      location_state: 'State',
      product_images: {
        1: {
          id: 1,
          url: 'x.jpg'
        },
        2: {
          id: 2,
          url: 'y.jpg'
        }
      }
  },

  posts: {
    1: {
      id: 1,
      text: 'Example post body...',
      post_images: {
        1: {
          id: 1,
          url: 'x.jpg'
        },
        2: {
          id: 2,
          url: 'y.jpg'
        }
      },
      comments: {
        12: {
          id: 12,
          text: 'This is a comment....',
          user: {
            id: 5,
            username: 'fake-user2',
            first_name: 'Fake',
            last_name: 'User',
            email: 'fake-user.io'
          }
      },
      user: {
        id: 4,
        username: 'fake-user',
        first_name: 'Fake',
        last_name: 'User',
        email: 'fake-user.io'
      }
  },

  user_posts: {
    22: {
      id: 22,
      text: 'Example post body...',
      post_images: {
        18: {
          id: 18,
          url: 'x.jpg'
        },
        19: {
          id: 19,
          url: 'y.jpg'
        }
      },
      comments: {
        30: {
          id: 30,
          text: 'This is a comment....',
          user: {
            id: 2,
            username: 'example-user',
            first_name: 'Example',
            last_name: 'User',
            email: 'example-user.io'
          }
        }
      }
    }
  }
}





* optional comments slice:

  comments: {
    post: {
      2: {}
      4: {}
      13: {}
    },
    user: {
      1: {},
      4: {},
      18: {},
      20: {}
    }
  }


```




  