## 예상 시나리오 (FE쪽) 
- 2 (팀의 매칭 목록 가져온다)
- 3 (참여하고 싶은 선택한다) 
- 4 (3에서 true가 오면 start를 한다) / (처음 선수 목록과 정보를 받는다 )
- 5 (피치의 결과를 전달한다) (여러번 반복한다) 
- 6 (회차 전환의 경우 정보를 전달하면 다음 회차의 정보를 받는다) 
***
| 번호 | URL | 기능 | 설명 |
| ---------------------- | ------------------------- | -------------------------- | ------------------------- |
| 1 | `POST /users/:id` | userId로 로그인한다. | OAuth로 변경 예정 ( ex. userId = 1, 2, 3... ) |
| 2 | `GET /matches` | 팀의 매칭 목록을 가져온다 | 
| 3 | `POST /teams/:id` | 참여하고 싶은 팀을 선택한다. | teamId는 `GET /matches` 요청에서 확인할 수 있다, 가능여부가 boolean으로 오며, true(선택가능)일 경우 gameId도 함께 전달된다 |
| 4 | `GET /games/:id/start` | 해당 게임의 시작된다 |
| 5 | `POST /games/:id/pitch` | 수비팀에서 pitch를 눌렀을 경우 | 게임판 정보가 request에 포함 | 
| 6 | `POST /games/:id/halfInning | 게임이 다음회차로 넘어갈 경우(공격/수비 바뀔경우) | 
| 7 | `GET /games/:id/score` | 현재 진행되고 있는 상세 정보 얻기 | 
| 8 | `GET /games/:id/players` | 선수명단팝업가져오기 | 

## 2. `GET /matches`
- response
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
                "user" : true/false 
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
- response
- 참여 가능시 (game_id 반환) 
```
{
 "select_status": true,
 "game_id": 1
}
```
- 불가시 
```
{
 "select_status" : false
}
```

## 4 `GET /games/:id/start`
- response
```
{   
    "game_info" : {
         "id" : 1
         "current_inning": 1,
         "frame" : "top"
    },
    "fielding_team" : {
         "name" : "hanwha",
         "field" : "home",
         "score" : 0,
         "pitcher" : {
              "id" : 1, 
              "name" : "김광진" 
          }
    },
    "batting_team" : {
        "name" : "doosan",
        "field" : "away",
        "score" : 0,
        "batters" : [
            {
               "id" : 10,
               "name" : "호눅스"
            },
            {
               "id" : 11,
               "name" : "크롱"
            },
            {
               "id" : 12,
               "name" : "제이케이"
            },
            {
               "id" : 13,
               "name" : "네이스"
            },
            {
               "id" : 14,
               "name" : "디코"
            },
            {
               "id" : 15,
               "name" : "봉프"
            },
            {
               "id" : 16,
               "name" : "햄버거"
            },
            {
               "id" : 17,
               "name" : "치킨"
            },
            {
               "id" : 18,
               "name" : "피자콜라"
            }
         ]       
    }
}
```
## 5. `POST /games/:id/pitch`
- request (pitch 후 총 결과가 request로 전달된다) 
```
{
  "player" : {
      "id" : 4,
      "pitch_result" : "STRIKE"
      "out" : true
   },
   "ground_info" : {
        "strike" : 1,
        "ball" : 1,
        "out" : 3 
    },
    "base": {
        "first" : 1,
        "second" : 2,
        "third" : null
    }
    "score": {
        "fielding_team" : 2,
        "batting_team" : 1
    }
```
## 6. `POST /games/:id/halfInning`
- request 
```
{   
    "game_info" {
         "id" : 1
         "current_inning": : 1,
         "frame" : "bottom"
    },
    "fielding_team" : {
         "score" : 1,
    },
    "batting_team" : {
        "score" : 0,
    }
}
```  
- respone 
```
{   
    "game_info" : {
         "id" : 2
         "current_inning": 1,
         "frame" : "top"
    },
    "fielding_team" : {
         "name" : "doosan",
         "field" : "away",
         "score" : 0,
         "pitcher" : {
              "id" : 1, 
              "name" : "김광진" 
          }
    },
    "batting_team" : {
        "name" : "hanwha",
        "field" : "home",
        "score" : 0,
        "batters" : [
            {
               "id" : 10,
               "name" : "호눅스"
            },
            {
               "id" : 11,
               "name" : "크롱"
            },
            {
               "id" : 12,
               "name" : "제이케이"
            },
            {
               "id" : 13,
               "name" : "네이스"
            },
            {
               "id" : 14,
               "name" : "디코"
            },
            {
               "id" : 15,
               "name" : "봉프"
            },
            {
               "id" : 16,
               "name" : "햄버거"
            },
            {
               "id" : 17,
               "name" : "치킨"
            },
            {
               "id" : 18,
               "name" : "피자콜라"
            }
         ]       
    }
}
```
```
## 수정내용 
- 1) 공격의 경우에도 현재상태를 보여주는 방식이 되어 둘다 같은 url을 사용할 수 있을 것 같다 
   - 단, 어떻게 시간차를 두고 공격 게임을 아웃될 때까지 진행할지는 미해결 
   - 일단은 get 요청을 하는 것을 할 때마다 공격팀에서 하는 pitch로 생각 

- 게임 매칭된 사용자 외 다른 사용자가 접근시 -> 로그인 세션 확인으로 해결 
- 순서에 어긋난 게임 접근시 (ex. 공격 상태인데 defense 요청을 날릴 경우) 방어 로직 필요할 것으로 보입니다. 