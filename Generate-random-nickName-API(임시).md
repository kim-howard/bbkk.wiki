## Request
- endpoint: GET /v1/generate/nickname

## Response
- status code: 200
- body

| key | value | type | info | essential |
|:---:|:-----:|:----:|:----:|:---------:|
| code | 200 | int | 응답 코드 | true |
| msg | OK | string | 응답 메시지 | true |
| result |  | json object | 결과 값 | true |

- example
```json
{
    "code": 200,
    "msg": "OK",
    "result": {
      "nickname": "코딩하는 오징어"
    }
}
```
