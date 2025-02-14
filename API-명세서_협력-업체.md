# 업체 등록

## Request
- Method : POST
- URL : /admins/companies
- Content-Type : application/json
- Authorization : accessToken

|필드명|타입|필수 여부|설명|
|---|---|---|---|
|userId|Long|Y|업체 관리자 아이디|
|name|String|Y|업체명|
|description|String|Y|업체 설명|

```
{
    "userId": 1,
    "name": "스파르타 컴퍼니",
    "description": "교육 플랫폼 회사"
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
    "message": "업체 생성 완료",
    "data": {
        "id": 1,
        "userId": 1,
        "name": "스파르타 컴퍼니",
        "description": "교육 플랫폼 회사",
        "createdAt": "2025-02-14 15:32",
        "updatedAt": "2025-02-14 15:32"
    }
}
```

# 업체 수정

## Request
- Method : PATCH
- URL : /admins/companies/{companyId}
- Content-Type : application/json
- Authorization : accessToken

|필드명|타입|필수 여부|설명|
|---|---|---|---|
|description|String|Y|업체 설명|

```
{
    "description": "개발자 체험"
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
    "message": "업체 수정 완료",
    "data": {
        "id": 1,
        "userId": 1,
        "name": "스파르타 컴퍼니",
        "description": "개발자 체험",
        "createdAt": "2025-02-14 15:32",
        "updatedAt": "2025-02-14 15:32"
    }
}
```

# 업체 전체 조회

## Request
- Method : GET
- URL : /partners/companies
- Content-Type : -
- Authorization : accessToken

## Response
|상태 코드|응답|
|---|---|
|200 OK|성공|
|401 Unauthorized|실패|

```
{
    "message": "업체 전체 조회 완료",
    "data": [
        {
            "id": 1,
            "userId": 1,
            "name": "스파르타 컴퍼니",
            "description": "개발자 체험",
            "createdAt": "2025-02-14 15:32",
            "updatedAt": "2025-02-14 15:52"
        },
        {
            "id": 2,
            "userId": 1,
            "name": "스파르타 컴퍼니2",
            "description": "교육 플랫폼 회사",
            "createdAt": "2025-02-14 15:51",
            "updatedAt": "2025-02-14 15:51"
        }
    ]
}
```

# 업체 단건 조회

## Request
- Method : GET
- URL : /partners/companies/{companyId}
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
    "message": "업체 단건 조회 완료",
    "data": {
        "id": 1,
        "userId": 1,
        "name": "스파르타 컴퍼니",
        "description": "개발자 체험",
        "createdAt": "2025-02-14 15:32",
        "updatedAt": "2025-02-14 15:52"
    }
}
```

# 업체 삭제

## Request
- Method : DELETE
- URL : /partners/companies/{companyId}
- Content-Type : -
- Authorization : accessToken

## Response
|상태 코드|응답|
|---|---|
|200 OK|성공|
|401 Unauthorized|실패|
|404 Not Found|실패|

```
업체 삭제 완료
```