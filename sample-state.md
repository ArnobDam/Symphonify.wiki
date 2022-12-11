```js
{
  entities: {
    users: {
      1: {
        id: 1,
        username: "arnob_dam",
        email: "arnob@arnob.com"       
      },
      2: {
        id: 2,
        username: "kyle_walker",
        email: "kyle@kyle.com"
      }
    },
    playlists: {
      1: {
        id: 1,
        title: "rap music",
        creatorId: 1,
        songs: [1, 3]
      },
      2: {
        id: 2,
        title: "country music",
        creatorId: 2,
        songs: [2]
      }
    },
    songs: {
        1: {
           id: 1, 
           title: "Bust Down",
           album_id: 1,
           song_url: "bust_down_url"
        },
        2: {
           id: 2, 
           title: "My Truck",
           album_id: 2,
           song_url: "my_truck_url"
        },
        3: {
           id: 3, 
           title: "Icy",
           album_id: 1,
           song_url: "icy_url"
        },
    artists: {
         1: {
            id: 1,
            name: "Biggie",
            albums: [1],
            artist_photo_url: null
         },
         2: {
            id: 2,
            name: "Cowboy Dan",
            albums: [2],
            artist_photo_url: "cowboy_dan_url"
         },
    albums: {
         1: {
            id: 1,
            title: "Rap Album",
            artist_id: 1,
            year: 1996,
            songs: [1, 3],
            album_photo_url: "rap_album_cover_url"
         },
         2: {
            id: 2,
            title: "Country Album",
            artist_id: 2,
            year: 2010,
            songs: [2],
            album_photo_url: "country_album_cover_url"
         }
    } 
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"]
  },
  session: { currentUserId: 2 }
}
```