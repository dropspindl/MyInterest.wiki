## html 

* `GET / StaticPagesController#root` 

## API Endpoints 

### `users`

* `GET /api/users/:username` get info for profile page (but on pinterest it's just pinterest/:username ?)
*  `POST /api/users` sign up 

### `session` 

* `POST /api/session` sign in 
* `DELETE /api/session` sign out

### `boards` 

* `GET /api/:username/boards` show all the users boards
* `POST api/:username/boards` create a board
* `GET api/:username/:board_title` show a single board 
* `PATCH api/:username/:board_title` edit a single board 
* `DELETE api/:username/:board_title` delete a single board 


### `pins`

* `GET /api/pin/:pin_id` show an individual pin
* `POST /api/pin/:pin_id` create an individual pin
* `PATCH /api/pin/:pin_id` edit an individual pin
* `DELETE /api/pin/:pin_id` delete an individual pin

Do joins tables get routes??