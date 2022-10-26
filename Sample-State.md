```js
{
  entities: {
    users: {
      1: {
        id: 1,
        email: "demo@demo.com",
        name: "demo",
      },
      2: {
        id: 2,
        email: "jdoe29@email.com",
        name: "john doe",
      },
    },
    products:{
      1: {
        id: 1,
        name: "derby rise tumble",
        description: "Orthotic-friendly removable footbed Swap in your own insoles for a perfect fit. Padded back collars No break-in time or ankle rubs for instant happy wears. Canvas and leather linings keep your feet cool and dry, you can ditch the socks.",
        imageUrl: "aws.prod_image_1.jpg",
        category: "women shoes" ,
        color: ["black", "bone", "flower", "copper"],
        size: [5, 6, 7, 8, 9, 10, 11, 12],
        price: 175.00,
      },
      2: {
        id: 2,
        name: "penny loafer rise",
        description: "Orthotic-friendly removable footbed Swap in your own insoles for a perfect fit. Padded back collars No break-in time or ankle rubs for instant happy wears. Canvas and leather linings keep your feet cool and dry, you can ditch the socks.",
        imageUrl: "aws.prod_image_2.jpg",
        category: "women shoes" ,
        color: ["black", "soft tan", "leopard", "black patent"],
        size: [5, 6, 7, 8, 9, 10, 11, 12],
        price: 175.00,
      },
      3: {
        id: 3,
        name: "chelsea m stack",
        description: "Orthotic-friendly removable footbed Swap in your own insoles for a perfect fit. Anti-slip rubber outsole Avoid slippery moments in our trade mark Rollie tread. Elasticised gusset Super easy to slip on and off, you'll be ready to go in no time",
        imageUrl: "aws.prod_image_3.jpg",
        category: "men shoes" ,
        color: ["black", "brown"],
        size: [7, 8, 9, 10, 11, 12, 13],
        price: 150.00,
      },
      4: {
        id: 4,
        name: "weekender mens",
        description: "Orthotic-friendly removable footbed Swap in your own insoles for a perfect fit. Nitrobounce™ soles Get uplifted floating above thousands of micro air bubbles. 3M Reflective Strip Jump on your bike and be seen after dark.",
        imageUrl: "aws.prod_image_4.jpg",
        category: "men shoes" ,
        color: ["black", "white", "cobalt", "mint"],
        size: [7, 8, 9, 10, 11, 12, 13],
        price: 150.00,
      }
    },
    categories: {
      1: {
        id: 1,
        name: "women shoes",
      },
      2: {
        id: 2,
        name: "men shoes",
      },
    },
    cartItems: {
      1: {
        id: 1,
        userId: 2,
        productId: 1,
        quantity: 2,
      },
    },
    reviews: {
      1: {
        id: 1,
        title: "looking smart",
        body: "Perfect fit especially when you had orthotics & more importantly look very smart at the same time!",
        quality: "excellent",
        fit: "runs large",
        stars: 5,
        productId: 1,
        reviewerId: 2,
      }
    },
  },
  ui: {
    loading: true/false,
    modal: true/false
  },
  errors: {
    signUp: ["Invalid email or password"],
    login: ["Incorrect email/password combination"],
    reviews: ["Review body cannot be blank"],
  },
  session: { 
    currentUserId: 1 
  }
}
```