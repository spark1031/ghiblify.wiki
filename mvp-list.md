### Minimum Viable Product:

Ghiblify is a Studio Ghibli-themed music streaming application (Spotify-clone) that allows users to: 1) create their own playlists 2) save their favorite Studio Ghibli soundtrack songs to their libraries by adding songs to their playlists, and 3) continuously play music while navigating the site.

### 1. User Auth: Sign up, login/logout, and guest/demo login (2 days, 12/11/2018-12/13/2018)

- Users can sign up, and are immediately logged in
- Users can login/logout
- Users have the option to explore the site with a demo login
- Users must be logged in to have access to certain features (creating playlists, searching songs)
- Adequate styling
- Smooth, bug-free navigation
- Adequate and appropriate seeds to demonstrate feature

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

#### 4b. Implement Library Presentational Skeleton (0.5 day)

- Users can toggle between seeing their saved playlists, songs, albums, or artists
- Clicking on Playlists/Songs/Albums/Artists will display corresponding Collection components (tile-presentation or list-presentation)
- Users can click "New Playlist" button (will open an overlay Form component)
- Users can hover over album/playlist/artist images and see a play button
- Users can hover over album/playlist/artist titles/subTitles and these will change color
- Users can hover over songs to reveal:
  - play button (left): allows song play via music player
  - "+" button (right): saves song to library

### 5. Implement Home/Library Functionality (2 days, 12/14/2018-12/16/2018)

#### 5a. Build out Album/Playlist Show Pages (1.5 days)

(Home and Library link to same Album/Playlist Show Pages)
(Playlist Show Page has the same format as Album Show Page)

- Users can click on album/playlist title/name to see the corresponding album/playlist show page
- Users can click on album or playlist images to play corresponding songs with the music player (will implement later when I add continuous play feature)
- Users can see all songs in album/playlist
- Users can hover over songs to reveal play button and "..." button ("..." opens popover with "save to library" and "add to playlist" functionality)
- Users can click on specific songs to play (will implement functionality later)

#### 5b. Build out Song Show Page (0.5 day)

(Home has NO Song category, Library has Song category and links to this Song Show Page)

- Users can see all their saved songs in list format
- Users can hover over songs to reveal play button and "..." button ("..." opens popover with "save to library" and "add to playlist" functionality)
- Users can click on Song to play

#### 5c. Build out Artist Show Page (optional)

- Users can click on artist name to see the corresponding artist show page
- Users can click on artist images to see the corresponding artist show page (if I have time, clicking on artist image will play artist's "popular" songs, which will be listed on the artist's show page)

### 6. Implement Playlists (1.5 day, 12/16/2018-12/18/2018)

- Users can create new playlists and add/remove songs from them
- Users can save playlists to their own libraries

#### 6a. Implement New Playlist Flow (0.5 day)

- Users can create a new playlist

#### 6b. Adding Songs to a Playlist (0.5 day)

- Users can add songs to a playlist

#### 6c. Saving Playlists to Library (0.5 day)

- A user will automatically have the playlists he/she creates, saved to his/her library
- Users can save other people's playlists to their libraries

### 7. Continuous Play (2 days, 12/18/2018-12/20/2018)

- Users can click "play" buttons for individual songs/albums/playlists to play music in music player
- Users can navigate site while music continues to play
- Users can pause music
- Users can go back to previous song or go forward to next song
- Users can adjust volume of music player
- Users can save currently playing song to library
- Users can click on a playing song's album image, song title, artist name (displayed to left of progress bar)
- Users can put player on shuffle/repeat mode (optional)

### 8. Search (1 days, 12/20/2018-12/21/2018)

- Users can search for songs, albums, artists, and/or playlists
- Search results are displayed below search bar (same way as featured page)
- Search results are clickable (Collection component functionality)

### 7. Production README.md (1 day)

### Bonus:

#### 8. (Bonus) Artist Show Pages, Artist "play" button functionality when user is on Collection component

#### 9. (Bonus) Shuffle Play
