# 상품 등록

## Request
- Method : POST
- URL : /partners/companies/{companyId}/products
- Content-Type : application/json
- Authorization : accessToken

|필드명|타입|필수 여부|설명|
|---|---|---|---|
|name|String|Y|상품명|
|description|String|Y|상품 설명|
|price|Integer|Y|가격|
|address|String|Y|주소|
|saleStartAt|LocalDate|Y|판매 시작일|
|saleEndAt|LocalDate|Y|판매 종료일|

```
{
    "name": "백엔드 직무 체험",
    "description": "백엔드 직무 체험",
    "price": 20000,
    "address": "서울 종로구 효자로 33",
    "saleStartAt": "2025-01-30",
    "saleEndAt": "2025-02-28"
}
```

## Response
|상태 코드|응답|
|---|---|
|201 Created|성공|
|400 Bad Request|실패|
|401 Unauthorized|실패|
|403 Forbidden|실패|

```
{
    "message": "레저/티켓 생성 완료",
    "data": {
        "id": 1,
        "companyId": 1,
        "name": "백엔드 직무 체험",
        "description": "백엔드 직무 체험",
        "price": 20000,
        "address": "서울 종로구 효자로 33",
        "saleStartAt": "2025-01-30",
        "saleEndAt": "2025-02-28",
        "createdAt": "2025-02-14T16:21:32.6294417",
        "updatedAt": "2025-02-14T16:21:32.6294417"
    }
}
```