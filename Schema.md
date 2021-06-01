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
| `name`           	|   string 	| not null, unique within `city` 	|  yes  	|
| `email`          	|   string  	| not null                       	|       	|
| `phone_no`       	|   string  	| not null                       	|       	|
| `street_address` 	|   string  	| not null                       	|       	|
| `city`           	|   string  	| not null                       	|  yes  	|
| `description`    	|    text   	|                                	|       	|
| `capacity`       	|  integer  	| not null                       	|       	|
| `cuisine`        	|   string  	| not null                       	|  yes  	|
| `owner_id`       	|  integer  	| not null, foreign key          	|  yes  	|
| `created_at`     	|  datetime 	| not null                       	|       	|
| `updated_at`     	|  datetime 	| not null                       	|       	|
- `has_many:` reservations, reviews
- `has_one:` schedule
- `belongs_to:` user via `owner_id`
## `reservation`
| column name     	| data type 	| validations                                	| index 	|
|-----------------	|:---------:	|--------------------------------------------	|:-----:	|
| `id`            	|  integer  	| not null, primary key                      	|       	|
| `time`          	|  datetime 	| not null                                   	|       	|
| `party_size`    	|  integer  	|                  not null                  	|       	|
| `user_id`       	|  integer  	| not null, foreign key                      	|  yes  	|
| `restaurant_id` 	|  integer  	| not null, foreign key, unique in `user_id` 	|  yes  	|
| `created_at`    	|  datetime 	| not null                                   	|       	|
| `updated_at`    	|  datetime 	| not null                                   	|       	|
- `belongs_to:` users, restaurants
- `has_one:` review
## `review`
| column name    	| data type 	| validations           	| index 	|
|----------------	|:---------:	|-----------------------	|:-----:	|
| `id`             	|  integer  	| not null, primary key 	|       	|
| `comment`        	|    text   	|                       	|       	|
| `filter_tags`    	|   string   	|                       	|       	|
| `food_ratings`   	|  integer  	| not null              	|       	|
| `service_ratings`   	|  integer  	| not null              	|       	|
| `ambience_ratings`   	|  integer  	| not null              	|       	|
| `value_ratings`   	|  integer  	| not null              	|       	|
| `reservation_id` 	|  integer  	| not null, foreign key 	|  yes  	|
| `created_at`     	|  datetime 	| not null              	|       	|
| `updated_at`     	|  datetime 	| not null              	|       	|
- `belongs_to:` user, restaurant, reservation
## `schedule`
| column name   | data type | validations           | index |
|---------------|:---------:|-----------------------|:-----:|
| schedule_id   |  integer  | not null, primary key |       |
| restaurant_id |  integer  | not null, foreign key |  yes  |
| monday        |   string  | not null              |       |
| mon_open      | time      |                       |       |
| mon_close     | time      |                       |       |
| tuesday       | string    | not null              |       |
| tue_open      | time      |                       |       |
| tue_close     | time      |                       |       |
| wednesday     | string    | not null              |       |
| wed_open      | time      |                       |       |
| wed_close     | time      |                       |       |
| thursday      | string    | not null              |       |
| thu_open      | time      |                       |       |
| thu_close     | time      |                       |       |
| friday        | string    | not null              |       |
| fri_open      | time      |                       |       |
| fri_close     | time      |                       |       |
| saturday      | string    | not null              |       |
| sat_open      | time      |                       |       |
| sat_close     | time      |                       |       |
| sunday        | string    | not null              |       |
| sun_open      | time      |                       |       |
| sun_close     | time      |                       |       |
- `belongs_to`: restaurant

