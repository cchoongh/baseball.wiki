## 1. 로그인
유저 번호 정하기
- POST `/users/{유저번호}`

## 2. 매치 및 팀 선택
매치 목록 불러오기
- GET `/matches`
팀 선택하기
- POST `/teams/{팀 id}`
- HTTP body - (팀 선택 가능하면)true, 게임id

## 3. 게임 진행

현재 게임 상황 조회하기

### 3.1 수비일 경우 

- GET `/game/defense` 
- POST `/game/defense/pitch` 

### 3.2 공격일 경우 

- GET `/game/offense`


## 4. 상세 점수 얻기
 
- GET `/game/score`

## 5. 선수명단 가져오기 
- GET `/game/players`