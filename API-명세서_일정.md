# 일정 등록

## Request
- Method : POST
- URL : /partners/products/{productId}/parts
- Content-Type : application/json
- Authorization : accessToken

|필드명|타입|필수 여부|설명|
|---|---|---|---|
|openAt|LocalTime|Y|시작 시간|
|closeAt|LocalTime|Y|종료 시간|
|maxQuantity|Integer|Y|활동 가능 인원 수|

```
{
    "openAt": "14:00",
    "closeAt": "16:00",
    "maxQuantity": 10
}
```

## Response
|상태 코드|응답|
|---|---|
|201 Created|성공|
|400 Bad Request|실패|
|401 Unauthorized|실패|
|403 Forbidden|실패|
|409 CONFLICT|실패|

```
{
    "message": "레저/티켓 일정 등록 완료",
    "data": {
        "id": 1,
        "openAt": "14:00:00",
        "closeAt": "16:00:00",
        "maxQuantity": 10
    }
}
```

# 일정 수정

## Request
- Method : PATCH
- URL : /partners/products/{productId}/parts/{partId}
- Content-Type : application/json
- Authorization : accessToken

|필드명|타입|필수 여부|설명|
|---|---|---|---|
|openAt|LocalTime|Y|시작 시간|
|closeAt|LocalTime|Y|종료 시간|
|maxQuantity|Integer|Y|활동 가능 인원 수|

```
{
    "openAt": "17:00",
    "closeAt": "19:00",
    "maxQuantity": 15
}
```

## Response
|상태 코드|응답|
|---|---|
|200 OK|성공|
|400 Bad Request|실패|
|401 Unauthorized|실패|
|403 Forbidden|실패|
|409 CONFLICT|실패|

```
{
    "message": "레저/티켓 일정 수정 완료",
    "data": {
        "id": 3,
        "openAt": "17:00:00",
        "closeAt": "19:00:00",
        "maxQuantity": 15
    }
}
```

# 일정 삭제

## Request
- Method : DELETE
- URL : /partners/products/{productId}/parts/{partId}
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
레저/티켓 일정 삭제 완료
```