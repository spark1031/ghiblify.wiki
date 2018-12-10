# Sample State

```js
const walkmanXState = {
	entities: {
		users: {
			1: {
				id: 1,
				username: "sparky",
				photoUrl: "https://cdn.bulbagarden.net/upload/7/70/Ritchie_Sparky.png"
			},
			2: {
				id: 2,
				username: "bchillman",
				photoUrl: "https://pbs.twimg.com/media/DZjAWVHVAAALpBd.jpg"
			},
			3: {
				id: 3,
				username: "curlyboiz",
				photoUrl:
					"http://www.benmvp.com/static/object-literal-8be4cb006c190374c78335d2828a8c74-b10a0.png"
			}
		},
		albums: {
			1: {
				id: 1,
				title: "Worlds",
				year: "2014",
				genre: "Electronic",
				coverUrl:
					"https://upload.wikimedia.org/wikipedia/en/e/eb/Porter_Robinson_-_Worlds.jpg",
				artistId: 1
			}
		},
		songs: {
			1: {
				id: 1,
				title: "Divinity",
				duration: 150,
				songUrl:
					"https://www.toneden.io/badhabitedm/post/divinity-bad-habit-flip",
				artistId: 1,
				albumId: 1
			},
			2: {
				id: 2,
				title: "Sad Machine",
				duration: 183,
				songUrl:
					"https://www.toneden.io/badhabitedm/post/sad-machine-bad-habit-flip",
				artistId: 1,
				albumId: 1
			},
			3: {
				id: 3,
				title: "RSPEC",
				duration: 183,
				songUrl:
					"https://www.youtube.com/watch?v=6FOUqQt3Kg0",
				artistId: 2,
				albumId: 2
			},
			4: {
				id: 4,
				title: "Sad Machine",
				duration: 183,
				songUrl:
					"https://www.toneden.io/badhabitedm/post/sad-machine-bad-habit-flip",
				artistId: 1,
				albumId: 1
			}
		},
		artists: {
			1: {
				id: 1,
				name: "Porter Robinson",
				imageUrl:
					"https://www.edmtunes.com/wp-content/uploads/2017/12/porterrobinson.jpg"
			},
			2: {
				id: 2,
				name: "Aretha Franklin",
				imageUrl: "https://www.youtube.com/watch?v=6FOUqQt3Kg0"
			}
		},
		playlists: {
			1: {
				id: 1,
				name: "Awakening",
				creatorId: 1
			},
			2: {
				id: 2,
				name: "Chill Vibes",
				creatorId: 2
			},
			3: {
				id: 3,
				name: "Vanilla DOM",
				creatorId: 1
			}
		},
		playlistSaves: {
			1: {
				id: 1,
				userId: 2,
				playlistId: 3
			},
			2: {
				id: 2,
				userId: 3,
				playlistId: 3
			}
		},
		albumSaves: {
			1: {
				id: 1,
				userId: 2,
				albumId: 1
			},
			2: {
				id: 2,
				userId: 1,
				albumId: 1
			}
		},
		artistSaves: {
			1: {
				id: 1,
				userId: 2,
				artistId: 1
			},
			2: {
				id: 2,
				userId: 1,
				artistId: 1
			}
		},
		playlistSongs: {
			1: {
				id: 1,
				songId: 2,
				playlistId: 3
			},
			2: {
				id: 2,
				songId: 1,
				playlistId: 3
			},
			3: {
				id: 1,
				songId: 2,
				playlistId: 1
			}
		}
	},

	ui: {
		modalOpen: true / false,
		musicPlayer: {
			songIds: [1, 2],
			currentSongIndex: 1 (0 thru songs.length),
			isPlaying: true/false,
			currentPlayDuration: 22 (in seconds, gets updated every second)
		}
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
