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
| `album_id` | integer | not null, indexed, foreign key |
| `playlist_id` | integer | indexed, foreign key |
| `song_url` | string | not null |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

- `album_id` references `albums`
- `playlist_id` references `playlists`
- index on `album_id`
- index on `playlist_id`
- `belongs_to playlist`
- `belongs_to album`
- `has_one artist through album`

<!-- ## `playlist_songs`

| column name | data type | details |
| ------------ | ------------ | --- |
| `id`  | integer  | not null, primary key |
| `playlist_id` | integer | not null, indexed, foreign key |
| `song_id` | integer | not null, indexed, foreign key |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

- `playlist_id` references `playlists`
- `song_id` references `songs`
- `belongs_to playlist`
- `belongs_to user`
-->

## `albums`

| column name | data type | details |
| ------------ | ------------ | --- |
| `id`  | integer  | not null, primary key |
| `title` | string | not null, indexed |
| `artist_id` | integer | not null, indexed, foreign key |
| `year` | integer | not null |
| `album_photo_url` | string |  |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

- `artist_id` references `artists`
- index on `artist_id`
- index on `title`
- `belongs_to artist`
- `has_many songs`

## `artists`

| column name | data type | details |
| ------------ | ------------ | --- |
| `id`  | integer  | not null, primary key |
| `name` | string | not null, indexed |
| `artist_photo_url` | string |  |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

- index on `name`
- `has_many albums`
