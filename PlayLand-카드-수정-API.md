## Update PlayLand Card API

### Request
- endpoint: PUT /v1/playland/update
- body

| key | value | type | info | essential |
|:---:|:-----:|:----:|:----:|:---------:|
| id | 1 | int | playland pk | true |
| title | 한강 나들이 | string | 카드 제목 | true |
| category | 한강 유원지 | string | 카드 카테고리 | true |
| season | AUTUMN | enum(SPRING,SUMMER,AUTUMN,WINTER) | 계절타입 | true |
| content | 맥주 한잔 하기 좋은 곳 | string | 카드 내용 | true |
| position | 뚝섬 유원지 2번 출구 앞 | string | 관광 명소 위치 | true |

### Success

#### Response
- status code: 200
- body

| key | value | type | info | essential |
|:---:|:-----:|:----:|:----:|:---------:|
| code | 200 | int | 응답 코드 | true |
| msg | OK | string | 응답 메시지 | true |
| result |  | json object | 결과 값 | true |

- result

| key | value | type | info | essential |
|:---:|:-----:|:----:|:----:|:---------:|
| id | 1 | int | playland pk | true |
| title | 한강 나들이 | string | 카드 제목 | true |
| category | 한강 유원지 | string | 카드 카테고리 | true |
| season | AUTUMN | enum(SPRING,SUMMER,AUTUMN,WINTER) | 계절타입 | true |
| content | 맥주 한잔 하기 좋은 곳 | string | 카드 내용 | true |
| position | 뚝섬 유원지 2번 출구 앞 | string | 관광 명소 위치 | true |
| image_url | https://skjasf/bbkk/playland/askdf1.png,... | string | 이미지 url | true |
| review_cnt | 0 | int | 좋아요 수 | true |
| created_at | 2018-09-24T09:00:15 | string | 카드 작성 시간 | true |

- image url은 ','로 구분되어 여러 장이 주어질 수 있습니다.
- example
```json
{
    "code": 200,
    "msg": "OK",
    "result": {
        "id": 2,
        "title": "hello update playland",
        "category": "update category field",
        "season": "AUTUMN",
        "content": "update test",
        "position": "in my home",
        "image_url": "https://s3.ap-northeast-2.amazonaws.com/bbkk/playLand/1/WINTER/7L2U65Sp7ZWY64qUIOyYpOynleyWtCDruJTroZzqt7g-0.png,https://s3.ap-northeast-2.amazonaws.com/bbkk/playLand/1/WINTER/7L2U65Sp7ZWY64qUIOyYpOynleyWtCDruJTroZzqt7g-1.png",
        "like_cnt": 0,
        "created_at": "2018-09-24T09:00:15"
    }
}
```

### Fail

#### Bad Request
- 필수 파라미터들이 빠진 경우
- 계절 enum값이 맞지 않을 경우
- status code : 400
- body

| key | value | type | info | essential |
|:---:|:-----:|:----:|:----:|:---------:|
| code | 400 | int | 응답 코드 | true |
| msg | Bad Request | string | 응답 메시지 | true |
| timestamp | 2018-09-01T01:31:18 | string | 에러 발생 시간 | true |

#### Not Found PlayLand
- 수정하려는 카드가 존재하지 않는 경우
- status code : 200
- body

| key | value | type | info | essential |
|:---:|:-----:|:----:|:----:|:---------:|
| code | 4004 | int | 응답 코드 | true |
| msg | Not found playLand | string | 응답 메시지 | true |
| timestamp | 2018-09-01T01:31:18 | string | 에러 발생 시간 | true |

#### Internal ServerError
- 서버 에러
- status code : 500
- body

| key | value | type | info | essential |
|:---:|:-----:|:----:|:----:|:---------:|
| code | 500 | int | 응답 코드 | true |
| msg | Internal Server Error | string | 응답 메시지 | true |
| timestamp | 2018-09-01T01:31:18 | string | 에러 발생 시간 | true |
