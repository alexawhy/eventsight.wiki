# Frontend Routes
- Root
  - App
    - Nav
    - (Main Component)
    - Footer

---
The following routes will render components between `Nav` and `Footer`:

- `/`
  - Splash with Events Index
- `/signup`
  - `SignUpForm`
- `/login`
  - `LoginForm`
- `/events/create`
  - `EventForm`
- `/events/:eventId`
  - `EventShow`
- `/events/:eventId/edit`
  - `EventForm`
- `/users/:userId/events`
  - `OrganizedEventsIndex`
    - `OrganizedEventsIndexItem`
- `/users/:userId/registrations`
  - `RegistrationIndex`
    - `RegistrationIndexItem`
- `/users/:userId/bookmarks/`
  - `BookmarkIndex`
    - ` BookmarkIndexItem`