# <ins> Data Schema Diagram </ins>

<img src='https://github.com/kchauntell/SoloProject-AdviseMe/blob/369fe3fb05f404ebbe98228c03d063d29c54d12f/Screen%20Shot%202021-11-08%20at%2010.46.01%20AM.png'>

## Users Table
| column_name     	| column_type  	| constraints      	|
|-----------------	|--------------	|------------------	|
| id              	| int          	| PK, not null     	|
| user_name       	| varchar(50) 	| unique, not null 	|
| email           	| varchar(255) 	| unique, not null 	|
| hashed_password 	| varchar(255) 	| not null         	|

***

# noteBooks Table
## Users Table
| column_name     	| column_type  	| constraints      	|
|-----------------	|--------------	|------------------	|
| id              	| int          	| PK, not null     	|
| title          	| varchar(256)  | not null         	|
| notesId               | int           | not null              |
| genre         	| varchar(25) 	| not null 	|
| userId          	| int   	| not null 	|
| private       	| boolean 	| not null         	|

***

# Notes Table 
## Users Table
| column_name     	| column_type  	| constraints      	|
|-----------------	|--------------	|------------------	|
| id              	| int          	| PK, not null     	|
| note          	| text  	| not null         	|
| userId        	| int    	| not null         	|
| noteBookId       	| int   	| not null 	|
| private           	| boolean 	| not null 	|

***

# Advice Table
