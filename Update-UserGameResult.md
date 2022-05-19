## URL  
|  <center>Method</center> |  <center>Path</center> |  <center>Description</center> |
|:--------:|:--------:|:--------:|
|<center>PUT</center> | <center>/api/users</center> |<center>Update user information after game ends</center>|

## HTTP Request 
### HEADER
```
Content-Type: application/json
Authorization: Bearer accessToken
```
### BODY
|  <center>Variable</center> |  <center>Data Type</center> |  <center>Description</center> |
|:--------:|:--------:|:--------:|
|<center>gameId</center> | <center>Long</center> |<center>GameId</center>|
|<center>username</center> | <center>String</center> |<center>Username</center>|
|<center>numRound</center> | <center>Integer</center> |<center>Number of rounds played by the player</center>|
|<center>crystal</center> | <center>Integer</center> |<center>Rewards from the game</center>|
|<center>won</center> | <center>Boolean</center> |<center>Player wins or loses</center>|
```
{
  "gameId": "1",
  "username": "gwangjin",
  "numRound": "5",
  "crystal": "1500",
  "won": "true"
}
```
## Response
### SUCCESS
#### Status Code (200)
#### Body
```
{
    "statusCode": 200,
    "username": "gwangjin",
    "maxRound": 5,
    "crystal": 1500,
    "numWins": 1
}
```
### FAIL
#### Status Code (400)
#### Body
```
{
    "statusCode": 404,
    "message": "Game not found",
    "details": "uri=/api/users"
}
```

참고
- 현재 유저의 최대 라운드 수보다 라운드가 적으면 갱신되지 않는다.
- 승자만 crystal이 더해진다. (바꿀 수도 있다)