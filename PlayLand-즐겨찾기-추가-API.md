## PlayLand Bookmark Add API

### Request
- endpoint: POST /v1/playland/bookmark
- body

| key | value | type | info | essential |
|:---:|:-----:|:----:|:----:|:---------:|
| playland_id | 1 | int | 카드(관광지) pk | true |
| traveler_id | 1 | int | traveler pk | true |

### Success
- status code : 204

### Fail

#### Not found playLand
- 즐겨찾기하려는 playland가 존재하지 않을 경우
- status code : 200
- body

| key | value | type | info | essential |
|:---:|:-----:|:----:|:----:|:---------:|
| code | 4004 | int | 응답 코드 | true |
| msg | Not found playLand | string | 응답 메시지 | true |
| timestamp | 2018-09-01T01:31:18 | string | 에러 발생 시간 | true |

#### Not found traveler
- 즐겨찾기하려는 traveler가 존재하지 않을 경우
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
