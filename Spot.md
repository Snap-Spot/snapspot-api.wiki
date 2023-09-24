## SUMMARY
| URI | Description |
|:---|:---:|
|**GET**  /photos|[스팟 개별 조회](#스팟-개별-조회-GET--spots--spotId)|

<br />

## 스팟 개별 조회 **GET**  /spots/{spotId}  
**Request Parameters**

**Response Parameters**
| Field | Type | Description |
|:---|:---|:---|
|spotId|Long|스팟 ID|
|name|string|스팟 이름|
|address|string|스팟 주소|
|theme|string|스팟 테마|
|images||스팟 이미지 리스트|

<br/>

**예시 요청/응답**
<br/>
Request
```json
```

Response
```json
{
    "spotId": 1,
    "name": "2012_비보이 R16 Korea",
    "address": "서울 송파구 올림픽공원 올림픽홀",
    "theme": null,
    "images": []
}
```
