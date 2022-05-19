## URL  
|  <center>Method</center> |  <center>Path</center> |  <center>Description</center> |
|:--------:|:--------:|:--------:|
|<center>DELETE</center> | <center>/api/games/{id}</center> |<center>Delete game by given id</center>|

## HTTP Request 
### HEADER
```
Authorization: Bearer accessToken
```

## Response
### SUCCESS
#### Status Code (200)

### FAIL
#### Status Code (403)
#### Body
```
{
    "error_message": "Request processing failed; nested exception is org.springframework.dao.EmptyResultDataAccessException: No class com.mse.showmetheenemyserver.domain.Game entity with id 1 exists!"
}
```

