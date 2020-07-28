# Frontend Routes

### Our components will be organized as follows:
- Root
    - App
        - NavBar
        - (main component goes here)
        - Footer

***

### These routes, established in App, will render components between our NavBar and Footer.

-  / - home page - Can be viewed regardless of logged in state
    - EventIndex
- /signup
    - SessionForm
- /login
    - SessionForm
- /users/:userId
    - ProfileComponent - profile page for user to view registrations, bookmarks, and events hosted
    - RegistrationsIndex - will show all events a user is registered up to attend
        - RegistrationItem - ability to unregister from an event (if option exists)
    - EventsHostedIndex - will show all events a user is hosting
    - BookmarkIndex - shows all bookmarks (events the user is thinking about attending)
        - BookmarkItem (ability to unbookmark)
- /events/create - form to create new event
    - EventForm
- /events/:eventId
    - EventShow
- /events/:eventId/edit
    - EventForm