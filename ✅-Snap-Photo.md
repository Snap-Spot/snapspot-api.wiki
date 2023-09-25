## SUMMARY
| URI | Description |
|:---|:---:|
|📌 **POST**  /photos| [베스트 스냅사진 등록](#베스트-스냅사진-등록-POST--photos) |
|📌 **GET**  /photos|[베스트 스냅사진 모아보기](#베스트-스냅사진-모아보기-GET--photos)|

<br />

## 베스트 스냅사진 등록 **POST**  /photos  
**📌 Request Parameters**
- Headers: Authorization

| Field | Type | Description |
|:---|:---|:---|
|imageUrl|string|등록할 사진 URL|
|photoDate|LocalDateTime|사진 촬영 일자 <br/> `yyyy-MM-ddThh:mm:ss`|
|location|string|사진 촬영 장소|
|photographerId|Long|사진 작가 ID|
|tag1|string|태그 1|
|tag2|string|태그 2|
|tag3|string|태그 3|

**Response Parameters - List**
| Field | Type | Description |
|:---|:---|:---|
|snapPhotoId|Long|베스트 스냅사진 ID|
|imageUrl|string|등록한 사진 URL|
|photoDate|LocalDateTime|사진 촬영 일자 <br/> `yyyy-MM-ddThh:mm:ss`|
|location|string|사진 촬영 장소|
|photographerId|Long|사진 작가 ID|
|tag1|string|태그 1|
|tag2|string|태그 2|
|tag3|string|태그 3|

<br/>

**예시 요청/응답**
<br/>
📌 Request
```json
{
    "imageUrl": "http://image.co.kr",
    "photoDate": "2023-09-10T20:32:00",
    "location": "서울시 마포구 우리집",
    "photographerId": 25,
    "photographerName": "사진작가예지",
    "tag1": "tag1",
    "tag2": "tag2",
    "tag3": "tag3"
}
```

Response
```json
{
    "snapPhotoId": 1,
    "imageUrl": "http://image.co.kr",
    "photoDate": "2023-09-10T20:32:00",
    "location": "서울시 마포구 우리집",
    "photographerId": 25,
    "photographerName": "사진작가예지",
    "tag1": "tag1",
    "tag2": "tag2",
    "tag3": "tag3"
}
```

## 베스트 스냅사진 모아보기 **GET**  /photos  
**📌 Request Parameters**
- Headers: Authorization

**Response Parameters**
| Field | Type | Description |
|:---|:---|:---|
|snapPhotoId|Long|베스트 스냅사진 ID|
|imageUrl|string|등록한 사진 URL|
|photoDate|LocalDateTime|사진 촬영 일자. `yyyy-MM-ddThh:mm:ss`|
|location|string|사진 촬영 장소|
|photographerId|Long|사진 작가 ID|
|tag1|string|태그 1|
|tag2|string|태그 2|
|tag3|string|태그 3|

<br/>

**예시 요청/응답**
<br/>
📌 Request
```json
{
    "imageUrl": "http://image.co.kr",
    "photoDate": "2023-09-10T20:32:00",
    "location": "서울시 마포구 우리집",
    "photographerId": 25,
    "photographerName": "사진작가예지",
    "tag1": "tag1",
    "tag2": "tag2",
    "tag3": "tag3"
}
```

Response
```json
[
    {
        "snapPhotoId": 1,
        "imageUrl": "http://image.co.kr",
        "photoDate": "2023-09-10T20:32:00",
        "location": "서울시 마포구 우리집",
        "photographerId": 25,
        "photographerName": "사진작가예지",
        "tag1": "tag1",
        "tag2": "tag2",
        "tag3": "tag3"
    },
    {
        "snapPhotoId": 2,
        "imageUrl": "http://image.com",
        "photoDate": "2023-09-21T00:16:00",
        "location": "서울시 마포구 중동동",
        "photographerId": 25,
        "photographerName": "사진작가예지",
        "tag1": "태그1",
        "tag2": "태그2",
        "tag3": "태그그3"
    }
]
```