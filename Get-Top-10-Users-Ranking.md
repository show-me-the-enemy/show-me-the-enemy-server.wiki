## base url
| <center>Protocol</center> | <center>HOST</center> | <center>Port</center> |
|:--------:|:--------:|:--------:|
|<center>HTTP</center> |<center>ec2-3-37-203-23.ap-northeast-2.compute.amazonaws.com</center> | <center>8080</center> |

## Request  
| <center>HTTP Method</center> | <center>Path</center> | <center>Description</center> |
|:--------:|:--------:|:--------:|
| <center>GET</center> | <center>/api/games/connect/random/{username}</center> | <center>Join any New Game</center> |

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
    "secondUsername": "hyunho",
    "status": "IN_PROGRESS"
}
```
### FAIL
#### Status Code (404)
#### Body
```
{
    "statusCode": 404,
    "message": "Game not found",
    "details": "uri=/api/games/connect/random/hyunho"
}
```

