# Backend Routes

## HTML
- GET / StaticPagesController#root

## API Endpoints
### users
- GET /api/users - returns created events, events registered for, and bookmarked events, user info
- POST /api/users - Sign up
- PATCH /api/users - updates profile information (i.e. email)
### session
- GET /api/session - Log in
- DELETE /api/session - Log out
### events
- GET /api/events - lists all events until search by category is implemented (i.e. Food, Los Angeles, etc)
- GET /api/events/:id - returns event information (location, date/time, cost, title, description etc.)
- POST /api/events/ - creates an event
- PATCH /api/events/:id - edit an event
- DELETE /api/events/:id - remove event
### registrations
- POST /api/events/:event_id/registrations - register for event
- DELETE /api/events/:event_id/registrations - unregister for event
### bookmarked events
- POST /api/events/:event_id/bookmarks - bookmark an event
- DELETE /api/events/:event_id/bookmarks - unbookmark an event