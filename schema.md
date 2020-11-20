# Database Schema

## `users`
| column name       | data type | details                   |
|-------------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `email`           | string    | not null, indexed, unique |
| `fname`           | string    | not null                  |
| `lname`           | string    | not null                  |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

- index on `email, unique: true`
- index on `session_token, unique: true`

## `events`
| column name    | data type | details                        |
|----------------|-----------|--------------------------------|
| `id`           | integer   | not null, indexed, primary key |
| `organizer_id` | integer   | not null, indexed, foreign key |
| `category_id`  | integer   | not null, indexed, foreign key |
| `title`        | string    | not null, indexed, unique      |
| `description`  | text      | not null                       |
| `venue`        | string    | not null                       |
| `start_date`   | date      | not null                       |
| `start_time`   | time      | not null                       |
| `end_date`     | date      | not null                       |
| `end_time`     | time      | not null                       |
| `created_at`   | datetime  | not null                       |
| `updated_at`   | datetime  | not null                       |

- index on `title, unique: true`
- `organizer_id` references `users`
- index on `organizer_id`
- `category_id` references `categories`
- index on `category_id`

## `registrations`
| column name  | data type | details                        |
|--------------|-----------|--------------------------------|
| `id`         | integer   | not null, indexed, primary key |
| `user_id`    | integer   | not null, indexed, foreign key |
| `event_id`   | integer   | not null, indexed, foreign key |
| `created_at` | datetime  | not null                       |
| `updated_at` | datetime  | not null                       |

- `user_id` references `users`
- `event_id` references `events`
- index on `[:user_id, :event_id], unique: true`

## `categories`
| column name  | data type | details                        |
|--------------|-----------|--------------------------------|
| `id`         | integer   | not null, indexed, primary key |
| `category`   | string    | not null, indexed, unique      |
| `created_at` | datetime  | not null                       |
| `updated_at` | datetime  | not null                       |

- index on `category, unique: true`

## `bookmarks`
| column name  | data type | details                        |
|--------------|-----------|--------------------------------|
| `id`         | integer   | not null, indexed, primary key |
| `user_id`    | integer   | not null, indexed, foreign key |
| `event_id`   | integer   | not null, indexed, foreign key |
| `created_at` | datetime  | not null                       |
| `updated_at` | datetime  | not null                       |

- `user_id` references `users`
- `event_id` references `events`
- index on `[:user_id, :event_id], unique: true`