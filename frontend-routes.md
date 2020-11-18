# Frontend Routes
- Root
  - App
    - Nav
    - (Main Component)
    - Footer

---
The following routes will render components between `NavBar` and `Footer`:

- `/`
  - Splash with Events Index
- `/signup`
  - `SessionForm`
- `/signin`
  - `SessionForm`
- `/events/create`
  - `EventForm`
- `/events/:eventId`
  - `EventShow`
- `/events/:eventId/edit`
  - `EventForm`
- `/users/:userId/`
  - `RegistrationIndex`
    - `RegistrationIndexItem`
- `/users/:userId/bookmarks/`
  - `BookmarkIndex`
    - ` BookmarkIndexItem`