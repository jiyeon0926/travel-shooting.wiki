# 포스터 신고

## Request
- Method : POST
- URL : /posters/{posterId}/reports
- Content-Type : application/json
- Authorization : accessToken

|필드명|타입|필수 여부|설명|
|---|---|---|---|
|reason|String|Y|신고 이유|

```
{
    "reason": "부적절해요!"
}
```

## Response
|상태 코드|응답|
|---|---|
|200 OK|성공|
|400 Bad Request|실패|
|401 Unauthorized|실패|
|404 Not Found|실패|
|409 Conflict|실패|

```
{
    "message": "포스터 신고 완료",
    "data": {
        "id": 1,
        "userId": 5,
        "type": "POSTER",
        "fkId": 1,
        "reason": "부적절해요!",
        "createdAt": "2025-02-15T00:12:16.2679908"
    }
}
```

# 댓글 신고

## Request
- Method : POST
- URL : /posters/{posterId}/comments/{commentId}/reports
- Content-Type : application/json
- Authorization : accessToken

|필드명|타입|필수 여부|설명|
|---|---|---|---|
|reason|String|Y|신고 이유|

```
{
    "reason": "광고 같아요!!!"
}
```

## Response
|상태 코드|응답|
|---|---|
|200 OK|성공|
|400 Bad Request|실패|
|401 Unauthorized|실패|
|404 Not Found|실패|
|409 Conflict|실패|

```
{
    "message": "댓글 신고 완료",
    "data": {
        "id": 2,
        "userId": 5,
        "type": "COMMENT",
        "fkId": 1,
        "reason": "광고 같아요!!!",
        "createdAt": "2025-02-15T00:15:31.7651049"
    }
}
```

# 신고 전체 조회

## Request
- Method : GET
- URL : /admins/reports
- Content-Type : -
- Authorization : accessToken

## Response
|상태 코드|응답|
|---|---|
|200 OK|성공|
|401 Unauthorized|실패|

```
{
    "message": "신고 전체 조회 완료",
    "data": [
        {
            "id": 1,
            "userId": 5,
            "type": "POSTER",
            "fkId": 1,
            "reason": "부적절해요!",
            "createdAt": "2025-02-15T00:12:16.267991"
        },
        {
            "id": 2,
            "userId": 5,
            "type": "COMMENT",
            "fkId": 1,
            "reason": "광고 같아요!!!",
            "createdAt": "2025-02-15T00:15:31.765105"
        }
    ]
}
```

# 신고 단건 조회

## Request
- Method : GET
- URL : /admins/reports/{reportId}
- Content-Type : -
- Authorization : accessToken

## Response
|상태 코드|응답|
|---|---|
|200 OK|성공|
|401 Unauthorized|실패|
|404 Not Found|실패|

```
{
    "message": "신고 전체 조회 완료",
    "data": {
        "id": 1,
        "userId": 5,
        "type": "POSTER",
        "fkId": 1,
        "reason": "부적절해요!",
        "createdAt": "2025-02-15T00:12:16.267991"
    }
}
```