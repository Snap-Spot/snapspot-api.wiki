## SUMMARY
| URI | Description |
|:---|:---:|
|📌 **GET**  /photographers/me| [사진 작가 마이페이지 조회](#-사진-작가-마이페이지-조회-GET--photographersme) |
|📌 **PUT**  /photographers/setting|[사진 작가 계정 정보 수정](#-사진-작가-계정-정보-수정-PUT--photographerssetting)|
|📌 **PUT**  /photographers/me|[사진 작가 페이지 커스텀](#-사진-작가-페이지-커스텀-PUT--photographersme)|
|📌 **GET**  /photographers/{photographerId}| [사진 작가 개별 조회](#-사진-작가-개별-조회-GET--photographersphotographerId) |
|**GET**  /photographers?areaId={areaId}&special={special}&ableDate={date}&sort={sort}| [사진 작가 목록 조회](#사진-작가-목록-조회-GET--photographersareaIdareaIdspecialspecialableDatedatesortsort) |
|**GET**  /photographers/search?keyword={keyword}| [사진 작가 검색](#사진-작가-검색-GET--photographerssearchkeywordkeyword) |
|**GET**  /photographers/name| [사진 작가 이름 목록 조회](#사진-작가-이름-목록-조회-GET--photographersname) |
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
|images||사진 작가 대표 이미지. 최대 10개<br>`image1`~`image10`으로 구성|
|areas||사진 작가 활동 지역 리스트<br>`areaId`, `metropolitan`, `city`로 구성|
|areaId|Long|지역 ID|
|metropolitan|string|지역 대분류|
|city|string|지역 소분류|
|unableSchedules||불가 스케줄 리스트<br>`unableDates`로 구성|
|unableDates|LocalDateTime|불가 날짜<br>`yyyy-MM-ddThh:mm:ss`|
|sns||sns 리스트<br>`hompage`, `instagram`, `kakaoChannel`, `twitter`, `naverBlog`로 구성|
|specialList||사진 작가 전문분야 리스트<br>`keywords`로 구성|
|keywords|string|`COUPLE` 커플스냅, `FREIND` 우정스냅, `GRADUATION` 졸업스냅, `WEDDING` 웨딩스냅, `FAMILY` 가족스냅, `ETC` 기타|
|tags||사진 작가 태그 리스트<br>`tag1`, `tag2`, `tag3`로 구성|
|review||리뷰 관련<br>`totalReview`, `averageScore`, `reviews`로 구성|
|totalReview|Integer|사진 작가의 리뷰 개수|
|averageScore|Double|사진 작가의 리뷰 평균 별점|
|reviews||리뷰 리스트<br>`reviewId`, `plan`, `score`, `image`, `title`, `comment`로 구성|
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
|paymentImage|string|가격표 이미지|
|lowestPay|string|최저 가격|
|bio|string|소개|
|areaId|Long|작가의 활동 지역. 여러 개 입력 가능|
|sns||sns<br>`hompage`, `instagram`, `kakaoChannel`, `twitter`, `naverBlog`로 구성|
|instagram|string|인스타그램 계정|
|twitter|string|트위터 계정|
|kakaoChannel|string|카카오톡 채널|
|naverBlog|string|네이버 블로그 주소|
|homepage|string|홈페이지 주소|
|specialList|string|사진 작가 전문분야 리스트. 여러 개 입력 가능<br>`COUPLE` 커플스냅, `FREIND` 우정스냅, `GRADUATION` 졸업스냅, `WEDDING` 웨딩스냅, `FAMILY` 가족스냅, `ETC` 기타|
|tag||태그<br>`tag1`, `tag2`, `tag3`로 구성|
|tag1|string|태그 1|
|unableDates|LocalDateTime|불가 날짜 리스트. 여러 개 입력 가능<br>`yyyy-MM-ddThh:mm:ss`|
|image||사진 작가 대표 이미지. 최대 10개<br>`image1`~`image10`으로 구성|
|image1|string|이미지 1|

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
|images||사진 작가 대표 이미지. 최대 10개<br>`image1`~`image10`으로 구성|
|areas||사진 작가 활동 지역 리스트<br>`areaId`, `metropolitan`, `city`로 구성|
|areaId|Long|지역 ID|
|metropolitan|string|지역 대분류|
|city|string|지역 소분류|
|unableSchedules||불가 스케줄 리스트<br>`unableDates`로 구성|
|unableDates|LocalDateTime|불가 날짜<br>`yyyy-MM-ddThh:mm:ss`|
|sns||sns<br>`hompage`, `instagram`, `kakaoChannel`, `twitter`, `naverBlog`로 구성|
|specialList||사진 작가 전문분야 리스트<br>`keywords`로 구성|
|keywords|string|`COUPLE` 커플스냅, `FREIND` 우정스냅, `GRADUATION` 졸업스냅, `WEDDING` 웨딩스냅, `FAMILY` 가족스냅, `ETC` 기타|
|tags||사진 작가 태그 리스트<br>`tag1`, `tag2`, `tag3`로 구성|
|review||리뷰 관련<br>`totalReview`, `averageScore`, `reviews`로 구성|
|totalReview|Integer|사진 작가의 리뷰 개수|
|averageScore|Double|사진 작가의 리뷰 평균 별점|
|reviews||리뷰 리스트<br>`reviewId`, `plan`, `score`, `image`, `title`, `comment`로 구성|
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
{
    "nickname" : "행복스냅",
    "profileImage" : "https://test.profile.com",
    "paymentImage" : "https://test.payment.com",
    "lowestPay" : 50000,
    "bio" : "자연스러운 모습을 담아드려요",
    "areaId" : [1, 2, 3],
    "sns" : {
        "instagram" : "happysnap_",
        "twitter" : "happysnap_",
        "kakaoChannel" : "https://pf.kakao.com/_happySNAP",
        "naverBlog" : "https://blog.naver.com",
        "homepage" : "https://happysnap.com"          
     },
    "specialList" : ["FRIEND"],
    "tag" : {
        "tag1" : "친구",
        "tag2" : "추억",
        "tag3" : "몽환적"
    },
    "unableDates" : ["2023-11-11T00:00:00"],
    "image" : {
        "image1" : "https://test.image1.com",
        "image2" : "https://test.image2.com",
        "image3" : "https://test.image3.com",
        "image4" : "https://test.image4.com",
        "image5" : "https://test.image5.com"
    }
}
```

Response
```json
{
    "member": {
        "email": "photographerkim@email.com",
        "nickname": "행복스냅",
        "profile": "https://test.profile.com",
        "role": "ROLE_PHOTOGRAPHER"
    },
    "photographerId": 25,
    "lowestPay": 50000,
    "paymentImage": "https://test.payment.com",
    "bio": "자연스러운 모습을 담아드려요",
    "images": {
        "image1": "https://test.image1.com",
        "image2": "https://test.image2.com",
        "image3": "https://test.image3.com",
        "image4": "https://test.image4.com",
        "image5": "https://test.image5.com",
        "image6": null,
        "image7": null,
        "image8": null,
        "image9": null,
        "image10": null
    },
    "areas": [],
    "unableSchedules": {
        "unableDates": []
    },
    "sns": {
        "homepage": "https://happysnap.com",
        "instagram": "happysnap_",
        "kakaoChannel": "https://pf.kakao.com/_happySNAP",
        "twitter": "happysnap_",
        "naverBlog": "https://blog.naver.com"
    },
    "specialList": {
        "keywords": []
    },
    "tags": {
        "tag1": "친구",
        "tag2": "추억",
        "tag3": "몽환적"
    },
    "review": {
        "totalReview": 0,
        "averageScore": "NaN",
        "reviews": []
    }
}
```

## 📌 사진 작가 개별 조회 **GET**  /photographers/{photographerId} 
**📌 Request Parameters**
- Headers: Authorization


**Response Parameters**
| Field | Type | Description |
|:---|:---|:---|
|photograher||사진 작가 정보|
|member||`email`, `nickname`, `profile`, `role`로 구성|
|email|string|사진작가의 이메일|
|nickname|string|사진작가의 닉네임|
|profile|string|사진작가의 프로필 사진|
|role|string|`ROLE_PHOTOGRAPHER`|
|photographerId|Long|사진작가 ID|
|lowestPay|Long|사진작가의 최저 가격|
|paymentImage|string|가격표 이미지|
|bio|string|사진 작가 소개|
|images||사진 작가 대표 이미지. 최대 10개<br>`image1`~`image10`으로 구성|
|areas||사진 작가 활동 지역 리스트<br>`areaId`, `metropolitan`, `city`로 구성|
|areaId|Long|지역 ID|
|metropolitan|string|지역 대분류|
|city|string|지역 소분류|
|unableSchedules||불가 스케줄 리스트<br>`unableDates`로 구성|
|unableDates|LocalDateTime|불가 날짜<br>`yyyy-MM-ddThh:mm:ss`|
|sns||sns<br>`hompage`, `instagram`, `kakaoChannel`, `twitter`, `naverBlog`로 구성|
|specialList||사진 작가 전문분야 리스트<br>`keywords`로 구성|
|keywords|string|`COUPLE` 커플스냅, `FREIND` 우정스냅, `GRADUATION` 졸업스냅, `WEDDING` 웨딩스냅, `FAMILY` 가족스냅, `ETC` 기타|
|tags||사진 작가 태그 리스트<br>`tag1`, `tag2`, `tag3`로 구성|
|review||리뷰 관련<br>`totalReview`, `averageScore`, `reviews`로 구성|
|totalReview|Integer|사진 작가의 리뷰 개수|
|averageScore|Double|사진 작가의 리뷰 평균 별점|
|reviews||리뷰 리스트<br>`reviewId`, `plan`, `score`, `image`, `title`, `comment`로 구성|
|reviewId|Long|리뷰 ID|
|plan||예약 관련|
|score|Integer|별점|
|image|string|후기 사진|
|title|string|리뷰 제목|
|comment|string|리뷰 평|
|isLiked|boolean|고객이 좋아요를 눌렀는지 여부|
<br/>

**예시 요청/응답**
<br/>
📌 Request
```json
```

Response
```json
{
    "photographer": {
        "member": {
            "email": "nara.photo@gmail.com",
            "nickname": "한나라",
            "profile": "https://images.unsplash.com/photo-1635353866477-f77a828b431a?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxzZWFyY2h8MTd8fCVFRCU5NSU5QyVFQSVCNSVBRCUyMCVFQyU5NyVBQyVFQyU4NCVCMXxlbnwwfHwwfHx8MA%3D%3D&auto=format&fit=crop&w=500&q=60",
            "role": "ROLE_PHOTOGRAPHER"
        },
        "photographerId": 21,
        "lowestPay": 120000,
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
            "reviews": []
        }
    },
    "isLiked": true
}
```


## 사진 작가 목록 조회 **GET**  /photographers?areaId={areaId}&special={special}&ableDate={date}&sort={sort} 
**Request Parameters**
- areaId: Long
- special: `COUPLE`(커플스냅), `FREIND`(우정스냅), `GRADUATION`(졸업스냅), `WEDDING`(웨딩스냅), `FAMILY`(가족스냅), `ETC`(기타)
- date: `yyyy-MM-ddThh:mm:ss`
- sort: `REVIEW`(리뷰 많은 순 정렬), `SCORE`(별점 높은 순 정렬), `PAY`(가격 낮은 순 정렬)

<br>

**Response Parameters - List**
| Field | Type | Description |
|:---|:---|:---|
|photographerId|Long|사진작가 ID|
|nickname|string|사진작가의 닉네임|
|lowestPay|Long|사진작가의 최저 가격|
|image|string|사진 작가 대표 이미지 1개|
|areas||사진 작가 활동 지역 리스트<br>`areaId`, `metropolitan`, `city`로 구성|
|areaId|Long|지역 ID|
|metropolitan|string|지역 대분류|
|city|string|지역 소분류|
|specialList||사진 작가 전문분야 리스트<br>`keywords`로 구성|
|keywords|string|`COUPLE` 커플스냅, `FREIND` 우정스냅, `GRADUATION` 졸업스냅, `WEDDING` 웨딩스냅, `FAMILY` 가족스냅, `ETC` 기타|
|tags||사진 작가 태그 리스트<br>`tag1`, `tag2`, `tag3`로 구성|
|totalReview|Integer|사진 작가의 리뷰 개수|
|averageScore|Double|사진 작가의 리뷰 평균 별점|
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
        "photographerId": 1,
        "nickname": "sunnasdfy",
        "lowestPay": null,
        "image": null,
        "areas": [],
        "specialList": {
            "keywords": [
                "FAMILY"
            ]
        },
        "tags": {
            "tag1": null,
            "tag2": null,
            "tag3": null
        },
        "totalReview": 1,
        "averageScore": 5
    },
    {
        "photographerId": 2,
        "nickname": "sunnasrtdfgdfy",
        "lowestPay": null,
        "image": null,
        "areas": [],
        "specialList": {
            "keywords": [
                "FAMILY"
            ]
        },
        "tags": {
            "tag1": null,
            "tag2": null,
            "tag3": null
        },
        "totalReview": 0,
        "averageScore": "NaN"
    },
    ...
]
```

## 사진 작가 검색 **GET**  /photographers/search?keyword={keyword}
**Request Parameters**
- keyword: string
<br>

**Response Parameters - List**
| Field | Type | Description |
|:---|:---|:---|
|nicknameResult||검색어를 닉네임으로 갖는 사진 작가 리스트|
|areaResult||검색어에 해당하는 지역에서 활동하는 사진 작가 리스트|
|photographerId|Long|사진작가 ID|
|nickname|string|사진작가의 닉네임|
|lowestPay|Long|사진작가의 최저 가격|
|image|string|사진 작가 대표 이미지 1개|
|areas||사진 작가 활동 지역 리스트<br>`areaId`, `metropolitan`, `city`로 구성|
|areaId|Long|지역 ID|
|metropolitan|string|지역 대분류|
|city|string|지역 소분류|
|specialList||사진 작가 전문분야 리스트<br>`keywords`로 구성|
|keywords|string|`COUPLE` 커플스냅, `FREIND` 우정스냅, `GRADUATION` 졸업스냅, `WEDDING` 웨딩스냅, `FAMILY` 가족스냅, `ETC` 기타|
|tags||사진 작가 태그 리스트<br>`tag1`, `tag2`, `tag3`로 구성|
|totalReview|Integer|사진 작가의 리뷰 개수|
|averageScore|Double|사진 작가의 리뷰 평균 별점|
<br/>

**예시 요청/응답**
<br/>
📌 Request
```json
```

Response
```json
{
    "nicknameResult": [
        {
            "photographerId": 5,
            "nickname": "서니서니",
            "lowestPay": 100000,
            "image": "https://test.image3.com",
            "areas": [
                {
                    "areaId": 1,
                    "metropolitan": "서울",
                    "city": "강남/역삼/삼성/논현"
                },
                {
                    "areaId": 2,
                    "metropolitan": "서울",
                    "city": "서초/신사/방배"
                },
                {
                    "areaId": 3,
                    "metropolitan": "서울",
                    "city": "잠실/신천"
                }
            ],
            "specialList": {
                "keywords": [
                    "WEDDING"
                ]
            },
            "tags": {
                "tag1": "웅냥",
                "tag2": "발랄",
                "tag3": "짱귀"
            },
            "totalReview": 0,
            "averageScore": "NaN"
        }
    ],
    "areaResult": [],
    "recommend": null
}
```

## 사진 작가 이름 목록 조회 **GET**  /photographers/name
**Request Parameters**
<br>

**Response Parameters - List**
| Field | Type | Description |
|:---|:---|:---|
|photographerId|Long|사진작가 ID|
|nickname|string|사진작가의 닉네임|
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
        "photographerId": 1,
        "nickname": "abc"
    },
    {
        "photographerId": 2,
        "nickname": "photo"
    },
    {
        "photographerId": 3,
        "nickname": "photo1"
    },
    ...
]
```

