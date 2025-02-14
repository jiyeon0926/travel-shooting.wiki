# 사용자 회원가입

## Request
- Method : POST
- URL : /users/signup
- Content-Type : multipart/form-data
- Authorization : -

|필드명|타입|필수 여부|설명|
|---|---|---|---|
|userReqDto|JSON|Y|회원 정보|
|file|File|N|프로필 이미지|

```
{
  "email": "user1@naver.com",
  "name": "유저1",
  "password": "User123@"
}
```

## Response
- 상태코드 : 201 Created, 400 Bad Request
```
{
    "message": "사용자 회원가입 완료",
    "data": {
        "id": 1,
        "email": "user1@naver.com",
        "name": "유저1",
        "role": "USER",
        "imageUrl": "https://travel-shooting-bucket.s3.ap-northeast-2.amazonaws.com/0763ac0a-9acd-408d-b052-e2007296db69_travel-shooting%20%EC%B5%9C%EC%A2%85.png"
    }
}
```

# 관리자 회원가입

## Request
- Method : POST
- URL : /admins
- Content-Type : multipart/form-data
- Authorization : -

|필드명|타입|필수 여부|설명|
|---|---|---|---|
|userReqDto|JSON|Y|회원 정보|
|file|File|N|프로필 이미지|

```
{
  "email": "user2@naver.com",
  "name": "유저2",
  "password": "User123@"
}
```

## Response
- 상태코드 : 201 Created, 400 Bad Request
```
{
    "message": "관리자 회원가입 완료",
    "data": {
        "id": 2,
        "email": "user2@naver.com",
        "name": "유저2",
        "role": "ADMIN",
        "imageUrl": "https://travel-shooting-bucket.s3.ap-northeast-2.amazonaws.com/0763ac0a-9acd-408d-b052-e2007296db69_travel-shooting%20%EC%B5%9C%EC%A2%85.png"
    }
}
```