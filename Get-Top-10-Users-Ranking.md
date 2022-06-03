# API DESCRIPTION
This API is for **getting top 10 users ranking** based on user's count of wins and max round.  
When ranking the users, the **count of wins has a higher priority than the max round**.

## BASE URL
| <center>PROTOCOL</center> | <center>HOST</center> | <center>PORT</center> |
|:--------:|:--------:|:--------:|
|<center>HTTP</center> |<center>ec2-3-37-203-23.ap-northeast-2.compute.amazonaws.com</center> | <center>8080</center> |

## HTTP REQUEST
| <center>METHOD</center> | <center>PATH</center> | <center>SHORT DESCRIPTION</center> |
|:--------:|:--------:|:--------:|
| <center>GET</center> | <center>/api/users/rankings</center> | <center>Get top 10 users ranking list</center> |

### Headers
| <center>KEY</center> | <center>VALUE</center> |
|:--------:|:--------:|
| <center>Authorization</center> | <center>Bearer accessToken</center> |

### Body
```
none
```

## HTTP RESPONSE
### SUCCESS (200 OK)
#### Body
```
[
    {
        "rank": 1,
        "username": "gwangjin8",
        "numWins": 13,
        "maxRound": 7
    },
    {
        "rank": 2,
        "username": "gwangjin10",
        "numWins": 10,
        "maxRound": 3
    },
    {
        "rank": 3,
        "username": "gwangjin3",
        "numWins": 7,
        "maxRound": 5
    },
    {
        "rank": 4,
        "username": "gwangjin6",
        "numWins": 6,
        "maxRound": 13
    },
    {
        "rank": 5,
        "username": "gwangjin2",
        "numWins": 5,
        "maxRound": 7
    },
    {
        "rank": 6,
        "username": "gwangjin",
        "numWins": 5,
        "maxRound": 3
    },
    {
        "rank": 7,
        "username": "gwangjin1",
        "numWins": 5,
        "maxRound": 1
    },
    {
        "rank": 8,
        "username": "gwangjin9",
        "numWins": 3,
        "maxRound": 5
    },
    {
        "rank": 9,
        "username": "gwangjin7",
        "numWins": 3,
        "maxRound": 3
    },
    {
        "rank": 10,
        "username": "gwangjin4",
        "numWins": 1,
        "maxRound": 10
    }
]
```
### FAIL (403 Forbidden) - No Authorization