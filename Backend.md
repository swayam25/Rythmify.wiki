## 🔒️ Authorization

### `GET /auth/login`

Redirects to discord login

### `GET /auth/callback`

Gets redirected here after logging in via discord & saves user's data in the browser

### `GET /auth/logout`

Removes user's data from browser and logs out from website

### `GET /auth/delete`

Removes user's data from browser and deleted user's database

### `GET /auth/user`

Returns user's data if any in browser

## 🎧️ Song

### `WS /song/ws`

Provides real-time communication for song-related events. It allows clients to establish a WebSocket connection to receive live updates on events related to songs.

| Parameter | Type      | Description                                        |
|:----------|:---------:|:---------------------------------------------------|
| `user_id` | `Integer` | The discord ID of the user (*or a random integer*) |

1. Fetch `base` data (*for home page & trending page*)
    - **Request**

        ```json
        {
            "type": "base"
        }
        ```

    - **Response**

        ```json
        {
            "type": "base",
            "results": {
                "home": [
                    {
                        "title": "Bekhayali (Arijit Singh Version) [From 'Kabir Singh']",
                        "artist": "Arijit Singh",
                        "cover": "...",
                        "id": "bSNHjd10RVw",
                        "duration": "6:11"
                    },
                    {
                        "title": "Ram Siya Ram",
                        "artist": "Sachet Tandon",
                        "cover": "...",
                        "id": "j_c4S1n710A",
                        "duration": "3:51"
                    },
                    ...
                ],
                "trending": [
                    {
                        "title": "Kya Mujhe Pyaar Hai",
                        "artist": "K.K.",
                        "cover": "...",
                        "id": "XPu9ZE4Onzc",
                        "duration": "4:27"
                    },
                    {
                        "title": "Starboy (feat. Daft Punk)",
                        "artist": "The Weeknd",
                        "cover": "...",
                        "id": "3_g2un5M350",
                        "duration": "3:51"
                    },
                    ...
                ]
            }
        }
        ```

2. Fetch `search` results

    - **Request**

        ```json
        {
            "type": "search",
            "query": "..."
        }
        ```

    - **Response**

        ```json
        {
            "type": "search",
            "results": [
                {
                    "title": "Bekhayali (Arijit Singh Version) [From 'Kabir Singh']",
                    "artist": "Arijit Singh",
                    "cover": "...",
                    "id": "bSNHjd10RVw",
                    "duration": "6:11"
                },
                {
                    "title": "Ram Siya Ram",
                    "artist": "Sachet Tandon",
                    "cover": "...",
                    "id": "j_c4S1n710A",
                    "duration": "3:51"
                },
                ...
            ]
        }
        ```

3. Fetch song `info`

    - **Request**

        - Single song info

            ```json
            {
                "type": "info",
                "id": "j_c4S1n710A"
            }
            ```

        - Mass song info

            ```json
            {
                "type": "info",
                "id": "j_c4S1n710A,bSNHjd10RVw,..."
            }
            ```

    - **Response**

        - Single song info

            ```json
            {
                "type": "info",
                "results": {
                    "j_c4S1n710A": {
                        "title": "Ram Siya Ram",
                        "artist": "Sachet Tandon",
                        "cover": "...",
                        "id": "j_c4S1n710A",
                        "duration": "3:51"
                    }
                }
            }
            ```

        - Mass song info

            ```json
            {
                "type": "info",
                "results": {
                    "j_c4S1n710A": {
                        "title": "Ram Siya Ram",
                        "artist": "Sachet Tandon",
                        "cover": "...",
                        "id": "j_c4S1n710A",
                        "duration": "3:51"
                    },
                    "bSNHjd10RVw": {
                        "title": "Bekhayali (Arijit Singh Version) [From 'Kabir Singh']",
                        "artist": "Arijit Singh",
                        "cover": "...",
                        "id": "bSNHjd10RVw",
                        "duration": "6:11"
                    },
                    ...
                }
            }
            ```

