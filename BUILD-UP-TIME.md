## URL  
|  <center>Method</center> |  <center>Path</center> |  <center>Description</center> |
|:--------:|:--------:|:--------:|
|<center>Message</center> | <center>/pub/build-up</center> |<center>build-up</center>|

## Request 

### Body (Key/Value)
|  <center>Variable</center> |  <center>Data Type</center> |  <center>Description</center> |
|:--------:|:--------:|:--------:|
|<center>id</center> | <center>STRING</center> |<center>game ID</center>|
|<center>sender</center> | <center>STRING</center> |<center>sender</center>|
|<center>type</center> | <center>STRING</center> |<center>item type</center>|
|<center>name</center> | <center>STRING</center> |<center>item name</center>|
|<center>count</center> | <center>STRING</center> |<center>count</center>|
```
{
    "id": 4,
    "sender": "gwangjin",
    "type": "weapon",
    "name": "sword",
    "count": 52
}
```
### Unity Example
```C#
[참고 코드] https://github.com/huhuhong/websocket-csharp-net-stomp-client
```
