# Database Schema

## `users`
| column name 	| data type 	| details               	|
|:-----------:	|:---------:	|-----------------------	|
|      id     	|  integer  	| not null, primary key 	|
| username    	| string    	| not null              	|
| email       	| string    	| not null, unique      	|
| createdAt   	| datetime  	| not null              	|
| updateAt    	| datetime  	| not null              	|

## `coffees`
| column name 	| data type 	|        details        	|
|:-----------:	|:---------:	|:---------------------:	|
|      id     	|  integer  	| not null, primary key 	|
|    userId   	|  integer  	| not null, foreign key 	|
|     name    	|  varchar  	|        not null       	|
| description 	|    text   	|        not null       	|
|   imageUrl  	|  varchar  	|        not null       	|
|  createdAt  	|  datetime 	|        not null       	|
|  updatedAt  	|  datetime 	|        not null       	|
* `userId` references `users` table

## `checkins`
| column name 	| data type 	|        details        	|
|:-----------:	|:---------:	|:---------------------:	|
|      id     	|  integer  	| not null, primary key 	|
|    userId   	|  integer  	| not null, foreign key 	|
|   drinkId   	|  integer  	| not null, foreign key 	|
|   location   	|  varchar  	|        not null 	        |
|  createdAt  	|  datetime 	|        not null       	|
|  updatedAt  	|  datetime 	|        not null       	|
* `userId` references `users` table
* `drinkId` references `coffees` table

![database schema](https://res.cloudinary.com/dd1ndszow/image/upload/v1638989386/DB_Schema_211208_rsjpfy.png)