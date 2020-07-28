```javascript
{
  entities: {
    events: {
      1: {
        id: 1,
        title: "Rage Against the Machine",
        hostId: 5,
        event_image: "http://www.boredumbreakers.com/assets/images/ratms.jpg",
        date_time: 10-20-2020:1800
      },
      2: {
        id: 2,
        title: "Black Lives Matter - NYC",
        hostId: 8,
        event_image: "http://www.boredumbreakers.com/assets/images/blm-nyc.jpg",
        date_time: 9-5-2020:1830
      },
      3: {
        id: 3,
        title: "Online BBQ Lesson",
        hostId: 44,
        event_image: "http://www.boredumbreakers.com/assets/images/bbq-online.jpg",
        date_time: 12-11-2020:1315
      }
    },
    users: {
      5: {
        id: 5,
        name: "Peter Kupchick",
        email: "pkupchick@gmail.com",
        bookmarked_events: [2, 3],
        hosted_events: [1]
      },
      13: {
        id: 13,
        name: "Aschel Gregory",
        email: "agregory@gmail.com",
        bookmarked_events: [1, 3]
      }
      8: {
        id: 8,
        name: "Melora Gregory",
        email: "melora@gmail.com",
        bookmarked_events: [1, 2],
        registered_events: [3]
       },
    },
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    eventForm: ["Event requires location, time/date, and max attendees"],
  },
  session: { currentUserId: 5 }
}
```