```javascript
{
  entities: {
    Users: {
      2: {
        id: 2,
        username: "mena",
        email:'mena@mena.com',
        hostEvents: [1, 3],
        imgUrl:
          "https://cdn.pixabay.com/photo/2015/10/01/16/43/toucan-967334_960_720.jpg"
      },
      3: {
        id: 3,
        username: "EO",
        email:'mena@mena.com',
        hostEvents: [2],
        imgUrl:
          "https://cdn.pixabay.com/photo/2015/10/01/16/43/toucan-967334_960_720.jpg"
      }
    },

    Events: {
      1: {
        id: 1,
        title: "bluebirds like blueberries",
        description: "today is a great day",
        collectionId: 3,
        author_Id: 2
      },
      2: {
        id: 2,
        title: "I also like blueberries",
        description: "today is another great day",
        author_Id: 3
      },
      3: {
        id: 3,
        title: "who does not like blueberries?",
        description: "today is one more great day",
        author_Id: 2
      }
    },

    Collections: {
      10: {
        Id: 2,
        colletionName: "spring in NYC",
        event_Id: [1, 2]
      },
      11: {
        Id: 3,
        colletionName: "summer in NYC",
        event_id: []
      }
    },
    UI: {
      loading: true / false
    },
    Errors: {
      login: ["Incorrect username/password combination"],
      event_form: ["Event title cannot be blank"]
    },
    Session: { currentUserId: 2 }
  }
};

```
