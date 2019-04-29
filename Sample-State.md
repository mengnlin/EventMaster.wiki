```javascript
{
 Entities: {
    Users: {
      2: {
        id: 2,
        username: "mena",
        hostEvents: [1, 3],
        imgUrl:
          "https://cdn.pixabay.com/photo/2015/10/01/16/43/toucan-967334_960_720.jpg"
      },
      3: {
        id: 3,
        username: "EO",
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
    Favorite_events: {
      10: {
        liker_Id: 11,
        event_Id: 1
      },
      11: {
        liker_Id: 25,
        event_Id: 1
      },
      12: {
        liker_Id: 25,
        event_Id: 3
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
