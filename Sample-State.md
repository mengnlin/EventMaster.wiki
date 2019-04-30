```javascript
{
  entities: {
    users: {
      2: {
        id: 2,
        username: "mena",
        email:'mena@mena.com',
        hostEvents: [1, 3],
        collections:[1,2],
        imgUrl:
          "https://cdn.pixabay.com/photo/2015/10/01/16/43/toucan-967334_960_720.jpg"
      },
    },

    events: {
      1: {
        id: 1,
        title: "bluebirds like blueberries",
        description: "today is a great day",
        date:'03/10/2019',
        time:'3:20',
        location:'33 park ave',
        price:22,
        authorId: 2
      },
    },

    collections: {
      10: {
        id: 2,
        colletionName: "spring in NYC",
        eventId: [1, 2],
        imgUrl:
          "https://cdn.pixabay.com/photo/2015/10/01/16/43/toucan-967334_960_720.jpg"
      },
    },
    ui: {
      loading: true / false
    },
    errors: {
      login: ["Incorrect username/password combination"],
      event_form: ["Event title cannot be blank"]
    },
    session: { currentUserId: 2 }
  }
};

```
