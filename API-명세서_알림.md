# 알림 전체 조회

## Request
- Method : GET
- URL : /notifications
- Content-Type : -
- Authorization : accessToken

## Response
|상태 코드|응답|
|---|---|
|200 OK|성공|
|401 Unauthorized|실패|

```
{
    "message": "알림 내역 전체 조회 완료",
    "data": [
        {
            "id": 2,
            "domainType": "RESERVATION",
            "fkId": 1,
            "subject": "예약 신청 알림이 왔습니다.",
            "notificationType": "RESERVATION_APPLY",
            "createdAt": "2025-02-14T19:28:02.283667"
        },
        {
            "id": 4,
            "domainType": "RESERVATION",
            "fkId": 2,
            "subject": "예약 신청 알림이 왔습니다.",
            "notificationType": "RESERVATION_APPLY",
            "createdAt": "2025-02-14T19:31:37.663645"
        },
        {
            "id": 6,
            "domainType": "RESERVATION",
            "fkId": 2,
            "subject": "예약 취소 알림이 왔습니다.",
            "notificationType": "RESERVATION_CANCELED",
            "createdAt": "2025-02-14T19:41:39.448394"
        },
        {
            "id": 8,
            "domainType": "RESERVATION",
            "fkId": 1,
            "subject": "예약 승인 알림이 왔습니다.",
            "notificationType": "RESERVATION_APPROVED",
            "createdAt": "2025-02-14T19:48:44.419472"
        },
        {
            "id": 10,
            "domainType": "RESERVATION",
            "fkId": 1,
            "subject": "예약 승인 알림이 왔습니다.",
            "notificationType": "RESERVATION_APPROVED",
            "createdAt": "2025-02-14T19:52:43.047195"
        }
    ]
}
```