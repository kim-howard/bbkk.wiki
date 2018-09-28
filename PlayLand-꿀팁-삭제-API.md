## PlayLand Delete Review API

### Request
- endpoint: DELETE /v1/react/review/delete
- body

| key | value | type | info | essential |
|:---:|:-----:|:----:|:----:|:---------:|
| traveler_id | 1 | int | 댓글 작성자 pk | true |
| review_id | 1 | int | 꿀팁(댓글) pk | true |

### Success
- status code : 204

### Fail

#### Bad Request
- 필수 파라미터가 존재하지않는 경우
- status code : 400
- body

| key | value | type | info | essential |
|:---:|:-----:|:----:|:----:|:---------:|
| code | 400 | int | 응답 코드 | true |
| msg | Bad Request | string | 응답 메시지 | true |
| timestamp | 2018-09-01T01:31:18 | string | 에러 발생 시간 | true |

#### Not found playLand
- 꿀팁을 남긴 카드가 존재하지 않는 경우
- status code : 200
- body

| key | value | type | info | essential |
|:---:|:-----:|:----:|:----:|:---------:|
| code | 4004 | int | 응답 코드 | true |
| msg | Not found playLand | string | 응답 메시지 | true |
| timestamp | 2018-09-01T01:31:18 | string | 에러 발생 시간 | true |

#### Forbidden
- 삭제를 요청한 클라이언트가 삭제를 하려는 댓글의 작성자가 아닌 경우
- status code : 403
- body

| key | value | type | info | essential |
|:---:|:-----:|:----:|:----:|:---------:|
| code | 403 | int | 응답 코드 | true |
| msg | Forbidden | string | 응답 메시지 | true |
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
