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
        reviewIds: [2, 3] 
      },
      2: {
        id: 2,
        fname: "Sasuke",
        lname: "Uchiha",
        reviewIds: []
         
      },
      3: {
        id: 3,
        fname: "Kurosaki",
        lname: "Ichigo",
        reviewIds: [1]
        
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
        category: 'Restaurant',
        sub_category: 'Chinese',
        description: "A place where ninja live.",
        open_hour: "9:00AM",
        closing_hour: "9:00PM",
        latitude: 30.431,
        longitude: -120.112,
        phone: "111-121-1111",
        website: "leafuwu.com",
        priceRange: "Ultra High-End",
        parking: "Street",
        takeout: "Yes",
        noise_level: "High",
        accept_card: "Yes",
        cater: "Yes",
        wifi: "No",
        reviewIds: []
      },
      2: {
        id: 2,
        name: "The House",
        address: "123 House St",
        city: "San Francisco",
        state: "CA",
        zipcode: "94122",
        category: 'Boba',
        sub_category: null,
        description: "A place where ninja live.",
        open_hour: "9:00AM",
        closing_hour: "9:00PM",
        latitude: 31.431,
        longitude: -120.112,
        phone: "111-111-1112",
        website: "houseuwu.com",
        priceRange: "Pricey",
        parking: "Street",
        takeout: "Yes",
        noise_level: "High",
        accept_card: "Yes",
        cater: "Yes",
        wifi: "No",
        reviewIds: [1, 2]
      },
      3: {
        id: 3,
        name: "Clown's Cakery",
        address: "123 Nightmarket St",
        city: "San Francisco",
        state: "CA",
        zipcode: "94122",
        category: 'Restaurant',
        sub_category: 'Desert',
        description: "A place where ninja live.",
        open_hour: "9:00AM",
        closing_hour: "9:00PM",
        latitude: 30.431,
        longitude: -120.112,
        phone: "111-111-1111",
        website: "clownuwu.com",
        priceRange: "Inexpensive",
        parking: "Street",
        takeout: "Yes",
        noise_level: "Low",
        accept_card: "No",
        cater: "Yes",
        wifi: "No",
        reviewIds: 
        reviewIds: [3]
      },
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