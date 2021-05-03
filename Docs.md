
# Note
All authenticated requests must have a `token` in their header, this will not be included in the parameters!
Every API call will return *status code 402* if the token is not present or you have insufficient permissions for the operation you are trying to do. 

# Without authentication
## /login
__Method:__ POST 

__Description__: Get a token from the user's credentials (tokens expire after 2 hours)  

__Parameters:__  
| Header   | Type   | Description             | 
|----------|--------|-------------------------|
| username | String | plain-text username     |
| password | String | SHA-512 hashed password |

__Return type:__  
```json
{
	"response": "<token>"
}
```

## /logout
__Method:__ POST 

__Description__: Invalidate a user's token 

__Parameters:__ 
| Header | Type   | Description  |
|--------|--------|--------------|
| token  | String | user's token |

__Return type:__ It's always the same. 
```json
{
	"response": "Ok"
}
```

## *Temporary:* /register
__Method:__ POST 

__Description:__ Register a *student* new account 

__Parameters:__ 
| Header   | Type   | Description                    |
|----------|--------|--------------------------------|
| username | String | username for the new account   |
| password | String | SHA-512 hashed user's password |
| name     | String | user's full name               |

__Return type:__ 
```json
{
	"response": {
		"id": "<new user's id>",
		"username": "<new user's username>",
		"password": "<new user-s hashed password>",
		"name": "<new user's full name>",
		"isTeacher": "false"
	}
}
```

# Teacher only:

## /api/admin/student
__Method__: PUT 

__Description:__ Create a new *student* account 

__Parameters:__  
| Header   | Type   | Description                    |   
|----------|--------|--------------------------------|
| username | String | username for the new account   |
| password | String | SHA-512 hashed user's password |
| name     | String | user's full name               |

__Return type:__ 
```json
{
	"response": {
		"id": "<new user's id>",
		"username": "<new user's username>",
		"password": "<new user-s hashed password>",
		"name": "<new user's full name>",
		"isTeacher": "false"
	}
}
```

## /api/admin/student
__Method:__ DELETE 

__Description:__ Delete a student's account 

__Parameters:__ 
| Query parameter | Type | Description                           |
|-----------------|------|---------------------------------------|
| userId          | Long | userId of the user you want to delete |

__Return type on success:__  
```json
{
	"response": "Ok"
}
```
__Return type if the `userId` isn't a student's `userId` or the `userId` doesn't exist:__ 
```json
{
	"response": "No such user"
}
``` 
*Status code 404*

## /api/admin/student
__Method:__ PATCH 

__Description:__ Change a student's password 

__Parameters:__ 
| Query parameter | Type   | Description                                           |
|-----------------|--------|-------------------------------------------------------|
| userId          | Long   | userId of the user of which password you are changing |
| newPassword     | String | SHA-512 hashed new password                           | 

__Return type on success:__ 
```json
{
	"response": {
		"id": "<userId>",
		"username": "<user's username>",
		"password": "<user-s hashed new password>",
		"name": "<user's full name>",
		"isTeacher": "false"
	}
}
``` 

__Return type if the `userId` isn't a student's `userId` or the `userId` doesn't exist:__ 
```json
{
	"response": "No such user"
}
``` 
*Status code 404*

## /api/admin/teacher
__Method__: PUT 

__Description:__ Create a new *teacher* account 

__Parameters:__  
| Header   | Type   | Description                    |   
|----------|--------|--------------------------------|
| username | String | username for the new account   |
| password | String | SHA-512 hashed user's password |
| name     | String | user's full name               | 

__Return type:__ 
```json
{
	"response": {
		"id": "<new user's id>",
		"username": "<new user's username>",
		"password": "<new user-s hashed password>",
		"name": "<new user's full name>",
		"isTeacher": "true"
	}
}
``` 

## /api/admin/teacher
__Method:__ DELETE 

__Description:__ Delete a teacher's account 

__Parameters:__ 
| Query parameter | Type | Description                           |
|-----------------|------|---------------------------------------|
| userId          | Long | userId of the user you want to delete | 

__Return type on success:__ 
```json
{
	"response": "Ok"
}
``` 
__Return type if the `userId` isn't a teacher's `userId` or the `userId` doesn't exist:__ 
```json
{
	"response": "No such user"
}
``` 
*Status code 404*

