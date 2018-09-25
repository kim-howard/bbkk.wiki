## PlayLand Like API

### Request
- endpoint: POST /v1/react/like/playland
- body

| key | value | type | info | essential |
|:---:|:-----:|:----:|:----:|:---------:|
| playland-id | 1 | int | 카드(관광지) pk | true |
| traveler-id | 1 | int | 댓글 작성자 pk | true |

### Success
- status code : 204

### Fail

#### Not found playLand
- 좋아요를 주려는 카드가 존재하지 않는 경우
- status code : 200
- body

| key | value | type | info | essential |
|:---:|:-----:|:----:|:----:|:---------:|
| code | 4004 | int | 응답 코드 | true |
| msg | Internal Server Error | string | 응답 메시지 | true |
| timestamp | 2018-09-01T01:31:18 | string | 에러 발생 시간 | true |

#### Not found traveler
- 좋아요를 하려는 여행자가 존재하지 않는 경우
- status code : 200
- body

| key | value | type | info | essential |
|:---:|:-----:|:----:|:----:|:---------:|
| code | 500 | int | 응답 코드 | true |
| msg | Internal Server Error | string | 응답 메시지 | true |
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

## PlayLand Like Cancel API

### Request
- endpoint: PUT /v1/react/like/cancel/playland
- body

| key | value | type | info | essential |
|:---:|:-----:|:----:|:----:|:---------:|
| playland-id | 1 | int | 카드(관광지) pk | true |
| traveler-id | 1 | int | 댓글 작성자 pk | true |

### Success
- status code : 204

### Fail

#### Not found playLand
- 좋아요를 주려는 카드가 존재하지 않는 경우
- status code : 200
- body

| key | value | type | info | essential |
|:---:|:-----:|:----:|:----:|:---------:|
| code | 4004 | int | 응답 코드 | true |
| msg | Internal Server Error | string | 응답 메시지 | true |
| timestamp | 2018-09-01T01:31:18 | string | 에러 발생 시간 | true |

#### Not found traveler
- 좋아요를 하려는 여행자가 존재하지 않는 경우
- status code : 200
- body

| key | value | type | info | essential |
|:---:|:-----:|:----:|:----:|:---------:|
| code | 500 | int | 응답 코드 | true |
| msg | Internal Server Error | string | 응답 메시지 | true |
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
