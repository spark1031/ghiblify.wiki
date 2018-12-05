# Database Schema

## `users`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `username`        | string    | not null, indexed         |
| `email`           | string    | not null, indexed, unique |         
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

+ index on `username, unique: true`
+ index on `session_token, unique: true`
  
## `albums`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, primary key          |
| `title`              | string    | not null                       |
| `coverUrl`           | string    | not null, unique               |
| `artist_id`          | integer   | not null, indexed              |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |

+ `artist_id` references `artists`
+ index on `artist_id`

## `songs`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, primary key          |
| `title`              | string    | not null                       |
| `songUrl`            | string    | not null, unique               |
| `artist_id`          | integer   | not null, indexed              |
| `album_id`           | integer   | not null, indexed              |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |

+ `artist_id` references `artists`
+ `album_id` references `albums`
+ index on `artist_id`
+ index on `album_id`

## `artists`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, primary key          |
| `name`               | string    | not null                       |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |

+ index on `name`

## `playlists`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, primary key          |
| `name`               | string    | not null                       |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |

+ index on `name`

//joins table: a user follows many playlists & a playlist has many followers
## `users_playlists`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `user_id`            | integer   | not null, indexed              |
| `playlist_id`        | integer   | not null, indexed              |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |

+ `user_id` references `users`
+ `playlist_id` references `playlists`
+ index on `user_id`
+ index on `playlist_id`

//joins table: a user has many followers & a user follows many users
## `users_followers`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `user1_id`           | integer   | not null, indexed              |
| `user2_id`           | integer   | not null, indexed              |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |

+ `user1_id` references `users`
+ `user2_id` references `users`
+ index on `user1_id`
+ index on `user2_id`

//joins table: a user follows many artists & a artist has many followers
## `users_artists`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `user_id`            | integer   | not null, indexed              |
| `artist_id`          | integer   | not null, indexed              |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |

+ `user_id` references `users`
+ `artist_id` references `artists`
+ index on `user_id`
+ index on `artist_id`

//joins table: a playlist has many songs & a song is part of many playlists
## `playlists_songs`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `song_id`            | integer   | not null, indexed              |
| `playlist_id`        | integer   | not null, indexed              |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |

+ `song_id` references `songs`
+ `playlist_id` references `playlists`
+ index on `song_id`
+ index on `playlist_id`
