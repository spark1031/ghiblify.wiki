### Minimum Viable Product:

Ghiblify is a Studio Ghibli-themed music streaming application (Spotify-clone) that allows users to: 1) save their favorite Studio Ghibli soundtrack songs/albums/playlists/artists to their libraries, 2) create their own playlists and add songs to their playlists, 3) continuously play music while navigating the site

### 1. User Auth: Sign up, login/logout, and guest/demo login (2 days, 12/11/2018-12/13/2018)

- Users can sign up, and are immediately logged in
- Users can login/logout
- Users have the option to explore the site with a demo login
- Users must be logged in to have access to certain features (creating playlists, searching songs)
- Adequate styling
- Smooth, bug-free navigation
- Adequate and appropriate seeds to demonstrate feature

Additionally:

- Establish User CRUD API Endpoints
  - Seed user profile data

```js
$.ajax({
	method: "GET",
	url: "api/user",
	data: {
		userId: 1
	}
});
```

### 2. Hosting on Heroku (0.5 day, 12/13/2018)

### 3. Create frontend navigational scaffolding (0.5 day, 12/13/2018)

- Complete top level skeleton component for app (sidebar, main-content)
- Hook up react router so that sidebar elements link to different main-content pages

### 4. Implement Presentational Skeleton (1 day, 12/13/2018-12/14/2018)

#### 4a. Implement Home Presentational Skeleton (0.5 day)

- Users can toggle between seeing featured items, all albums, or all artists (may add `genre` if I have time later)
- Clicking on Featured/Albums/Artists/Genres will display their corresponding Collection components (tile-presentation)
- Users can hover over albums/playlist/artist images and see a play button
- Users can hover over titles/subTitles and these will change color

This requires:

- Establishing album GET API endpoints
  - Seeding albums data and corresponding songs and artists data
- Fetching albums on home page (able to issue ajax request, fetchAlbums, to store on global state)
- Making generic Collection and CollectionItem components (`image`, `title`, optional: `subTitle`)
  - display items in a grid format
  - `image` presentation will differ between artist and album/playlist (css for dealing with image presentation - circular: true for artists, circular: false for albums/playlists)
- Routing "Home" link on sidebar to '/browse/featured'

#### 4b. Implement Library Presentational Skeleton (0.5 day)

- Users can toggle between seeing their saved playlists, songs, albums, or artists
- Clicking on Playlists/Songs/Albums/Artists will display corresponding Collection components (tile-presentation or list-presentation)
- Users can click "New Playlist" button (will open an overlay Form component)
- Users can hover over album/playlist/artist images and see a play button
- Users can hover over album/playlist/artist titles/subTitles and these will change color
- Users can hover over songs to reveal:
  - play button (left): allows song play via music player
  - "+" button (right): saves song to library

This requires:

- Establishing playlist CRUD API endpoints
  - Seeding playlist data and corresponding songs and artists data
- Establishing artist CRUD API endpoints
  - Seeding artist data and corresponding songs and albums data
- Establishing album CRUD API endpoints
  - Seeding albums data and corresponding songs and artists data
- Making generic Collection and CollectionItem components (`image`, `title`, optional: `subTitle`)
  - display items in a grid format
  - `image` presentation will differ between artist and album/playlist (css for dealing with image presentation - circular: true for artists, circular: false for albums/playlists)
- Routing "Library" link on sidebar to '/library/playlists'

### 5. Implement Home/Library Functionality (2 days, 12/14/2018-12/16/2018)

#### 5a. Build out Album/Playlist Show Pages (1.5 days)

(Home and Library link to same Album/Playlist Show Pages)
(Playlist Show Page has the same format as Album Show Page)

- Users can click on album/playlist title/name to see the corresponding album/playlist show page
- Users can click on album or playlist images to play corresponding songs with the music player (will implement later when I add continuous play feature)
- Users can see all songs in album/playlist
- Users can hover over songs to reveal play button and "..." button ("..." opens popover with "save to library" and "add to playlist" functionality)
- Users can click on specific songs to play (will implement functionality later)

This requires:

- Setting up AWS/S3 database

- Fetching specific album information:

1. list of song titles and durations
2. album cover image
3. album title
4. artist
5. album year
6. number of songs - query for # of songs

- Creating List and ListItem components (to display songs)
  - Hovering over song darkens it and clicking song plays it
  - Each ListItem has "+" button that let's user save song to their library
- Creating AlbumDetails component (to display album info)
  - cover image
  - album title
  - artist name
  - play button
  - album year, number of songs
  - "remove from library" button

#### 5b. Build out Song Show Page (0.5 day)

(Home has NO Song category, Library has Song category and links to this Song Show Page)

