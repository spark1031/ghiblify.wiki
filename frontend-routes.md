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

      - `FeaturedContainer`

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

    - `AlbumsContainer`
      - `Albums`
        - `AlbumCollectionContainer` (display all)
          - `Collection`
            - `CollectionItem`

  - `/browse/artist`

    - `ArtistsContainer`
      - `Artists`
        - `ArtistCollection` (display all)
          - `Collection`
            - `CollectionItem`

  - `/browse/genres`\* (optional)
    - `GenresContainer`
      - `Genres`
        - `GenreCollection` (display 5 genres: Pop, Dance/Electronic, Country, R&B, Indie)
          - `Collection`
            - `CollectionItem`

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
            - `CollectionItem`
        - `ArtistCollection`
          - `Collection`
            - `CollectionItem`
        - `PlaylistCollectionContainer`
          - `Collection`
            - `CollectionItem`
        - `UserCollection`
          - `Collection`
            - `CollectionItem`

---

## `Your Library` (user's saved/followed items)

- `/library` (redirects to `/library/playlists`)

  - `Library`

    - `CategorySelector` (playlists / songs / albums / artists / new playlist button)

    - `PlaylistFormContainer` (overlay, url does NOT change)

    - `/library/playlists`

      - `LibraryPlaylistsContainer` (fetch saved playlists, fetch the songs inside playlists)
        - `PlaylistCollectionContainer`
          - `Collection`
            - `CollectionItem`

    - `/library/songs`

      - `LibrarySongsContainer` (fetch saved songs)
        - `SongListContainer`
          - `List`
            - `ListItem`

    - `/library/albums`

      - `LibraryAlbumsContainer` (fetch saved albums)
        - `AlbumCollectionContainer` (fetch the songs inside specific album)
          - `Collection`
            - `CollectionItem`

    - `/library/artists`
      - `LibraryArtistsContainer` (fetch saved artists)
        - `ArtistCollectionContainer`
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

```js
import { keys } from 'lodash';
const mapStateToProps = (state, ownProps) => {
  return (
    songs: playlistSongSelector(ownProps.match.params.playlistId, state.entities)
  )
}

const mapDispatchToProps
```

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

## `MusicPlayer`

- `MusicPlayerContainer`
  - `MusicPlayer`

    - `SongInfo` (album art, song title, artist)
    - `MusicControls`
    - `ProgressBar`
    - `VolumeSlider`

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

---
