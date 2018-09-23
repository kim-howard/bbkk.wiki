## Confirm Traveler API

### Request
- endpoint: GET /v1/traveler/confirm
- header

| key | value | type | info | essential |
|:---:|:-----:|:----:|:----:|:---------:|
| uuid | aksjf-eskane-dkja | string | uuid | true |

### Success

#### 등록되어있는 uuid인 경우
- status code : 200
- body

| key | value | type | info | essential |
|:---:|:-----:|:----:|:----:|:---------:|
| code | 200 | int | 응답 코드 | true |
| msg | OK | string | 응답 메시지 | true |
| result |  | json object | 결과 값 | true |

- result

| key | value | type | info | essential |
|:---:|:-----:|:----:|:----:|:---------:|
| id | 1 | int | 유저 pk | true |
| nickname | 코딩하는 오징어 | string | 닉네임 | true |
| property | PROGRAMMER | enum | 여행자 타입 | true |

- example
```json
{
    "code": 200,
    "msg": "OK",
    "result": {
        "id": 1,
        "nickname": "codingsquid",
        "property": "PROGRAMMER"
    }
}
```

#### 등록되어있지 않은 uuid인 경우
- status code : 200
- body

| key | value | type | info | essential |
|:---:|:-----:|:----:|:----:|:---------:|
| code | 4004 | int | 응답 코드 | true |
| msg | Not found traveler | string | 응답 메시지 | true |

- example
```json
{
    "code": 4004,
    "msg": "Not found traveler",
    "timestamp": "2018-09-23T02:46:59"
}
```

### Fail

#### Bad Request
- header에 uuid값이 없는 경우
- status code : 400
- body

| key | value | type | info | essential |
|:---:|:-----:|:----:|:----:|:---------:|
| code | 400 | int | 응답 코드 | true |
| msg | Bad Request | string | 응답 메시지 | true |
| timestamp | 2018-09-01T01:31:18 | string | 에러 발생 시간 | true |

#### Not Found Taveler
- 카드 등록하는 여행자의 정보가 존재하지 않을 경우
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
