# Backend Routes

## HTML

- `GET/ StaticPagesController#root`

## API Endpoints

### `session`

- `POST` `api/session` - logs in user
- `DELETE` `api/session` - logs out user

### `users`

- `GET` `api/users/:id` - returns user info (id, username, followers, artists/playlists/albums saved to library)
- `POST` `api/users` - creates user

---

- `GET` `api/song_saves` - returns songs saved by current user as an array
- `GET` `api/playlist_saves` - returns playlists saved/created by current user as an array
- `GET` `api/album_saves` - returns albums saved by current user as an array
- `GET` `api/artist_saves` - returns artists saved by current user as an array

### `songs`

- `GET` `api/songs` - returns a set number of songs from database
- `GET` `api/songs/:songId` - returns information on specific song (name, album)

### `albums`

- `GET` `api/albums` - returns a set number of albums from database
- `GET` `api/albums/:albumId` - returns information for specific album (id, title, genre, year, artist_id)

---

- `GET` `api/albums/:albumId/songs - returns songs in a specific album as an array

### `playlists`

- `GET` `api/playlists` - returns a set number of playlists from database
- `GET` `api/playlists/:playlistId` - returns information for specific playlist (name, creator)
- `POST` `api/playlists` - creates new playlist
- `PATCH` `api/playlists/:playlistId` - updates existing playlist (e.g. changing playlist name)
- `DELETE` `api/playlists/:playlistId` - deletes a playlist

### `playlist_songs`

- `POST` `api/playlistSongs` - adds song to a playlist
- `DELETE` `api/playlistSongs/:playlistSongId` - removes a song from a playlist

### `artists`

- `GET` `api/artists` - returns a set number of artists from database
- `GET` `api/artists/:artistId` - returns information for specific artist (id, name) along with his/her corresponding albums/songs
