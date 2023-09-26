## SUMMARY
| URI | Description |
|:---|:---:|
|**POST**  /messages | [메세지 전송](#-메세지-전송-post--messages) |
|**GET**  /messages/{planId} | [개별 촬영 일정에 대한 메세지 전체 조회](#-개별-촬영-일정에-대한-메세지-전체-조회-get--messages) |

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

<br>

## 📌 개별 촬영 일정에 대한 메세지 전체 조회 **GET**  /messages
**Request Hedaer**
| Field | Type | Description |
|:---|:---|:---|
|Authorization|JWT|AccessToken|

<br>

**Request Param**
| Field | Type | Description |
|:---|:---|:---|
|planId|uuid|plan을 개별적으로 구별하는 id|

<br>

**Response Body(List)**
| Field | Type | Description |
|:---|:---|:---|
|messageId|number|message를 개별적으로 구별하는 id|
|isMine|boolean|사용자의 메세지인지(true) 상대의 메세지인지(false)를 구분|
|sender|enum(string)|메세지 전송자의 계정 타입(MEMBER, PHOTOGRAPHER)|
|contents|string|메세지 본문|

<br>

**Response Exmaple**
```json
[
  {
    "messageId": 0,
    "isMine": true,
    "sender": "MEMBER",
    "contents": "string"
  }
]
```
