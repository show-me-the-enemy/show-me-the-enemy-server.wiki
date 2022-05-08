## URL  
|  <center>Method</center> |  <center>Path</center> |  <center>Description</center> |
|:--------:|:--------:|:--------:|
|<center>POST</center> | <center>/api/games/start/{username}</center> |<center>Create new game</center>|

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
    "id": 1,
    "firstUsername": "gwangjin",
    "secondUsername": null,
    "status": "NEW"
}
```
### FAIL
#### Status Code (403)
#### Body
```
{
    "error_message": "The string '{\"suf��艝݅����������̈艡���輽���������������������Ѡ�������������������������' doesn't have a valid JSON format."
}
```
token 값 잘못 입력한 경우
