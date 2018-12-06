# Database Schema

## `users`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `username`        | string    | not null, indexed, unique |
| `email`           | string    | not null, indexed, unique |         
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

+ index on `username, unique: true`
+ index on `email, unique: true`
+ index on `session_token, unique: true`
  
## `albums`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, primary key          |
| `title`              | string    | not null                       |
| `year`               | integer   | not null                       |
| `genre`              | string    | not null, indexed              |
| `cover_url`          | string    | not null, unique               |
| `artist_id`          | integer   | not null, indexed              |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |

+ `belongs_to` artist
+ `has_many` songs
+ `cover_url, unique: true`
+ `artist_id` references `artists`
+ index on `artist_id`
+ index on `genre`

## `songs`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, primary key          |
| `title`              | string    | not null                       |
| `song_url`           | string    | not null, unique               |
| `artist_id`          | integer   | not null, indexed              |
| `album_id`           | integer   | not null, indexed              |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |

+ `belongs_to` artist
+ `belongs_to` album
+ `song_url, unique: true`
+ `artist_id` references `artists`
+ `album_id` references `albums`
+ index on `artist_id`
+ index on `album_id`

## `artists`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, primary key          |
| `name`               | string    | not null                       |
| `image_url`          | string    |                                |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |

+ `has_many` albums
+ `has_many` songs
+ index on `name`

## `playlists`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, primary key          |
| `name`               | string    | not null                       |
| `creator_id`         | integer   | not null                       |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |

+ `creator_id` references `users`
+ index on `creator_id`
+ index on `name`

## `playlist_followers`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `user_id`            | integer   | not null, indexed              |
| `playlist_id`        | integer   | not null, indexed              |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |

+ joins table: a user follows many playlists & a playlist has many followers
+ `user_id` references `users`
+ `playlist_id` references `playlists`
+ index on `user_id`
+ index on `playlist_id`

## `user_followers`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `user1_id` followee_id           | integer   | not null, indexed              |
| `user2_id` follower_id           | integer   | not null, indexed              |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |

+ joins table: a user has many followers & a user follows many users
+ `user1_id` references `users`
+ `user2_id` references `users`
+ index on `user1_id`
+ index on `user2_id`

## `artist_followers`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `user_id`            | integer   | not null, indexed              |
| `artist_id`          | integer   | not null, indexed              |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |

+ joins table: a user follows many artists & a artist has many followers
+ `user_id` references `users`
+ `artist_id` references `artists`
+ index on `user_id`
+ index on `artist_id`

## `playlist_songs`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `song_id`            | integer   | not null, indexed              |
| `playlist_id`        | integer   | not null, indexed              |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |

+ joins table: a playlist has many songs & a song is part of many playlists
+ `song_id` references `songs`
+ `playlist_id` references `playlists`
+ index on `song_id`
+ index on `playlist_id`
belongs to a song, belongs to a playlist

playlist has many playlist songs; song has many playlist songs; song has many playlists through playlist songs, source: song