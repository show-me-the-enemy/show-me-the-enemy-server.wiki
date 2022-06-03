## URL  
|  <center>Method</center> |  <center>Path</center> |  <center>Description</center> |
|:--------:|:--------:|:--------:|
|<center>GET</center> | <center>/api/users/lobby/{username}</center> |<center>get status in lobby</center>|

## Request 
### Header
```
Authorization: Bearer accessToken
```
Bearer와 accessToken 사이에 꼭 띄어쓰기 넣어주세요!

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
