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
|status|number| - |
|code|string| - |
|message|string| - |
|details|string| - |
