# 경기도 맛집 저장

## Request
- Method : POST
- URL : /restaurants/regions/gyeonggi?page={page}&size={size}
- Content-Type : -
- Authorization : -

## Response
|상태 코드|응답|
|---|---|
|201 Created|성공|

```
{
    "message": "경기도 맛집 정보 저장 완료",
    "data": [
        {
            "id": 124,
            "region": "경기도",
            "city": "부천시",
            "placeName": "명가추어탕",
            "addressName": "경기도 부천시 원종동 291-1번지",
            "roadAddressName": "경기도 부천시 원종로86번길 7",
            "phone": "032-678-1314",
            "longitude": "126.8097303",
            "latitude": "37.52380397"
        },
        {
            "id": 125,
            "region": "경기도",
            "city": "부천시",
            "placeName": "송도 숯불장어",
            "addressName": "경기도 부천시 상동 534-9번지",
            "roadAddressName": "경기도 부천시 길주로 81",
            "phone": "032-221-0505",
            "longitude": "126.7515325",
            "latitude": "37.50633295"
        }
    ]
}
```

# 맛집 검색

## Request
- Method : GET
- URL : /restaurants/search
- Content-Type : -
- Authorization : -

## Response
|상태 코드|응답|
|---|---|
|200 OK|성공|

```
{
    "message": "맛집 검색 완료",
    "data": [
        {
            "id": 1,
            "region": "경기도",
            "city": "성남시",
            "placeName": "두향",
            "addressName": "경기도 성남시 분당구 정자동 225번지",
            "roadAddressName": "경기도 성남시 분당구 불곡남로 5",
            "phone": "031-718-3344",
            "longitude": "127.1230194",
            "latitude": "37.35892569",
            "imageUrl": null,
            "recommendCount": 1
        }
    ]
}
```

# 맛집 대표 이미지 저장

## Request
- Method : POST
- URL : /restaurants/{restaurantId}/attachments
- Content-Type : multipart/form-data
- Authorization : -

|필드명|타입|필수 여부|설명|
|---|---|---|---|
|file|File|Y|음식점 대표 이미지|

## Response
|상태 코드|응답|
|---|---|
|200 OK|성공|

```
{
    "message": "파일 업로드 완료",
    "data": {
        "id": 1,
        "region": "경기도",
        "city": "성남시",
        "placeName": "두향",
        "addressName": "경기도 성남시 분당구 정자동 225번지",
        "roadAddressName": "경기도 성남시 분당구 불곡남로 5",
        "phone": "031-718-3344",
        "longitude": "127.1230194",
        "latitude": "37.35892569",
        "imageUrl": "https://travel-shooting-bucket.s3.ap-northeast-2.amazonaws.com/f0344477-12ab-4780-b23d-14a6de312bc8_%EB%91%90%ED%96%A5.jfif"
    }
}
```