# 포스터 작성

## Request
- Method : POST
- URL : /posters
- Content-Type : application/json
- Authorization : accessToken

|필드명|타입|필수 여부|설명|
|---|---|---|---|
|paymentId|Long|Y|결제 아이디|
|expenses|Integer|Y|여행 경비|
|restaurantId|Long|N|맛집 아이디|
|title|String|Y|제목|
|content|String|Y|내용|
|travelStartAt|LocalDateTime|Y|여행 시작 날짜|
|travelEndAt|LocalDateTime|Y|여행 종료 날짜|

```
{
    "paymentId": 4,
    "expenses": 150000,
    "restaurantId": 1,
    "title": "백엔드 직무 체험 후기",
    "content": "Spring Boot를 사용해 가벼운 웹 사이트를 만들었습니다. 백엔드 직무 체험 이외 다른 직무 체험도 많으니 취준생 친구와 같이 경험해보면 좋을 것 같아요! IT 체험 코스로 추천합니다👍",
    "travelStartAt": "2025-02-14T00:00:00",
    "travelEndAt": "2025-02-15T00:00:00"
}
```

## Response
|상태 코드|
|---|
|201 Created|
|400 Bad Request|
|401 Unauthorized|
|404 Not Found|

```
{
    "message": "포스터 생성 완료",
    "data": {
        "id": 1,
        "userId": 4,
        "restaurantId": 1,
        "paymentId": 4,
        "expenses": 150000,
        "title": "백엔드 직무 체험 후기",
        "content": "Spring Boot를 사용해 가벼운 웹 사이트를 만들었습니다. 백엔드 직무 체험 이외 다른 직무 체험도 많으니 취준생 친구와 같이 경험해보면 좋을 것 같아요! IT 체험 코스로 추천합니다👍",
        "travelStartAt": "2025-02-14T00:00:00",
        "travelEndAt": "2025-02-15T00:00:00",
        "likes": 0,
        "createdAt": "2025-02-15T22:08:10.2267438",
        "updatedAt": "2025-02-15T22:08:10.2267438"
    }
}
```

# 포스터 수정

## Request
- Method : PATCH
- URL : /posters/{posterId}
- Content-Type : application/json
- Authorization : accessToken

|필드명|타입|필수 여부|설명|
|---|---|---|---|
|paymentId|Long|Y|결제 아이디|
|expenses|Integer|Y|여행 경비|
|restaurantId|Long|N|맛집 아이디|
|title|String|Y|제목|
|content|String|Y|내용|
|travelStartAt|LocalDateTime|Y|여행 시작 날짜|
|travelEndAt|LocalDateTime|Y|여행 종료 날짜|

```
{
    "paymentId": 4,
    "expenses": 150000,
    "restaurantId": 1,
    "title": "백엔드 직무 체험 추천합니다!",
    "content": "Spring Boot를 사용해 가벼운 웹 사이트를 만들었습니다. 백엔드 직무 체험 이외 다른 직무 체험도 많으니 취준생 친구와 같이 경험해보면 좋을 것 같아요! IT 체험 코스로 추천합니다👍",
    "travelStartAt": "2025-02-14T00:00:00",
    "travelEndAt": "2025-02-15T00:00:00"
}
```

## Response
|상태 코드|
|---|
|201 Created|
|400 Bad Request|
|401 Unauthorized|
|404 Not Found|

```
{
    "message": "포스터 수정 완료",
    "data": {
        "id": 1,
        "userId": 4,
        "restaurantId": 1,
        "paymentId": 4,
        "expenses": 150000,
        "title": "백엔드 직무 체험 추천합니다!",
        "content": "Spring Boot를 사용해 가벼운 웹 사이트를 만들었습니다. 백엔드 직무 체험 이외 다른 직무 체험도 많으니 취준생 친구와 같이 경험해보면 좋을 것 같아요! IT 체험 코스로 추천합니다👍",
        "travelStartAt": "2025-02-14T00:00:00",
        "travelEndAt": "2025-02-15T00:00:00",
        "likes": 0,
        "createdAt": "2025-02-14T22:08:10.226744",
        "updatedAt": "2025-02-14T22:08:10.226744"
    }
}
```

# 포스터 단건 조회

