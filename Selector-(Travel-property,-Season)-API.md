## Selector PlayLand season API

### Request
- endpoint: GET /v1/season/list

### Success
- status code : 200
- body

| key | value | type | info | essential |
|:---:|:-----:|:----:|:----:|:---------:|
| code | 200 | int | 응답 코드 | true |
| msg | OK | string | 응답 메시지 | true |
| result |  | json array | 결과 값 | true |

- result
```json
{
    "code": 200,
    "msg": "OK",
    "result": [
        "SPRING",
        "SUMMER",
        "AUTUMN",
        "WINTER"
    ]
}
```

### Fail

#### Internal ServerError
- 서버 에러
- status code : 500
- body

| key | value | type | info | essential |
|:---:|:-----:|:----:|:----:|:---------:|
| code | 500 | int | 응답 코드 | true |
| msg | Internal Server Error | string | 응답 메시지 | true |
| timestamp | 2018-09-01T01:31:18 | string | 에러 발생 시간 | true |

## Selector Travel property API

### Request
- endpoint: GET /v1/travel-property/list

### Success
- status code : 200
- body

| key | value | type | info | essential |
|:---:|:-----:|:----:|:----:|:---------:|
| code | 200 | int | 응답 코드 | true |
| msg | OK | string | 응답 메시지 | true |
| result |  | json array | 결과 값 | true |

- result
```json
{
    "code": 200,
    "msg": "OK",
    "result": [
        "TRAVELER",
        "BEGGER",
        "PROGRAMMER"
    ]
}
```

### Fail

#### Internal ServerError
- 서버 에러
- status code : 500
- body

| key | value | type | info | essential |
|:---:|:-----:|:----:|:----:|:---------:|
| code | 500 | int | 응답 코드 | true |
| msg | Internal Server Error | string | 응답 메시지 | true |
| timestamp | 2018-09-01T01:31:18 | string | 에러 발생 시간 | true |

