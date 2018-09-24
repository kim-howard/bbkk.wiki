## Feed PlayLand API

### Request
- endpoint: GET /v1/playland/feed?cursor={cursor}&size={size}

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
| next_cursor | {cursor + size} | int | 다음 offset | true |
| total_size | 300 | int | 카드 총 갯수 | true |
| data | [example](#ex1) 참조 | json array | 피드 데이터 | true |

- example<a id="ex1"></a>
```json
{
    "code": 200,
    "msg": "OK",
    "result": {
      "next_cursor": 10,
      "total_size": 300,
      "data": [
        {
          "id": 1,
          "title": "hello update playland A",
          "season": "AUTUMN",
          "content": "update test A",
          "position": "in my home A",
          "imageUrl": "https://s3.a...",
          "likeCnt": 0
        },
        {
          "id": 2,
          "title": "hello update playland B",
          "season": "AUTUMN",
          "content": "update test B",
          "position": "in my home B",
          "imageUrl": "https://s3.a...",
          "likeCnt": 0
        },
        {
          "id": 3,
          "title": "hello update playland C",
          "season": "AUTUMN",
          "content": "update test C",
          "position": "in my home C",
          "imageUrl": "https://s3.a...",
          "likeCnt": 0
        }...
      ]
    }
}
```
- 피드의 정렬은 카드 작성 최신 순입니다.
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
