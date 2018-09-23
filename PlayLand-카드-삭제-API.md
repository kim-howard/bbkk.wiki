## Delete PlayLand Card API

### Request
- endpoint: DELETE /v1/playland/delete/{playland_id}

### Success

### Response
- status code: 204
- body

| key | value | type | info | essential |
|:---:|:-----:|:----:|:----:|:---------:|
| code | 204 | int | 응답 코드 | true |
| msg | OK | string | 응답 메시지 | true |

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
