## SUMMARY
| URI | Description |
|:---|:---:|
|**GET**  /areas/{areaId} | [지역 개별 조회](#지역-개별-조회-GET--areasareaId) |
|**GET**  /areas/feed | [내비게이션 헤더의 '피드' 메뉴에 사용됨](#지역-개별-조회-get--areasareaid-1)| 

<br />

## 지역 개별 조회 **GET**  /areas/{areaId}  
**Request Parameters**
<br>

**Response Parameters**
| Field | Type | Description |
|:---|:---|:---|
|areaId|Long|지역 ID|
|metropolitan|string|지역 대분류|
|city|string|지역 소분류|

<br/>

**예시 요청/응답**  
Request
```json
```

Response
```json
{
    "areaId": 1,
    "metropolitan": "서울",
    "city": "강남/역삼/삼성/논현"
}
```

## 지역 개별 조회 **GET**  /areas/feed?page={page}&size={size}
**Request Parameters**
| Field | Type | Description |
|:---|:---|:---|
|page|number|page 번호: 0부터 시작|
|size|number|데이터의 개수: 미지정 시 48개|

<br>

**Response Parameters**
| Field | Type | Description |
|:---|:---|:---|
|pageNumber|number|page 번호: 0부터 시작(1-900 사이 난수 생성)|
|size|number|데이터의 개수: 미지정 시 48개|
|total|number|데이터 총 개수|
|images|object|객체 list|

- images

| Field | Type | Description |
|:---|:---|:---|
|area|object|지역 정보|
|title|string|사진 이름|
|location|string|지역 상세 이름|
|photographer|string|사진작가명|
|url|string|사진 url|

- images-area

| Field | Type | Description |
|:---|:---|:---|
|areaId|Long|지역 ID|
|metropolitan|string|지역 대분류|
|city|string|지역 소분류|


<br>

**예시 응답**
```json
{
  "images": [
    {
      "area": {
        "areaId": 0,
        "metropolitan": "string",
        "city": "string"
      },
      "title": "string",
      "location": "string",
      "photographer": "string",
      "url": "string"
    }
  ],
  "pageNumber": 0,
  "size": 0,
  "total": 0
}
```