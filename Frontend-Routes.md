Our components are organized as follows:
- `Root`
    - `App`
        - `NavBar`
        - (main component goes here)
        - `Footer`

The following routes, defined in App, will render components between NavBar and Footer.

- `/`
    - Splash
- `/login`
    - `SessionForm`
- `/signup`
    - `SessionForm`
- `/discover`
    - `GenreIndex`
        - `GenreIndexItem`
            - `SongIndexItem`
- `/stream`
    - `RecommendedSongsIndex`
        - `SongStreamItem`
- `users/:userId`
    - `RecentSongsIndex`
        - `SongStreamItem`
- `users/:userId/popular-tracks`
    - `PopularSongsIndex`
        - `SongStreamItem`
- `users/:userId/tracks`
    - `SongIndex`
        - `SongIndexItem`
- `/songs/upload`
    - `SongForm`
- `/songs/:songId`
    - `SongShow`
- `/songs/:songId/edit`
    - `SongForm`