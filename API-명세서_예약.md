# 사용자 예약 신청

## Request
- Method : POST
- URL : /products/{productId}/reservations
- Content-Type : application/json
- Authorization : accessToken

|필드명|타입|필수 여부|설명|
|---|---|---|---|
|partId|Long|Y|일정 아이디|
|reservationDate|LocalDate|Y|예약 날짜|
|headCount|Integer|Y|예약 인원|

```
{
    "partId": 1,
    "reservationDate": "2025-02-15",
    "headCount": 3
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
    "message": "레저/티켓 예약 신청 완료",
    "data": {
        "id": 1,
        "userId": 4,
        "productId": 1,
        "partId": 1,
        "reservationDate": "2025-02-15",
        "headCount": 3,
        "totalPrice": 90000,
        "status": "PENDING",
        "createdAt": "2025-02-14T19:28:01.767667",
        "updatedAt": "2025-02-14T19:28:01.767667"
    }
}
```

# 사용자 예약 전체 조회

## Request
- Method : GET
- URL : /products/{productId}/reservations
- Content-Type : -
- Authorization : accessToken

## Response
|상태 코드|응답|
|---|---|
|200 OK|성공|
|401 Unauthorized|실패|

```
{
    "message": "레저/티켓 예약 전체 조회 완료",
    "data": [
        {
            "id": 1,
            "userId": 4,
            "productId": 1,
            "partId": 1,
            "reservationDate": "2025-02-15",
            "headCount": 3,
            "totalPrice": 90000,
            "status": "PENDING",
            "createdAt": "2025-02-14T19:28:01.767667",
            "updatedAt": "2025-02-14T19:28:01.767667"
        },
        {
            "id": 2,
            "userId": 4,
            "productId": 1,
            "partId": 1,
            "reservationDate": "2025-02-16",
            "headCount": 3,
            "totalPrice": 90000,
            "status": "PENDING",
            "createdAt": "2025-02-14 19:31:37.644652",
            "updatedAt": "2025-02-14 19:31:37.644652"
        }
    ]
}
```

# 사용자 예약 단건 조회

## Request
- Method : GET
- URL : /products/{productId}/reservations/{reservationId}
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
    "message": "레저/티켓 예약 단 건 조회 완료",
    "data": {
        "id": 1,
        "userId": 4,
        "productId": 1,
        "partId": 1,
        "reservationDate": "2025-02-15",
        "headCount": 3,
        "totalPrice": 90000,
        "status": "PENDING",
        "createdAt": "2025-02-14T19:28:01.767667",
        "updatedAt": "2025-02-14T19:28:01.767667"
    }
}
```

# 사용자 예약 취소

## Request
- Method : DELETE
- URL : /products/{productId}/reservations/{reservationId}
- Content-Type : -
- Authorization : accessToken

## Response
|상태 코드|응답|
|---|---|
|200 OK|성공|
|401 Unauthorized|실패|
|404 Not Found|실패|

```
레저/티켓 예약 취소 완료
```

# 예약 신청 승인/거절

## Request
- Method : PATCH
- URL : /partners/products/{productId}/reservations/{reservationId}
- Content-Type : application/json
- Authorization : accessToken

|필드명|타입|필수 여부|설명|
|---|---|---|---|
|status|String|Y|예약 상태|

```
{
    "status": "APPROVED"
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
    "message": "레저/티켓 예약 상태 변경 완료",
    "data": {
        "id": 1,
        "userId": 4,
        "productId": 1,
        "partId": 1,
        "reservationDate": "2025-02-15",
        "headCount": 3,
        "totalPrice": 90000,
        "status": "APPROVED",
        "createdAt": "2025-02-14T19:28:01.767667",
        "updatedAt": "2025-02-14T19:48:44.401469"
    }
}
```

# 업체 예약 전체 조회

## Request
- Method : GET
- URL : /partners/products/{productId}/reservations
- Content-Type : -
- Authorization : accessToken

## Response
|상태 코드|응답|
|---|---|
|200 OK|성공|
|401 Unauthorized|실패|

```
{
    "message": "레저/티켓 예약 전체 조회 완료",
    "data": [
        {
            "id": 1,
            "userId": 4,
            "productId": 1,
            "partId": 1,
            "reservationDate": "2025-02-15",
            "headCount": 3,
            "totalPrice": 90000,
            "status": "APPROVED",
            "createdAt": "2025-02-14T19:28:01.767667",
            "updatedAt": "2025-02-14T19:52:42.552188"
        }
    ]
}
```

# 업체 예약 단건 조회

## Request
- Method : GET
- URL : /partners/products/{productId}/reservations/{reservationId}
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
    "message": "레저/티켓 예약 단 건 조회 완료",
    "data": {
        "id": 1,
        "userId": 4,
        "productId": 1,
        "partId": 1,
        "reservationDate": "2025-02-15",
        "headCount": 3,
        "totalPrice": 90000,
        "status": "APPROVED",
        "createdAt": "2025-02-14T19:28:01.767667",
        "updatedAt": "2025-02-14T19:52:42.552188"
    }
}
```