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
|  <center>Variable</center> |  <center>Data Type</center> |  <center>Description</center> | |  <center>Validation</center> |
|:--------:|:--------:|:--------:|:--------:|
|<center>username</center> | <center>STRING</center> |<center>username</center>| |<center>at least 6 characters long</center>|
|<center>password</center> | <center>STRING</center> |<center>password</center>| |<center>at least 8 characters long</center>|
|<center>matchingPassword</center> | <center>STRING</center> |<center>matchingPassword</center>| |<center>at least 8 characters long</center>|
```
{
    "username": "gwangjin",
    "password": "12345678",
    "matchingPassword": "12345678"
}
```
## Response
### SUCCESS
#### Status Code (201)
#### Body
```
{
    "statusCode": 201,
    "username": "gwangjin"
}
```
### FAIL
#### Status Code (400)
#### Body
```
{
    "statusCode": 400,
    "message": "The passwords do not match",
    "details": "uri=/api/auth/register"
}
```
#### Status Code (400)
#### Body
```
{
    "statusCode": 400,
    "message": "Username already exists",
    "details": "uri=/api/auth/register"
}
```

