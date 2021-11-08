# <ins> Data Schema Diagram </ins>

<img src='https://github.com/kchauntell/SoloProject-AdviseMe/blob/d3bea297000d9c8c79627b4c30f9b2b23cd0632c/Screen%20Shot%202021-11-08%20at%201.56.17%20PM.png'>

## Users Table
| column_name     	| column_type  	| constraints      	|
|-----------------	|--------------	|------------------	|
| id              	| int          	| PK, not null     	|
| user_name       	| varchar(50) 	| unique, not null 	|
| email           	| varchar(255) 	| unique, not null 	|
| hashed_password 	| varchar(255) 	| not null         	|

***

# Notebooks Table
| column_name     	| column_type  	| constraints      	|
|-----------------	|--------------	|------------------	|
| id              	| int          	| PK, not null     	|
| title          	| varchar(256)  | not null         	|
| notesId               | int           | not null              |
| genre         	| varchar(25) 	| not null 	|
| userId          	| int   	| not null 	|
| private       	| boolean 	| not null         	|

Foreign Key constraints: <br>
"Notebooks_userId_fkey" <br>
FOREIGN KEY ("userId") <br>
REFERENCES "Users"(id) <br>

Foreign Key constraints: <br>
"Notebooks_notesId_fkey" <br>
FOREIGN KEY ("notesId") <br>
REFERENCES "Notes"(id) <br>
***

## Notes Table 

| column_name     	| column_type  	| constraints      	|
|-----------------	|--------------	|------------------	|
| id              	| int          	| PK, not null     	|
| note          	| text  	| not null         	|
| userId        	| int    	| not null         	|
| noteBookId       	| int   	| not null 	|
| private           	| boolean 	| not null 	|

Foreign Key constraints: <br>
"Notes_userId_fkey" <br>
FOREIGN KEY ("userId") <br>
REFERENCES "Users"(id) <br>

Foreign Key constraints: <br>
"Notes_noteBookId_fkey" <br>
FOREIGN KEY ("noteBookId") <br>
REFERENCES "Notebooks"(id) <br>
***

##Advice Table

| column_name     	| column_type  	| constraints      	|
|-----------------	|--------------	|------------------	|
| id              	| int          	| PK, not null     	|
| advice         	| text  	| not null         	|
| userId        	| int   	| not null         	|
| notesId       	| int   	| not null 	|
| private        	| boolean 	| not null 	|

Foreign Key constraints: <br>
"Advice_userId_fkey" <br>
FOREIGN KEY ("userId") <br>
REFERENCES "Users"(id) <br>

Foreign Key constraints: <br>
"Advice_notesId_fkey" <br>
FOREIGN KEY ("notesId") <br>
REFERENCES "Notes"(id) <br>
