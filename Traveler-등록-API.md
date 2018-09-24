## Register Traveler API

### Request
- endpoint: POST /v1/traveler/register
- header

| key | value | type | info | essential |
|:---:|:-----:|:----:|:----:|:---------:|
| uuid | aksjf-eskane-dkja | string | uuid | true |

- body

| key | value | type | info | essential |
|:---:|:-----:|:----:|:----:|:---------:|
| nickname | 코딩하는 오징어 | int | 응답 코드 | true |
| property | PROGRAMMER | enum(PROGRAMMER,BEGGER...협의) | 응답 메시지 | true |

### Success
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

### Fail

#### Bad Request
- 필수 파라미터가 빠진 경우
- status code : 400
- body

| key | value | type | info | essential |
|:---:|:-----:|:----:|:----:|:---------:|
| code | 400 | int | 응답 코드 | true |
| msg | 이미 등록된 유저입니다. | string | 응답 메시지 | true |
| timestamp | 2018-09-01T01:31:18 | string | 에러 발생 시간 | true |

#### Duplicated Request
- header에 uuid값이 없는 경우
- status code : 409
- body

| key | value | type | info | essential |
|:---:|:-----:|:----:|:----:|:---------:|
| code | 409 | int | 응답 코드 | true |
| msg | Bad Request | string | 응답 메시지 | true |
| timestamp | 2018-09-01T01:31:18 | string | 에러 발생 시간 | true |

#### Not Found Traveler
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
