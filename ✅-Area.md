## SUMMARY
| URI | Description |
|:---|:---:|
|**GET**  /areas/{areaId} | [지역 개별 조회](#지역-개별-조회-GET--areasareaId) |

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