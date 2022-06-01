# Show Me The Enemey Server REST API Spec

## Base URL
ec2-3-37-203-23.ap-northeast-2.compute.amazonaws.com

## Port
8080

## STOMP over WebSocket
URL for WebSocket connection  
ws://ec2-3-37-203-23.ap-northeast-2.compute.amazonaws.com:8080/ws-gameplay/websocket

생성 된 게임 방 구독  
/sub/games/{id}

## 피니쉬 할 때 순서
(죽은 사람)Update Game Status To Finished -> 두 플레이어에게 구독된 웹소켓으로 동시에 FINISHED status Json 메세지 response 받은 후 웹소켓 구독 취소 
-> Update UserGameResult -> 업데이트 성공 시 "statusCode": 200 와 함께 body로 response(문서 참고) -> Delete Game By Id -> Status Code (200) response
 
## APIs
[Sign Up](https://github.com/show-me-the-enemy/show-me-the-enemy-server/wiki/Sign-Up)  
[Login](https://github.com/show-me-the-enemy/show-me-the-enemy-server/wiki/Login)  
[Lobby](https://github.com/show-me-the-enemy/show-me-the-enemy-server/wiki/Get-Status-In-Lobby)  
[Create Game](https://github.com/show-me-the-enemy/show-me-the-enemy-server/wiki/Create-Game)  
[Join any New Game](https://github.com/show-me-the-enemy/show-me-the-enemy-server/wiki/Join-any-New-Game)  
[Build UP Time](https://github.com/show-me-the-enemy/show-me-the-enemy-server/wiki/BUILD-UP-TIME)  
[Delete Game By Id](https://github.com/show-me-the-enemy/show-me-the-enemy-server/wiki/Delete-Game-By-Id)  
[Update UserGameResult](https://github.com/show-me-the-enemy/show-me-the-enemy-server/wiki/Update-UserGameResult)  
[Update Game Status To Finished](https://github.com/show-me-the-enemy/show-me-the-enemy-server/wiki/Update-Game-Status-To-Finished)  
[Delete All Games](https://github.com/show-me-the-enemy/show-me-the-enemy-server/wiki/Delete-All-Games)  
