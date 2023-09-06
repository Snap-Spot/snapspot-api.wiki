# Auth

## 일반 회원가입
* 필요 정보를 입력하고 일반 회원가입을 합니다.
* Method: `POST`
* URI: `/auth/signup`
* Request Body
  ```json
  {
      "role" : "ROLE_MEMBER",
      "email" : "photolove@gmail.com",
      "nickname" : "traveler",
      "password" : "traveler0809" 
  }  
  ```
* Success Response
  * HTTP Status Code: `200 OK` <br/>
  ```json
  {
      "nickname" : "traveler",
      "email" : "photolove@gmail.com",
      "role" : "ROLE_MEMBER"
  }
  ```

## 일반 로그인
* 아이디와 비밀번호를 입력하고 로그입 합니다.
* Method: `POST`
* URI: `/auth/signin`
* Request Body
  ```json
  {
      "email" : "photolove@gmail.com",
      "password" : "traveler0809"
  }
  ```
* Success Response
  * HTTP Status Code: `200 OK` <br/>
  ```json
  {
      "email" : "photolove@gmail.com",
      "token" : "Bearer eyJhbGciOiJIUzI1NiJ9.eyJzdWIiOiJnb2dhZWtAZ21haWwuY29tIiwicm9sZSI6IlJPTEVfTUVNQkVSIiwiZXhwIjoxNjkzNzI2MDEyfQ.5ptMImvU6KmX4XyMocNjetCSy_SGJ0gHXLmHqLCvz3M"
  }
  ```

## 카카오 회원가입
* 카카오 계정으로 회원가입합니다.
* Method: `POST`
* URI: `/auth/kakao/signup`
* Request Body
  ```json
  
  ```
* Success Response
  * HTTP Status Code:
  ```json
  
  ```

## 카카오 로그인
* 카카오 계정으로 로그인합니다.
* Method: `POST`
* URI: `/auth/kakao/signin`
* Request Body
  ```json

  ```
* Success Response
  * HTTP Status Code: 
  ```json

  ```

# Member

## 계정 정보 조회
* 
* Method: 
* URI: 
* Request Body
  ```json

  ```
* Success Response
  * HTTP Status Code: 
  ```json

  ```

# Photographer

# Plan

# Spot

# SpotImage

# Area