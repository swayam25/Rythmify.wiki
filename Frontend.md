## 🔒️ Authorization

### Login Flow

1. Clicking login redirects to `/auth/login` (*backend*).
2. After access granted, user gets redirected to `/auth/callback` (*backend*), storing data in the browser.
3. Redirected to `/` (*frontend*) fetching user data from `/auth/user` (*backend*).
4. Data stored in `svelte stores`.
5. User successfully logged in.
    
### Stored Data

```js
{
    id: ...,
    name: "...",
    avatar: "..."
}
```

### Data Usage

The data is only fetched once from the `API`. Then it is stored via `svelte stores` & it can be used by the app whenever needed.

## 📚️ Database (`WS`)

The database is not initialized until the user is logged in. After getting logged the database gets initialized by establishing a websocket connection.
It only stores the user based data.
When the user gets logged in it fetches:
1. `history`
2. All the `playlists` and their songs

Before fetching any song info it first searches in the [`song store`](./Frontend-APP#%EF%B8%8F-songs-ws). If the data isn't there it then requests to the backend.
*This helps to speed up the process of playing songs*

### Stored Data

```js
{
    history: [
        {
            title: "Bekhayali (Arijit Singh Version) [From 'Kabir Singh']",
            artist: "Arijit Singh",
            cover: "...",
            id: "bSNHjd10RVw",
            duration: "6:11"
        },
        {
            title: "Ram Siya Ram",
            artist: "Sachet Tandon",
            cover: "...",
            id: "j_c4S1n710A",
            duration: "3:51"
        },
        ...
    ],
    playlist: {
        "Chill Mood": [
            {
                title: "Bekhayali (Arijit Singh Version) [From 'Kabir Singh']",
                artist: "Arijit Singh",
                cover: "...",
                id: "bSNHjd10RVw",
                duration: "6:11"
            },
            {
                title: "Ram Siya Ram",
                artist: "Sachet Tandon",
                cover: "...",
                id: "j_c4S1n710A",
                duration: "3:51"
            },
            ...
        ],
        ...
    }
}
```

### Data Usage

The data here is shown in a `reversed` manner in their pages, so that the recent ones will be shown on top.

## 🎧️ Songs (`WS`)

It doesn't matter if the user is logged it or not. This is the core component of the app, every info, player details etc is fetched from here.
It stores non-user related data.
Most of the song related works are carried away by this.
If the user is logged in the `user ID` is sent to API else it sends a random `integer` to establish a websocket connection.

Every component first checks that if the song is stored here or not, if not it sends request to the API.

### Stored Data

```js
{
    home: [ // Home page
        {
            title: "Bekhayali (Arijit Singh Version) [From 'Kabir Singh']",
            artist: "Arijit Singh",
            cover: "...",
            id: "bSNHjd10RVw",
            duration: "6:11"
        },
        {
            title: "Ram Siya Ram",
            artist: "Sachet Tandon",
            cover: "...",
            id: "j_c4S1n710A",
            duration: "3:51"
        },
        ...
    ],
    trending: [ // Trending page
        {
            title: "Kya Mujhe Pyaar Hai",
            artist: "K.K.",
            cover: "...",
            id: "XPu9ZE4Onzc",
            duration: "4:27"
        },
        {
            title: "Starboy (feat. Daft Punk)",
            artist: "The Weeknd",
            cover: "...",
            id: "3_g2un5M350",
            duration: "3:51"
        },
        ...
    ],
    search: [ // Stores all the search data only for a temporary period
        {
            title: "Kya Mujhe Pyaar Hai",
            artist: "K.K.",
            cover: "...",
            id: "XPu9ZE4Onzc",
            duration: "4:27"
        },
        {
            title: "Starboy (feat. Daft Punk)",
            artist: "The Weeknd",
            cover: "...",
            id: "3_g2un5M350",
            duration: "3:51"
        },
        ...
    ],
    info: { // All the song info are stored
        j_c4S1n710A: {
            title: "Ram Siya Ram",
            artist: "Sachet Tandon",
            cover: "...",
            id: "j_c4S1n710A",
            duration: "3:51",
            stream: "...", // Only if requested
            lyrics: "..." // Only if requested
        },
        bSNHjd10RVw: {
            title: "Bekhayali (Arijit Singh Version) [From 'Kabir Singh']",
            artist: "Arijit Singh",
            cover: "...",
            id: "bSNHjd10RVw",
            duration: "6:11",
            stream: "...", // Only if requested
            lyrics: "..." // Only if requested
        },
        ...
    }
}
```

### Data Usage

The data stored in `info` does a lot of work.
It works like a cache system, once the data is fetched it can be re-used instead of fetching it from the API which reduces time delay.
So when the [`player`](./Frontend-APP#%EF%B8%8F-player) or any other component requires a song info it checks here first if not then sends request to server.

## 🎬️ Player

This a core component of the app. All the song playing system is controlled by this.

### Stored Data

```js
{
    current: { // Current playing song info
        stream: "",
        meta: {},
        index: 0
    },
    loading: false, // Where the player is in loading state or not
    queue: [], // PLayer's queue
    paused: true // Pause / Play state
}
```

### Data Usage

When the user requests to play a song (*search, page, etc*).
The the song gets requested here which further searches song info from `song store` if there it loads it, if not it requests to the API and loads the song.

> [!IMPORTANT]
> All the data are stored in `svelte stores`
