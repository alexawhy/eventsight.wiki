```javascript
{
  entities: {
    events: {
      1: {
        id: 1,
        organizerId: 1,
        category_id: 10,
        title: "aA Graduation Party",
        description: "The Graduation Party for aA NYC 2020 August cohort",
        venue: "90 5th Ave, New York, NY 10011",
        attendees: [2],
        start: 2020-12-18 18:00:00,
        end: 2020-12-18 21:00:00
      },
      2: {
        id: 2,
        organizerId: 2,
        category_id: 5,
        title: "Muay Thai Introduction",
        description: "An online introductory Muay Thai teaching session",
        venue: "Online",
        attendees: [1],
        start: 2020-12-04 19:00:00,
        end: 2020-12-04 21:00:00
      }
    },
    categories: {
      5: {
        id: 5,
        category: "Hobbies"
      },
      10: {
        id: 10,
        category: "Education"
      }
    },
    users: {
      1: {
        id: 1,
        email: "alexaw@gmail.com",
        fname: "Alexandria",
        lname: "Wong",
        organizedEvents: [1],
        attendingEvents: [2],
        bookmarkedEvents: [2]
      },
      2: {
        id: 2,
        email: "jasminel@gmail.com",
        fname: "Jasmine",
        lname: "Lok",
        organizedEvents: [2],
        attendingEvents: [1],
        bookmarkedEvents: []
      }
    },
  },
  ui: {
    eventModal: true/false;
  },
  errors: {
    session: ["Incorrect username/password"],
    eventForm: ["Event title cannot be blank", "Event venue cannot be blank"],
  },
  session: {currentUserId: 1}
}
```