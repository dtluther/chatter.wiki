## Backend Routes
### `users`
* `GET api/users/:id` - returns a user
* `POST api/users/:id` - creates/logs in a user

### `session`
* `POST api/session` - login
* `DELETE api/session` - logout

### `sounds`
* Do not need a `GET api/sounds` because tracks are shown on User show page (`GET api/users/:id`)
* `GET api/sounds/:id` - returns a sound
* `POST api/sounds` - creates a sound
* `PATCH api/sounds/:id` - updates track info (only available to `current_user`)
* `DELETE api/sounds/:id` - deletes a track (only via `current_user`)

### `follows`
* `GET api/follows/:id` - returns a list of followees that follower follows
* `POST api/follows` - creates a follow
* `DELETE api/follows/:id` - deletes a track (only available to `current_user`)

### `likes`
* `GET api/likes/:sound_id` - returns a list of user ids that that like the sound
* `POST api/likes` - creates a follow
* `DELETE api/likes/:id` - deletes a like (only available to `current_user`)

 ---------

## Frontend Routes
* `/`
  * `LandingPage`
* `/login`
  * `SessionForm`
* `/signup`
  * SessionForm
* `/home`
  * `Home`
    * `SoundIndex`
* `/users/:username`
  * `UserProfile`
* `/sound/:id`
  * `SoundShow`
* `/sound/new` or `/make_noise` (create modal)
  * `SoundForm`
* `/sound/:sound_id/edit`
  * `SoundForm`

