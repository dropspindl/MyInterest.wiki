
### `users`
|  column name	| data type  	|   specs	|  notes 	| 
|---	|---	|---	|---	|
|   id	        |   integer	|   	|   made automatically	| 
|   username	|  string 	|   	null:false, unique |  In pinterest they have separate username and firstname 	| 
|  password_digest	|string   	|   null:false	|   	| 
|  session_token|   string	|   add index, null:false, unique	|   	| 
|  timestamp	|   	|   	|   	| 


### `boards`
|   column name	| data type	|  specs	|  notes 	|   
|---	|---	|---	|---	|
|   id	        |   integer	|   	|   made automatically	| 
|  title 	|  string 	|  not null, unique	|   	|
|  creator 	|   integer	|  not null	|   user_id	| 
|  description 	|   string	|   	|  not particularly necessary 	|
|  privacy	|   boolean?	|   	|   BONUS	|


### `pins`
|   column name	| data type	|  specs	|  notes 	|   
|---	|---	|---	|---	|
|   id	        |   integer	|   	|   made automatically	|
| image_url  	| string  	| not null	|   MAY NOT NEED THIS	|
| title  	| string  	| not null  	|   	| 
| body  	|  text  	| 	|   	|
| link  	| string 	|   	|   outside link	|
| timestamp  	|   	|   	|   	|


### `board_follows`

|   column name	| data type	|  specs	|  notes 	|   
|---	|---	|---	|---	|
|   id	        |   integer	|   	|   made automatically	|
| board_id  	|integer	|  not null, add index 	|   	|
| user_id  	|integer   	| not null, add index  	|   	| 



### `user_follows`

|   column name	| data type	|  specs	|  notes 	|   
|---	|---	|---	|---	|
|   id	        |   integer	|   	|   made automatically	|
| follower_id  	| integer  	|   not null, add index	|  user_id 	|
| user_id  	| integer  	|   not null, add index	|  user_id for followed person	| 



