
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
|  title 	|  string 	|   null:false, unique:true	|   	|
|  creator 	|   integer	|   null: false	|   user_id	| 
|  description 	|   string	|   	|  not particularly necessary 	|
|  privacy	|   boolean?	|   	|   BONUS	|


### `pins`
|   column name	| data type	|  specs	|  notes 	|   
|---	|---	|---	|---	|
| image_url  	| string  	| not null	|   MAY NOT NEED THIS	|
| title  	| string  	| not null  	|   	| 
| body  	|  text  	| 	|   	|
| link  	| string 	|   	|   outside link	|
| timestamp  	|   	|   	|   	|


### `board_follows`
(joins table)
|   column name	| data type	|  specs	|  notes 	|   
|---	|---	|---	|---	|
| board_id  	|integer	|  not null, add index 	|   	|
| user_id  	|integer   	| not null, add index  	|   	| 



### `user_follows`
(joins table)
|   column name	| data type	|  specs	|  notes 	|   
|---	|---	|---	|---	|
| follower_id  	| integer  	|   not null, add index	|  user_id 	|
| user_id  	| integer  	|   not null, add index	|  user_id for followed person	| 




### boards
|   column name	| data type	|  specs	|  notes 	|   
|---	|---	|---	|---	|
|   	|   	|   	|   	|
|   	|   	|   	|   	| 
|   	|   	|   	|   	|




### boards
|   column name	| data type	|  specs	|  notes 	|   
|---	|---	|---	|---	|
|   	|   	|   	|   	|
|   	|   	|   	|   	| 
|   	|   	|   	|   	|