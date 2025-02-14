# 결제

## Request
- Method : POST
- URL : /products/{productId}/reservations/{reservationId}/payments/ready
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
    "message": "결제 준비 완료",
    "data": {
        "next_redirect_pc_url": "https://online-payment.kakaopay.com/mockup/bridge/pc/pg/one-time/payment/24f9ae91c5bebc0ce29a8b48cd0c1b0ecb0b1139d1c6c6352d4528bf5c747ebe"
    }
}
```

# 결제 내역 전체 조회

## Request
- Method : GET
- URL : /payments
- Content-Type : -
- Authorization : accessToken

## Response
|상태 코드|응답|
|---|---|
|200 OK|성공|
|401 Unauthorized|실패|

```
{
    "message": "결제 내역 전체 조회 완료",
    "data": [
        {
            "id": 1,
            "reservationId": 1,
            "productName": "백엔드 직무 체험",
            "headCount": 3,
            "totalPrice": 90000,
            "type": "MONEY",
            "status": "APPROVED",
            "refundType": "NO_REFUND",
            "cancelPrice": null,
            "createdAt": "2025-02-14T20:36:55.373184",
            "updatedAt": "2025-02-14T20:37:57.859236"
        }
    ]
}
```

# 결제 내역 단건 조회

## Request
- Method : GET
- URL : /payments/{paymentId}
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
    "message": "결제 내역 단 건 조회 완료",
    "data": {
        "id": 1,
        "reservationId": 1,
        "productName": "백엔드 직무 체험",
        "headCount": 3,
        "totalPrice": 90000,
        "type": "MONEY",
        "status": "APPROVED",
        "refundType": "NO_REFUND",
        "cancelPrice": null,
        "createdAt": "2025-02-14T20:36:55.373184",
        "updatedAt": "2025-02-14T20:37:57.859236"
    }
}
```

# 결제 취소

## Request
- Method : POST
- URL : /payments/{paymentId}/cancel
- Content-Type : -
- Authorization : accessToken

## Response
|상태 코드|응답|
|---|---|
|200 OK|성공|
|400 Bad Request|실패|
|401 Unauthorized|실패|
|404 Not Found|실패|

```
{
    "message": "결제 취소 완료",
    "data": {
        "status": "PART_CANCEL_PAYMENT",
        "reservationId": "1",
        "userId": "4",
        "type": "MONEY",
        "productName": "백엔드 직무 체험",
        "headCount": 3,
        "cancelPrice": 27000,
        "canceledAt": "2025-02-14T20:42:45"
    }
}
```