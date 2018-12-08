# Sample State

```js
  const walkmanXState = {
    entities: {
      users: {
        1: {
          id: 1,
          username: 'sparky'
        },
        2: {
          id: 2,
          username: 'bchillman'
        },
        3: {
          id: 3,
          username: 'curlyboiz'
        }
      },
      albums: {
        1: {
          id: 1,
          title: 'Worlds',
          year: '2014',
          genre: 'Electronic',
          coverUrl: 'https://upload.wikimedia.org/wikipedia/en/e/eb/Porter_Robinson_-_Worlds.jpg',
          artistId: 1
        }
      },
      songs: {
        1: {
          id: 1,
          title: 'Divinity',
          songUrl: 'https://www.toneden.io/badhabitedm/post/divinity-bad-habit-flip',
          artistId: 1,
          albumId: 1
        },
        2: {
          id: 2,
          title: 'Sad Machine',
          songUrl: 'https://www.toneden.io/badhabitedm/post/sad-machine-bad-habit-flip',
          artistId: 1,
          albumId: 1
        }
      },
      artists: {
        1: {
          id: 1,
          name: 'Porter Robinson',
          imageUrl: 'https://www.edmtunes.com/wp-content/uploads/2017/12/porterrobinson.jpg'
        }
      },
      playlists: {
        1: {
          id: 1,
          name: 'Awakening',
          creatorId: 1
        },
        2: {
          id: 2,
          name: 'Chill Vibes',
          creatorId: 2
        },
        3: {
          id: 3,
          name: 'Vanilla DOM',
          creatorId: 1
        }
      },
      playlistFollows: {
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
      userFollows: {
        1: {
          id: 1,
          followeeId: 2,
          followerId: 3
        },
        2: {
          id: 2,
          followeeId: 1,
          followerId: 3
        }
      },
      artistFollows: {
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
      modalOpen: true/false,
      playbackProgressBar: percentage
    },

    session: {
      currentUserId: 1
    },

    errors: {
      playlistErrors: ["Please name your playlist", "Playlist must have at least one song"],
      sessionErrors: ["Invalid username/password"]
    }
  }
```