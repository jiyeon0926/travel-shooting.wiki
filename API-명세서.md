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
|상태 코드|응답|
|---|---|
|201 Created|성공|
|400 Bad Request|실패|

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
|userReqDto|JSON|Y|관리자 정보|
|file|File|N|프로필 이미지|

```
{
  "email": "admin1@naver.com",
  "name": "관리자",
  "password": "Admin123@"
}
```

## Response
|상태 코드|응답|
|---|---|
|201 Created|성공|
|400 Bad Request|실패|

```
{
    "message": "관리자 회원가입 완료",
    "data": {
        "id": 2,
        "email": "admin1@naver.com",
        "name": "관리자",
        "role": "ADMIN",
        "imageUrl": null
    }
}
```

# 로그인

## Request
- Method : POST
- URL : /users/login
- Content-Type : application/json
- Authorization : -

|필드명|타입|필수 여부|설명|
|---|---|---|---|
|email|String|Y|이메일|
|password|String|Y|비밀번호|

```
{
  "email": "user2@naver.com",
  "password": "User123@"
}
```

## Response
|상태 코드|응답|
|---|---|
|200 OK|성공|
|400 Bad Request|실패|
|404 Not Found|실패|

```
{
    "message": "로그인 완료",
    "data": {
        "tokenAuthScheme": "Bearer",
        "accessToken": "eyJhbGciOiJIUzI1NiJ9.eyJzdWIiOiJ1c2VyMkBuYXZlci5jb20iLCJpYXQiOjE3Mzk1MTE3MjIsImV4cCI6MTczOTUxMjYyMiwicm9sZSI6IlVTRVIifQ.NtDvMJgX2NY9xCs3R-cMCcnOW-jmg-SUrCP3YBTUu8U",
        "refreshToken": "eyJhbGciOiJIUzI1NiJ9.eyJzdWIiOiJ1c2VyMkBuYXZlci5jb20iLCJpYXQiOjE3Mzk1MTE3MjIsImV4cCI6MTc0MDExNjUyMn0.onZ42GoPiSBq9O2jcV1DE7fUclv50XhIyFwmwLQRgxw"
    }
}
```

# 로그아웃

## Request
- Method : POST
- URL : /users/logout
- Content-Type : -
- Authorization : accessToken

## Response
|상태 코드|응답|
|---|---|
|200 OK|성공|
|401 Unauthorized|실패|

```
로그아웃 되었습니다.
```

# 비밀번호 변경

## Request
- Method : PUT
- URL : /users/{userId}/password
- Content-Type : application/json
- Authorization : accessToken

|필드명|타입|필수 여부|설명|
|---|---|---|---|
|oldPassword|String|Y|기존 비밀번호|
|newPassword|String|Y|새 비밀번호|

```
{
    "oldPassword": "User123@",
    "newPassword": "User124@"
}
```

## Response
|상태 코드|응답|
|---|---|
|200 OK|성공|
|400 Bad Request|실패|
|401 Unauthorized|실패|

```
비밀번호 변경 완료
```

# 비밀번호 변경

## Request
- Method : DELETE
- URL : /users/{userId}
- Content-Type : application/json
- Authorization : accessToken

|필드명|타입|필수 여부|설명|
|---|---|---|---|
|password|String|Y|비밀번호 인증 후 회원탈퇴|

```
{
    "password": "User123@"
}
```

## Response
|상태 코드|응답|
|---|---|
|200 OK|성공|
|400 Bad Request|실패|
|401 Unauthorized|실패|

```
회원 탈퇴 성공
```