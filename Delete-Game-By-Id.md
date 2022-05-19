## URL  
|  <center>Method</center> |  <center>Path</center> |  <center>Description</center> |
|:--------:|:--------:|:--------:|
|<center>DELETE</center> | <center>/api/games/{id}</center> |<center>Delete game by given id</center>|

## Request 
### HEADER
```
Authorization: Bearer accessToken
```

## Response
### SUCCESS
#### Status Code (201)
#### Body
```
{
    "statusCode": 201,
    "id": 1,
    "firstUsername": "gwangjin",
    "secondUsername": "hyunho",
    "status": "IN_PROGRESS"
}
```
### FAIL
#### Status Code (404)
#### Body
```
{
    "statusCode": 404,
    "message": "Game not found",
    "details": "uri=/api/games/connect/random/hyunho"
}
```

