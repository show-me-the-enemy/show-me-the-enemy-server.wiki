## URL  
|  <center>Method</center> |  <center>Path</center> |  <center>Description</center> |
|:--------:|:--------:|:--------:|
|<center>GET</center> | <center>/api/users/lobby/{id}</center> |<center>get status in lobby</center>|

## Request 
### Header
```
Content-Type: application/json
```
## Response
### SUCCESS
#### Status Code (201)
#### Body
```
{
    "statusCode": 201,
    "username": "gwangjin",
    "maxRound": 10,
    "crystal": 1000,
    "numWins": 15;
}
```
