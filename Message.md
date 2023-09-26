## SUMMARY
| URI | Description |
|:---|:---:|
|**POST**  /messages | [메세지 전송]() |
|**GET**  /messages/{planId} | [개별 촬영 일정에 대한 메세지 전체 조회]() |

## 📌 메세지 전송 **POST**  /messages
**Request Hedaer**
| Field | Type | Description |
|:---|:---|:---|
|Authorization|JWT|AccessToken|

<br>

**Request Body**
| Field | Type | Description |
|:---|:---|:---|
|planId|uuid|plan을 개별적으로 구별하는 id|
|contents|string|전송할 메세지 본문|

<br>

**Response Body**
| Field | Type | Description |
|:---|:---|:---|
|status|number|200|
|code|string|OK|
|message|string|메세지가 성공적으로 전송되었습니다.|
|details|string|메세지가 성공적으로 전송되었습니다.|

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
  "contents": "string"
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
