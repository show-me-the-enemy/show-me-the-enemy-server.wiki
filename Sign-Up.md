# SIGN UP
## URL  
|  <center>Method</center> |  <center>Path</center> |  <center>Description</center> |
|:--------:|:--------:|:--------:|
|<center>POST</center> | <center>/api/auth/register</center> |<center>sign up</center>|

## Request 
### Header
```
Content-Type: application/json
```
### Body 
|  <center>Variable</center> |  <center>Data Type</center> |  <center>Description</center> |
|:--------:|:--------:|:--------:|
|<center>username</center> | <center>STRING</center> |<center>username</center>|
|<center>password</center> | <center>STRING</center> |<center>password</center>|
|<center>matchingPassword</center> | <center>STRING</center> |<center>matchingPassword</center>|
```
{
    "username": "gwangjin",
    "password": "1234",
    "matchingPassword": "1234"
}
```
## Response
### Body 
SUCCESS  
```
{
   "username": "gwangjin",
}
```
FAIL
```
{
    "timestamp": "2022-04-28T21:58:42.536239",
    "message": "The passwords do not match",
    "details": "uri=/api/auth/register"
}
```
```
{
    "timestamp": "2022-04-28T22:00:41.915841",
    "message": "Username already exists",
    "details": "uri=/api/auth/register"
}
```

