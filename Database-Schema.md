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
|     name    	|   string  	|        not null       	|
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
|   drinkId   	|   string  	| not null, foreign key 	|
|  createdAt  	|  datetime 	|        not null       	|
|  updatedAt  	|  datetime 	|        not null       	|
* `userId` references `users` table
* `drinkId` references `coffeess` table

![database schema](https://i.imgur.com/Ukxqcyx.png)