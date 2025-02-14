# 댓글 작성

## Request
- Method : POST
- URL : /posters/{posterId}/comments
- Content-Type : application/json
- Authorization : accessToken

|필드명|타입|필수 여부|설명|
|---|---|---|---|
|content|String|Y|내용|

```
{
    "content": "안녕하세요. 스파르타 컴퍼니 입니다. 좋은 후기 감사합니다 ㅎㅎ!"
}
```

## Response
|상태 코드|응답|
|---|---|
|201 Created|성공|
|400 Bad Request|실패|
|401 Unauthorized|실패|
|404 Not Found|실패|

```
{
    "message": "댓글 생성 완료",
    "data": {
        "id": 1,
        "content": "안녕하세요. 스파르타 컴퍼니 입니다. 좋은 후기 감사합니다 ㅎㅎ!"
    }
}
```

# 댓글 수정

## Request
- Method : PATCH
- URL : /posters/{posterId}/comments/{commentId}
- Content-Type : application/json
- Authorization : accessToken

|필드명|타입|필수 여부|설명|
|---|---|---|---|
|content|String|Y|내용|

```
{
    "content": "안녕하세요. 스파르타 컴퍼니 입니다. 좋은 후기 감사합니다 👍"
}
```

## Response
|상태 코드|응답|
|---|---|
|200 OK|성공|
|400 Bad Request|실패|
|401 Unauthorized|실패|
|404 Not Found|실패|

```
{
    "message": "댓글 수정 완료",
    "data": {
        "id": 1,
        "content": "안녕하세요. 스파르타 컴퍼니 입니다. 좋은 후기 감사합니다 👍"
    }
}
```

# 댓글 전체 조회

## Request
- Method : GET
- URL : /posters/{posterId}/comments
- Content-Type : -
- Authorization : -

## Response
|상태 코드|응답|
|---|---|
|200 OK|성공|

```
{
    "message": "댓글 전체 조회 완료",
    "data": [
        {
            "id": 1,
            "content": "안녕하세요. 스파르타 컴퍼니 입니다. 좋은 후기 감사합니다 👍"
        }
    ]
}
```

# 댓글 삭제

## Request
- Method : DELETE
- URL : /posters/{posterId}/comments/{commentId}
- Content-Type : -
- Authorization : accessToken

## Response
|상태 코드|응답|
|---|---|
|200 OK|성공|
|401 Unauthorized|실패|
|403 Forbidden|실패|
|404 Not Found|실패|

```
댓글 삭제 완료
```