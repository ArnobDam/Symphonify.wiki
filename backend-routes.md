## HTML

- `GET /` - `StaticPagesController#root`

## API Endpoints

## `users`

- `POST /api/users` - sign up

## `session`

- `GET /api/session` - retrieve current user
- `POST /api/session` - log in
- `DELETE /api/session` - log out

## `playlists`

- `GET /api/playlists` - returns relevant playlists (filtered by data/params) 
- `GET /api/playlists/:id` - returns specific playlist
- `POST /api/playlists`- creates a playlist
- `PATCH /api/playlists/:id` - edits a playlist
- `DELETE /api/playlists/:id` - deletes a specific playlist

## `albums`

- `GET /api/albums` - returns relevant albums (filtered by data/params) 
- `GET /api/albums/:id` - returns specific album

## `artists`

- `GET /api/artists` - returns relevant artists (filtered by data/params) 
- `GET /api/artists/:id` - returns specific artist