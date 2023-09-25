## SUMMARY
| URI | Description |
|:---|:---:|
|📌 **GET**   /members/me| [고객 계정 정보 조회](#-고객-계정-정보-조회-GET--membersme) |
|📌 **PUT**   /members/setting| [고객 계정 정보 수정](#-고객-계정-정보-수정-PUT--memberssetting)|

<br />

## 📌 고객 계정 정보 조회 **GET**  /members/me
**📌 Request Parameters**
- Headers: Authorization
<br>

**Response Parameters**
| Field | Type | Description |
|:---|:---|:---|
|role|string|`ROLE_PHOTOGRAPHER` 혹은 `ROLE_MEMBER`의 값을 가짐. 사용자의 역할을 나타냄|
|email|string|사용자의 email|
|profile|string|사용자의 프로필 사진 url|
|nickname|string|사용자의 활동 이름|


<br/>

**예시 요청/응답**
<br/>
📌 Request
```json

```

Response
```json
{
    "email": "tourlover@gmail.com",
    "nickname": "traveler",
    "profile" : null,
    "role": "ROLE_MEMBER"
}
```


## 📌 고객 계정 정보 수정 **PUT**  /members/setting
**📌 Request Parameters**
- Headers: Authorization

| Field | Type | Description |
|:---|:---|:---|
|email|string|사용자의 email. 하나만 존재할 수 있음|
|nickname|string|사용자의 활동 이름. 여러 개 존재 가능|
|profileImage|string|사용자의 프로필 사진 url|
|password|string|사용자의 비밀번호와 일치하지 않으면 500 에러 발생|

**Response Parameters**
| Field | Type | Description |
|:---|:---|:---|
|role|string|`ROLE_PHOTOGRAPHER` 혹은 `ROLE_MEMBER`의 값을 가짐. 사용자의 역할을 나타냄|
|email|string|사용자의 email|
|profile|string|사용자의 프로필 사진 url|
|nickname|string|사용자의 활동 이름|

<br/>

**예시 요청/응답**
<br/>
📌 Request
```json
{
    "email" : "yeji111111@email.com",
    "nickname" : "예지",
    "profileImage" : "http://profile.com/profile123",
    "password" : "yeji"
}
```

Response
```json
{
    "email": "yeji111111@email.com",
    "nickname": "예지",
    "profile": "http://profile.com/profile123",
    "role": "ROLE_MEMBER"
}
```