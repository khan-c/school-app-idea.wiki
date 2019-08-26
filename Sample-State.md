```
{
  entities: {
    users: {
      5: {
        id: 5,
        first_name: "Brian",
        last_name: "Smith",
        reviews: [145, 176, 190, 201, 215, 230],
      },
      41: {
        id: 41,
        first_name: "Jane",
        last_name: "Doe",
        reviews: [146, 178, 191, 202, 216, 233],
      },
      20: {
        id: 29,
        first_name: "Ellen",
        last_name: "Poe",
        reviews: [147, 177, 192, 200, 217, 232],
      }
    },
    reviews: {
      145: {
        id: 145,
        title: "Great day!",
        date: 2019-08-20,
        body: "Brian did super well today. He was attentive and patient.",
        score: 10,
        comments: [393]
      },
      176: {
        id: 176,
        title: "A little trouble at lunch",
        date: 2019-08-21,
        body: "Brian was good today, but at lunch he got rather upset and fussy.",
        score: 7,
        comments: [453, 462, 470]
      },
      190: {
        id: 190,
        title: "Good",
        date: 2019-08-22,
        body: "Brian was good, nothing in particular stood out",
        score: 8,
        comments: []
      },
    },
    comments: {
      393: {
        id: 393,
        author: "Molly Smith",
        date: 2019-08-20,
        body: "That's so good to hear!"
        reviewID: 145
      }
      453: {
        id: 453,
        author: "Molly Smith",
        date: 2019-08-21,
        body: "Oh no! Did something happen?"
        reviewID: 176
      },
      462: {
        id: 462,
        author: "Martha Matthews",
        date: 2019-08-21,
        body: "There was a little misunderstanding with whose food was whose, but it was resolved quickly."
        reviewID: 176
      },
      470: {
        id: 470,
        author: "Molly Smith",
        date: 2019-08-21,
        body: "I see. Glad to hear it was nothing major"
        reviewID: 176
      }
    }
  },
  errors: {
    msg: {
      username: ["A user with this username already exists."]
    },
  },
  auth: {
    user: {
      id: 57,
      username: "Mrs_Matthews",
      first_name: "Martha",
      last_name: "Matthews",
      groups: [1,5],
      students/children: [5,41,20]
    },
    isAuthenticated: true,
    isLoading: false,
    token: '12903u0921u03jjsco0jjioc0eicwa03aw0i'
  },
}
```