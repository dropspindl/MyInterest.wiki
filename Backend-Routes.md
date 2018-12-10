## html 

* `GET / StaticPagesController#root` 

## API Endpoints 

### `users`

* `GET /api/:username` (??? profile page)
*  `POST /api/users` sign up 

### `session` 

* `POST /api/session` sign in 
* `DELETE /api/session` sign out

### `boards` 

* `GET /api/:username/boards` show all the users boards
* `POST api/:username/boards` create a board
* `GET api/:username/:board_title` show a single board 
* `PATCH api/:username/:board_title` show a single board 

### `pins`

* `GET /api/pin/:pin_id` show an individual pin
* `PATCH /api/pin/:pin_id` edit an individual pin

