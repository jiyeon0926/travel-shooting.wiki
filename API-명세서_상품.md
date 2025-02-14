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

# 상품 전체 조회

## Request
- Method : GET
- URL : /products
- Content-Type : -
- Authorization : accessToken

## Response
|상태 코드|응답|
|---|---|
|200 OK|성공|

```
{
    "message": "레저/티켓 전체 조회 완료",
    "data": [
        {
            "id": 1,
            "companyId": 1,
            "name": "백엔드 직무 체험",
            "description": "백엔드 직무 체험",
            "price": 20000,
            "address": "서울 종로구 효자로 33",
            "saleStartAt": "2025-01-30",
            "saleEndAt": "2025-02-28",
            "createdAt": "2025-02-14T16:21:32.629442",
            "updatedAt": "2025-02-14T16:21:32.629442"
        },
        {
            "id": 2,
            "companyId": 1,
            "name": "프론트엔드 직무 체험",
            "description": "프론트엔드 직무 체험",
            "price": 20000,
            "address": "서울 종로구 효자로 33",
            "saleStartAt": "2025-01-30",
            "saleEndAt": "2025-02-28",
            "createdAt": "2025-02-14T16:24:34.421935",
            "updatedAt": "2025-02-14T16:24:34.421935"
        }
    ]
}
```

# 상품 단건 조회

## Request
- Method : GET
- URL : /companies/{companyId}/products/{productId}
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
    "message": "레저/티켓 단건 조회 완료",
    "data": {
        "id": 1,
        "companyId": 1,
        "name": "백엔드 직무 체험",
        "description": "백엔드 직무 체험",
        "price": 30000,
        "address": "서울 종로구 효자로 33",
        "saleStartAt": "2025-02-14",
        "saleEndAt": "2025-02-28",
        "createdAt": "2025-02-14T16:21:32.629442",
        "updatedAt": "2025-02-14T16:42:53.435642",
        "parts": [
            {
                "id": 1,
                "openAt": "14:00:00",
                "closeAt": "16:00:00",
                "maxQuantity": 10
            },
            {
                "id": 3,
                "openAt": "15:00:00",
                "closeAt": "17:00:00",
                "maxQuantity": 10
            }
        ]
    }
}
```

# 상품 수정

## Request
- Method : PATCH
- URL : /partners/companies/{companyId}/products/{productId}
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
    "price": 30000,
    "address": "서울 종로구 효자로 33",
    "saleStartAt": "2025-02-14",
    "saleEndAt": "2025-02-28"
}
```

## Response
|상태 코드|응답|
|---|---|
|200 OK|성공|
|400 Bad Request|실패|
|401 Unauthorized|실패|
|403 Forbidden|실패|

```
{
    "message": "레저/티켓 수정 완료",
    "data": {
        "id": 1,
        "companyId": 1,
        "name": "백엔드 직무 체험",
        "description": "백엔드 직무 체험",
        "price": 30000,
        "address": "서울 종로구 효자로 33",
        "saleStartAt": "2025-02-14",
        "saleEndAt": "2025-02-28",
        "createdAt": "2025-02-14T16:21:32.629442",
        "updatedAt": "2025-02-14T16:42:53.435642"
    }
}
```

# 상품 삭제

## Request
- Method : DELETE
- URL : /partners/companies/{companyId}/products/{productId}
- Content-Type : -
- Authorization : accessToken

## Response
|상태 코드|응답|
|---|---|
|200 OK|성공|
|401 Unauthorized|실패|
|403 Forbidden|실패|
|404 Not Found|실패|
|409 CONFLICT|실패|

```
레저/티켓 삭제 완료
```