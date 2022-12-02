```js
{
  entities: {
    users: {
      1: {
        id: 1,
        username: "arnob_dam",       
      },
      2: {
        id: 2,
        username: "kyle_walker",
      }
    },
    playlists: {
      1: {
        id: 1,
        title: "rap music",
        creatorId: 1,
      },
      2: {
        id: 2,
        title: "country music",
        creatorId: 2,
      }
    },
    songs: {
        1: {
           id: 1, 
           title: "Bust Down",
           artist_id: "Biggie",
           album: "
           songURL: "bust_down_url"
        },
        2: {
           id: 2, 
           title: "My Truck",
           artist: "Cowboy Dan",
           songURL: "my_truck_url"
        },
        3: {
           id: 3, 
           title: "Icy",
           artist: "Tupac",
           songURL: "icy_url"
        },
    albums: {
         1: {
            id: 1,
            title: "Rap Album"
            
         }
    } 
    }
  },
  ui: {
    loading: true/false,
    modal: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"]
  },
  session: { currentUserId: 2 }
}
```