## ⚾ 야구 게임 - 예상 시나리오 
1. 팀 목록을 가져온다
2. 참여하고 싶은 팀을 선택한다
3. 2에서 true가 오면 `start`한다 - 선수 목록과 정보를 받는다
4. `pitch`의 결과를 전달한다 - 여러번 반복한다
5. 피치의 결과를 받는다
6. 회차 전환(`halfInning`)의 경우 정보를 전달하면 다음 회차의 정보를 받는다   


## 💁‍♂️ [BE] 배포 주소 [http://3.34.140.110:8080](http://3.34.140.110:8080)   

## 👩‍💻API 사용설명서
| 번호 | URL | 기능 | 설명 |
| ---------------------- | ------------------------- | -------------------------- | ------------------------- |
| 1 | POST `/users/{userId}` | userId로 로그인한다. | OAuth로 변경 예정( ex. userId = 1, 2, 3 .. ) |
| 2 | GET `/games` | 팀 목록을 가져온다 | 
| 3 | POST `/games/{gameId}/teams/{teamId}` | 참여하고 싶은 팀을 선택한다 | 
| 4 | PUT `/games/{gameId}/teams/{teamId}` | 선택한 팀을 해제한다 |
| 5 | GET `/games/{gameId}/start` | 게임을 시작한다 |
| 6 | POST `/games/{gameId}/pitch` | 수비팀에서 공을 던진다(`pitch`) |  
| 7 | GET `/games/{gameId}/pitchResult` | `pitch`후의 게임 진행 상황을 조회한다 |  
| 8 | GET `/games/{gameId}/score` | 현재 게임의 점수판을 조회한다 | 
| 9 | GET `/games/{gameId}/pa` | 현재 게임의 선수 명단을 조회한다 | 
| 10 | POST `/games/{gameId}/halfInning` | 한 회(초/말)을 끝낸다 | 
| 11 | POST `/games/{gameId}/end` | 게임을 끝낸다 | 
| 12 | POST `/games/{gameId}/batterRecord` | 중계 영역에 들어갈 데이터를 입력한다 | 
| 13 | GET `/games/{gameID}/batterBoard` | 중계 영역의 데이터를 가져온다 |

## 1. POST `/users/{userId}`
- user는 1,2,3 만 있는 상태 
- reponse 
```
Success!
```

## 2. GET `/games`


## 3. POST `/games/{gameId}/teams/{teamId}`
- response
- 참여 가능시 

- 불가시 


## 4. PUT `/games/{gameId}/teams/{teamId}`
- 두 유저가 게임을 선택하지 않는 경우 에러 
- response


## 5. GET `/games/{gameId}/start`
- request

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