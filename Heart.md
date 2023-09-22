## SUMMARY
| URI | Description |
|:---|:---:|
|**POST**  /auth/signup| [일반 회원가입](#일반-회원가입-post--authsignup) |
|**POST**  /auth/signin|일반 로그인|
|**POST**  /auth/kakao/signup|카카오 회원가입|
|**POST**  /auth/kakao/signin|카카오 로그인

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