# Postgres Database Schema
## `user`
|   column name   	| data type 	| validations               	|
|:---------------:	|:---------:	|---------------------------	|
| id              	|  integer  	| not null, primary key     	|
| first_name      	|   string  	| not null                  	|
| last_name       	|   string  	| not null                  	|
| email           	|   string  	| not null, indexed, unique 	|
| phone_number    	| string    	| not null                  	|
| password_digest 	|   string  	| not null                  	|
| session_token   	|   string  	| not null, indexed, unique 	|
| created_at      	|  datetime 	| not null                  	|
| updated_at      	|  datetime 	| not null                  	|
- index on `email, unique: true
- index on `session_token, unique: true
- `has_many:` reservations, reviews, restaurants
## `restaurant`
|   column name   	| data type 	| validations                       	|
|:---------------:	|:---------:	|-----------------------------------	|
| id              	|  integer  	| not null, primary key             	|
| Name            	|   string  	| not null, indexed, unique in city 	|
| email           	|   string  	| not, null, indexed, unique        	|
| phone_number    	|   string  	|                                   	|
| street_address  	| string    	| not null                          	|
| city            	|   string  	| not null, indexed                 	|
| description     	| text      	|                                   	|
| capacity        	| integer   	| not null                          	|
| cuisine         	| string    	| not null                          	|
| tags            	| array     	|                                   	|
| menu items      	| array     	|                                   	|
| schedule        	| hash     	| not null                          	|
| owner_id        	| integer     	| not null, indexed, foreign key       	|
| created_at      	|  datetime 	| not null                          	|
| updated_at      	| datetime  	| not null                          	|
- index on `name, unique within the scope of city`
- index on `email, unique: true
- index on `owner_id`
- `has_many:` reservations, reviews
- `belongs_to:` user via `owner_id`
## `reservation`
|  column name  	| data type 	| validations                                       	|
|:-------------:	|:---------:	|---------------------------------------------------	|
| id            	|  integer  	| not null, primary key                             	|
| time          	|  datetime 	| not null                                          	|
| party_size    	|  integer  	| not null                                          	|
| user_id       	|  integer  	| not null, foreign key, indexed                    	|
| restaurant_id 	| integer   	| not null, foreign key, indexed, unique in user_id 	|
| created_at    	| datetime  	| not null                                          	|
| updated_at    	| datetime  	| not null                                          	|
- index on `restaurant_id`
- index on `user_id, unique within scope of restaurant_id & time`
- `belongs_to:` users, restaurants
- `has_one:` review
## `review`
| column name    	| data type 	| validations           	| index 	|
|----------------	|:---------:	|-----------------------	|:-----:	|
| id             	|  integer  	| not null, primary key 	|       	|
| comment        	|    text   	|                       	|       	|
| filter_tags    	|   array   	|                       	|       	|
| star_ratings   	|   array   	| not null              	|       	|
| user_id        	|  integer  	| not null, foreign key 	|  yes  	|
| restuarant_id  	|  integer  	| not null, foreign key 	|  yes  	|
| reservation_id 	|  integer  	| not null, foreign key 	|  yes  	|
| created_at     	|  datetime 	| not null              	|       	|
| updated_at     	|  datetime 	| not null              	|       	|
- `belongs_to:` user, restaurant, reservation