## /api/admin/teacher
__Method:__ PATCH 

__Description:__ Change a teacher's password 

__Parameters:__ 
| Query parameter | Type   | Description                                           |
|-----------------|--------|-------------------------------------------------------|
| userId          | Long   | userId of the user of which password you are changing |
| newPassword     | String | SHA-512 hashed new password                           | 

__Return type on success:__ 
```json
{
	"response": {
		"id": "<userId>",
		"username": "<user's username>",
		"password": "<user-s hashed new password>",
		"name": "<user's full name>",
		"isTeacher": "true"
	}
}
``` 

__Return type if the `userId` isn't a teacher's `userId` or the `userId` doesn't exist:__ 
```json
{
	"response": "No such user"
}
``` 
*Status code 404* 

## /api/homework
__Method:__ PUT 

__Description:__ Create new homework 

__Parameters:__ 
| JSON body | Type                     | Description                                 |
|-----------|--------------------------|---------------------------------------------|
| classId   | Long                     | classId of the class the homework is for    |
| title     | String                   | title of the homework                       |
| text      | String                   | markdown text of the homework               |
| due       | Date (dd-MM-yy HH:mm:ss) | due date for this homework                  |
| fromDate  | Date (dd-MM-yy HH:mm:ss) | date from which this homework can be opened | 

__Return type:__ 
```json
{
	"response": {
		"id": "<new homework's id>",
		"clazz": {
			"id": "<classId>",
			"name": "<name of the class this homework is for>"	
		},
		"title": "<new homework's title>",
		"text": "<new homework's markdown text>",
		"due": "<due>",
		"fromDate": "<fromDate>"
	}
}
``` 

## /api/homework
__Method:__ DELETE 

__Description:__ Delete homework 

__Parameters:__ 
| Query parameter | Type                     | Description                                   |
|-----------------|--------------------------|-----------------------------------------------|
| homeworkId      | Long                     | homeworkId of the homework you want to delete | 

__Return type:__ 
```json
{
	"response": "Ok"
}
``` 

## /api/homework
__Method:__ PATCH 

__Description:__ Edit homework 

__Parameters:__ 
| JSON body  | Type                     | Description                                              |
|------------|--------------------------|----------------------------------------------------------|
| homeworkId | Long                     | id of the homework you want to edit                      |
| classId    | Long                     | new (or old) id of the class this homework is for        |
| title      | String                   | new (or old) title of the homework                       |
| text       | String                   | new (or old) markdown text of the homework               |
| due        | Date (dd-MM-yy HH:mm:ss) | new (or old) due date for this homework                  |
| fromDate   | Date (dd-MM-yy HH:mm:ss) | new (or old) date from which this homework can be opened | 

__Return type:__ 
```json
{
	"response": {
		"id": "<edited homework's id>",
		"clazz": {
			"id": "<new classId>",
			"name": "<name of the class this homework is for>"	
		},
		"title": "<edited homework's new title>",
		"text": "<edited homework's new markdown text>",
		"due": "<edited homework's new due date>",
		"fromDate": "<edited homework's new from date>"
	}
}
``` 

# Request for everyone! (authenticated)
## /api/file/upload
__Method:__ POST 

__Description:__ Upload a file to the server (when turning in homework or when assigning homework) 

__Parameters:__ 
| JSON body  | Type                     | Description                                              |
|------------|--------------------------|----------------------------------------------------------|
| filename   | String                   | name of the file                                         |
| data       | ByteArray                | raw byte data of the file                                | 

__Return type:__ 
```json
{
	"response": {
		"id": "<new file's id>",
		"name": "<new file's name>"
		"path": "<new file's local path on the server (this is probably irrelevant for you)>"
	}
}
``` 

## /api/file/download
__Method:__ GET 

__Description:__ Download a file from the server 

__Parameters:__ 
| Query parameter | Type                     | Description                                                |
|-------------------|--------------------------|----------------------------------------------------------|
| fileId            | Long                     | id of the file you want to download                      | 

__Return type:__ Literally the file 

## /api/homework/class
__Method:__ GET 

__Description:__ Get all homework for a class 

