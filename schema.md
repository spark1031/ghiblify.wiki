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

- `has_many` `playlist_follows`
- `has_many` `followed_playlists` (`through` `playlist_follows`; `source` `user`)
- `has_many` `user_follows`
- `has_many` `followed_users` (`through` `user_follows`; `source` `user`)
- `has_many` `followers` (`through` `user_follows`; `source` `user`)
- `has_many` `artist_follows`
- `has_many` `followed_artists` (`through` `artist_follows`; `source` `user`)
- `has_many` `playlists`
- index on `username, unique: true`
- index on `email, unique: true`
- index on `session_token, unique: true`

## `albums`

| column name  | data type | details               |
| :----------- | :-------: | :-------------------- |
| `id`         |  integer  | not null, primary key |
| `title`      |  string   | not null              |
| `year`       |  integer  | not null              |
| `genre`      |  string   | not null, indexed     |
| `cover_url`  |  string   | not null, unique      |
| `artist_id`  |  integer  | not null, indexed     |
| `created_at` | datetime  | not null              |
| `updated_at` | datetime  | not null              |

- `belongs_to` `artist`
- `has_many` `songs`
- `artist_id` references `artists`
- index on `artist_id`
- index on `genre`
- `cover_url, unique: true`

## `songs`

| column name  | data type | details               |
| :----------- | :-------: | :-------------------- |
| `id`         |  integer  | not null, primary key |
| `title`      |  string   | not null              |
| `song_url`   |  string   | not null, unique      |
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
- `song_url, unique: true`

## `artists`

| column name  | data type | details               |
| :----------- | :-------: | :-------------------- |
| `id`         |  integer  | not null, primary key |
| `name`       |  string   | not null              |
| `image_url`  |  string   |                       |
| `created_at` | datetime  | not null              |
| `updated_at` | datetime  | not null              |

- `has_many` `artist_follows`
- `has_many` `followers` (`through` `artist_follows`; `source` `artist`)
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

- `has_many` `playlist_follows`
- `has_many` `followers` (`through` `playlist_follows`; `source` `playlist`)
- `has_many` `playlist_songs`
- `has_many` `songs` (`through` `playlist_songs`; `source` `playlist`)
- `belongs_to` `creator` (user)
- `creator_id` references `users`
- index on `creator_id`
- index on `name`

## `playlist_follows`

| column name   | data type | details               |
| :------------ | :-------: | :-------------------- |
| `id`          |  integer  | not null, primary key |
| `user_id`     |  integer  | not null, indexed     |
| `playlist_id` |  integer  | not null, indexed     |
| `created_at`  | datetime  | not null              |
| `updated_at`  | datetime  | not null              |

- joins table: a user follows many playlists & a playlist has many followers
- `belongs_to` `follower`
- `belongs_to` `playlist`
- `user_id` references `users`
- `playlist_id` references `playlists`
- index on `user_id`
- index on `playlist_id`

## `user_follows`

| column name   | data type | details               |
| :------------ | :-------: | :-------------------- |
| `id`          |  integer  | not null, primary key |
| `followee_id` |  integer  | not null, indexed     |
| `follower_id` |  integer  | not null, indexed     |
| `created_at`  | datetime  | not null              |
| `updated_at`  | datetime  | not null              |

- joins table: a user has many followers & a user follows many users
- `belongs_to` `followee`
- `belongs_to` `follower`
- `followee_id` references `users`
- `follower_id` references `users`
- index on `followee_id`
- index on `follower_id`

## `artist_follows`

| column name  | data type | details               |
| :----------- | :-------: | :-------------------- |
| `id`         |  integer  | not null, primary key |
| `user_id`    |  integer  | not null, indexed     |
| `artist_id`  |  integer  | not null, indexed     |
| `created_at` | datetime  | not null              |
| `updated_at` | datetime  | not null              |

- joins table: a user follows many artists & a artist has many followers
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
