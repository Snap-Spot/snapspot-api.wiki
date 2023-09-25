## SUMMARY
| URI | Description |
|:---|:---:|
|**POST**  /auth/signup| [일반 회원가입](#일반-회원가입-post--authsignup) |
|**POST**  /auth/signin|[일반 로그인](#일반-로그인-post--authsignin)|
|**POST**  /auth/kakao/signup|[카카오 회원가입](#카카오-회원가입-post--authkakaosignup)|
|**POST**  /auth/kakao/signin|[카카오 로그인](#카카오-로그인-post--authkakaosignin)|
|**POST**  /auth/reissue|[리프레시 토큰으로 로그인 연장](#리프레시-토큰으로-로그인-연장-post--authreissue)|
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

Response - 200 SUCCESS
```json
{
    "nickname": "문서용 테스트",
    "email": "document@gmail.com",
    "role": "ROLE_MEMBER"
}
```

Response - 500 이미 가입된 이메일인 경우
```json
{
    "status": 500,
    "error": "이미 가입된 이메일입니다.",
    "code": "INTERNAL_SERVER_ERROR",
    "message": "이미 가입된 이메일입니다.",
    "details": "이미 가입된 이메일입니다."
}
```
<br />

## 일반 로그인 **POST**  /auth/signin
**Request Parameters**
| Field | Type | Description |
|:---|:---|:---|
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

<br/>

## 카카오 회원가입 **POST**  /auth/kakao/signup  
**Request Parameters**
role에 다른 문자를 기입하면 400 Bad Request 에러가 발생할 수 있습니다.
| Field | Type | Description |
|:---|:---|:---|
|role|string|`ROLE_PHOTOGRAPHER` 혹은 `ROLE_MEMBER`의 값을 가짐. 사용자의 역할을 나타냄|
|accessToken|string|카카오에 /token 요청시 받는 accessToken|
|refreshToken|string|카카오에 /token 요청시 받는 refreshToken|

**Response Parameters**
| Field | Type | Description |
|:---|:---|:---|
|role|string|`ROLE_PHOTOGRAPHER` 혹은 `ROLE_MEMBER`의 값을 가짐. 사용자의 역할을 나타냄|
|email|string|사용자의 email. 하나만 존재할 수 있음|
|nickname|string|사용자의 활동 이름. 여러 개 존재 가능|

**예시 요청 / 응답**
Request
```json
{
  "accessToken": "string",
  "refreshToken": "string",
  "role": "ROLE_MEMBER"
}
```

Response - 200 SUCCESS
```json
{
    "nickname": "문서용 테스트",
    "email": "document@gmail.com",
    "role": "ROLE_MEMBER"
}
```

Response - 500 이미 가입된 사용자일 때
```json
{
    "status": 500,
    "error": "이미 가입된 계정입니다.",
    "code": "INTERNAL_SERVER_ERROR",
    "message": "이미 가입된 계정입니다.",
    "details": "이미 가입된 계정입니다."
}
```

<br/>

## 카카오 로그인 **POST**  /auth/kakao/signin
**Request Parameters**=
| Field | Type | Description |
|:---|:---|:---|
|accessToken|string|카카오에 /token 요청시 받는 accessToken|
|refreshToken|string|카카오에 /token 요청시 받는 refreshToken|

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
  "accessToken": "string",
  "refreshToken": "string"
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

Response - 500 가입되지 않은 사용자일 때
```json
{
    "status": 500,
    "error": "PROD_KAKAO에 의해 가입되지 않은 사용자입니다.",
    "code": "INTERNAL_SERVER_ERROR",
    "message": "PROD_KAKAO에 의해 가입되지 않은 사용자입니다.",
    "details": "PROD_KAKAO에 의해 가입되지 않은 사용자입니다."
}
```

<br/>

## 리프레시 토큰으로 로그인 연장 **POST**  /auth/reissue
refreshToken으로 새로운 accessToken을 발급합니다.  
**Request Parameters**
| Field | Type | Description |
|:---|:---|:---|
|token|string|refresh Token|

**Response Parameters**
| Field | Type | Description |
|:---|:---|:---|
|accessToken|string|일반적인 인증에 사용되는, 유효 기간이 짧은 accessToken|
|refresthToken|string|로그인 연장에 사용되는, 유효 기간이 긴 refreshToken|

**예시 요청/응답**  
Request
```json
{
  "token": "string"
}
```

Response - 200 OK
```json
{
  "accessToken": "string",
  "refreshToken": "string"
}
```


<br/>

## JWT가 만료될 시 발생하는 전역 응답
accessToken과 refreshToken 모두 적용됩니다.  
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