__Parameters:__ 
| Query parameter | Type                     | Description                                                |
|-------------------|--------------------------|----------------------------------------------------------|
| classId           | Long                     | id of the class of which homework you want               |  

__Return type:__  
```json
{
	"response": [
		{
			"id": "<some homework's id>",
			"clazz": {
				"id": "<classId of the class this homework is for>",
				"name": "<name of the class this homework is for>"	
			},
			"title": "<this homework's title>",
			"text": "<this homework's markdown text>",
			"due": "<this homework's due date>",
			"fromDate": "<this homework's from date>"
		},
		...
	]
}
``` 

## /api/homework/date
__Method:__ GET 

__Description:__ Get all homework that can be opened and turned in at a given date 

__Parameters:__ 
| Query parameter  | Type                     | Description                                              |
|------------------|--------------------------|----------------------------------------------------------|
| classId          | Long                     | id of the class of which homework you want               |
| date             | Date (dd-MM-yy)          | the date????                                             | 

__Return type:__  
```json
{
	"response": [
		{
			"id": "<some homework's id>",
			"clazz": {
				"id": "<classId of the class this homework is for>",
				"name": "<name of the class this homework is for>"	
			},
			"title": "<some homework's title>",
			"text": "<some homework's markdown text>",
			"due": "<some homework's due date>",
			"fromDate": "<some homework's from date>"
		},
		...
	]
}
``` 

## /api/search/class
__Method:__ GET 

__Description:__ Get all classes that have a substring  in their name 

__Parameters:__ 
| Query parameters | Type   | Description                          |
|------------------|--------|--------------------------------------|
| query            | String | the substring you want to search for | 

__Return type:__  
```json
{
	"response": [
		{
			"id": "<some class's id>",
			"name": "<some class's name>"
		},
		...
	]
}
``` 

## /api/search/homework/title
__Method:__ GET 

__Description:__ Get all homework that have a substring in their title 

__Parameters:__ 
| Query parameters | Type   | Description                          |
|------------------|--------|--------------------------------------|
| query            | String | the substring you want to search for | 

__Return type:__  
```json
{
	"response": [
		{
			"id": "<some homework's id>",
			"clazz": {
				"id": "<classId of the class this homework is for>",
				"name": "<name of the class this homework is for>"	
			},
			"title": "<some homework's title>",
			"text": "<some homework's markdown text>",
			"due": "<some homework's due date>",
			"fromDate": "<some homework's from date>"
		},
		...
	]
}
``` 

## /api/search/homework/title
__Method:__ GET 

__Description:__ Get all homework that have a substring in their text 

__Parameters:__ 
| Query parameters | Type   | Description                          |
|------------------|--------|--------------------------------------|
| query            | String | the substring you want to search for | 

__Return type:__ 
```json
{
	"response": [
		{
			"id": "<some homework's id>",
			"clazz": {
				"id": "<classId of the class this homework is for>",
				"name": "<name of the class this homework is for>"	
			},
			"title": "<some homework's title>",
			"text": "<some homework's markdown text>",
			"due": "<some homework's due date>",
			"fromDate": "<some homework's from date>"
		},
		...
	]
}
``` 

## /api/search/homework/any
__Method:__ GET 

__Description:__ Get all homework that have a substring in their text or title 

__Parameters:__ 
| Query parameters | Type   | Description                          |
|------------------|--------|--------------------------------------|
| query            | String | the substring you want to search for |

__Return type:__  
```json
{
	"response": [
		{
			"id": "<some homework's id>",
			"clazz": {
				"id": "<classId of the class this homework is for>",
				"name": "<name of the class this homework is for>"	
			},
			"title": "<some homework's title>",
			"text": "<some homework's markdown text>",
			"due": "<some homework's due date>",
			"fromDate": "<some homework's from date>"
		},
		...
	]
}
``` 

## /api/search/user
__Method:__ GET 

__Description:__ Get all users that have a substring in their name 

__Parameters:__ 
| Query parameters | Type   | Description                          |
|------------------|--------|--------------------------------------|
| query            | String | the substring you want to search for | 

__Return type:__ *a list of userIds of users that have your substring in their name* 
```json
{
	"response": [1, 2, 3, ...]
}
``` 