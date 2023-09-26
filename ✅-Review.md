## SUMMARY
| URI | Description |
|:---|:---:|
|📌 **POST**  /review | [리뷰 작성](#-post—review—리뷰-작성) |
|📌 **GET**  /review/photographer | [사진 작가 계정에서 고객이 쓴 리뷰 조회](#-get—reviewphotographer—사진-작가-계정에서-고객이-쓴-리뷰-조회) |
|📌 **GET**  /review/member | [일반 계정에서 자신이 쓴 리뷰 조회](#-get--reviewmember--일반-계정에서-자신이-쓴-리뷰-조회) |
|📌 **GET**  /review/photographer/{photographerId} | [개별 사진 작가에 대한 리뷰 전체 조회](#-get—reviewphotographerphotographerid) |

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
|image|string|리뷰에 첨부되는 이미지 url|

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

<br>

## 📌 **GET**  /review/photographer  사진 작가 계정에서 고객이 쓴 리뷰 조회
**Request Header**
| Field | Type | Description |
|:---|:---|:---|
|Authorization|JWT|AccessToken|

<br>

**Response Body(List)**
| Field | Type | Description |
|:---|:---|:---|
|reviewId|number|리뷰에 대한 고유번호|
|plan|object|plan에 대한 정보|
|score|number|review 점수|
|title|string|리뷰 제목|
|comment|string|리뷰 본문|
|image|string|리뷰에 첨부되는 이미지 url|

- plan

| Field | Type | Description |
|:---|:---|:---|
|planId|uuid|plan을 개별적으로 구별하는 id|
|customer|object|고객에 대한 정보|
|photographer|object|사진작가에 대한 정보|

- customer, photographer

| Field | Type | Description |
|:---|:---|:---|
|email|string| 이메일 |
|nickname|string|사용하는 이름|
|profile|string|프로필 사진|
|role|enum(string)|ROLE_PHOTOGRAPHER | ROLE_MEMBER|

<br>

**Example Response**
```json
[
  {
    "reviewId": 0,
    "plan": {
      "planId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "customer": {
        "email": "string",
        "nickname": "string",
        "profile": "string",
        "role": "ROLE_MEMBER"
      },
      "photographer": {
        "email": "string",
        "nickname": "string",
        "profile": "string",
        "role": "ROLE_MEMBER"
      },
      "planDate": "2023-09-26T07:57:21.731Z",
      "time": "string",
      "category": "COUPLE",
      "people": 0,
      "wishPlace": "string",
      "price": 0,
      "request": "string",
      "status": "REQUEST"
    },
    "score": 0,
    "image": "string",
    "title": "string",
    "comment": "string"
  }
]
```

## 📌 **GET**  /review/member  일반 계정에서 자신이 쓴 리뷰 조회
**Request Header**
| Field | Type | Description |
|:---|:---|:---|
|Authorization|JWT|AccessToken|

<br>

**Response Body(List)**
| Field | Type | Description |
|:---|:---|:---|
|reviewId|number|리뷰에 대한 고유번호|
|plan|object|plan에 대한 정보|
|score|number|review 점수|
|title|string|리뷰 제목|
|comment|string|리뷰 본문|
|image|string|리뷰에 첨부되는 이미지 url|

- plan

| Field | Type | Description |
|:---|:---|:---|
|planId|uuid|plan을 개별적으로 구별하는 id|
|customer|object|고객에 대한 정보|
|photographer|object|사진작가에 대한 정보|

- customer, photographer

| Field | Type | Description |
|:---|:---|:---|
|email|string| 이메일 |
|nickname|string|사용하는 이름|
|profile|string|프로필 사진|
|role|enum(string)|ROLE_PHOTOGRAPHER | ROLE_MEMBER|

<br>

**Example Response**
```json
[
  {
    "reviewId": 0,
    "plan": {
      "planId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "customer": {
        "email": "string",
        "nickname": "string",
        "profile": "string",
        "role": "ROLE_MEMBER"
      },
      "photographer": {
        "email": "string",
        "nickname": "string",
        "profile": "string",
        "role": "ROLE_MEMBER"
      },
      "planDate": "2023-09-26T07:57:21.731Z",
      "time": "string",
      "category": "COUPLE",
      "people": 0,
      "wishPlace": "string",
      "price": 0,
      "request": "string",
      "status": "REQUEST"
    },
    "score": 0,
    "image": "string",
    "title": "string",
    "comment": "string"
  }
]
```

## 📌 **GET**  /review/photographer/{photographerId}
**Request Param**
| Field | Type | Description |
|:---|:---|:---|
|photographerId|number|사진 작가에 대한 고유 id|

<br>

**Response Body(List)**
| Field | Type | Description |
|:---|:---|:---|
|totalReview|number|리뷰 전체 개수|
|averageScore|float|리뷰 평점|
|reviews|list(object)|개별 리뷰 정보|

<br>

- reviews

| Field | Type | Description |
|:---|:---|:---|
|reviewId|number|리뷰에 대한 고유번호|
|plan|object|plan에 대한 정보|
|score|number|review 점수|
|title|string|리뷰 제목|
|comment|string|리뷰 본문|
|image|string|리뷰에 첨부되는 이미지 url|

- plan

| Field | Type | Description |
|:---|:---|:---|
|planId|uuid|plan을 개별적으로 구별하는 id|
|customer|object|고객에 대한 정보|
|photographer|object|사진작가에 대한 정보|

- customer, photographer

| Field | Type | Description |
|:---|:---|:---|
|email|string| 이메일 |
|nickname|string|사용하는 이름|
|profile|string|프로필 사진|
|role|enum(string)|ROLE_PHOTOGRAPHER | ROLE_MEMBER|

<br>

**Example Response**
```json
{
  "totalReview": 0,
  "averageScore": 0,
  "reviews": [
    {
      "reviewId": 0,
      "plan": {
        "planId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
        "customer": {
          "email": "string",
          "nickname": "string",
          "profile": "string",
          "role": "ROLE_MEMBER"
        },
        "photographer": {
          "email": "string",
          "nickname": "string",
          "profile": "string",
          "role": "ROLE_MEMBER"
        },
        "planDate": "2023-09-26T08:06:17.515Z",
        "time": "string",
        "category": "COUPLE",
        "people": 0,
        "wishPlace": "string",
        "price": 0,
        "request": "string",
        "status": "REQUEST"
      },
      "score": 0,
      "image": "string",
      "title": "string",
      "comment": "string"
    }
  ]
}
```