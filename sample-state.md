```
{
  entities: {
    reviews: {
      1: {
        id: 1,
        body: "these shoe's fit well and give me an advantage on the court",
        authorId: 8,
      },
      2: {
        id: 2,
        body: "i honestly hate these shoes, terrible quality",
        authorId: 88,
      },
      3: {
        id: 3,
        body: "michael jordan is the goat",
        authorId: 11,
      }
    },
    users: {
      8: {
        id: 8,
        username: "book_meat"   
      },
      88: {
        id: 88,
        username: "MeatBook",
        imgUrl: "https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcSftouyMWa08WnwAx2Sst8QHmL-wobrZXVC7JpIQHrmZNCQvklQ4WZtMd4Us9jV7kYV9IQ&usqp=CAU"
      }
    },
    products: { 
      1:{
      id: 1,
      name: 'Nike Alphafly 2',
      description: 'Once you take a few strides in the Nike Alphafly 2, you’ll never look at your favorite pair of old racing shoes the same.',
      price: 3.99,
      style-code: DZ4784-304,

    },
    2:{
      id: 2,
      name: 'Nike Invincible 3',
      description: 'With maximum cushioning to support every mile, the Invincible 3 gives you our highest level of comfort underfoot to help you stay on your feet today, tomorrow and beyond',
      categoryId: 2,
      price: 180
    },
    3:{
      id: 3,
      name: "Nike Air Max 270",
      description: 'Add a lightweight, airy upper and sporty low-cut collar and you've got the perfect kicks for every day.',
      categoryId: 3,
      price: 160
    }

 
   }
  },
  ui: {
    loading: true/false,
    modal: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    reviewForm: ["Review body cannot be blank"],
  },
  session: { currentUserId: 88 }
}
```