## URL  
|  <center>Method</center> |  <center>Path</center> |  <center>Description</center> |
|:--------:|:--------:|:--------:|
|<center>POST</center> | <center>/api/auth/login</center> |<center>login</center>|

## Request 
### Header
```
Content-Type: application/x-www-form-urlencoded
```
### Body (Key/Value)
|  <center>Variable</center> |  <center>Data Type</center> |  <center>Description</center> |
|:--------:|:--------:|:--------:|
|<center>username</center> | <center>STRING</center> |<center>username</center>|
|<center>password</center> | <center>STRING</center> |<center>password</center>|
```
{
    "username": "gwangjin",
    "password": "12345678",
}
```
### Unity Example
```C#
WWWForm form = new WWWForm();
form.AddField("username", "gwangjin");
form.AddField("password", "12345678");
 
UnityWebRequest www = UnityWebRequest.Post("http://ec2-3-37-203-23.ap-northeast-2.compute.amazonaws.com:8080/api/auth/login", form);
www.SetRequestHeader("Content-Type", "application/x-www-form-urlencoded");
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

