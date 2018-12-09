# Backend Routes

## HTML

- `GET/ StaticPagesController#root`

## API Endpoints

### `session`

- `POST` `api/session` - logs in user
- `DELETE` `api/session` - logs out user

### `users`

- `GET` `api/users/:id` - returns user info (id, username, followers, followees, artists/playlists/albums saved to library)
- `POST` `api/users` - creates user

---

- `GET` `api/users/:userId/songs` - returns songs saved by current user as an array
- `GET` `api/users/:userId/playlists` - returns playlists saved/created by current user as an array
- `GET` `api/users/:userId/albums` - returns albums saved/created by current user as an array
- `GET` `api/users/:userId/users` - returns users followed by current user as an array
- `GET` `api/users/:userId/artists` - returns artists saved/created by current user as an array

---

- `POST` `api/user_follows` - follow a user (followee_id, follower_id)
- `DELETE` `api/user_follows/:followedUserId` - unfollow a user (followee_id, follower_id)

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
- `DELETE` `api/playlists/:playlistId` - deletes a playlist

---

- `GET` `api/playlists/:playlistId/songs` - returns songs in a specific playlist as an array
- `POST` `api/playlists/:playlistId/songs` - add song to playlist
- `DELETE` `api/playlists/:playlistId/songs/:songId` - remove a song from playlist

### `artists`

- `GET` `api/artists` - returns a set number of artists from database
- `GET` `api/artists/:artistId` - returns information for specific artist (id, name)

---

- `GET` `api/artists/:artistId/songs` - returns a specific artist's songs as an array

---

- `GET` `api/artists/:artistId/albums` - returns a specific artist's albums as an array

\*\*adding song to playlist, following a friend (how would I establish these routes, how do I utilize my joins tables)

```js
const getFeaturedSongs = num =>
	$.ajax({
		method: "GET",
		url: "api/songs",
		data: {
			count: num
		}
	});

//nested resources required
const getUserSongs = userId =>
	$.ajax({
		method: "GET",
		url: "api/users/{userId}/songs"
	});
```

```ruby
class Api::SongsController < ApplicationController

  def index
    @songs = Song.take(params.count)
    if @songs
      render json: 'api/songs/index'
    else
      # errors
    end
  end
end

```
