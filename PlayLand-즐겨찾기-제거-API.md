## PlayLand Bookmark Delete API

### Request
- endpoint: DELETE /v1/playland/bookmark
- body

| key | value | type | info | essential |
|:---:|:-----:|:----:|:----:|:---------:|
| playland_id | 1 | int | 카드(관광지) pk | true |
| traveler_id | 1 | int | 여행자 pk | true |

### Success
- status code : 204

### Fail

#### Forbidden
- 삭제하려는 즐겨찾기를 추가한 traveler가 아닌 경우
- status code : 403
- body

| key | value | type | info | essential |
|:---:|:-----:|:----:|:----:|:---------:|
| code | 403 | int | 응답 코드 | true |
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