- Users can see all their saved songs in list format
- Users can hover over songs to reveal play button and "..." button ("..." opens popover with "save to library" and "add to playlist" functionality)
- Users can click on Song to play

This requires:

- Fetching current user's saved songs (via ajax request)
- Fetching specific song information:

1. song title
2. album title
3. artist
4. song duration

- Creating List and ListItem components (to display songs) - most of this should be done in part 5b!
  - Hovering over song darkens it and clicking song plays it
  - Each ListItem has "+" button that let's user save song to their library

#### 5c. Build out Artist Show Page (optional)

- Users can click on artist name to see the corresponding artist show page
- Users can click on artist images to see the corresponding artist show page (if I have time, clicking on artist image will play artist's "popular" songs, which will be listed on the artist's show page)

### 6. Implement Playlists (1.5 day, 12/16/2018-12/18/2018)

- Users can create new playlists and add/remove songs from them
- Users can save playlists to their own libraries

#### 6a. Implement New Playlist Flow (0.5 day)

- Users can create a new playlist

This requires:

- "New Playlist" button to open a new-playlist-form overlay
- NewPlaylistForm component includes:
  - header: "Create new playlist"
  - input: "playlist name" with blinking cursor
  - cancel button
  - create button
  - "x" button in top right corner (to exit out of overlay)

#### 6b. Adding Songs to a Playlist (0.5 day)

- Users can add songs to a playlist

This requires:

- Adding a "..." button for each song on display that appears when you hover over song
- Replace "+" button from earlier and add popover that shows "Add to Playlist" and "Save to Library"
- "Add to Playlist" button opens add-to-playlist overlay
- AddToPlaylist component includes:
  - user-specific PlaylistCollectionContainer (tiled-presentation)
  - include empty tile with just a "+" for adding new playlist

#### 6c. Saving Playlists to Library (0.5 day)

- A user will automatically have the playlists he/she creates, saved to his/her library
- Users can save other people's playlists to their libraries

This requires:

- Establishing PlaylistSaves API endpoint
  - Seed playlist_saves data

```js
$.ajax({
	method: "POST",
	url: "api/playlist/saves",
	data: {
		userId: 1,
		playlistId: 2
	}
});
```

- Implementing "save to library" functionality on Playlist Show Page
  - User clicks on "save to library"
    - onClick, dispatches savePlaylist action, which makes a 'POST' API call to PlaylistSaves

### 7. Continuous Play (2 days, 12/18/2018-12/20/2018)

- Users can click "play" buttons for individual songs/albums/playlists to play music in music player
- Users can navigate site while music continues to play
- Users can pause music
- Users can go back to previous song or go forward to next song
- Users can adjust volume of music player
- Users can save currently playing song to library
- Users can click on a playing song's album image, song title, artist name (displayed to left of progress bar)

- Users can put player on shuffle/repeat mode (optional)

This requires:

- Adding a "play" button to each SongListItem component
  - This button will dispatch an action, "playSongs"
- Creating a MusicPlayer component
  - This will be connected to redux to get current songs in queue
  - Look into "audio controls" HTML5
- Styling the MusicPlayer
  - Album art img, song name, album name (on the left) -> clicking on any of these takes your to album page
  - "+" button that saves song/album/playlist to library
  - Add PlaybackControls (shuffle, previous, play, next, repeat buttons)
    - Each button will dispatch an action (e.g. playCurrentSong action, pauseCurrentSong, playNextSong, playPreviousSong action - booleans)
    - Make sure "play" button toggles to "pause"
  - Make ProgressBar component (slidable, clickable - needs to take us to specific timepoint in song)
    - Partial time amount and total song time amount displayed on either side of ProgressBar
  - Make Volume component (volume slider - same functionality as the ProgressBar component)

### 8. Search (1 days, 12/20/2018-12/21/2018)

- Users can search for songs, albums, artists, and/or playlists
- Search results are displayed below search bar (same way as featured page)
- Search results are clickable (Collection component functionality)

This requires:

- Routing "search" link in SideBar component to SearchPage
- Implementing the SearchPage component
  - Make an input SearchBar component ("Start typing ...")
  - Make SearchResults component (lists results in separate components)
    - reuse Homepage sub-components for Artists, Albums, Song (list of titles)
    - if one of these categories are empty for a specific search, just hide that sub-component

* Adequate styling
* Smooth, bug-free navigation
* Adequate and appropriate seeds to demonstrate the feature

### 7. Production README.md (1 day)

### Bonus:

#### 8. (Bonus) Artist Show Pages, Artist "play" button functionality when user is on Collection component

#### 9. (Bonus) Shuffle Play
