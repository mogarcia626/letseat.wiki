# Postgres Database Schema
## `user`
| column name       	| data type 	| validations           	| index 	|
|-------------------	|:---------:	|-----------------------	|:-----:	|
| `id`              	|  integer  	| not null, primary key 	|       	|
| `first_name`      	|   string  	| not null              	|       	|
| `last_name`       	|   string  	| not null              	|       	|
| `email`           	|   string  	| not null, unique      	|  yes  	|
| `phone_no`        	|   string  	| not null              	|       	|
| `password_digest` 	|   string  	| not null              	|       	|
| `session_token`   	|   string  	| not null, unique      	|  yes  	|
| `created_at`      	|  datetime 	| not null              	|       	|
| `updated_at`      	|  datetime 	| not null              	|       	|
- `has_many:` reservations, reviews, restaurants
## `restaurant`
| column name      	| data type 	| validations                    	| index 	|
|------------------	|:---------:	|--------------------------------	|:-----:	|
| `id`             	|  integer  	| not null, primary key          	|       	|
| `name`           	|  datetime 	| not null, unique within `city` 	|  yes  	|
| `email`          	|  integer  	| not null, unique               	|       	|
| `phone_no`       	|   string  	| not null                       	|       	|
| `street_address` 	|  integer  	| not null                       	|       	|
| `city`           	|   string  	| not null                       	|  yes  	|
| `description`    	|    text   	|                                	|       	|
| `capacity`       	|  integer  	| not null                       	|       	|
| `cuisine`        	|   string  	| not null                       	|       	|
| `tags`           	|   array   	|                                	|       	|
| `menu`           	|   array   	|                                	|       	|
| `schedule`       	|    hash   	|                                	|       	|
| `owner_id`       	|  integer  	| not null, foreign key          	|  yes  	|
| `created_at`     	|  datetime 	| not null                       	|       	|
| `updated_at`     	|  datetime 	| not null                       	|       	|
- `has_many:` reservations, reviews
- `belongs_to:` user via `owner_id`
## `reservation`
| column name     	| data type 	| validations                                	| index 	|
|-----------------	|:---------:	|--------------------------------------------	|:-----:	|
| `id`            	|  integer  	| not null, primary key                      	|       	|
| `time`          	|  datetime 	| not null                                   	|       	|
| `party_size`    	|  integer  	|                  not null                  	|       	|
| `user_id`       	|  integer  	| not null, foreign key                      	|  yes  	|
| `restuarant_id` 	|  integer  	| not null, foreign key, unique in `user_id` 	|  yes  	|
| `created_at`    	|  datetime 	| not null                                   	|       	|
| `updated_at`    	|  datetime 	| not null                                   	|       	|
- `belongs_to:` users, restaurants
- `has_one:` review
## `review`
| column name    	| data type 	| validations           	| index 	|
|----------------	|:---------:	|-----------------------	|:-----:	|
| `id`             	|  integer  	| not null, primary key 	|       	|
| `comment`        	|    text   	|                       	|       	|
| `filter_tags`    	|   array   	|                       	|       	|
| `star_ratings`   	|   array   	| not null              	|       	|
| `user_id`        	|  integer  	| not null, foreign key 	|  yes  	|
| `restuarant_id`  	|  integer  	| not null, foreign key 	|  yes  	|
| `reservation_id` 	|  integer  	| not null, foreign key 	|  yes  	|
| `created_at`     	|  datetime 	| not null              	|       	|
| `updated_at`     	|  datetime 	| not null              	|       	|
- `belongs_to:` user, restaurant, reservation

