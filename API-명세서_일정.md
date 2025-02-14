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
|상태 코드|
|---|
|201 Created|
|400 Bad Request|
|401 Unauthorized|
|403 Forbidden|
|409 Conflict|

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
|상태 코드|
|---|
|200 OK|
|400 Bad Request|
|401 Unauthorized|
|403 Forbidden|
|409 Conflict|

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
|상태 코드|
|---|
|200 OK|
|401 Unauthorized|
|403 Forbidden|
|404 Not Found|

```
레저/티켓 일정 삭제 완료
```