## Request
- Method : GET
- URL : /posters/{posterId}
- Content-Type : -
- Authorization : -

## Response
|상태 코드|
|---|
|200 OK|
|404 Not Found|

```
{
    "message": "포스터 단 건 조회 완료",
    "data": {
        "id": 1,
        "userId": 4,
        "restaurantId": 1,
        "paymentId": 4,
        "expenses": 150000,
        "title": "백엔드 직무 체험 추천합니다!",
        "content": "Spring Boot를 사용해 가벼운 웹 사이트를 만들었습니다. 백엔드 직무 체험 이외 다른 직무 체험도 많으니 취준생 친구와 같이 경험해보면 좋을 것 같아요! IT 체험 코스로 추천합니다👍",
        "travelStartAt": "2025-02-14T00:00:00",
        "travelEndAt": "2025-02-15T00:00:00",
        "likes": 0,
        "createdAt": "2025-02-14T22:08:10.226744",
        "updatedAt": "2025-02-14T22:24:33.484851"
    }
}
```

# 포스터 검색

## Request
- Method : GET
- URL : /posters/search
- Content-Type : -
- Authorization : -

|파라미터|타입|필수 여부|설명|
|---|---|---|---|
|minExpenses|Integer|N|최소 예상 경비|
|maxExpenses|Integer|N|최대 예상 경비|
|travelStartAt|LocalDate|N|여행 시작 날짜|
|travelEndAt|LocalDate|N|여행 종료 날짜|
|days|Integer|N|여행 기간 (일)|
|month|Integer|N|여행하는 월 (1 ~ 12)|

## Response
|상태 코드|
|---|
|200 OK|

```
{
    "message": "여행 코스 검색 완료",
    "data": [
        {
            "id": 1,
            "userId": 4,
            "restaurantId": 1,
            "paymentId": 4,
            "expenses": 150000,
            "title": "백엔드 직무 체험 추천합니다!",
            "content": "Spring Boot를 사용해 가벼운 웹 사이트를 만들었습니다. 백엔드 직무 체험 이외 다른 직무 체험도 많으니 취준생 친구와 같이 경험해보면 좋을 것 같아요! IT 체험 코스로 추천합니다👍",
            "travelStartAt": "2025-02-14T00:00:00",
            "travelEndAt": "2025-02-15T00:00:00",
            "likes": 0,
            "createdAt": "2025-02-14T22:08:10.226744",
            "updatedAt": "2025-02-14T22:24:33.484851"
        }
    ]
}
```

# 포스터 삭제

## Request
- Method : DELETE
- URL : /posters/{posterId}
- Content-Type : -
- Authorization : accessToken

## Response
|상태 코드|
|---|
|200 OK|
|401 Unauthorized|
|404 Not Found|

```
포스터 삭제 완료
```

# 포스터 파일 업로드

## Request
- Method : POST
- URL : /posters/{posterId}/attachments
- Content-Type : multipart/form-data
- Authorization : accessToken

|필드명|타입|필수 여부|설명|
|---|---|---|---|
|files|File|Y|포스터 파일 업로드|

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
            "fileName": "운영 데이터를 개발로 가져오는 방법.txt",
            "url": "https://travel-shooting-bucket.s3.ap-northeast-2.amazonaws.com/b7d1c4d6-91ec-4065-bfd7-36ae898bd710_%EC%9A%B4%EC%98%81%20%EB%8D%B0%EC%9D%B4%ED%84%B0%EB%A5%BC%20%EA%B0%9C%EB%B0%9C%EB%A1%9C%20%EA%B0%80%EC%A0%B8%EC%98%A4%EB%8A%94%20%EB%B0%A9%EB%B2%95.txt"
        }
    ]
}
```

# 포스터 이미지 삭제

## Request
- Method : DELETE
- URL : /posters/{posterId}/attachments/{attachmentId}
- Content-Type : -
- Authorization : accessToken

## Response
|상태 코드|
|---|
|204 No Content|
|401 Unauthorized|
|404 Not Found|

# 포스터 파일 조회

## Request
- Method : GET
- URL : /posters/{posterId}/attachments
- Content-Type : -
- Authorization : accessToken

## Response
|상태 코드|
|---|
|200 OK|
|401 Unauthorized|