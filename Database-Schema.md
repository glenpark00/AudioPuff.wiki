## `users`
Column | Data Type | Details
--- | --- | ---
`id` | integer | not null, primary key
`profile_url` | string | not null, unique, indexed
`display_name` | string | not null
`email` | string | not null, unique, indexed
`profile_image_url` | string | not null, default value
`header_image_url`| string | not null, default value
`age` | integer | greater than or equal to 15
`gender` | string | not null
`password_digest` | string | not null
`session_token` | string | not null, unique, indexed
`first_name` | string | no constraints
`last_name` | string | no constraints
`city` | string | no constraints
`country` | string | no constraints
`bio` | text | no constraints
`created_at` | datetime | not null
`updated_at` | datetime | not null

## `songs`
Column | Data Type | Details
--- | --- | ---
`id` | integer | not null, primary key
`title` | string | not null
`description` | text | no constraints
`image_url` | string | not null, default value
`minutes` | integer | not null
`seconds` | integer | not null
`user_id` | integer | not null, indexed, foreign key
`created_at` | datetime | not null
`updated_at` | datetime | not null

- `user_id` references `users`

## `likes`
Column | Data Type | Details
--- | --- | ---
`id` | integer | not null, primary key
`user_id` | integer | not null, indexed, foreign key
`song_id` | integer | not null, indexed, foreign key
`created_at` | datetime | not null
`updated_at` | datetime | not null

- `user_id` references `users`
- `song_id` references songs
- Index on `[:song_id, :user_id]`, `unique: true`

## `follows`
Column | Data Type | Details
--- | --- | ---
`id` | integer | not null, primary key
`follower_id` | integer | not null, indexed, foreign key
`followee_id` | integer | not null, indexed, foreign key

- `follower_id` and `followee_id` both reference `users`
- Index on `[follower_id, followee_id]`, `unique: true`

## `comments`
Column | Data Type | Details
--- | --- | ---
`id` | integer | not null, primary key
`content` | text | not null
`minutes` | integer | not null
`seconds` | integer | not null 
`user_id` | integer | not null, indexed, foreign key
`song_id` | integer | not null, indexed, foreign key
`created_at` | datetime | not null
`updated_at` | datetime | not null

- `user_id` references `users`