## SUMMARY
| URI | Description |
|:---|:---:|
|📌 **GET**  /photographers/me| [사진 작가 마이페이지 조회](#-사진-작가-마이페이지-조회-GET--photographersme) |
|📌 **PUT**  /photographers/setting|[사진 작가 계정 정보 수정](#-사진-작가-계정-정보-수정-PUT--photographerssetting)|
|📌 **PUT**  /photographers/me|[사진 작가 페이지 커스텀](#-사진-작가-페이지-커스텀-PUT--photographersme)|
|📌 **GET**  /photographers/{photographerId}| [사진 작가 개별 조회](#-사진-작가-개별-조회-GET--photographers-photographerId) |

<br />

## 📌 사진 작가 마이페이지 조회 **GET**  /photographers/me  
**📌 Request Parameters**
- Headers: Authorization


**Response Parameters**
| Field | Type | Description |
|:---|:---|:---|
|member||`email`, `nickname`, `profile`, `role`로 구성|
|email|string|사진작가의 이메일|
|nickname|string|사진작가의 닉네임|
|profile|string|사진작가의 프로필 사진|
|role|string|`ROLE_PHOTOGRAPHER`|
|photographerId|Long|사진작가 ID|
|lowestPay|Long|사진작가의 최저 가격|
|paymentImage|string|가격표 이미지|
|bio|string|사진 작가 소개|
|images||사진 작가 대표 이미지. 최대 10개 / `image1`~`image10`으로 구성|
|areas||사진 작가 활동 지역 리스트 / `areaId`, `metropolitan`, `city`로 구성|
|areaId|Long|지역 ID|
|metropolitan|string|지역 대분류|
|city|string|지역 소분류|
|unableSchedules||불가 스케줄 리스트 / `unableDates`로 구성|
|unableDates|LocalDateTime|불가 날짜. `yyyy-MM-ddThh:mm:ss`|
|sns||sns 리스트 / `hompage`, `instagram`, `kakaoChannel`, `twitter`, `naverBlog`로 구성|
|specialList||사진 작가 전문분야 리스트 / `keywords`로 구성|
|keywords|ENUM|`COUPLE` 커플스냅, `FREIND` 우정스냅, `GRADUATION` 졸업스냅, `WEDDING` 웨딩스냅, `FAMILY` 가족스냅, `ETC` 기타|
|tags||사진 작가 태그 리스트 / `tag1`, `tag2`, `tag3`로 구성|
|review||리뷰 관련 / `totalReview`, `averageScore`, `reviews`로 구성|
|totalReview|Integer|사진 작가의 리뷰 개수|
|averageScore|Double|사진 작가의 리뷰 평균 별점|
|reviews||리뷰 리스트 / `reviewId`, `plan`, `score`, `image`, `title`, `comment`로 구성|
|reviewId|Long|리뷰 ID|
|plan||예약 관련|
|score|Integer|별점|
|image|string|후기 사진|
|title|string|리뷰 제목|
|comment|string|리뷰 평| 
<br/>

**예시 요청/응답**
<br/>
📌 Request
```json
```

Response
```json
{
    "member": {
        "email": "photographerkim@email.com",
        "nickname": "사진작가예지",
        "profile": "http://ewha.com/ewha",
        "role": "ROLE_PHOTOGRAPHER"
    },
    "photographerId": 21,
    "lowestPay": 100000,
    "paymentImage": "https://www.kkday.com/ko/blog/wp-content/uploads/graduation_campus_photography_promotion.jpg",
    "bio": "개인스냅과 우정스냅을 낭만적인 느낌으로 찍어드립니다",
    "images": {
        "image1": "https://images.unsplash.com/photo-1536010305525-f7aa0834e2c7?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxzZWFyY2h8MTEyfHwlRUQlOTUlOUMlRUElQjUlQUQlMjAlRUMlOTclQUMlRUMlODQlQjF8ZW58MHx8MHx8fDA%3D&auto=format&fit=crop&w=500&q=60",
        "image2": "https://images.unsplash.com/photo-1475823678248-624fc6f85785?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxzZWFyY2h8NHx8JUVEJTk1JTlDJUVBJUI1JUFEJTIwJUVDJTk3JUFDJUVDJTg0JUIxfGVufDB8fDB8fHww&auto=format&fit=crop&w=500&q=60",
        "image3": "https://images.unsplash.com/photo-1505200063777-4a0b90b007c8?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxzZWFyY2h8NXx8JUVEJTk1JTlDJUVBJUI1JUFEJTIwJUVDJTk3JUFDJUVDJTg0JUIxfGVufDB8fDB8fHww&auto=format&fit=crop&w=500&q=60",
        "image4": "https://images.unsplash.com/photo-1556159916-26bf2ce06da9?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxzZWFyY2h8Mjd8fCVFRCU5NSU5QyVFQSVCNSVBRCUyMCVFQyU5NyVBQyVFQyU4NCVCMXxlbnwwfHwwfHx8MA%3D%3D&auto=format&fit=crop&w=500&q=60",
        "image5": "https://images.unsplash.com/photo-1669557465701-bc21f2c83d81?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxzZWFyY2h8MTAzfHwlRUQlOTUlOUMlRUElQjUlQUQlMjAlRUMlOTclQUMlRUMlODQlQjF8ZW58MHx8MHx8fDA%3D&auto=format&fit=crop&w=500&q=60",
        "image6": "https://images.unsplash.com/photo-1669557465702-f589e964fbc0?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxzZWFyY2h8MTE0fHwlRUQlOTUlOUMlRUElQjUlQUQlMjAlRUMlOTclQUMlRUMlODQlQjF8ZW58MHx8MHx8fDA%3D&auto=format&fit=crop&w=500&q=60",
        "image7": "https://images.unsplash.com/photo-1520512571425-be5116940a2c?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxzZWFyY2h8MTIxfHwlRUQlOTUlOUMlRUElQjUlQUQlMjAlRUMlOTclQUMlRUMlODQlQjF8ZW58MHx8MHx8fDA%3D&auto=format&fit=crop&w=500&q=60",
        "image8": null,
        "image9": null,
        "image10": null
    },
    "areas": [],
    "unableSchedules": {
        "unableDates": [
            "2023-10-06T00:00:00",
            "2023-10-20T00:00:00"
        ]
    },
    "sns": {
        "homepage": "https://naraphoto.com",
        "instagram": "naraphoto",
        "kakaoChannel": "https://pf.kakao.com/narasnap",
        "twitter": "",
        "naverBlog": ""
    },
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
    "review": {
        "totalReview": 0,
        "averageScore": "NaN",
        "reviews": [
            {
                "reviewId": 7,
                "plan": {
                    "planId": "f2ce844d-1b18-480f-ac78-548818e5c417",
                    "customer": {
                        "email": "tourlover@gmail.com",
                        "nickname": "traveler",
                        "profile": null,
                        "role": "ROLE_MEMBER"
                    },
                    "photographer": {
                        "email": "happysnap@gmail.com",
                        "nickname": "행복스냅",
                        "profile": "https://test.profile.com",
                        "role": "ROLE_PHOTOGRAPHER"
                    },
                    "planDate": "2022-11-05T15:00:00",
                    "time": "12:30",
                    "category": "FRIEND",
                    "people": 6,
                    "wishPlace": "이화여자대학교",
                    "price": null,
                    "request": "잘 부탁드립니다!",
                    "status": "REQUEST"
                },
                "score": 5,
                "image": "snap.jpg",
                "title": "멋진 사진 감사해요",
                "comment": "사진 너무 예쁘네요~ 감사합니다"
            }
        ]
    }
}
```


## 📌 사진 작가 계정 정보 수정 **PUT**  /photographers/setting 
**📌 Request Parameters**
- Headers: Authorization

| Field | Type | Description |
|:---|:---|:---|
|nickname|string|변경할 닉네임|
|profileImage|string|변경할 프로필 사진 URL|
|email|string|변경할 이메일|
|password|string|사용자의 비밀번호와 일치하지 않으면 500 에러 발생|


**Response Parameters**
| Field | Type | Description |
|:---|:---|:---|
|nickname|string|변경된 닉네임|
|profile|string|변경된 프로필 사진 URL|
|email|string|변경된 이메일|
|role|string|`ROLE_PHOTOGRAPHER`|

<br/>

**예시 요청/응답**
<br/>
📌 Request
```json
{
    "nickname" : "사진작가예지",
    "profileImage" : "http://ewha.com/ewha",
    "email" : "photographerkim@email.com",
    "password" : "kimyeji"
}
```

Response
```json
{
    "email": "photographerkim@email.com",
    "nickname": "사진작가예지",
    "profile": "http://ewha.com/ewha",
    "role": "ROLE_PHOTOGRAPHER"
}
```

## 📌 사진 작가 페이지 커스텀 **PUT**  /photographers/me  
**📌 Request Parameters**
- Headers: Authorization

| Field | Type | Description |
|:---|:---|:---|
|nickname|string|닉네임|
|profileImage|string|프로필 사진 URL|
|paymentImage|string|변경할 이메일|
|lowestPay|string|사용자의 비밀번호와 일치하지 않으면 500 에러 발생|
|nickname|string|닉네임|
|nickname|string|닉네임|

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

## 📌 사진 작가 개별 조회 **GET**  /photographers/{photographerId} 
**📌 Request Parameters**
- Headers: Authorization


**Response Parameters**
| Field | Type | Description |
|:---|:---|:---|
|member||`email`, `nickname`, `profile`, `role`로 구성|
|email|string|사진작가의 이메일|
|nickname|string|사진작가의 닉네임|
|profile|string|사진작가의 프로필 사진|
|role|string|`ROLE_PHOTOGRAPHER`|
|photographerId|Long|사진작가 ID|
|lowestPay|Long|사진작가의 최저 가격|
|paymentImage|string|가격표 이미지|
|bio|string|사진 작가 소개|
|images||사진 작가 대표 이미지. 최대 10개 / `image1`~`image10`으로 구성|
|areas||사진 작가 활동 지역 리스트 / `areaId`, `metropolitan`, `city`로 구성|
|areaId|Long|지역 ID|
|metropolitan|string|지역 대분류|
|city|string|지역 소분류|
|unableSchedules||불가 스케줄 리스트 / `unableDates`로 구성|
|unableDates|LocalDateTime|불가 날짜. `yyyy-MM-ddThh:mm:ss`|
|sns||sns 리스트 / `hompage`, `instagram`, `kakaoChannel`, `twitter`, `naverBlog`로 구성|
|specialList||사진 작가 전문분야 리스트 / `keywords`로 구성|
|keywords|ENUM|`COUPLE` 커플스냅, `FREIND` 우정스냅, `GRADUATION` 졸업스냅, `WEDDING` 웨딩스냅, `FAMILY` 가족스냅, `ETC` 기타|
|tags||사진 작가 태그 리스트 / `tag1`, `tag2`, `tag3`로 구성|
|review||리뷰 관련 / `totalReview`, `averageScore`, `reviews`로 구성|
|totalReview|Integer|사진 작가의 리뷰 개수|
|averageScore|Double|사진 작가의 리뷰 평균 별점|
|reviews||리뷰 리스트 / `reviewId`, `plan`, `score`, `image`, `title`, `comment`로 구성|
|reviewId|Long|리뷰 ID|
|plan||예약 관련|
|score|Integer|별점|
|image|string|후기 사진|
|title|string|리뷰 제목|
|comment|string|리뷰 평| 
<br/>

**예시 요청/응답**
<br/>
📌 Request
```json
```

Response
```json
{
    "member": {
        "email": "photographerkim@email.com",
        "nickname": "사진작가예지",
        "profile": "http://ewha.com/ewha",
        "role": "ROLE_PHOTOGRAPHER"
    },
    "photographerId": 21,
    "lowestPay": 100000,
    "paymentImage": "https://www.kkday.com/ko/blog/wp-content/uploads/graduation_campus_photography_promotion.jpg",
    "bio": "개인스냅과 우정스냅을 낭만적인 느낌으로 찍어드립니다",
    "images": {
        "image1": "https://images.unsplash.com/photo-1536010305525-f7aa0834e2c7?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxzZWFyY2h8MTEyfHwlRUQlOTUlOUMlRUElQjUlQUQlMjAlRUMlOTclQUMlRUMlODQlQjF8ZW58MHx8MHx8fDA%3D&auto=format&fit=crop&w=500&q=60",
        "image2": "https://images.unsplash.com/photo-1475823678248-624fc6f85785?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxzZWFyY2h8NHx8JUVEJTk1JTlDJUVBJUI1JUFEJTIwJUVDJTk3JUFDJUVDJTg0JUIxfGVufDB8fDB8fHww&auto=format&fit=crop&w=500&q=60",
        "image3": "https://images.unsplash.com/photo-1505200063777-4a0b90b007c8?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxzZWFyY2h8NXx8JUVEJTk1JTlDJUVBJUI1JUFEJTIwJUVDJTk3JUFDJUVDJTg0JUIxfGVufDB8fDB8fHww&auto=format&fit=crop&w=500&q=60",
        "image4": "https://images.unsplash.com/photo-1556159916-26bf2ce06da9?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxzZWFyY2h8Mjd8fCVFRCU5NSU5QyVFQSVCNSVBRCUyMCVFQyU5NyVBQyVFQyU4NCVCMXxlbnwwfHwwfHx8MA%3D%3D&auto=format&fit=crop&w=500&q=60",
        "image5": "https://images.unsplash.com/photo-1669557465701-bc21f2c83d81?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxzZWFyY2h8MTAzfHwlRUQlOTUlOUMlRUElQjUlQUQlMjAlRUMlOTclQUMlRUMlODQlQjF8ZW58MHx8MHx8fDA%3D&auto=format&fit=crop&w=500&q=60",
        "image6": "https://images.unsplash.com/photo-1669557465702-f589e964fbc0?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxzZWFyY2h8MTE0fHwlRUQlOTUlOUMlRUElQjUlQUQlMjAlRUMlOTclQUMlRUMlODQlQjF8ZW58MHx8MHx8fDA%3D&auto=format&fit=crop&w=500&q=60",
        "image7": "https://images.unsplash.com/photo-1520512571425-be5116940a2c?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxzZWFyY2h8MTIxfHwlRUQlOTUlOUMlRUElQjUlQUQlMjAlRUMlOTclQUMlRUMlODQlQjF8ZW58MHx8MHx8fDA%3D&auto=format&fit=crop&w=500&q=60",
        "image8": null,
        "image9": null,
        "image10": null
    },
    "areas": [],
    "unableSchedules": {
        "unableDates": [
            "2023-10-06T00:00:00",
            "2023-10-20T00:00:00"
        ]
    },
    "sns": {
        "homepage": "https://naraphoto.com",
        "instagram": "naraphoto",
        "kakaoChannel": "https://pf.kakao.com/narasnap",
        "twitter": "",
        "naverBlog": ""
    },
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
    "review": {
        "totalReview": 0,
        "averageScore": "NaN",
        "reviews": [
            {
                "reviewId": 7,
                "plan": {
                    "planId": "f2ce844d-1b18-480f-ac78-548818e5c417",
                    "customer": {
                        "email": "tourlover@gmail.com",
                        "nickname": "traveler",
                        "profile": null,
                        "role": "ROLE_MEMBER"
                    },
                    "photographer": {
                        "email": "happysnap@gmail.com",
                        "nickname": "행복스냅",
                        "profile": "https://test.profile.com",
                        "role": "ROLE_PHOTOGRAPHER"
                    },
                    "planDate": "2022-11-05T15:00:00",
                    "time": "12:30",
                    "category": "FRIEND",
                    "people": 6,
                    "wishPlace": "이화여자대학교",
                    "price": null,
                    "request": "잘 부탁드립니다!",
                    "status": "REQUEST"
                },
                "score": 5,
                "image": "snap.jpg",
                "title": "멋진 사진 감사해요",
                "comment": "사진 너무 예쁘네요~ 감사합니다"
            }
        ]
    }
}
```


## 📌 사진 작가 계정 정보 수정 **PUT**  /photographers/setting 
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