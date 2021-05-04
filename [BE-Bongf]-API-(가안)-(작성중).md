***
| 번호 | URL | 기능 | 설명 |
| ---------------------- | ------------------------- | -------------------------- | ------------------------- |
| 1 | `POST /users/:id` | userId로 로그인한다. | OAuth로 변경 예정 ( ex. userId = 1, 2, 3... ) |
| 2 | `GET /matches` | 팀의 매칭 목록을 가져온다 | 
| 3 | `POST /teams/:id` | 참여하고 싶은 팀을 선택한다. | teamId는 `GET /matches` 요청에서 확인할 수 있다, 가능여부가 boolean으로 오며, true(선택가능)일 경우 gameId도 함께 전달된다 |
| 4 | `GET /games/:id/start` | 해당 게임의 시작된다 |
| 5 | `GET /games/:id/current` | 해당 게임의 현재 상태가 전달된다 |
| 6 | `POST /games/:id/pitch` | 수비팀에서 pitch를 눌렀을 경우 | 선수의 정보가 request에 포함 | 
| 7 | `POST /games/:id/out` | 선수가 아웃되었을 경우 | 선수의 정보가 request에 포함 | 
| 8 | `POST /games/:id/score` | 공격팀에서 점수를 득했을 경우 | 득한 정보가 request에 포함 |
| 9 | `POST /games/:id/halfInning | 게임이 다음회차로 넘어갈 경우(공격/수비 바뀔경우) | 
| 10 | `GET /games/:id/score` | 현재 진행되고 있는 상세 정보 얻기 | 
| 11 | `GET /games/:id/players` | 선수명단팝업가져오기 | 

## 2. `GET /matches`
```
{   
    "matches" : [
        {
           "id" : 1,
           "home" :  {
               "name" : "hanwha"
            },
            "away" : {
                "name" : "doosan"
             },
        },
        {
            "id" : 2,
            "home" :  {
                "name" : "kia"
            },
            "away" : {
                "name" : "samsung"
            },
        },
        {
            "id" : 3,
            "home" : {
                "team_name" : "lotte"
            }
            "away" : {
                "team_name" : "lg"
            }
        }
    ]
}   
```

## 3 `POST /teams/{team_name}`
- 참여 가능시 (game_id 반환) 
```
{
 "select_status": true,
 "id": 1
}
```
- 불가시 
```
{
 "select_status" : false
}
```

## 4 `GET /games/:id/start`
```
{   
    "game_info" {
         "current_inning": : 1,
         "frame" : "top"
    },
    "defense" : {
         "name" : "hanwha"
         "field" : "home" 
         "score" : 0,
         "pitcher" : {
              "id" : 1, 
              "name" : "김광진" 
          }
    },
    "offense" : {
        "name" : "doosan",
        "field" : "away" 
        "score" : 0,
        "batters" : [
            {
               "id" : 10,
               "name" : "호눅스",
            },
            {
               "id" : 11,
               "name" : "크롱",
            },
            {
               "id" : 12,
               "name" : "제이케이",
            },
            {
               "id" : 13,
               "name" : "네이스",
            },
            {
               "id" : 14,
               "name" : "디코",
            },
            {
               "id" : 15,
               "name" : "봉프",
            },
            {
               "id" : 16,
               "name" : "햄버거",
            },
            {
               "id" : 17,
               "name" : "치킨",
            },
            {
               "id" : 18,
               "name" : "피자콜라",
            }
         ]       
    }
}
```
## 5 `GET /games/:id/current`
```
{   
    "game_info" {
         "current_inning": : 1,
         "frame" : "top"
    },
    "defense" : {
         "name" : "hanwha"
         "field" : "home" 
         "score" : 0,
         "pitcher" : {
              "id" : 1, 
              "name" : "김광진" 
          }
    },
    "offense" : {
        "name" : "doosan",
        "field" : "away" 
        "score" : 0,
    }
}
```
## 6 `POST /games/:id/pitch` 
- request (타자 선수id) 
```
{
   "id" : 1
}
```
- response (스트라이크(STRIKE), 볼(BALL), 안타(HIT)) 
```
{
  "result" : "BALL"  
}
```

## 7. `POST /games/:id/out`  
```
{
  "id" :  1
}
```

## 8. `POST /games/:id/score`
- request (teamId) 
```
{
  "id" :  1,
  "score" : 1
}
```
## 9. `POST /games/:id/halfInning`
```
{   
    "game_info" {
         "current_inning": : 1,
         "frame" : "bottom"
    },
    "defense" : {
         "name" : "doosan"
         "field" : "away" 
         "score" : 1,
         "pitcher" : {
              "id" : 1, 
              "name" : "김광진" 
          }
    },
    "offense" : {
        "name" : "hanwha",
        "field" : "home" 
        "score" : 0,
    }
}
```  



- 백엔드 관리할 데이터 : 몇회말 몇회초 / 회차별 점수 / 선수별 타율 
- 백엔드가 몰라도 되는 것 : 주자들 어디에 있나. SBO 각각 몇 개 있는가 


## 수정내용 
- 1) 공격의 경우에도 현재상태를 보여주는 방식이 되어 둘다 같은 url을 사용할 수 있을 것 같다 
   - 단, 어떻게 시간차를 두고 공격 게임을 아웃될 때까지 진행할지는 미해결 
   - 일단은 get 요청을 하는 것을 할 때마다 공격팀에서 하는 pitch로 생각 

##  비비와 상의할 것 
- DB에 저장할 게임 데이터의 범위 
  - 회차별 점수 
- DB에 저장할 선수 데이터 
  - 선수별 타율 
- (상세점수팝업, 선수명단팝업) 실시간으로 score와 선수 명단을 확인해야 하기 때문에 offense에 한 번에 게임의 결과가 전달되면 안될 것 같습니다. 
   -  이 부분 어떻게 할지 고민   
- game repository는 필요할 것 같습니다. 요구사항에도 게임의 진행사항을 저장하라는 말과 함께 game이 저장되지 않을 경우 어떻게 데이터를 주고 받을지 감이 오지 않습니다. 
- 게임 매칭된 사용자 외 다른 사용자가 접근시 -> 로그인 세션 확인으로 해결 
- 순서에 어긋난 게임 접근시 (ex. 공격 상태인데 defense 요청을 날릴 경우) 방어 로직 필요할 것으로 보입니다. 