# Sample State

```js
{
  entities: {
    reviews: {
      1 : {
        id: 1,
        body: "This place has good fried chicken!!",
        rating: 5,
        authorId: 3,
        businessId: 2,
        markIds: [1, 2, 3]
      },
      2 : {
        id: 2,
        body: "The water they serve is the best! better than smart water",
        rating: 5,
        authorId: 1,
        businessId: 2,
        markIds: []
      },
      3 : {
        id: 3,
        body: "Bruhhh, worst place ever. They can't even steam rice my G.",
        rating: 3,
        authorId: 1,
        businessId: 3,
        markIds: []
      },
    },
    users: {
      1: {
        id: 1,
        fname: "Luffy",
        lname: "Monkey",
        reviewIds: [2, 3],
        profPicId: 1
      },
      2: {
        id: 2,
        fname: "Sasuke",
        lname: "Uchiha",
        reviewIds: [],
        profPicId: 2
      },
      3: {
        id: 3,
        fname: "Kurosaki",
        lname: "Ichigo",
        reviewIds: [1],
        profPicId: 3
      },
    },
    businesses: {
      1: {
        id: 1,
        name: "Hidden Leaf Village",
        address: "123 Battery St",
        city: "San Francisco",
        state: "CA",
        zipcode: "94122",
        phone: "111-121-1111",
        website: "leafuwu.com",
        priceRange: "bougie",
        latitude: 30.431,
        longitude: 130.112,
        reviewIds: [],
        categoryIds: [1]
      },
      2: {
        id: 2,
        name: "The House",
        address: "123 House St",
        city: "San Francisco",
        state: "CA",
        zipcode: "94122",
        phone: "111-111-1112",
        website: "houseuwu.com",
        priceRange: "moderate",
        latitude: 30.431,
        longitude: 150.112,
        reviewIds: [1, 2],
        categoryIds: [1, 2]
      },
      3: {
        id: 3,
        name: "Clown's Cakery",
        address: "123 Nightmarket St",
        city: "San Francisco",
        state: "CA",
        zipcode: "94122",
        phone: "111-111-1111",
        website: "clownuwu.com",
        priceRange: "cheap",
        latitude: 30.431,
        longitude: 120.112,
        reviewIds: [3],
        categoryIds: [1]
      },
    },
    categories: {
      1: {
        id: 1,
        category: "Chinese",
        businessIds: [1, 2, 3]
      },
      2: {
        id: 2,
        category: "Boba",
        businessIds: [2]
      }
    },
    Marks: {
      1: {
        id: 1,
        userId: 1,
        reviewId: 1,
        markType: "Funny"
      },
      2: {
        id: 2,
        userId: 2,
        reviewId: 1,
        markType: "Useful"
      },
      3: {
        id: 3,
        userId: 1,
        reviewId: 1,
        markType: "Funny"
      }
    },
    images: {
      1: {
        id: 1,
        businessId: 1,
        imgUrl: "/pics/lala.jpg",
        userId: 1
      }
    },
    profilePics: {
      1: {
        id: 1,
        img_url "/pics/luffy.jpg"
      },
      2: {
        id: 2,
        img_url "/pics/sasuke.jpg"
      },
      3: {
        id: 3,
        img_url "/pics/ichigo.jpg"
      }
    },
    ui: {
      loading: true/false
    },
    errors: {
      session: ["invalid email or password"],
      reviewForm: ["Review body/ rating cannot be blank"],
    },
    session: { currentUserId: 1}
  }
}
```