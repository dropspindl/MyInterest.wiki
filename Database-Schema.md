
### users
|  column name	| data type  	|   specs	|  notes 	| 
|---	|---	|---	|---	|
|   id	|   integer	|   	|   made automatically	| 
|   username	|  string 	|   	null:false, unique: true|  In pinterest they have separate username and firstname 	| 
|  password_digest	|string   	|   null:false	|   	| 
|  session_token|   string	|   null:false, unique:true	|   	| 
|  timestamp	|   	|   	|   	| 