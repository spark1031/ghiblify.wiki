# Frontend Routes

### Component Hierarchy:

- `Root`
  - `App`
    - `SideNavBar` (left-side - only available post-login)
    - {main components}
    - `MusicPlayer` (bottom - only available post-login)

---

## `Home` (logged out)

- `/`

  - `LoggedOutContainer`
    - `LoggedOut`
      - `TopNavBar` (LinkedIn / Github | Sign Up / Login / Demo)
      - `Splash`
        - `Button` (links to `NewUserFormContainer`)

---

- `/signup`
  - `NewUserFormContainer`
    - `NewUserForm`
- `/login`
  - `SessionFormContainer`
    - `SessionForm`

---

## `Home` (logged in)

- `/browse` (redirects to `/browse/featured`)

  - `Browse`

    - `CategorySelector` (featured / albums / artists / genres)

    - `/browse/featured`

      - `Featured`
        - `CollectionList`
          - `PlaylistCollectionContainer` (since I need to dispatch actions to update `player` state in global store)
            - `Collection` (pass down `playlists: [{},{}]` as props)
              - `CollectionItem` (display 2)
          - `AlbumCollectionContainer` (since I need to dispatch actions to update `player` state in global store)
            - `Collection` (pass down `albums: [{} x6]` as props)
              - `CollectionItem` (display 6)
          - `ArtistCollection` (specify in render, circular images and pass down as props; pass down `playlists: [{} x6]` as props)
            - `Collection`
              - `CollectionItem` (display 6)

* CollectionItem props include `circular: true/false` key-value pair

  - `/browse/albums`

    - `Albums`
      - `AlbumCollectionContainer` (display all)
        - `Collection`

  - `/browse/artist`

    - `Artists`
      - `ArtistCollection` (display all)
        - `Collection`

  - `/browse/genres`\* (optional)
    - `Genres`
      - `GenreCollection` (display 5 genres: Pop, Dance/Electronic, Country, R&B, Indie)
        - `Collection`

---

## `Search`

- `/search/`

  - `Search`
    - `SearchBar`
    - `EmptySearch` ("Search Spotify")

- `/search/:input`

  - `Search`
    - `SearchBar`
    - `SearchResults`
      - `CollectionList`
        - `SongListContainer`
          - `List`
        - `AlbumCollectionContainer`
          - `Collection`
        - `ArtistCollection`
          - `Collection`
        - `PlaylistCollectionContainer`
          - `Collection`
        - `UserCollection`
          - `Collection`

---

## `Your Library` (user's saved/followed items)

- `/library` (redirects to `/library/playlists`)

  - `Library`

    - `CategorySelector` (playlists / songs / albums / artists / new playlist button)

    - `PlaylistFormContainer` (overlay, url does NOT change)

    - `/library/playlists`

      - `PlaylistCollectionContainer`
        - `Collection`
          - `CollectionItem`

    - `/library/songs`

      - `SongListContainer`
        - `List`
          - `ListItem`

    - `/library/albums`

      - `AlbumCollectionContainer`
        - `Collection`
          - `CollectionItem`

    - `/library/artists`

      - `ArtistCollection`
        - `Collection`
          - `CollectionItem`

---

## `Albums` (album's show)

- `/album/:albumId`
  - `AlbumDetailsContainer`
    - `AlbumDetails`
      - `AlbumInfo` (album art, album title, artist, release year, # of songs, play button)
      - `SongListContainer`
        - `List`
          - `ListItem`

---

## `Playlists` (playlist's show)

- `/playlist/:playlistId`
  - `PlaylistDetailsContainer`
    - `PlaylistDetails`
      - `PlaylistInfo` (album art of first song, playlist name, creator username, # of songs, play button)
      - `SongListContainer`
        - `List`
          - `ListItem`

---

## `Artists` (artist's show)\* (optional)

- `/artist/:artistId`
  - `ArtistDetailsContainer`
    - ArtistDetails`
      - `ArtistHeader` (artist image, play & follow/save to your library buttons)
    - `SongListContainer` (Popular: display 5)
      - `List`
        - `ListItem`
    - `AlbumCollectionContainer` (Albums: display all)
      - `AlbumCollection`
        - `Collection`
          - `CollectionItem`

---

## `Users` (user's show)\* (optional)

- `/user/:userId`
  - `UserDetailsContainer`
    - `UserDetails`
      - `UserHeader` (display image, username)
      - `PlaylistCollectionContainer` (display public playlists)
        - `PlaylistCollection`
          - `Collection`
            - `CollectionItem`
      - `UserFollowsList` (list of user's followers and followees)

---
