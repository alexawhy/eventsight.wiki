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
- `/signin`
  - `SessionForm`
- `/signin/signup`
  - `SignUpForm`
- `/signin/login`
  - `LoginForm`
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