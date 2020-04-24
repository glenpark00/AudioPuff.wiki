## HTML
- `GET / StaticPagesController#root`

## API Endpoints

### `users`
- `GET /api/users` - returns the user information, and also used for the User Search feature
- `GET /api/users/:id` - returns a specific users information
- `POST /api/users` - sign up
- `PATCH /api/users/:id` - edit profile information of a user

### `session`
- `POST /api/session` - log in
- `DELETE /api/session` - log out

### `songs`
- `GET /api/songs` - returns relevant songs (filtered by `data`/`params`)
- `GET /api/songs/:id` - returns specific song
- `POST /api/songs` - creates a new song
- `PATCH /api/songs/:id` - edit a song
- `DELETE /api/songs/:id` - remove a song

### `likes`
- `POST /api/songs/:song_id/likes` - like a song
- `DELETE /api/songs/:song_id/likes` - unlike a song

### `follows`
- `POST /api/users/:followee_id/follows` - follow a user
- `DELETE /api/users/:followee_id/follows` - unfollow a user

### `comments`
- `POST /api/songs/:song_id/comments` - create a new comment on a song
- `PATCH /api/songs/:song_id/comments/:id` - edit a comment
- `DELETE /api/songs/:song_id/comments/:id` - remove a comment