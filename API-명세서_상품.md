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
|상태 코드|
|---|
|201 Created|
|400 Bad Request|
|401 Unauthorized|
|403 Forbidden|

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
|상태 코드|
|---|
|200 OK|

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
|상태 코드|
|---|
|200 OK|
|401 Unauthorized|
|404 Not Found|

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
|상태 코드|
|---|
|200 OK|
|400 Bad Request|
|401 Unauthorized|
|403 Forbidden|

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
|상태 코드|
|---|
|200 OK|
|401 Unauthorized|
|403 Forbidden|
|404 Not Found|

```
레저/티켓 삭제 완료
```

# 상품 이미지 저장

## Request
- Method : POST
- URL : /leisure/{leisureId}/attachments
- Content-Type : multipart/form-data
- Authorization : accessToken

|필드명|타입|필수 여부|설명|
|---|---|---|---|
|files|File|Y|상품 이미지|

## Response
|상태 코드|
|---|
|200 OK|
|401 Unauthorized|
|404 Not Found|

```
{
    "message": "파일 업로드 완료",
    "data": [
        {
            "id": 1,
            "fileName": "6_(ESH) 관계기관 점검관리_등록 화면 관계법령 기준 정보 수정 위치 통보 요청.xlsx_240514.zip",
            "url": "https://travel-shooting-bucket.s3.ap-northeast-2.amazonaws.com/ec751019-dd21-46cc-9c14-ba6732e08daa_6_%28ESH%29%20%EA%B4%80%EA%B3%84%EA%B8%B0%EA%B4%80%20%EC%A0%90%EA%B2%80%EA%B4%80%EB%A6%AC_%EB%93%B1%EB%A1%9D%20%ED%99%94%EB%A9%B4%20%EA%B4%80%EA%B3%84%EB%B2%95%EB%A0%B9%20%EA%B8%B0%EC%A4%80%20%EC%A0%95%EB%B3%B4%20%EC%88%98%EC%A0%95%20%EC%9C%84%EC%B9%98%20%ED%86%B5%EB%B3%B4%20%EC%9A%94%EC%B2%AD.xlsx_240514.zip"
        },
        {
            "id": 2,
            "fileName": "6_123_240514.zip",
            "url": "https://travel-shooting-bucket.s3.ap-northeast-2.amazonaws.com/9fc1f236-3cb5-4ce2-9106-a7dcf261b209_6_123_240514.zip"
        },
        {
            "id": 3,
            "fileName": "6_리포트 화면 개발.txt_240514.zip",
            "url": "https://travel-shooting-bucket.s3.ap-northeast-2.amazonaws.com/b090217b-429d-41ba-9283-debfea3504a6_6_%EB%A6%AC%ED%8F%AC%ED%8A%B8%20%ED%99%94%EB%A9%B4%20%EA%B0%9C%EB%B0%9C.txt_240514.zip"
        }
    ]
}
```

# 상품 이미지 삭제

## Request
- Method : DELETE
- URL : /leisure/{leisureId}/attachments/{attachmentId}
- Content-Type : -
- Authorization : accessToken

## Response
|상태 코드|
|---|
|204 No Content|
|401 Unauthorized|
|404 Not Found|