# Auth

## 일반 회원가입
* 회원가입 유형을 선택하고 필요 정보를 입력한 뒤 일반 회원가입을 합니다.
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
  * HTTP Status Code: `201 Created`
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
  * HTTP Status Code: `201 Created`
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
* 회원가입 유형을 선택하고 카카오 계정으로 회원가입합니다.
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
  * HTTP Status Code: `201 Created`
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
  * HTTP Status Code: `201 Created`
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

## 고객 계정 정보 조회
* 토큰으로 고객 계정 정보를 조회합니다.
* Method: `GET`
* URI: `/members/me`
* Request Body <br>
  Headers: Authorization
  ```json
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

## 사진 작가 계정 정보 조회
* 토큰으로 사진 작가 계정 정보를 조회합니다.
* Method: `GET`
* URI: `/photographers/me`
* Request Body <br>
  Headers: Authorization
    ```json
    ```
* Success Response
  * HTTP Status Code: `200 OK`
  ```json
  {
      "member": {
          "email": "happysnap@gmail.com",
          "nickname": "happysnap",
          "role": "ROLE_PHOTOGRAPHER"
      },
      "photographerId": 14,
      "lowestPay": null,
      "paymentImage": null,
      "bio": null,
      "images": {
          "urls": []
      },
      "areas": [],
      "unableSchedules": {
          "unableDates": []
      },
      "sns": {
          "homepage": null,
          "instagram": null,
          "kakaoChannel": null,
          "twitter": null,
          "naverBlog": null
      },
      "specialList": {
          "keywords": []
      },
      "tags": {
          "tags": []
      }
  }
  ```

## 사진 작가 프로필 수정
* 사진 작가 프로필 정보를 수정합니다.
* Method: `PUT`
* URI: `/photographers/me`
* Request Body <br>
  Headers: Authorization
  ```json
  {
      "nickname" : "행복스냅",
      "profileImage" : "profile.jpg",
      "pyamentImage" : "payment.jpg",
      "lowestPay" : 50000,
      "bio" : "자연스러운 모습을 담아드려요",
      "areaId" : [1, 2, 3],
      "instagram" : "happysnap_",
      "twitter" : "happysnap_",
      "kakaoChannel" : "https://pf.kakao.com/_happySNAP",
      "naverBlog" : "https://blog.naver.com/happysnap",
      "homepage" : "https://happysnap.com",
      "specialList" : ["FRIEND"],
      "tagList" : ["친구", "추억", "몽환적"],
      "unableDates" : ["2023-09-06", "2023-09-13", "2023-09-20", "2023-09-27"],
      "photographerImages" : ["photo1.jpg", "photo2.jpg", "photo3.jpg"]
  }
  ```
* Success Response
  * HTTP Status Code: `200 OK`
  ```json
  {
      "member": {
          "email": "happysnap@gmail.com",
          "nickname": "happysnap",
          "role": "ROLE_PHOTOGRAPHER"
      },
      "lowestPay": 50000,
      "paymentImage": "payment.jpg",
      "bio": "자연스러운 모습을 담아드려요",
      "images": {
          "urls": [
              "photo1.jpg",
              "photo2.jpg",
              "photo3.jpg"
          ]
      },
      "areas": [
          {
              "areaId": 1,
              "metropolitan": "서울",
              "city": "강남/역삼/삼성/논현"
          },
          {
              "areaId": 2,
              "metropolitan": "서울",
              "city": "서초/신사/방배"
          },
          {
              "areaId": 3,
              "metropolitan": "서울",
              "city": "잠실/신천"
          }
      ],
      "unableSchedules": {
          "unableDates": [
              "2023-09-06T00:00:00",
              "2023-09-13T00:00:00",
              "2023-09-20T00:00:00",
              "2023-09-27T00:00:00"
          ]
      },
      "sns": {
          "homepage": "https://happysnap.com",
          "instagram": "happysnap_",
          "kakaoChannel": "https://pf.kakao.com/_happySNAP",
          "twitter": "happysnap_",
          "naverBlog": "https://blog.naver.com/happysnap"
      },
      "specialList": {
          "keywords": [
              "FRIEND"
          ]
      },
      "tags": {
          "tags": [
              "친구",
              "추억",
              "몽환적"
          ]
      }
  }
  ```

## 사진 작가 개별 조회
* 사진 작가 한 명을 조회합니다.
* Method: `GET`
* URI: `/photographers/{photographerId}`
* Request Body
  ```json
  ```
* Success Response
  * HTTP Status Code: `200 OK`
  ```json
  {
      "member": {
          "email": "happysnap@gmail.com",
          "nickname": "happysnap",
          "role": "ROLE_PHOTOGRAPHER"
      },
      "photographerId" : 14,
      "lowestPay": 50000,
      "paymentImage": "payment.jpg",
      "bio": "자연스러운 모습을 담아드려요",
      "images": {
          "urls": [
              "photo1.jpg",
              "photo2.jpg",
              "photo3.jpg"
          ]
      },
      "areas": [
          {
              "areaId": 1,
              "metropolitan": "서울",
              "city": "강남/역삼/삼성/논현"
          },
          {
              "areaId": 2,
              "metropolitan": "서울",
              "city": "서초/신사/방배"
          },
          {
              "areaId": 3,
              "metropolitan": "서울",
              "city": "잠실/신천"
          }
      ],
      "unableSchedules": {
          "unableDates": [
              "2023-09-06T00:00:00",
              "2023-09-13T00:00:00",
              "2023-09-20T00:00:00",
              "2023-09-27T00:00:00"
          ]
      },
      "sns": {
          "homepage": "https://happysnap.com",
          "instagram": "happysnap_",
          "kakaoChannel": "https://pf.kakao.com/_happySNAP",
          "twitter": "happysnap_",
          "naverBlog": "https://blog.naver.com/happysnap"
      },
      "specialList": {
          "keywords": [
              "FRIEND"
          ]
      },
      "tags": {
          "tags": [
              "친구",
              "추억",
              "몽환적"
          ]
      }
  }  
  ```

## 전체 사진 작가 목록 조회
* 전체 사진 작가 목록을 조회합니다.
* Method: `GET`
* URI: `/photographers`
* Request Body
  ```json
  ```
* Success Response
  * HTTP Status Code: `200 OK`
  ```json
  [
      {
          "member": {
              "email": "abcd@gmail.com",
              "nickname": "abc",
              "role": "ROLE_PHOTOGRAPHER"
          },
          "photographerId": 1,
          "lowestPay": null,
          "paymentImage": null,
          "bio": null,
          "images": {
              "urls": []
          },
          "areas": [],
          "unableSchedules": {
              "unableDates": []
          },
          "sns": {
              "homepage": null,
              "instagram": null,
              "kakaoChannel": null,
              "twitter": null,
              "naverBlog": null
          },
          "specialList": {
              "keywords": []
          },
          "tags": {
              "tags": []
          }
      },
      {
          "member": {
              "email": "photo@gmail.com",
              "nickname": "photo",
              "role": "ROLE_PHOTOGRAPHER"
          },
          "photographerId": 2,
          "lowestPay": null,
          "paymentImage": null,
          "bio": null,
          "images": {
              "urls": []
          },
          "areas": [],
          "unableSchedules": {
              "unableDates": []
          },
          "sns": {
              "homepage": null,
              "instagram": null,
              "kakaoChannel": null,
              "twitter": null,
              "naverBlog": null
          },
          "specialList": {
              "keywords": []
          },
          "tags": {
              "tags": []
          }
      },
      "..." 
  ]
  ```

## 전문 분야로 사진 작가 목록 조회
* 전문 분야별 사진 작가 목록을 조회합니다.
* Method: `GET`
* URI: `/photographers/search?keyword={keyword}`
* Request Body
  ```json
  ```
* Success Response
  * HTTP Status Code: `200 OK`
  ```json
  {
      "nicknameResult": [
          {
              "member": {
                  "email": "yeji@email.com",
                  "nickname": "예지3",
                  "role": "ROLE_PHOTOGRAPHER"
              },
              "photographerId": 7,
              "lowestPay": 230000,
              "paymentImage": "https://test.image2.com",
              "bio": "자기소개",
              "images": {
                  "urls": [
                      "https://test.image3.com",
                      "https://test.image4.com",
                      "https://test.image6.com"
                  ]
              },
              "areas": [
                  {
                      "areaId": 1,
                      "metropolitan": "서울",
                      "city": "강남/역삼/삼성/논현"
                  },
                  {
                      "areaId": 5,
                      "metropolitan": "서울",
                      "city": "신림/서울대/사당/동작"
                  },
                  {
                      "areaId": 6,
                      "metropolitan": "서울",
                      "city": "천호/길동/둔촌"
                  }
              ],
              "unableSchedules": {
                  "unableDates": [
                      "2023-09-15T00:00:00"
                  ]
              },
              "sns": {
                  "homepage": "",
                  "instagram": "instagram_123",
                  "kakaoChannel": "kakao_new",
                  "twitter": "twitter_123",
                  "naverBlog": "naver_123"
              },
              "specialList": {
                  "keywords": [
                      "FRIEND",
                      "COUPLE"
                  ]
              },
              "tags": {
                  "tags": [
                      "자연",
                      "벚꽃",
                      "인생사진진"
                  ]
              }
          }
      ],
      "areaResult": []
  }
  ```

***

# Spot

## 스팟 개별 조회
* 스팟 하나를 조회합니다.
* Method: `GET`
* URI: `/spots/{spotId}`
* Request Body
  ```json
  ```
* Success Response
  * HTTP Status Code: `200 OK`
  ```json
  {
      "spotId": 1,
      "name": "2012_비보이 R16 Korea",
      "address": "서울 송파구 올림픽공원 올림픽홀",
      "theme": null,
      "images": []
  }
  ```

<!--
## 테마로 스팟 목록 조회
* 테마를 기준으로 스팟을 목록 조회합니다.
* Method: `GET`
* URI: `/spots/theme`
* Request Body
  ```json
  ```
* Success Response
  * HTTP Status Code: ``
  ```json
  ```
-->

## 지역으로 스팟 목록 조회
* 지역을 기준으로 스팟을 목록 조회합니다.
* Method: `GET`
* URI: `/spots/area`
* Request Body
  ```json
  {
      "areaId" : 17
  }
  ```
* Success Response
  * HTTP Status Code: `200 OK`
  ```json
  [
      {
          "spotId": 7,
          "name": "9.81 파크",
          "address": "제주특별자치도 제주시 애월읍",
          "theme": null,
          "images": []
      },
      {
          "spotId": 11,
          "name": "애월 구엄리 돌염전",
          "address": "제주특별자치도 제주시 애월읍",
          "theme": null,
          "images": []
      }
  ]
  ```

## 스팟 이미지 개별 조회
* 스팟 이미지를 하나 조회합니다.
* Method: `GET`
* URI: `/images/{imageId}`
* Request Body
  ```json
  ```
* Success Response
  * HTTP Status Code: `200 OK`
  ```json
  {
      "imageId": 1,
      "spot": {
          "spotId": 1,
          "area": {
              "areaId": 1,
              "metropolitan": "서울",
              "city": "강남/역삼/삼성/논현"
          },
          "name": "2012_비보이 R16 Korea",
          "address": "서울 송파구 올림픽공원 올림픽홀",
          "theme": null
      },
      "image": null
  }
  ```

## 지역 개별 조회
* 지역 하나를 조회합니다.
* Method: `GET`
* URI: `/areas/{areaId}`
* Request Body
  ```json
  ```
* Success Response
  * HTTP Status Code: `200 OK`
  ```json
  {
      "areaId": 1,
      "metropolitan": "서울",
      "city": "강남/역삼/삼성/논현"
  }
  ```

***

# Plan


