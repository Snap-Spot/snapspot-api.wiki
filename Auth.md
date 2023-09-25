## SUMMARY
| URI | Description |
|:---|:---:|
|**POST**  /auth/signup| [일반 회원가입](#일반-회원가입-post--authsignup) |
|**POST**  /auth/signin|[일반 로그인](#일반-로그인-post--authsignin)|
|**POST**  /auth/kakao/signup|카카오 회원가입|
|**POST**  /auth/kakao/signin|카카오 로그인|
|**ERROR**  JWT EXPIRE|[JWT 기한 만료 시 전역에서 발생](#JWT가-만료될-시-발생하는-전역-응답)

<br />

## 일반 회원가입 **POST**  /auth/signup  
**Request Parameters**
role에 다른 문자를 기입하면 400 Bad Request 에러가 발생할 수 있습니다.
| Field | Type | Description |
|:---|:---|:---|
|role|string|`ROLE_PHOTOGRAPHER` 혹은 `ROLE_MEMBER`의 값을 가짐. 사용자의 역할을 나타냄|
|email|string|사용자의 email. 하나만 존재할 수 있음|
|nickname|string|사용자의 활동 이름. 여러 개 존재 가능|
|password|string|{unique 조건 기입}, bcrypt로 암호화하여 저장됨|

**Response Parameters**
| Field | Type | Description |
|:---|:---|:---|
|role|string|`ROLE_PHOTOGRAPHER` 혹은 `ROLE_MEMBER`의 값을 가짐. 사용자의 역할을 나타냄|
|email|string|사용자의 email. 하나만 존재할 수 있음|
|nickname|string|사용자의 활동 이름. 여러 개 존재 가능|

<br/>

**예시 요청/응답**
<br/>
Request
```json
{
    "role":"ROLE_MEMBER",
    "nickname":"문서용 테스트",
    "email":"document@gmail.com",
    "password":"@document12345"
}
```

Response
```json
{
    "nickname": "문서용 테스트",
    "email": "document@gmail.com",
    "role": "ROLE_MEMBER"
}
```
<br />

## 일반 로그인 **POST**  /auth/signin
**Request Parameters**
| Field | Type | Description |
|email|string|사용자의 email. 하나만 존재할 수 있음|
|password|string|{unique 조건 기입}, bcrypt로 암호화하여 저장됨|

**Response Parameters**
| Field | Type | Description |
|:---|:---|:---|
|email|string|사용자의 email. 하나만 존재할 수 있음|
|token-accessToken|string|일반적인 인증에 사용되는, 유효 기간이 짧은 accessToken|
|token-refresthToken|string|로그인 연장에 사용되는, 유효 기간이 긴 refreshToken|

<br/>

**예시 요청/응답**  
Request
```json
{
  "email": "string",
  "password": "string"
}
```

Response - 200
```json
{
  "email": "string",
  "token": {
    "accessToken": "string",
    "refreshToken": "string"
  }
}
```

Response - 500: 이메일 혹은 비밀번호가 올바르지 않은 경우
```json
{
    "status": 500,
    "error": "Bad credentials",
    "code": "INTERNAL_SERVER_ERROR",
    "message": "Bad credentials",
    "details": "Bad credentials"
}
```

## JWT가 만료될 시 발생하는 전역 응답
**Response Parameters**
| Field | Type | Description |
|:---|:---|:---|
|status|number|REST API에서 정의된 상태 코드로, 500 고정|
|error|string|error에 대한 상세한 메세지|
|code|string|status(500)에 대한 일반적인 설명|
|message|string|error에 대한 상세한 메세지|
|details|string|"JWT EXPIRED"로 고정, 에러 종류 상수값|
```json
{
    "status": 500,
    "error": "JWT expired at 2023-09-23T06:50:01Z. Current time: 2023-09-25T06:37:30Z, a difference of 172049438 milliseconds.  Allowed clock skew: 0 milliseconds.",
    "code": "INTERNAL_SERVER_ERROR",
    "message": "JWT expired at 2023-09-23T06:50:01Z. Current time: 2023-09-25T06:37:30Z, a difference of 172049438 milliseconds.  Allowed clock skew: 0 milliseconds.",
    "details": "JWT EXPIRED"
}
```