## SUMMARY
| URI | Description |
|:---|:---:|
|📌 **POST**  /hearts| [좋아요 생성](#-좋아요-생성-POST--hearts) |
|📌 **DELETE**  /hearts|[좋아요 취소](#-좋아요-취소-DELETE--hearts)|
|📌 **GET**  /hearts|[좋아요 모아보기](#-좋아요-모아보기-GET--hearts)|

<br />

## 📌 좋아요 생성 **POST**  /hearts  
**📌 Request Parameters**
- Headers: Authorization

| Field | Type | Description |
|:---|:---|:---|
|photographerId|Long|좋아하는 작가의 ID|


**Response Parameters**
| Field | Type | Description |
|:---|:---|:---|
|heartId|Long|좋아요 ID|
|memberName|string|사용자의 닉네임|
|photographerName|string|사진작가의 닉네임|
|message|String|"좋아요를 눌렀습니다."|

<br/>

**예시 요청/응답**
<br/>
📌 Request
```json
{
    "photographerId" : 23
}
```

Response
```json
{
    "heartId": 4,
    "memberName": "yeji",
    "photographerName": "강지석",
    "message": "좋아요를 눌렀습니다."
}
```


## 📌 좋아요 취소 **DELETE**  /hearts  
**📌 Request Parameters**
- Headers: Authorization

| Field | Type | Description |
|:---|:---|:---|
|photographerId|Long|좋아요를 눌렀던 작가의 ID|


**Response Parameters**
| Field | Type | Description |
|:---|:---|:---|
|memberName|string|사용자의 닉네임|
|photographerName|string|사진작가의 닉네임|
|message|String|"좋아요를 취소했습니다."|

<br/>

**예시 요청/응답**
<br/>
📌 Request
```json
{
    "photographerId" : 23
}
```

Response
```json
{
    "memberName": "yeji",
    "photographerName": "강지석",
    "message": "좋아요를 취소했습니다."
}
```

## 📌 좋아요 모아보기 **GET**  /hearts  
**📌 Request Parameters**
- Headers: Authorization


**Response Parameters**
| Field | Type | Description |
|:---|:---|:---|
|photographerId|Long|사진작가 ID|
|nickname|string|사진작가의 닉네임|
|lowestPay|Long|사진작가의 최저 가격|
|image|String|사진 작가 썸네일|
|areas||사진 작가 활동 지역 리스트 / `areaId`, `metropolitan`, `city`로 구성|
|areaId|Long|지역 ID|
|metropolitan|String|지역 대분류|
|city|String|지역 소분류|
|specialList||사진 작가 전문분야 리스트 / `keywords`로 구성|
|keywords|ENUM|`COUPLE` 커플스냅, `FREIND` 우정스냅, `GRADUATION` 졸업스냅, `WEDDING` 웨딩스냅, `FAMILY` 가족스냅, `ETC` 기타|
|tags||사진 작가 태그 리스트 / `tag1`, `tag2`, `tag3`로 구성|
|totalReview|Integer|사진 작가의 후기 개수|
|averageScore|Double|사진 작가의 후기 평균 별점|

<br/>

**예시 요청/응답**
<br/>
📌 Request
```json
```

Response
```json
[
    {
        "photographerId": 21,
        "nickname": "한나라",
        "lowestPay": 120000,
        "image": "https://images.unsplash.com/photo-1536010305525-f7aa0834e2c7?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxzZWFyY2h8MTEyfHwlRUQlOTUlOUMlRUElQjUlQUQlMjAlRUMlOTclQUMlRUMlODQlQjF8ZW58MHx8MHx8fDA%3D&auto=format&fit=crop&w=500&q=60",
        "areas": [],
        "specialList": {
            "keywords": [
                "FRIEND"
            ]
        },
        "tags": {
            "tag1": "아련",
            "tag2": "낭만",
            "tag3": "몽환적"
        },
        "totalReview": 0,
        "averageScore": "NaN"
    },
    {
        "photographerId": 22,
        "nickname": "유진아",
        "lowestPay": 100000,
        "image": "https://images.unsplash.com/photo-1541339907198-e08756dedf3f?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxzZWFyY2h8ODR8fCVFQyVBMSVCOCVFQyU5NyU4NSVFQyU4QSVBNCVFQiU4MyU4NXxlbnwwfHwwfHx8MA%3D%3D&auto=format&fit=crop&w=500&q=60",
        "areas": [
            {
                "areaId": 5,
                "metropolitan": "서울",
                "city": "신림/서울대/사당/동작"
            },
            {
                "areaId": 9,
                "metropolitan": "서울",
                "city": "신촌/홍대/합정/연남"
            },
            {
                "areaId": 12,
                "metropolitan": "서울",
                "city": "종로/대학로/동묘"
            },
            {
                "areaId": 13,
                "metropolitan": "서울",
                "city": "성신여대/성북/월곡"
            },
            {
                "areaId": 14,
                "metropolitan": "서울",
                "city": "이태원/용산/서울역"
            },
            {
                "areaId": 18,
                "metropolitan": "서울",
                "city": "회기/고려대/청량리/신설동"
            },
            {
                "areaId": 20,
                "metropolitan": "서울",
                "city": "왕십리/성수/금호"
            },
            {
                "areaId": 22,
                "metropolitan": "서울",
                "city": "상봉/중랑/면목"
            },
            {
                "areaId": 23,
                "metropolitan": "서울",
                "city": "태릉/노원/도봉/창동"
            }
        ],
        "specialList": {
            "keywords": [
                "FRIEND",
                "GRADUATION"
            ]
        },
        "tags": {
            "tag1": "우정",
            "tag2": "청춘",
            "tag3": "행복"
        },
        "totalReview": 0,
        "averageScore": "NaN"
    },
    {
        "photographerId": 23,
        "nickname": "강지석",
        "lowestPay": 200000,
        "image": "https://images.unsplash.com/photo-1603367563698-67012943fd67?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxzZWFyY2h8Njh8fCVFQSVCMCU4MCVFQyVBMSVCMSVFQyU4MiVBQyVFQyVBNyU4NHxlbnwwfHwwfHx8MA%3D%3D&auto=format&fit=crop&w=500&q=60",
        "areas": [],
        "specialList": {
            "keywords": [
                "FAMILY"
            ]
        },
        "tags": {
            "tag1": "가족",
            "tag2": "사랑",
            "tag3": "행복"
        },
        "totalReview": 0,
        "averageScore": "NaN"
    }
]
```