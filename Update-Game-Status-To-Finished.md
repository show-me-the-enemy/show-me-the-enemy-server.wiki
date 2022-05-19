## URL  
|  <center>Method</center> |  <center>Path</center> |  <center>Description</center> |
|:--------:|:--------:|:--------:|
|<center>PUT</center> | <center>/api/games/{id}</center> |<center>Update game status of the given game id to finished</center>|

## HTTP Request 
### HEADER
```
Authorization: Bearer accessToken
```

## Response
### SUCCESS
#### Status Code (200)
```
{
    "statusCode": 200,
    "id": 1,
    "firstUsername": "gwangjin",
    "secondUsername": "hyunho",
    "status": "FINISHED"
}
```

### FAIL
#### Status Code (404)
#### Body
```
{
    "statusCode": 404,
    "message": "Game not found",
    "details": "uri=/api/games/1"
}
```