## PlayLand Bookmark Retreieve API

### Request
- endpoint: GET /v1/bookmark?traveler-id={id}
- query parameter

| key | value | type | info | essential |
|:---:|:-----:|:----:|:----:|:---------:|
| traveler-id | 1 | int | 여행자 pk | true |

### Success
- status code : 200
- body

| key | value | type | info | essential |
|:---:|:-----:|:----:|:----:|:---------:|
| code | 200 | int | 응답 코드 | true |
| msg | OK | string | 응답 메시지 | true |
| result | [example](#result) | json array | 응답 코드 | true |

- result<a id="result"><a/>

```json
{
    "code": 200,
    "msg": "OK",
    "result": [
        {
            "bookmark_id": 3,
            "playLand": {
                "id": 1,
                "title": "?? ???",
                "category": "? ??? ?? ???",
                "season": "WINTER",
                "traveler": {
                    "id": 1,
                    "nickname": "???? ???",
                    "property": "PROGRAMMER"
                },
                "content": "??? ??",
                "position": "Tistory IDC",
                "review_cnt": null,
                "image_url": "https://s3...,
                "created_at": "2018-09-27T10:08:20"
            },
            "mark_at": "2018-09-30T02:00:16"
        }
    ]
}
```

### Fail

#### Bad Request
- query parameter가 없는 경우
- query parameter가 String인 경우
- status code : 400
- body

| key | value | type | info | essential |
|:---:|:-----:|:----:|:----:|:---------:|
| code | 400 | int | 응답 코드 | true |
| msg | Bad Request | string | 응답 메시지 | true |
| timestamp | 2018-09-01T01:31:18 | string | 에러 발생 시간 | true |

#### Not found traveler
- traveler가 존재하지 않는 경우
- status code : 200
- body

| key | value | type | info | essential |
|:---:|:-----:|:----:|:----:|:---------:|
| code | 4004 | int | 응답 코드 | true |
| msg | Not found traveler | string | 응답 메시지 | true |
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
