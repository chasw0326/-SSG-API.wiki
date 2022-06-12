## Index

1. [API 공통 사항](#0-api-공통-사항)
    - [페이징 처리](#페이징-처리)

| 대분류   | 기능                          | method | URI                                  |
|----------|-------------------------------|--------|--------------------------------------|
| User     | [회원가입](#1-1-회원가입)                      | POST   | /auth/user           |
|          | [로그인](#1-2-로그인)                        | POST   | /api/signin            |
|          | [사용자의 정보 조회](#1-3-내-정보-조회)     | GET    | /api/user               |
|          | [회원 탈퇴](#1-4-회원-탈퇴) | GET    | /api/user/withdrawal              |
|          | [정보 수정](#1-5-정보-수정)            | PUT    | /api/user       |
|          | [비밀번호 변경](#1-6-비밀번호-변경)        | PUT   | /api/user/password           |
| Product  | [단일 상품조회](#2-1-단일-상품조회)       | GET   | /api/product/{productId}   |
|          | [일반회원용 상품조회](#2-2-일반회원용-상품조회) |GET | /api/product/normal |
|          | [기업회원용 상품조회](#2-3-기업회원용-상품조회) |GET | /api/product/enterprise |
---

# 0. API 공통 사항

## 페이징 처리

- 페이징 옵션이 필요한 경우 `page`, `size`를 추가 Query paramter로 전달한다.

#### Request 예시

- `/api/?page=2&size=2`

#### 페이징 처리가 되어 있는 API


# 1. User 

## 1-1. 회원가입

- 회원가입

### URL

- `POST /api/user`

### Request

| param        | type | required | description                 |
|--------------|------|----------|-----------------------------|
| email        | body | true     | 이메일                       |
| password     | body | true     | 비밀번호(영소문자, 대문자, 특수문자, 숫자 포함 8~20글자) |
| name         | body | true     | 이름                 |
| userType     | body | true     | 유저타입 regexp = "(일반회원|기업회원)"|

#### Request 예시

```json
{
    "email": "testing@ssg.com",
    "password": "abcABC123!@#",
    "name": "홍길동",
    "userType" : "일반회원"
}
```

#### Response 예시

- 성공(200)

- 실패
    - 중복된 이메일(409)
```json
{
   "message": "Email already exists input:{email}"
}
```

- 실패   
    - 비밀번호 강도 미충족(400)

```json
{
   "message": "비밀번호 형식을 확인하세요. (8~20자, 대문자, 소문자, 특수문자, 숫자 포함)"
}
```
## 1-2. 로그인

- 사용자의 정보로 로그인한다.

## URL

- `POST /auth/signin`

### Request
| param        | type | required | description                 |
|--------------|------|----------|-----------------------------|
| email        | body | true     | 이메일                       |
| password     | body | true     | 비밀번호(영소문자, 대문자, 특수문자, 숫자 포함 8~20글자) |


### Request 예시

```json
{
    "email" : "cha@ssg.com" ,
    "password" : "ssgSSG123!@#"
}
```

### Response 예시

```text
eyJhbGciOiJIUzI1NiJ9.eyJpYXQiOjE2NDg1NDA3NjYsImV4cCI6MTY1MTEzMjc2Niwic3ViIjoiMzI5QG5hdmVyLmNvbSJ9.nN_yyOcOwLncc-OHPMRBXdngtTHaOdEJulG5_HHKRq0
```
- localStorage에 담아서 다음 요청보터 Authorization에 Bearer Token으로 보내주세요.

```code
const accessToken = localStorage.getItem("ACCESS_TOKEN");
  if (accessToken && accessToken !== null) {
    headers.append("Authorization", "Bearer " + accessToken);
  }
```

- 실패(403)
```json
   "message" : "아이디나 비밀번호를 확인하세요."
```
---

## 1-3. 내 정보 조회

- 내 정보를 조회한다.

### URL

- `GET /api/user`

### Request

- None

### Response

- 성공(200)

```json
{
    "createdAt": "2022-06-12T17:19:45.223567",
    "updatedAt": "2022-06-12T17:19:45.223567",
    "id": 1,
    "email": "cha@ssg.com",
    "name": "차선욱",
    "userType": [
        "일반회원"
    ],
    "userState": "정상"
}
```

---

## 1-4. 회원 탈퇴

- 회원을 탈퇴상태로 만듭니다.

### URL

- `GET /api/user/withdrawal`

### Request

- None

### Response

- 성공(200)
```json
```

---

## 1-5. 정보 수정

- 사용자의 이름을 수정합니다.

### URL

- `PUT /api/user`

### Request

| param        | type | required | description                 |
|--------------|------|----------|-----------------------------|
| name         | body | true     | 이름                 |



### Request 예시

```json
{
    "name" : "개명"
}
```

### Response

- 성공(200)
```json
```

---

## 1-6. 비밀번호 변경

- 사용자의 비밀번호를 변경합니다.

### URL

- `PUT /api/user/password`

### Request

| param        | type | required | description                 |
|--------------|------|----------|-----------------------------|
| oldPw        | body | true     | 현재 비밀번호                       |
| newPw     | body | true     | 새로운 비밀번호 |
| checkPw         | body | true     | 확인 비밀번호                 |



### Request 예시

```json
{
    "oldPw" : "ssgSSG123!@#",
    "newPw" : "abcABC123!@#",
    "checkPw" : "abcABC123!@#"
}
```

### Response

- 성공(200)
```json
```

- 실패
   - 비밀번호 강도가 약할 때(409)
```json
{
    "message": {
        "exception": "MethodArgumentNotValidException",
        "errors": {
            "newPw": "비밀번호는 영문 대,소문자와 숫자, 특수기호가 적어도 1개 이상씩 포함된 8자 ~ 20자의 비밀번호여야 합니다."
        }
    }
}
```
- 실패
   - 확인 비밀번호가 새 비밀번호와 다를 때(400)
```json
{
    "message": "확인 비밀번호가 새 비밀번호와 다릅니다."
}
```
---

# 2. Product

## 2-1. 단일 상품조회

- 하나의 상품을 조회합니다.

### URL

- `GET /api/product/{productId}`

### Request
- None

### Response

- 성공(200)
```json
{
    "name": "샤넬",
    "description": "핸드백3",
    "fullPrice": 2000000,
    "discountedPrice": 1400000,
    "startedAt": "2022-06-10T00:00:00",
    "endAt": "2022-06-30T23:59:59",
    "username": "이수경"
}
```

- 실패
   - 일반회원이 기업회원용 상품을 조회할 때(403)
```json
{
    "message": "권한이 없습니다."
}
```
- 실패
   - 탈퇴한 회원이 조회할 때(403)
```json
{
    "message": "권한이 없습니다."
}
```
---
## 2-2. 일반회원용 상품조회

- 일반회원용 상품들을 조회합니다.

### URL

- `GET /api/product/normal`

### Request
- None

### Response

- 성공(200)
```json
[
    {
        "id": 17,
        "name": "맥북프로",
        "description": "M1Pro 16Inch",
        "fullPrice": 4000000,
        "discountedPrice": 2400000,
        "createdAt": "2022-06-12T18:54:55.00431",
        "startAt": "2022-01-01T00:00:00",
        "endAt": "2022-12-31T23:59:59",
        "promotionId": 11,
        "promotionName": "프로모션11",
        "policy": "FIXED",
        "userId": 5,
        "username": "김구현",
        "userType": "일반회원"
    },
    {
        "id": 8,
        "name": "프라다",
        "description": "반지4",
        "fullPrice": 4000000,
        "discountedPrice": 2800000,
        "createdAt": "2022-06-12T18:54:54.945555",
        "startAt": "2022-01-01T00:00:00",
        "endAt": "2022-12-31T23:59:59",
        "promotionId": 6,
        "promotionName": "프로모션6",
        "policy": "FIXED",
        "userId": 1,
        "username": "차선욱",
        "userType": "일반회원"
    },
    {
        "id": 7,
        "name": "생로랑",
        "description": "반지3",
        "fullPrice": 2500000,
        "discountedPrice": 1750000,
        "createdAt": "2022-06-12T18:54:54.938574",
        "startAt": "2022-06-10T00:00:00",
        "endAt": "2022-06-30T23:59:59",
        "promotionId": 6,
        "promotionName": "프로모션6",
        "policy": "FIXED",
        "userId": 1,
        "username": "차선욱",
        "userType": "일반회원"
    },
    {
        "id": 6,
        "name": "불가리",
        "description": "반지2",
        "fullPrice": 1400000,
        "discountedPrice": 800000,
        "createdAt": "2022-06-12T18:54:54.932596",
        "startAt": "2022-06-01T00:00:00",
        "endAt": "2022-06-30T23:59:59",
        "promotionId": 7,
        "promotionName": "프로모션7",
        "policy": "FLAT",
        "userId": 1,
        "username": "차선욱",
        "userType": "일반회원"
    }
]
```

- 실패
   - 탈퇴한 회원이 조회할 때(403)
```json
{
    "message": "권한이 없습니다."
}
```
---
## 2-3. 기업회원용 상품조회

- 기업회원용 상품들을 조회합니다.

### URL

- `GET /api/product/enterprise`

### Request
- None

### Response

- 성공(200)
```json
[
    {
        "id": 19,
        "name": "까르띠에",
        "description": "시계5",
        "fullPrice": 150000000,
        "discountedPrice": 150000000,
        "createdAt": "2022-06-12T19:12:26.331247",
        "startAt": "2022-06-10T00:00:00",
        "endAt": "2022-06-30T23:59:59",
        "promotionId": null,
        "promotionName": null,
        "policy": null,
        "userId": 3,
        "username": "최상면",
        "userType": "기업회원"
    },
    {
        "id": 18,
        "name": "IWC",
        "description": "시계4",
        "fullPrice": 310000000,
        "discountedPrice": 310000000,
        "createdAt": "2022-06-12T19:12:26.325263",
        "startAt": "2022-06-10T00:00:00",
        "endAt": "2022-06-30T23:59:59",
        "promotionId": null,
        "promotionName": null,
        "policy": null,
        "userId": 3,
        "username": "최상면",
        "userType": "기업회원"
    },
    {
        "id": 11,
        "name": "바쉐린콘스탄틴",
        "description": "시계3",
        "fullPrice": 30000000,
        "discountedPrice": 21000000,
        "createdAt": "2022-06-12T19:12:26.277888",
        "startAt": "2022-06-10T00:00:00",
        "endAt": "2022-06-30T23:59:59",
        "promotionId": 3,
        "promotionName": "프로모션3",
        "policy": "FIXED",
        "userId": 3,
        "username": "최상면",
        "userType": "기업회원"
    }
]
```

- 실패
   - 탈퇴한 회원이 조회할 때(403)
```json
{
    "message": "권한이 없습니다."
}
```
- 실패
   - 일반회원이 조회할 때(403)
```json
{
    "message": "권한이 없습니다."
}
```

---