4. Fetch song `stream`
    - **Request**

        ```json
        {
            "type": "stream",
            "id": "j_c4S1n710A"
        }
        ```

    - **Response**

        ```json
        {
            "type": "stream",
            "results": {
                "j_c4S1n710A": "..."
            }
        }
        ```

    - **Errors**

        - Stream not found

            ```json
            {
                "type": "stream",
                "results": {
                    "j_c4S1n710A": "NONE"
                }
            }
            ```


5. Fetch song `lyrics`

    - **Request**

        ```json
        {
            "type": "lyrics",
            "id": "j_c4S1n710A"
        }
        ```

    - **Response**

        ```json
        {
            "type": "lyrics",
            "results": {
                "j_c4S1n710A": "..."
            }
        }
        ```

    - **Errors**

        - Lyrics not found

            ```json
            {
                "type": "lyrics",
                "results": {
                    "j_c4S1n710A": "NONE"
                }
            }
            ```

## 📚️ Database

### `WS /db/ws`

Provides real-time communication for database-related events. It allows clients to establish a WebSocket connection to receive live updates on events related to user's database.

| Parameter | Type      | Description                                        |
|:----------|:---------:|:---------------------------------------------------|
| `user_id` | `Integer` | The discord ID of the user (*or a random integer*) |

1. Get user's full data

    - **Request**
        ```json
        {
            "type": "get"
        }
        ```

    - **Response**

        ```json
        {
            "type": "get",
            "results": {
                "history": [
                    "j_c4S1n710A",
                    "bSNHjd10RVw",
                    "..."
                ],
                "playlist": {
                    "Hindi Hits": [
                        "bSNHjd10RVw",
                        "XPu9ZE4Onzc",
                        "..."
                    ],
                    "Spiritual": [
                        "j_c4S1n710A",
                        "..."
                    ]
                }
            }
        }
        ```

2. Add song to history

    - **Request**

        ```json
        {
            "type": "add_history",
            "results": "bSNHjd10RVw"
        }
        ```

    - **Response**

        ```json
        {
            "type": "add_history",
            "results": "bSNHjd10RVw"
        }
        ```

3. Remove song from history

    - **Request**

        ```json
        {
            "type": "remove_history",
            "results": "bSNHjd10RVw"
        }
        ```

    - **Response**

        ```json
        {
            "type": "remove_history",
            "results": "bSNHjd10RVw"
        }
        ```

     - **Errors**

        - User not found / song not found

            ```json
            {
                "type": "remove_history",
                "results": "NONE"
            }
            ```

4. Clear history

    - **Request**

        ```json
        {
            "type": "clear_history"
        }
        ```

    - **Response**

        ```json
        {
            "type": "clear_history",
            "results": []
        }
        ```

    - **Errors**

        - User not found

            ```json
            {
                "type": "clear_history",
                "results": "NONE"
            }
            ```

5. Create playlist

    - **Request**

        ```json
        {
            "type": "create_playlist",
            "name": "..."
        }
        ```

    - **Response**

        ```json
        {
            "type": "create_playlist",
            "results": "..."
        }
        ```

6. Add song to playlist

    - **Request**

        ```json
        {
           "type": "add_playlist",
           "name": "...",
           "id": "..."
        }
        ```

     - **Response**

        ```json
        {
            "type": "add_playlist",
            "results": {
                "name": "...",
                "id": "..."
            }
        }
        ```

     - **Errors**

        - Playlist not found

            ```json
            {
               "type": "add_playlist",
               "results": "NONE"
            }
            ```

7. Remove a song from playlist

    - **Request**

        ```json
        {
           "type": "remove_playlist",
           "name": "...",
           "id": "..."
        }
        ```

    - **Response**

        ```json
        {
            "type": "remove_playlist",
            "results": {
                "name": "...",
                "id": "..."
            }
        }
        ```

    - **Errors**

        - Playlist not found / User not found / Song not found

            ```json
            {
               "type": "add_playlist",
               "results": "NONE"
            }
            ```

5. Delete playlist

    - **Request**

        ```json
        {
           "type": "delete_playlist",
           "name": "..."
        }
        ```

    - **Response**

        ```json
        {
            "type": "delete_playlist",
            "results": "..."
        }
        ```

    - **Errors**

        - Playlist not found / User not found

            ```json
            {
               "type": "add_playlist",
               "results": "NONE"
            }
