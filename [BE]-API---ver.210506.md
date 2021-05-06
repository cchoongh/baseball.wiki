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


## 💁‍♂️ Mock API 주소 : [https://04e1da81-9181-4cf8-8346-4d3fbe5479ff.mock.pstmn.io](https://04e1da81-9181-4cf8-8346-4d3fbe5479ff.mock.pstmn.io)

### Sample API
**위의 Mock API 주소 뒤에 아래 샘플 URL을 붙여 요청하시면 됩니다**
ex) 팀 매칭 목록 가져오기 : `https://04e1da81-9181-4cf8-8346-4d3fbe5479ff.mock.pstmn.io/matches`
| 번호 | URL | 기능 | 설명 |
| ---------------------- | ------------------------- | -------------------------- | ------------------------- |
| 2 | `GET /matches` | 팀의 매칭 목록을 가져온다 | 
| 3 | `POST /teams/1` | team_id가 1번인 팀으로 플레이하도록 선택한다 |
| 4-1 | `GET /games/1/start` | 게임을 시작한다 (game_id=1) |
| 4-2 | `GET /games/2/start` | 게임을 시작한다 (game_id=2) |
| 4-3 | `GET /games/3/start` | 게임을 시작한다 (game_id=3) |
| 5 | `POST /games/1/pitch` | (수비)1번 팀으로서 pitch를 진행한다 | | 
| 6 | `POST /games/1/half_inning` | 게임이 다음회차로 넘어간다 | 



## 2. `GET /matches`
- response
```
{   
    "matches" : [
        {
           "id" : 1,
           "home" :  {
               "id" ": 1,
               "name" : "hanwha",
               "selected" : false
            },
            "away" : {
                "id" ": 2,
                "name" : "doosan",
                "selected" : true
             }
        },
        {
            "id" : 2,
            "home" :  {
                "id" ": 3,
                "name" : "kia",
                "selected" : true
            },
            "away" : {
                "id" ": 4,
                "name" : "samsung",
                "selected" : true
            }
        },
        {
            "id" : 3,
            "home" : {
                "id" ": 5,
                "team_name" : "lotte",
                "selected" : true
            },
            "away" : {
                "id" ": 6,
                "team_name" : "lg",
                "selected" : true           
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
         "id" : 1,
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
         },
         "batters" : [
            {
               "id" : 1,
               "name" : "김광진"
            },
            {
               "id" : 2,
               "name" : "크롱롱"
            },
            {
               "id" : 3,
               "name" : "제이세이"
            },
            {
               "id" : 4,
               "name" : "나이스"
            },
            {
               "id" : 5,
               "name" : "디코파기"
            },
            {
               "id" : 6,
               "name" : "봉프라이팬"
            },
            {
               "id" : 7,
               "name" : "햄버거지"
            },
            {
               "id" : 8,
               "name" : "치킨더가든"
            },
            {
               "id" : 9,
               "name" : "피자콜라면"
            }
         ]       
    },
    "batting_team" : {
        "name" : "doosan",
        "field" : "away",
        "score" : 0,
        "pitcher" : {
             ​"id" : 10, 
             ​"name" : "호눅스" 
         },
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
  "batter" : {
      "id" : 4,
      "pitch_result" : "STRIKE",
      "out" : true
   },
   "ball_count" : {
        "strike" : 1,
        "ball" : 1,
        "out" : 3 
    },
    "base": {
        "first" : 1,
        "second" : 2,
        "third" : null
    },
    "score": {
        "fielding_team" : 2,
        "batting_team" : 1
    }
}
```
## 6. `POST /games/:id/half_inning`
- request 
```
{   
    "game_info" : {
         "id" : 1,
         "current_inning": 1,
         "frame" : "bottom"
    },
    "fielding_team" : {
         "score" : 1
    },
    "batting_team" : {
        "score" : 0
    }
}
```  
- respone 
```
{   
    "game_info" : {
         "id" : 2,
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
        "batter" : {
               "id" : 10,
               "name" : "호눅스"
            }
    }
}
```
