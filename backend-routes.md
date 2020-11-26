# Backend Routes

## HTML
- `GET /` `StaticPagesController#root`

## API Endpoints

### `users`
- `GET /api/users` - returns the user organized and attending events
- `POST /api/users` - sign up

### `session`
- `POST /api/session/` - log in
- `DELELE /api/session/` - log out

### `events`
- `GET /api/events` - returns all events or filtered events (by `data/params`)
- `GET /api/events/:id` - returns event
- `POST /api/events` - creates new event
- `PATCH /api/events/:id` - updates event
- `DELETE /api/events/:id` - deletes event

### `registrations`
- `POST /api/events/:event_id/registrations` - creates registration
- `DELETE /api/events/:event_id/registrations/:id` - deletes registrations

### `bookmarks`
- `POST /api/events/:event:_id/bookmarks` - bookmark an event
- `DELETE /api/bookmarks`- deletes bookmark for event