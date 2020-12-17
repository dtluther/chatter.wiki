## Frontend Routes
* `/`
* `/login`
* `/signup`
* `/home`
* `/users/:username`
* `/sound/:id`
* `/make_noise` (create modal)

 ---------

## Backend Routes
### `users`
* `GET api/users/:id` - returns a user
* `POST api/users/:id` - creates/logs in a user

### `sounds`
* Do not need a `GET api/sounds` because tracks are shown on User show page (`GET api/users/:id`)
* `GET api/sounds/:id` - returns a sound
* `POST api/sounds` - creates a sound
* `PATCH api/sounds/:id` - updates track info (only available to `current_user`)
* `DELETE api/sounds/:id` - deletes a track (only via `current_user`)

### `follows`
* `GET api/comments/:id` - returns a comments
* `POST api/comments` - posts a comment
* `DELETE api/tracks/:id` - deletes a track (only available to `current_user`)
