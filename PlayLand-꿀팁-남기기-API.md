## PlayLand Review API

### Request
- endpoint: POST /v1/react/review/playland
- body

| key | value | type | info | essential |
|:---:|:-----:|:----:|:----:|:---------:|
| traveler_id | 1 | int | 댓글 작성자 pk | true |
| playland_id | 1 | int | 카드(관광지) pk | true |
| content | 넌 나에게 모욕감을 줬어 | string | 댓글 | true |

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
| total_size | 300 | int | 댓글 총 갯수 | true |
| popular_review | [example](#ex1) 참조 | json array | 좋아요가 많은 상위 3개 댓글 | true |
| review | [example](#ex1) 참조 | json array | 피드 댓글 데이터 | true |

- comment는 created_at을 기준으로 내림차순 입니다.
- example<a id="ex1"></a>
```json
{
  "code": 200,
  "msg": "OK",
  "result": {
    "next_cursor": 10,
    "total_size": 300,
    "popular_review": [
      {
        "id": 1,
        "traveler_id": 1,
        "nickname": "코딩하는 오징어",
        "content": "넌 나에게 모욕감을 줬어",
        "like_cnt": 19,
        "like_status": false,
        "review_at": "2018-09-26T14:47:22"
      },
      {
        "id": 2,
        "traveler_id": 3,
        "nickname": "노래하는 오징어",
        "content": "넌 나에게 모욕감을 줬어",
        "like_cnt": 10,
        "like_status": false,
        "review_at": "2018-09-26T14:47:10"
      },
      {
        "id": 3,
        "traveler_id": 2,
        "nickname": "게임하는 오징어",
        "content": "넌 나에게 모욕감을 줬어",
        "like_cnt": 17,
        "like_status": false,
        "review_at": "2018-09-26T14:47:09"
      }
    ],
    "comment": [
      {
        "id": 4,
        "traveler_id": 4,
        "nickname": "문서쓰는 오징어",
        "content": "넌 나에게 모욕감을 줬어",
        "like_cnt": 2,
        "like_status": false,
        "review_at": "2018-09-26T14:47:22"
      },
      {
        "id": 5,
        "traveler_id": 5,
        "nickname": "욕하는 오징어",
        "content": "넌 나에게 모욕감을 줬어",
        "like_cnt": 3,
        "like_status": false,
        "review_at": "2018-09-26T14:47:12"
      },
      {
        "id": 6,
        "traveler_id": 6,
        "nickname": "해킹하는 오징어",
        "content": "넌 나에게 모욕감을 줬어",
        "like_cnt": 7,
        "like_status": false,
        "review_at": "2018-09-26T14:47:10"
      }
    ]
  }
}
```

### Fail

#### Not Found Traveler
- status code : 200
- body

| key | value | type | info | essential |
|:---:|:-----:|:----:|:----:|:---------:|
| code | 4004 | int | 응답 코드 | true |
| msg | Not found traveler | string | 응답 메시지 | true |
| timestamp | 2018-09-01T01:31:18 | string | 예외 발생 시간 | true |

#### Not Found PlayLand
- 댓글을 남길 playland가 존재하지 않을 경우
- status code : 200
- body

| key | value | type | info | essential |
|:---:|:-----:|:----:|:----:|:---------:|
| code | 4004 | int | 응답 코드 | true |
| msg | Not found playLand | string | 응답 메시지 | true |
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
