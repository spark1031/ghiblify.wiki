# Database Schema

## `users`

| column name       | data type | details                   |
| :---------------- | :-------: | :------------------------ |
| `id`              |  integer  | not null, primary key     |
| `username`        |  string   | not null, indexed, unique |
| `email`           |  string   | not null, indexed, unique |
| `password_digest` |  string   | not null                  |
| `session_token`   |  string   | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

- `has_many` `playlist_saves`
- `has_many` `saved_playlists` (`through` `playlist_saves`; `source` `user`)
- `has_many` `album_saves`
- `has_many` `saved_albums` (`through` `album_saves`; `source` `user`)
- `has_many` `artist_saves`
- `has_many` `saved_artists` (`through` `artist_saves`; `source` `user`)
- `has_many` `playlists`
- index on `username, unique: true`
- index on `email, unique: true`
- index on `session_token, unique: true`

## `albums`

| column name  | data type | details               |
| :----------- | :-------: | :-------------------- |
| `id`         |  integer  | not null, primary key |
| `title`      |  string   | not null, indexed     |
| `year`       |  integer  | not null              |
| `genre`      |  string   | not null, indexed     |
| `artist_id`  |  integer  | not null, indexed     |
| `created_at` | datetime  | not null              |
| `updated_at` | datetime  | not null              |

- `belongs_to` `artist`
- `has_many` `songs`
- `artist_id` references `artists`
- index on `artist_id`
- index on `genre`
- index on `title`

## `songs`

| column name  | data type | details               |
| :----------- | :-------: | :-------------------- |
| `id`         |  integer  | not null, primary key |
| `title`      |  string   | not null, indexed     |
| `duration`   |  integer  | not null              |
| `artist_id`  |  integer  | not null, indexed     |
| `album_id`   |  integer  | not null, indexed     |
| `created_at` | datetime  | not null              |
| `updated_at` | datetime  | not null              |

- `has_many` `playlist_songs`
- `has_many` `playlists` (`through` `playlist_songs`; `source` `song`)
- `belongs_to` `artist`
- `belongs_to` `album`
- `artist_id` references `artists`
- `album_id` references `albums`
- index on `artist_id`
- index on `album_id`
- index on `title`
- `duration` in seconds

## `artists`

| column name  | data type | details               |
| :----------- | :-------: | :-------------------- |
| `id`         |  integer  | not null, primary key |
| `name`       |  string   | not null              |
| `created_at` | datetime  | not null              |
| `updated_at` | datetime  | not null              |

- `has_many` `album_saves`
- `has_many` `savers` (`through` `album_saves`; `source` `album`)
- `has_many` `artist_saves`
- `has_many` `savers` (`through` `artist_saves`; `source` `artist`)
- `has_many` `albums`
- `has_many` `songs`
- index on `name`

## `playlists`

| column name  | data type | details               |
| :----------- | :-------: | :-------------------- |
| `id`         |  integer  | not null, primary key |
| `name`       |  string   | not null              |
| `creator_id` |  integer  | not null              |
| `created_at` | datetime  | not null              |
| `updated_at` | datetime  | not null              |

- `has_many` `playlist_saves`
- `has_many` `savers` (`through` `playlist_saves`; `source` `playlist`)
- `has_many` `playlist_songs`
- `has_many` `songs` (`through` `playlist_songs`; `source` `playlist`)
- `belongs_to` `creator` (user)
- `creator_id` references `users`
- index on `creator_id`
- index on `name`

## `playlist_saves`

| column name   | data type | details               |
| :------------ | :-------: | :-------------------- |
| `id`          |  integer  | not null, primary key |
| `user_id`     |  integer  | not null, indexed     |
| `playlist_id` |  integer  | not null, indexed     |
| `created_at`  | datetime  | not null              |
| `updated_at`  | datetime  | not null              |

- joins table: a user saves many playlists & a playlist is saved by many users
- `belongs_to` `saver`
- `belongs_to` `playlist`
- `user_id` references `users`
- `playlist_id` references `playlists`
- index on `user_id`
- index on `playlist_id`

## `album_saves`

| column name  | data type | details               |
| :----------- | :-------: | :-------------------- |
| `id`         |  integer  | not null, primary key |
| `user_id`    |  integer  | not null, indexed     |
| `album_id`   |  integer  | not null, indexed     |
| `created_at` | datetime  | not null              |
| `updated_at` | datetime  | not null              |

- joins table: a user saves many albums & an album is saved by many users
- `belongs_to` `saver`
- `belongs_to` `album`
- `user_id` references `users`
- `album_id` references `albums`
- index on `user_id`
- index on `album_id`

## `artist_saves`

| column name  | data type | details               |
| :----------- | :-------: | :-------------------- |
| `id`         |  integer  | not null, primary key |
| `user_id`    |  integer  | not null, indexed     |
| `artist_id`  |  integer  | not null, indexed     |
| `created_at` | datetime  | not null              |
| `updated_at` | datetime  | not null              |

- joins table: a user saves many artists & an artist is saved by many users
- `belongs_to` `user`
- `belongs_to` `artist`
- `user_id` references `users`
- `artist_id` references `artists`
- index on `user_id`
- index on `artist_id`

## `playlist_songs`

| column name   | data type | details               |
| :------------ | :-------: | :-------------------- |
| `id`          |  integer  | not null, primary key |
| `song_id`     |  integer  | not null, indexed     |
| `playlist_id` |  integer  | not null, indexed     |
| `created_at`  | datetime  | not null              |
| `updated_at`  | datetime  | not null              |

- joins table: a playlist has many songs & a song is part of many playlists
- `belongs_to` `song`
- `belongs_to` `playlist`
- `song_id` references `songs`
- `playlist_id` references `playlists`
- index on `song_id`
- index on `playlist_id`
