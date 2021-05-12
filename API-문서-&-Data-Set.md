# API

API Prefix: `/baseball`

| URL | 기능 |
| ---- | ---- |
|GET `/games`|게임 불러오기|
|GET `/games/{teamId}`|입장가능한 팀인지 정보 불러오기|
|GET `/play/{gameId}/players`|선수명단 불러오기|
|PUT `/play/{gameId}/{playerId}`|타자 교체 시점에서 타율 업데이트|
|POST `/team`|팀, 선수 명단 등록|
|GET `/play/{gameId}/score`|스코어 불러오기|
|PATCH `/play/{playerId}/record`|선수 기록 업데이트|
|POST `/play/{teamId}/score`|이닝별 팀 스코어 등록|

# Data Set

- GET `/games`

  전체 게임 불러오기
```
[{
	"gameId": 1,
	"homeTeamName": "Captain",
	"homeTeamId": 1,
	"awayTeamName": "Marvel",
	"awayTeamId": 2
}, {
	"gameId": 2,
	"homeTeamName": "Tigers",
	"homeTeamId": 3,
	"awayTeamName": "Giants",
	"awayTeamId": 4
}, {
	"gameId": 3,
	"homeTeamName": "team5",
	"homeTeamId": 5,
	"awayTeamName": "team6",
	"awayTeamId": 6
}]
```

- GET `/games/{gameId}/{teamId}`

  입장가능한 게임일 때 정보 불러오기(불가능한 게임이라면 400 에러와 함께 메세지를 띄운다)
```
{
	"awayTeam": {
		"teamId": 1,
		"teamName": "Captain",
		"userSelected": true,
		"players": [{
			"id": 1,
			"name": "p1",
			"plateAppearance": 0,
			"hit": 0,
			"out": 0,
			"average": "0",
			"battingOrder": 1,
			"backNumber": 1,
			"pitcher": true
		}, {
			"id": 2,
			"name": "p2",
			"plateAppearance": 0,
			"hit": 0,
			"out": 0,
			"average": "0",
			"battingOrder": 2,
			"backNumber": 2,
			"pitcher": false
		}, {
			"id": 3,
			"name": "p3",
			"plateAppearance": 0,
			"hit": 0,
			"out": 0,
			"average": "0",
			"battingOrder": 3,
			"backNumber": 3,
			"pitcher": false
		}]
	},
	"homeTeam": {
		"teamId": 2,
		"teamName": "Marvel",
		"userSelected": false,
		"players": [{
			"id": 4,
			"name": "p4",
			"plateAppearance": 0,
			"hit": 0,
			"out": 0,
			"average": "0",
			"battingOrder": 4,
			"backNumber": 4,
			"pitcher": false
		}, {
			"id": 5,
			"name": "p5",
			"plateAppearance": 0,
			"hit": 0,
			"out": 0,
			"average": "0",
			"battingOrder": 5,
			"backNumber": 5,
			"pitcher": false
		}, {
			"id": 6,
			"name": "p6",
			"plateAppearance": 0,
			"hit": 0,
			"out": 0,
			"average": "0",
			"battingOrder": 6,
			"backNumber": 6,
			"pitcher": false
		}]
	}
}
```

- GET `/play/{gameId}/players`

  선수명단 불러오기
```
{
	"awayTeam": {
		"teamId": 1,
		"teamName": "Captain",
		"userSelected": true,
		"players": [{
			"id": 1,
			"name": "p1",
			"plateAppearance": 0,
			"hit": 0,
			"out": 0,
			"average": "0",
			"battingOrder": 1,
			"backNumber": 1,
			"pitcher": true
		}, {
			"id": 2,
			"name": "p2",
			"plateAppearance": 0,
			"hit": 0,
			"out": 0,
			"average": "0",
			"battingOrder": 2,
			"backNumber": 2,
			"pitcher": false
		}, {
			"id": 3,
			"name": "p3",
			"plateAppearance": 0,
			"hit": 0,
			"out": 0,
			"average": "0",
			"battingOrder": 3,
			"backNumber": 3,
			"pitcher": false
		}]
	},
	"homeTeam": {
		"teamId": 2,
		"teamName": "Marvel",
		"userSelected": false,
		"players": [{
			"id": 4,
			"name": "p4",
			"plateAppearance": 0,
			"hit": 0,
			"out": 0,
			"average": "0",
			"battingOrder": 4,
			"backNumber": 4,
			"pitcher": false
		}, {
			"id": 5,
			"name": "p5",
			"plateAppearance": 0,
			"hit": 0,
			"out": 0,
			"average": "0",
			"battingOrder": 5,
			"backNumber": 5,
			"pitcher": false
		}, {
			"id": 6,
			"name": "p6",
			"plateAppearance": 0,
			"hit": 0,
			"out": 0,
			"average": "0",
			"battingOrder": 6,
			"backNumber": 6,
			"pitcher": false
		}]
	}
}
```

- GET `/play/{gameId}/score`

  스코어 불러오기
```
 {
	"gameId" : 1,
	"awayTeam" : {
		"teamId" : 1,
		"teamName" : "어쩌구",
		"userSelected" : true | false,
		"scores" : [
			{
				"inning" : 1,
				"score" : 2
			}, 
			{
				"inning" : 2,
				"score" : 1
			}
		]
	},
	"homeTeam" : {
		"teamId" : 1,
		"teamName" : "저쩌구",
		"userSelected" : true | false,
		"scores" : [
			{
				"inning" : 1,
				"score" : 0
			}
		]
	}
}
```

- POST `/play/{teamId}/score`

  이닝별 팀 스코어 등록
```
{
	"inning" : 1,
	"score" : 2
}
```

- PATCH `/play/{teamId}/record`

  선수 기록 업데이트
```
{
        "playerId" : 1,
	"plateAppearance" : 2,
	"out" : 1,
	"hit" : 1
}
```