```javascript
{
  entities: {
    products: {
      1: {
        id: 1,
        promotion: 1,
        category: 1,
        size: 4,
        tags: [2, 12, 13],
        ingredients: [1, 13, 23, 25, 30],
        variations: [4, 5],
        name: 'Balm Dotcom',
        tagline: 'universal skin salve',
        description: 8,
        directions: 8
      },
      2: {
        id: 2,
        promotion: 2,
        category: 1,
        size: null,
        tags: [4, 16, 17, 29],
        ingredients: [4, 7, 18, 19, 20, 45],
        variations: [1, 30],
        name: 'Milky Jelly Cleanser',
        tagline: 'conditioning face wash',
        description: 2,
        directions: 2
      }
    },
    productVariations: {
      4: {
        id: 4,
        productId: 1,
        variationType: balm flavors,
        name: 'Rose',
        primary: false,
        stock: 368,
      }
      5: {
        id: 5,
        productId: 1,
        variationType: balm flavors,
        name: 'Cherry',
        primary: false,
        stock: 287,
      }
    },
    users: {
      11: {
        id: 11,
        firstName: 'Laura',
        lastName: 'Merci',
        email: 'lauramerci@gmail.com',        
      },
      12: {
        id: 12,
        firstName: 'Daven',
        lastName: 'Shoeheimer',
        email: 'dapershoes@gmail.com',        
      }
    },
    addresses: {
      5: {
        id: 5,
        userId: 16,
        address1: '123 Rainbow Road',
        address2: 'apt 321',
        city: 'Rainbowville',
        state: 'RA',
        zipCode: '123123'
      }
    },
    carts: {
      10: {
        cartId: 11,
        user_Id: 1,
        products: [23, 12, 2]
      },
      11: {
        cartId: 11,
        user_Id: 14,
        products: [1, 2]
      },
      12: {
        cartId: 12,
        user_Id: 3,
        products: [2]
      },
    }
  },
  orders: {
    1253: {
      orderNumber: 1253,
      userId: 12,
      total: 35.26,
      trackingNumber: '1Z6V80600307079065',
      status: 'complete',
      addressId: 12,
      paymentId: 321,
      date: '12 Nov 2020' 
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    cart: ["This item is no longer in stock"],
  },
  session: { currentUserId: 25 }
}
```