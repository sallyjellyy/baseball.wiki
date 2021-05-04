# API

API Prefix: `/baseball`

| URL | 기능 |
| ---- | ---- |
|GET `/games`|게임 불러오기|
|GET `/games/{gameId}`|입장가능한 게임인지 정보 불러오기|
|GET `/play/{gameId}/players`(미정)|선수명단 팝업|
|PUT `/play/{gameId}/{playerId}`(미정)|타자 교체 시점에서 타율 업데이트|
|POST `/team`|팀, 선수 명단 등록|

# Data Set

- GET `/games`

  전체 게임 불러오기
```
{
    "games" : [
        {
            "id" : 1,
            "home_team" : {
              	"name" : "captain"
            },
            "away_team" : {
              	"name" : "marvel"
            }
        },
        {
            "id" : 2,
            "home_team" : {
              	"name" : "twins"
            },
            "away_team" : {
              	"name" : "tigers"
            }
        },
        {
            "id" : 3,
            "home_team" : {
              	"name" : "rockets"
            },
            "away_team" : {
              	"name" : "dodgers"
            }
        }
    ]
}
```

- GET `/games/{gameId}`

  입장가능한 게임인지 정보 불러오기
```
{
    "id" : 1,
    "home_team_status" : false,
    "away_team_status" : true
}
```

- GET `/play/{gameId}/players`(미정)

  선수명단 팝업
```
{
    "home_team" : {
        "id" : 1,
        "players" : [
            {
            	"id" : 1,
                "name" : "m1",
                "at_home" : 1,
                "hit" : 1,
                "out" : 0,
                "average" : 1.000,
                "batting_order" : 1
            },
            {
            	"id" : 2,
                "name" : "m2",
                "at_home" : 1,
                "hit" : 1,
                "out" : 0,
                "average" : 1.000,
                "batting_order" : 2
            }
        ]
    },
    "away_team" : {
        "id" : 1,
        "players" : [
            {
            	"id" : 3,
                "name" : "m1",
                "at_home" : 1,
                "hit" : 1,
                "out" : 0,
                "average" : 1.000,
                "batting_order" : 1
            },
            {
		"id" : 4,
                "name" : "m2",
                "at_home" : 1,
                "hit" : 1,
                "out" : 0,
                "average" : 1.000,
                "batting_order" : 2
            }
        ]
    }
}
```