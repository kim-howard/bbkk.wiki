## Feed PlayLand API

### Request
- endpoint: GET /v1/playland/feed?cursor={cursor}&size={size}&rank-flag={rank-flag}&rank-data-size={rank-data-size}&season={season}
- query parameter

| key | value | type | info | essential |
|:---:|:-----:|:----:|:----:|:---------:|
| cursor | 0 | int | offset | false (default: true) |
| size | 10 | int | 한번에 가져올 카드 수 | false (default: 10) |
| rank-flag | true | boolean | 상위 카드 옵션 | false (default: true) |
| rank-data-size | 3 | int | 상위 카드를 가져올 갯수 | false (default: 3) |
| season | SPRING | 계절 enum(enum 참조) | 계절 | false (default: null) |

- rank-flag가 true라면 상위 랭크 카드를 보여준다.(rank-data-size만큼 가져온다.)
**rank-falg가 false이면 popular_data는 null 값이다.**
```json
{
  ...,
  "popular_data": null,
  ...
}
```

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
| next_cursor | {cursor + 응답 받은 size} | int | 다음 offset | true |
| total_size | 300 | int | 카드 총 갯수 | true |
| popular_data | [example](#ex1) 참조 | json array | 좋아요가 많은 상위 카드(rank_data_size만큼) | true |
| data | [example](#ex1) 참조 | json array | 피드 데이터 | true |

- image_url은 ','로 이미지들을 구분합니다.
- data는 created_at을 기준으로 내림차순 입니다.
- example<a id="ex1"></a>
```json
{
    "code": 200,
    "msg": "OK",
    "result": {
      "next_cursor": 10,
      "total_size": 300,
      "popular_data": [
        {
          "id": 1,
          "title": "hello update playland A",
          "category": "update category field",
          "season": "AUTUMN",
          "content": "update test A",
          "position": "in my home A",
          "image_url": "https://s3.a...",
          "traveler": {
            "id": 1,
            "nickname": "코딩하는 오징어",
            "property": "PROGRAMMER"
          },
          "review_cnt": 14,
          "created_at": "2018-09-24T09:00:36"
        },
        {
          "id": 2,
          "title": "hello update playland B",
          "category": "update category field",
          "season": "AUTUMN",
          "content": "update test B",
          "position": "in my home B",
          "image_url": "https://s3.a...",
          "traveler": {
            "id": 1,
            "nickname": "코딩하는 오징어",
            "property": "PROGRAMMER"
          },
          "review_cnt": 12,
          "created_at": "2018-09-24T09:00:40"
        },
        {
          "id": 3,
          "title": "hello update playland C",
          "category": "update category field",
          "season": "AUTUMN",
          "content": "update test C",
          "position": "in my home C",
          "image_url": "https://s3.a...",
          "traveler": {
            "id": 1,
            "nickname": "코딩하는 오징어",
            "property": "PROGRAMMER"
          },
          "review_cnt": 7,
          "created_at": "2018-09-24T09:00:35"
        }
      ],
      "data": [
        {
          "id": 1,
          "title": "hello update playland A",
          "category": "update category field",
          "season": "AUTUMN",
          "content": "update test A",
          "position": "in my home A",
          "image_url": "https://s3.a...",
          "traveler": {
            "id": 1,
            "nickname": "코딩하는 오징어",
            "property": "PROGRAMMER"
          },
          "review_cnt": 0,
          "created_at": "2018-09-24T09:00:30"
        },
        {
          "id": 2,
          "title": "hello update playland B",
          "category": "update category field",
          "season": "AUTUMN",
          "content": "update test B",
          "position": "in my home B",
          "image_url": "https://s3.a...",
          "traveler": {
            "id": 1,
            "nickname": "코딩하는 오징어",
            "property": "PROGRAMMER"
          },
          "review_cnt": 0,
          "created_at": "2018-09-24T09:00:20"
        },
        {
          "id": 3,
          "title": "hello update playland C",
          "category": "update category field",
          "season": "AUTUMN",
          "content": "update test C",
          "position": "in my home C",
          "image_url": "https://s3.a...",
          "traveler": {
            "id": 1,
            "nickname": "코딩하는 오징어",
            "property": "PROGRAMMER"
          },
          "review_cnt": 0,
          "created_at": "2018-09-24T09:00:15"
        }...
      ]
    }
}
```
### Fail

#### Not Acceptable
- cursor가 (total_size - 1) 보다 클 경우
- status code : 406
- body

| key | value | type | info | essential |
|:---:|:-----:|:----:|:----:|:---------:|
| code | 406 | int | 응답 코드 | true |
| msg | Not Acceptable | string | 응답 메시지 | true |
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
