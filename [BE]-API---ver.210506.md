## 예상 시나리오 
- 2 (팀의 매칭 목록 가져온다)
- 3 (참여하고 싶은 선택한다) 
- 4 (3에서 true가 오면 start를 한다) / (처음 선수 목록과 정보를 받는다 )
- 5 (피치의 결과를 전달한다) (여러번 반복한다) 
- 5-2 (피치의 결과를 받는다) 
- 6 (회차 전환의 경우 정보를 전달하면 다음 회차의 정보를 받는다) 

## 배포서버 http://13.209.85.221:8080/

***
| 번호 | URL | 기능 | 설명 |
| ---------------------- | ------------------------- | -------------------------- | ------------------------- |
| 1 | `POST /users/:id` | userId로 로그인한다. | OAuth로 변경 예정 ( ex. userId = 1, 2, 3) |
| 2 | `GET /games` | 팀의 매칭 목록을 가져온다 | 
| 3 | `POST /games/:id/teams/:id` | 참여하고 싶은 팀을 선택한다. | 
| 4 | `GET /games/:id/start` | 해당 게임의 시작된다 |
| 5 | `POST /games/:id/pitch` | 수비팀에서 pitch를 눌렀을 경우 | 게임판 정보가 request에 포함 | 
| 5 -2 | `GET /games/:id/pitchResult` | pitch의 최신 결과를 받는다 |  
| 6 | `POST /games/:id/halfInning | 게임이 다음회차로 넘어갈 경우(공격/수비 바뀔경우) | 
| 7 | `GET /games/:id/score` | 현재 진행되고 있는 상세 정보 얻기 | 
| 8 | `GET /games/:id/players` | 선수명단팝업가져오기 | 

## 1. : `POST /users/1`
- user는 1,2,3 만 있는 상태 
- reponse 
```
Success!
```

## 2. `GET /games`
- response
```
[
    {
        "game_id": 1,
        "home": {
            "id": 2,
            "name": "doosan",
            "selected": false
        },
        "away": {
            "id": 1,
            "name": "hanwha",
            "selected": false
        }
    },
    {
        "game_id": 2,
        "home": {
            "id": 4,
            "name": "samsung",
            "selected": false
        },
        "away": {
            "id": 3,
            "name": "kia",
            "selected": false
        }
    },
    {
        "game_id": 3,
        "home": {
            "id": 1,
            "name": "hanwha",
            "selected": false
        },
        "away": {
            "id": 5,
            "name": "lotte",
            "selected": false
        }
    }
]
```

## 3 `POST /games/:id/teams/:id`  
- response
- 참여 가능시 
```
{
    "status": "SELECT_OK",
    "message": "팀이 선택되었습니다."
}
```
- 불가시 
```
{
    "status": "SELECT_FAIL",
    "message": "이미 선택된 팀입니다. 다른 팀을 골라 주세요."
}
```

## 4 `GET /games/:id/start`
- 두 유저가 게임을 선택하지 않는 경우 에러 
- response
```
{
    "game_info": {
        "id": 1,
        "current_inning": 1,
        "frame": "TOP"
    },
    "fielding_team": {
        "id": 2,
        "name": "doosan",
        "score": 0,
        "pitcher": {
            "id": 4,
            "name": "박치국",
            "uniform_number": 4
        },
        "batters": [
            {
                "id": 4,
                "name": "박치국",
                "uniform_number": 4
            },
            {
                "id": 5,
                "name": "남호",
                "uniform_number": 5
            },
            {
                "id": 6,
                "name": "홍건희",
                "uniform_number": 6
            }
        ],
        "team_type": "HOME"
    },
    "batting_team": {
        "id": 1,
        "name": "hanwha",
        "score": 0,
        "pitcher": {
            "id": 1,
            "name": "김종수",
            "uniform_number": 1
        },
        "batters": [
            {
                "id": 1,
                "name": "김종수",
                "uniform_number": 1
            },
            {
                "id": 2,
                "name": "남지민",
                "uniform_number": 2
            },
            {
                "id": 3,
                "name": "임준섭",
                "uniform_number": 3
            }
        ],
        "team_type": "AWAY"
    }
}
```

## 5. `POST /games/:id/pitch`
- 수비팀 선수가 아닌 유저가 pitch시 에러 
- request
```
{
    "home_id": 1,
    "away_id": 2,
    "batting_team_id": 1,
    "pitch_result": "strike", // strike, ball, out, hit
    "batter": {
        "player_id": 1,
        "player_name": "김종수",
        "player_uniform_number": 1,
        "is_out": true
    },
    "ball_count": {
        "strike": 1,
        "ball": 1,
        "out": 2
    },
    "runners": [
        {
          playerId: 123,
          mode: 
        },
     {
          playerId: 123,
          mode: 
        },
 ...
    ],
    "score": {
        "home_score": 2,
        "away_score": 1
    }
  }
```
- response

## 5-2. `GET /games/:id/pitchResult`
- response
```
{
    "home_id": 1,
    "away_id": 2,
    "batting_team_id": 1,
    "pitch_result": "strike", // strike, ball, out, hit
    "batter": {
        "player_id": 1,
        "player_name": "김종수",
        "player_uniform_number": 1,
        "is_out": true
    },
    "ball_count": {
        "strike": 1,
        "ball": 1,
        "out": 2
    },
    "runners": [
        {
          playerId: 123,
          mode: 
        },
     {
          playerId: 123,
          mode: 
        },
 ...
    ],
    "score": {
        "home_score": 2,
        "away_score": 1
    }
  }
```  

## 7. `POST /games/:id/halfInning`
- request
```
{
    "home_id": 1,
    "away_id": 2,
    "batting_team_id": 1,
    "pitch_result": "strike", // strike, ball, out, hit
    "batter": {
        "player_id": 1,
        "player_name": "김종수",
        "player_uniform_number": 1,
        "is_out": true
    },
    "ball_count": {
        "strike": 1,
        "ball": 1,
        "out": 2
    },
    "runners": [
        {
          playerId: 123,
          mode: 
        },
     {
          playerId: 123,
          mode: 
        },
 ...
    ],
    "score": {
        "home_score": 2,
        "away_score": 1
    }
  }}
```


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