# <ins> Data Schema Diagram </ins>

<img src='https://github.com/kchauntell/SoloProject-AdviseMe/blob/369fe3fb05f404ebbe98228c03d063d29c54d12f/Screen%20Shot%202021-11-08%20at%2010.46.01%20AM.png'>

## Users Table
| column_name     	| column_type  	| constraints      	|
|-----------------	|--------------	|------------------	|
| id              	| int          	| PK, not null     	|
| user_name       	| varchar(100) 	| unique, not null 	|
| email           	| varchar(255) 	| unique, not null 	|
| hashed_password 	| varchar(255) 	| not null         	|

***

# Note Books Table

# Notes Table 

# Advice Table
