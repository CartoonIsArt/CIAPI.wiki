## 게시글 좋아요 삭제(감소)
- Method : PATCH
- URL : /document/:id/likeIt
- Content-Type : application/json; charset=utf-8

## Request

| 필드명 | 타입 | 필수여부 | 설명 |
| ---- | ---- | -------- | ----------- |
| id | Int | Required | 좋아요 취소한 게시글 PK |

예제
```
http PATCH https://:your-site/document/5/likeIt
```
## Response

예제
```
```

| http status code | code | message | comment |
| ---------------- | ---- | ------- | ------- |
| 204 | 0 | SUCCESS | 정상 응답 |
| 400 | 0 | FAIL | 비정상 응답 |
| 401 | 0 | Unathorized | 로그인 필요 |
| 403 | 0 | Forbidden | 권한 없음 |

## 의논할 부분
* eevee action/index.js에서 r을 받는데 백엔드에서는 안보내지 않나?