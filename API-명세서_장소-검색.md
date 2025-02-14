# 장소 검색

## Request
- Method : GET
- URL : /locals?keyword={keyword}&page={page}&size={size}
- Content-Type : -
- Authorization : -

## Response
|상태 코드|응답|
|---|---|
|200 OK|성공|

```
{
    "message": "장소 검색 완료",
    "data": [
        {
            "id": 18619553,
            "categoryName": "여행 > 관광,명소 > 문화유적 > 고궁,궁",
            "placeName": "경복궁",
            "addressName": "서울 종로구 세종로 1-1",
            "roadAddressName": "서울 종로구 사직로 161",
            "phone": "02-3700-3900",
            "longitude": "126.97689786832184",
            "latitude": "37.577613288258206"
        },
        {
            "id": 21160823,
            "categoryName": "교통,수송 > 지하철,전철 > 수도권3호선",
            "placeName": "경복궁역 3호선",
            "addressName": "서울 종로구 적선동 81-1",
            "roadAddressName": "서울 종로구 사직로 지하 130",
            "phone": "02-6110-3271",
            "longitude": "126.973691352767",
            "latitude": "37.5758061234865"
        },
        {
            "id": 17577343,
            "categoryName": "교통,수송 > 교통시설 > 주차장",
            "placeName": "경복궁 주차장",
            "addressName": "서울 종로구 세종로 1-1",
            "roadAddressName": "서울 종로구 사직로 161",
            "phone": "02-736-9536",
            "longitude": "126.97891528167602",
            "latitude": "37.57737760533285"
        },
        {
            "id": 20893851,
            "categoryName": "여행 > 관광,명소 > 문화유적",
            "placeName": "경복궁 교태전",
            "addressName": "서울 종로구 세종로 1-1",
            "roadAddressName": "",
            "phone": "",
            "longitude": "126.977086209549",
            "latitude": "37.5799441965917"
        },
        {
            "id": 18619551,
            "categoryName": "여행 > 관광,명소 > 문화유적",
            "placeName": "경복궁 경회루",
            "addressName": "서울 종로구 세종로 1-1",
            "roadAddressName": "",
            "phone": "",
            "longitude": "126.976035671158",
            "latitude": "37.5797746011469"
        }
    ]
}
```