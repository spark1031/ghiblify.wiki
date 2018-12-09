# Sample State

## Removed entities from my global state because each page is self-contained.
## For example: When I need a specific set of albums, there is no need for all the albums in my database to be in the frontend global state, because each component only requests a select number of them (i.e. the ones I specifically saved to my library, or the ones specifically featured).

```js
const walkmanXState = {
	ui: {
		modalOpen: true / false
	},

	player: {
		songs: [{
				id: 1,
				title: "Divinity",
				duration: 150,
				songUrl:
					"https://www.toneden.io/badhabitedm/post/divinity-bad-habit-flip",
				artistId: 1,
				albumId: 1
			}, {
				id: 2,
				title: "Sad Machine",
				duration: 183,
				songUrl:
					"https://www.toneden.io/badhabitedm/post/sad-machine-bad-habit-flip",
				artistId: 1,
				albumId: 1
			}
		],
		currentSongIndex: 1 (0 thru songs.length),
		isPlaying: true/false,
		currentPlayDuration: 22 (in seconds, gets updated every second)
	},

	session: {
		currentUserId: 1
	},

	errors: {
		playlistErrors: [
			"Please name your playlist",
			"Song has already been added"
		],
		sessionErrors: ["Invalid username/password"]
	}
};
```
