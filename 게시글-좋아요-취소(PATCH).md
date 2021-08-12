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

| 필드명 | 타입 | 필수여부 | 설명 |
| ---- | ---- | -------- | ----------- |
| account | Account | Required | 현재 계정 정보 |
| likedAccounts | Account | Required | 해당 게시글에 좋아요를 누른 계정들의 정보 |

예제
```
{
  "account": {
    "id": 1,
    "username": "pooh6195",
    //"isActive": 0,
    //"documentsCount": 1,
    //"commentsCount": 0,
    //"likedDocumentsCount": 1,
    "role": "non-regular",
    "profile": {
      //"id": 1,
      //"favoriteComic": "러브라이브 슈퍼스타",
      //"favoriteCharacter": "탕 쿠쿠",
      //"profileText": "",
      //"profileImage": "/images/",
      //"profileBannerImage": "/images/default_profile_banner_image"
    },
    "student": {
      //"id": 1,
      "name": "허석진",
      "nTh": 19,
      //"birthdate": "1998-07-06",
      //"major": "소프트웨어학부",
      //"email": "pooh6195@naver.com",
      //"phoneNumber": "010-5570-6195",
    }
  },
  "likedAccounts": [
    {
      "id": 2,
      //"username": "tester",
      //"isActive": 0,
      //"documentsCount": 1,
      //"commentsCount": 0,
      //"likedDocumentsCount": 1,
      "student": {
        //"id": 2,
        "name": "테스터",
        "nTh": 20,
        //"birthdate": "1999-08-12",
        //"major": "소프트웨어학부",
        //"email": "tester@naver.com",
        //"phoneNumber": "010-0000-0000"
      },
      {
          ...
      }
    }
  ]
}
```

| http status code | code | message | comment |
| ---------------- | ---- | ------- | ------- |
| 204 | 0 | SUCCESS | 정상 응답 |
| 400 | 0 | FAIL | 비정상 응답 |
| 401 | 0 | Unathorized | 로그인 필요 |
| 403 | 0 | Forbidden | 권한 없음 |

## 의논할 부분
* likedAccounts가 action에서 기존 feed랑 merageObject하는데 다 주는게 나을까?
* eevee action/index.js에서 r을 받는데 백엔드에서는 안보내지 않나?