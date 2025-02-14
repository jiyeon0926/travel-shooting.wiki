# 포스터 좋아요

## Request
- Method : POST
- URL : /posters/{posterId}/likes
- Content-Type : -
- Authorization : accessToken

## Response
|상태 코드|응답|
|---|---|
|200 OK|성공|
|401 Unauthorized|실패|
|404 Not Found|실패|

```
좋아요를 눌렀습니다.
```

# 포스터 좋아요 취소

## Request
- Method : DELETE
- URL : /posters/{posterId}/likes
- Content-Type : -
- Authorization : accessToken

## Response
|상태 코드|응답|
|---|---|
|200 OK|성공|
|401 Unauthorized|실패|
|404 Not Found|실패|

```
좋아요를 취소 했습니다.
```

# 사용자가 좋아요한 포스터 전체 조회

## Request
- Method : GET
- URL : /posters/likes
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
    "message": "좋아요한 포스터 전체 조회 완료",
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
            "likes": 1,
            "createdAt": "2025-02-14T22:08:10.226744",
            "updatedAt": "2025-02-14T22:24:33.484851"
        }
    ]
}
```