## URL  
|  <center>Method</center> |  <center>Path</center> |  <center>Description</center> |
|:--------:|:--------:|:--------:|
|<center>PUT</center> | <center>/api/users</center> |<center>Update user information after game ends</center>|

## HTTP Request 
### HEADER
```
Content-Type: application/json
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
  "won": "win"
}
```
## Response
### SUCCESS
#### Status Code (201)
#### Body
```
{
    "statusCode": 201,
    "message": "gwangjin is logged in correct",
    "accessToken": "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJzdWIiOiJnd2FuZ2ppbiIsImlzcyI6Imh0dHA6Ly9sb2NhbGhvc3Q6ODA4MC9hcGkvYXV0aC9sb2dpbiIsImV4cCI6MTY1MTE1ODk4N30.-09kY9a25lm8d8XSB9eGvsUYSM6vMVvur6etXX86CMc",
    "refreshToken": "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJzdWIiOiJnd2FuZ2ppbiIsImlzcyI6Imh0dHA6Ly9sb2NhbGhvc3Q6ODA4MC9hcGkvYXV0aC9sb2dpbiIsImV4cCI6MTY1MTE2MDE4N30.-BOAnh87pGKakN0mGwD0n-MlUfM2nIYzMPPP92-QRMc"
}
```
### FAIL
#### Status Code (400)
#### Body
```
{
    "statusCode": 400,
    "message": "Invalid username or password",
    "details": "/api/auth/login"
}
```

