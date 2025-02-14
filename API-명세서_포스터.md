# 포스터 작성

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