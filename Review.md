## SUMMARY
| URI | Description |
|:---|:---:|
|**POST**  /review | [리뷰 작성]() |
|**GET**  /review/photographer | [사진 작가 계정에서 고객이 쓴 리뷰 조회]() |
|**GET**  /review/member | [일반 계정에서 자신이 쓴 리뷰 조회]() |
|**GET**  /review/photographer/{photographerId} | [개별 사진 작가에 대한 리뷰 전체 조회]() |

## 📌 **POST**  /review  리뷰 작성
**Request Header**
| Field | Type | Description |
|:---|:---|:---|
|Authorization|JWT|AccessToken|

<br>

**Request Body**
| Field | Type | Description |
|:---|:---|:---|
|planId|uuid|plan을 개별적으로 구별하는 id|
|score|number|별점|
|title|string|리뷰 제목|
|comment|string|리뷰 본문|
|image|string|리뷰에 첨부되는 url|

<br>

**Response Body**
| Field | Type | Description |
|:---|:---|:---|
|status|number| 201 |
|code|string| CREATED |
|message|string| 리뷰가 등록되었습니다. |
|details|string| - |

<br>

**Example Request**
```json
{
  "Header": {
    "Authorization":""
  }
}
```
```json
{
    "planId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "score": 0,
    "title": "string",
    "comment": "string",
    "image": "string"
}
```

<br>

**Example Response**
```json
{
  "status": 0,
  "code": "string",
  "message": "string",
  "details": "string"
}
```
