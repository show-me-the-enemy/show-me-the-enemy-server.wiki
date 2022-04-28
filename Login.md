## URL  
|  <center>Method</center> |  <center>Path</center> |  <center>Description</center> |
|:--------:|:--------:|:--------:|
|<center>POST</center> | <center>/api/auth/register</center> |<center>sign up</center>|

## Request 
### Header
```
Content-Type: application/x-www-form-urlencoded
```
### Body 
|  <center>Variable</center> |  <center>Data Type</center> |  <center>Description</center> |
|:--------:|:--------:|:--------:|
|<center>username</center> | <center>STRING</center> |<center>username</center>|
|<center>password</center> | <center>STRING</center> |<center>password</center>|
```
{
    "username": "gwangjin",
    "password": "1234",
}
```
## Response
### SUCCESS
#### Status Code (201)
#### Body
```
{
    "message": "gwangjin is logged in correct",
    "accessToken": "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJzdWIiOiJnd2FuZ2ppbiIsImlzcyI6Imh0dHA6Ly9sb2NhbGhvc3Q6ODA4MC9hcGkvYXV0aC9sb2dpbiIsImV4cCI6MTY1MTE1MjA1Mn0.pRs4GA1kB1kdZZwJ-Y1TPC3A3U9Vi1YAfGRMTp5GsWE",
    "refreshToken": "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJzdWIiOiJnd2FuZ2ppbiIsImlzcyI6Imh0dHA6Ly9sb2NhbGhvc3Q6ODA4MC9hcGkvYXV0aC9sb2dpbiIsImV4cCI6MTY1MTE1MzI1Mn0.WqSfRpRie5dAtTSbBSUpHroE3CE0fiNbWKlGC92Eukg"
}
```
### FAIL
#### Status Code (400)
#### Body
```
{
    "timestamp": [
        2022,
        4,
        28,
        23,
        43,
        30,
        652682000
    ],
    "message": "Invalid username or password",
    "details": "/api/auth/login"
}
```

