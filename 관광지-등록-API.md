## Register PlayLand Card API

### Request
- endpoint: POST /v1/register/playland
- header

| key | value | type | info | essential |
|:---:|:-----:|:----:|:----:|:---------:|
| Access-Token | akcuaioefdaslkjv | string | 토큰 | true |

- body

| key | value | type | info | essential |
|:---:|:-----:|:----:|:----:|:---------:|
| nickname | 타락한 망둥어  | string | 여행자 닉네임 | true |
| title | 한강 나들이 | string | 카드 제목 | true |
| content | 맥주 한잔 하기 좋은 곳 | string | 카드 내용 | true |
| position | 뚝섬 유원지 2번 출구 앞 | string | 관광 명소 위치 | true |
| images | 128973hbzshak21+=2=12.. | string | 이미지 | false |

- images는 이미지의 바이너리 데이트를 base64인코딩한 값으로 보내야 합니다.
- 이미지가 여러장일 경우 **,** 로 구분하여 보내야 합니다.
- 이미지는 5장까지만 업로드가 가능합니다.

### Response
- body

| key | value | type | info | essential |
|:---:|:-----:|:----:|:----:|:---------:|
| code | 204 | int | 응답 코드 | true |
| msg | OK | string | 응답 메시지 | true |

### Fail

#### Bad Request
- 필수 파라미터들이 빠진 경우
- 이미지가 5장 초과인 경우
- 이미지 데이터가 Base64 색인표의 문자가 아닌 경우
- body

| key | value | type | info | essential |
|:---:|:-----:|:----:|:----:|:---------:|
| code | 400 | int | 응답 코드 | true |
| msg | 등록 가능한 이미지수 수를 초과 하였습니다. | string | 응답 메시지 | true |
| timestamp | 2018-09-01T01:31:18 | string | 에러 발생 시간 | true |

#### Internal ServerError
- 서버 에러
- body

| key | value | type | info | essential |
|:---:|:-----:|:----:|:----:|:---------:|
| code | 500 | int | 응답 코드 | true |
| msg | Internal Server Error | string | 응답 메시지 | true |
| timestamp | 2018-09-01T01:31:18 | string | 에러 발생 시간 | true |
