# Auth

## 일반 회원가입
* 필요 정보를 입력하고 일반 회원가입을 합니다.
* Method: `POST`
* URI: `/auth/signup`
* Request Body
  ```json
  {
      "role" : "ROLE_MEMBER",
      "email" : "tourlover@gmail.com",
      "nickname" : "traveler",
      "password" : "traveler0809" 
  }
  ```
* Success Response
  * HTTP Status Code: `201 Created` <br>
  ```json
  {
      "nickname" : "traveler",
      "email" : "tourlover@gmail.com",
      "role" : "ROLE_MEMBER"
  }
  ```

## 일반 로그인
* 아이디와 비밀번호를 입력하고 로그인합니다.
* Method: `POST`
* URI: `/auth/signin`
* Request Body
  ```json
  {
      "email" : "tourlover@gmail.com",
      "password" : "traveler0809"
  }
  ```
* Success Response
  * HTTP Status Code: `201 Created` <br>
  ```json
  {
      "email": "tourlover@gmail.com",
      "token": {
          "accessToken": "Bearer eyJhbGciOiJIUzI1NiJ9.eyJzdWIiOiJ0b3VybG92ZXJAZ21haWwuY29tIiwicm9sZSI6IlJPTEVfTUVNQkVSIiwiZXhwIjoxNjk0NDQ1Mjk0fQ.pwTjZdx6KFGWiq5w0hm9hlUUgeiAUBmOx4lYbfCyggI",
          "refreshToken": "eyJhbGciOiJIUzI1NiJ9.eyJleHAiOjE2OTQ3OTA4OTR9.zGIAE1sXwgMvT1C44S0c8INrXM_kkGOqF1uaMw7o_Vc"
      }
  }
  ```

## 카카오 회원가입
* 카카오 계정으로 회원가입합니다.
* Method: `POST`
* URI: `/auth/kakao/signup`
* Request Body
  ```json
  {
      "accessToken" : "Mg6j23h5mUCy0yZkzx9TVpu6kJXggo7tcsd070VmCiolTwAAAYpACPLH",
      "refreshToken" : "Mg6j23h5mUCy0yZkzx9TVpu6kJXggo7tcsd070VmCiolTwAAAYpACPLH",
      "role" : "ROLE_PHOTOGRAPHER"
  }
  ```
* Success Response
  * HTTP Status Code: `201 Created` <br>
  ```json
  {
      "nickname" : "happysnap",
      "email" : "happysnap2020@gmail.com",
      "role" : "ROLE_PHOTOGRAPHER"
  }
  ```

## 카카오 로그인
* 카카오 계정으로 로그인합니다.
* Method: `POST`
* URI: `/auth/kakao/signin`
* Request Body
  ```json
  {
      "accessToken" : "Mg6j23h5mUCy0yZkzx9TVpu6kJXggo7tcsd070VmCiolTwAAAYpACPLH",
      "refreshToken" : "Mg6j23h5mUCy0yZkzx9TVpu6kJXggo7tcsd070VmCiolTwAAAYpACPLH"
  }
  ```
* Success Response
  * HTTP Status Code: `201 Created` <br>
  ```json
  {
      "email" : "happysnap2020@gmail.com",
      "token": {
          "accessToken": "Bearer eyJhbGciOiJIUzI1NiJ9.eyJzdWIiOiJwaG90b2xvdmVAZ21haWwuY29tIiwicm9sZSI6IlJPTEVfTUVNFSKLDJjkldjfkSALmcnkQxNzIxfQ.ZBobiIRrAyeTlRKRu0BCsfdjl_jkj24ljsodjf55LSQ",
          "refreshToken": "eyJhbGciOiJIUzI1NiJ9.eysdfjlkEOXMXczMjF9.vVO8xEbzklkmnmzncbzCBNXMCiIgE1340tlW_5Q"
      }
  }
  ```
  
***

# Member

## 계정 정보 조회
* 토큰으로 계정 정보를 조회합니다.
* Method: `GET`
* URI: `/members/me`
* Request Body <br>
  Headers: Authorization
    ```json
    X
    ```
* Success Response
  * HTTP Status Code: `200 OK`
  ```json
  {
      "email": "tourlover@gmail.com",
      "nickname": "traveler",
      "role": "ROLE_MEMBER"
  }
  ```

***

# Photographer

***

# Spot

***

# SpotImage

***

# Area

***

# Plan