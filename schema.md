## `users`

| column name | data type | details |
| ------------- | ------------- | --- |
| `id`  | integer  | not null, primary key |
| `username`  | string  | not null, indexed, unique |
| `email` | string | not null, indexed, unique |
| `password_digest` | string  | not null |
| `session_token` | string | not null, indexed, unique |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

- index on `username, unique: true`
- index on `email, unique: true`
- index on `session_token, unique: true`
- `has_many playlists`


## `playlists`

| column name | data type | details |
| ------------ | ------------ | --- |
| `id`  | integer  | not null, primary key |
| `title` | string | not null, unique |
| `creator_id` | integer | not null, indexed, foreign key |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

- `creator_id` references `users`
- index on `creator_id`
- `belongs_to creator`
- `has_many songs`


## `songs`

| column name | data type | details |
| ------------ | ------------ | --- |
| `id`  | integer  | not null, primary key |
| `title` | string | not null |
| `artist` | string | not null |
| `song_url` | string | not null, unique |

- `belongs_to playlist`





