
### `users`
|  column name	| data type  	|   specs	|  notes 	| 
|---	|---	|---	|---	|
|   `id`	        |   integer	|   	|   made automatically	| 
|   `username`	|  string 	|   	null:false, unique |  	| 
|   `first_name`	|  string 	|   	null:false |  	| 
|   `last_name`	|  string 	|   	null:false |  	| 
|  `password_digest`	|string   	|   null:false	|   	| 
|  `session_token` |   string	|   add index, null:false, unique	|   	| 
|  `timestamp`	|   	|   	|   	| 

    * has many: boards (foreign key: creatorId)
    * has many: followers
    * has many: pins (foreign key: creatorId)
    * has many: board_follows 
    * has many: followed_boards through board_follows
    * has many: followed_users (foreign key: followed_id)



### `boards`
|   column name	| data type	|  specs	|  notes 	|   
|---	|---	|---	|---	|
|   `id`	        |   integer	|   	|   made automatically	| 
|  `title` 	|  string 	|  not null, unique	|   	|
|  `creator_id` 	|   integer	|  not null	|   user_id	| 
|  `description` 	|   string	|   	|  not particularly necessary 	|
|  `privacy`	|   boolean?	|   	|   BONUS	|

    * has many: pins through board_pins
    * has many: followers through board_follows
    * belongs to: user


### `pins`
|   column name	| data type	|  specs	|  notes 	|   
|---	|---	|---	|---	|
|   `id`	        |   integer	|   	|   made automatically	|
|   `creator_id`	        |   integer	|   	|   |
| `image_url`  	| string  	| not null	|   MAY NOT NEED THIS	|
| `title`  	| string  	| not null  	|   	| 
| `body`  	|  text  	| 	|   	|
| `link`  	| string 	|   	|   outside link	|
| `timestamp`  	|   	|   	|   	|

    * has many:  boards through board_pins
    * belongs to: creator


### `board_pins`

|   column name	| data type	|  specs	|  notes 	|   
|---	|---	|---	|---	|
|   `id`	        |   integer	|   	|   made automatically	|
| `board_id`  	|integer	|  not null, add index 	|   	|
| `pin_id`  	|integer   	| not null, add index  	|   	| 

    * belongs to: board
    * belongs to: pin


### `user_follows`

|   column name	| data type	|  specs	|  notes 	|   
|---	|---	|---	|---	|
|   `id`	        |   integer	|   	|   made automatically	|
| `follower_id`  	| integer  	|   not null, add index	|  user_id 	|
| `followed_user_id`  	| integer  	|   not null, add index	|  user_id for followed person	| 

    * belongs to: followed_user 
    * belongs to: follower


### BONUS `board_follows`

|   column name	| data type	|  specs	|  notes 	|   
|---	|---	|---	|---	|
|   `id`	        |   integer	|   	|   made automatically	|
| `board_id`  	|integer	|  not null, add index 	|   	|
| `user_id`  	|integer   	| not null, add index  	|   	| 




