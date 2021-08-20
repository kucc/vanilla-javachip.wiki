# KUCC_GUIDANCE API Document

## User

### 회원가입

`POST /api/user/signup`

#### HTTP request

```
POST /api/user/signup HTTP/1.1
Content-Type: application/json
Accept: application/json
Host: localhost:8080

{
  "name" : "홍길동",
  "email" : "test@korea.ac.kr",
  "password" : "1234",
  "comment" : "안녕하세요. 꿈꾸는개발자 홍길동입니다.",
  "link" : "https://github.com/kucc/vanilla-javachip"
}
```

| Path     | Type   | Description |
| -------- | ------ | ----------- |
| name     | String | 이름        |
| email    | String | 아이디      |
| password | String | 비밀번호    |
| comment  | String | 자기소개    |
| link     | Sring  | 깃헙링크    |

#### HTTP response

```
HTTP/1.1 200 OK
Content-Type: application/json

{
  "id" : 1,
  "name" : "홍길동",
  "email" : "test@korea.ac.kr",
  "password" : "1234",
  "comment" : "안녕하세요. 꿈꾸는개발자 홍길동입니다.",
  "link" : "https://github.com/kucc/vanilla-javachip"
}
```

### 로그인

`POST /api/user/login`

#### HTTP request

```
POST /api/user/login HTTP/1.1
Content-Type: application/json
Accept: application/json
Host: localhost:8080

{
  "email" : "test@korea.ac.kr",
  "password" : "1234"
}
```

| Path     | Type   | Description |
| -------- | ------ | ----------- |
| email    | String | 아이디      |
| password | String | 비밀번호    |

#### HTTP response

```
HTTP/1.1 200 OK
Content-Type: application/json

{
  "id" : 1,
  "name" : "홍길동",
  "token" : "Authorization token"
}
```

### 로그아웃

`PUT /api/user/logout`

#### HTTP request

```
GET /api/user/logout HTTP/1.1
Content-Type: application/json
Accept: application/json
Host: localhost:8080
```

#### HTTP response

```
HTTP/1.1 200 OK
Content-Type: application/json

{
  "message" : "로그아웃 완료"
}
```

### 프로필 조회

`GET /api/user/{userId}`

#### HTTP request

```
GET /api/user/1 HTTP/1.1
Content-Type: application/json
Accept: application/json
Host: localhost:8080

{
  "userId" : 1
}
```

| Path   | Type   | Description |
| ------ | ------ | ----------- |
| userId | Number | 유저 ID     |

#### HTTP response

```
HTTP/1.1 200 OK
Content-Type: application/json

{
  "id" : 1,
  "name": : "홍길동",
  "email" : "test@korea.ac.kr",
  "comment" : "안녕하세요. 꿈꾸는개발자 홍길동입니다.",
  "link" : "https://github.com/kucc/vanilla-javachip"
}
```

### 프로필 수정

`PUT /api/user/{userId}`

#### HTTP request

```
PUT /api/user/1 HTTP/1.1
Content-Type: application/json
Accept: application/json
Host: localhost:8080

{
  "userId" : 1,
  "name": : "홍길동",
  "email" : "test@korea.ac.kr",
  "comment" : "안녕하세요. 꿈꿨던 개발자 홍길동입니다.",
  "link" : "https://github.com/kucc/vanilla-chocochip"
}
```

| Path    | Type   | Description |
| ------- | ------ | ----------- |
| userId  | Number | 유저 ID     |
| name    | String | 이름        |
| email   | String | 아이디      |
| comment | String | 자기소개    |
| link    | Sring  | 깃헙링크    |

#### HTTP response

```
HTTP/1.1 200 OK
Content-Type: application/json

{
  "id" : 1,
  "name": : "홍길동",
  "email" : "test@korea.ac.kr",
  "comment" : "안녕하세요. 꿈꿨던 개발자 홍길동입니다.",
  "link" : "https://github.com/kucc/vanilla-chocochip"
}
```

### 회원탈퇴

`DELETE /api/user/{userId}`

#### HTTP request

```
POST /api/user/1 HTTP/1.1
Content-Type: application/json
Accept: application/json
Host: localhost:8080

{
  "userId" : 1
}
```

| Path   | Type   | Description |
| ------ | ------ | ----------- |
| userId | Number | 유저 ID     |

#### HTTP response

```
HTTP/1.1 200 OK
Content-Type: application/json

{
  "message" : "회원정보 삭제 완료"
}
```

## Main

### 메인 전체 조회

`GET /api/main`

#### HTTP request

```
GET /api/main HTTP/1.1
Content-Type: application/json
Accept: application/json
Host: localhost:8080
```

#### HTTP response

```
HTTP/1.1 200 OK
Content-Type: application/json
{
  "classes" : [ {
    "id" : 1,
    "title" : "바닐라 자바스크립트 세션",
    "leader" : "홍길동",
    "category" : "session",
    "difficulty" : "초급",
    "credit" : 1
  }, {
    "id" : 2,
    "title" : "바닐라 자바스크립트 스터디",
    "leader" : "홍길동",
    "category" : "study"
  } ]
}
```

| Path               | Type   | Description    |
| ------------------ | ------ | -------------- |
| classes[]          | Array  | 메인 전체 목록 |
| classes.id         | Number | 수업 ID        |
| classes.title      | String | 수업제목       |
| classes.leader     | String | 수업장 이름    |
| classes.category   | String | 수업 카테고리  |
| classes.difficulty | String | 수업 난이도    |
| classes.credit     | Number | 비유 학점      |

### 메인 세션 조회

`GET /api/main/sessions`

#### HTTP request

```
GET /api/main/sessions HTTP/1.1
Content-Type: application/json
Accept: application/json
Host: localhost:8080
```

#### HTTP response

```
HTTP/1.1 200 OK
Content-Type: application/json
{
  "sessions" : [ {
    "id" : 1,
    "title" : "바닐라 자바스크립트 세션",
    "leader" : "홍길동",
    "difficulty" : "초급",
    "credit" : 1
  }, {
    "id" : 2,
    "title" : "리액트 세션",
    "leader" : "홍길자",
    "difficulty" : "중",
    "credit" : 2
  } ]
}
```

| Path               | Type   | Description    |
| ------------------ | ------ | -------------- |
| classes[]          | Array  | 메인 전체 목록 |
| classes.id         | Number | 수업 ID        |
| classes.title      | String | 수업제목       |
| classes.leader     | String | 수업장 이름    |
| classes.difficulty | String | 수업 난이도    |
| classes.credit     | Number | 비유 학점      |

### 메인 스터디 조회

`GET /api/main/studies`

#### HTTP request

```
GET /api/main/studies HTTP/1.1
Content-Type: application/json
Accept: application/json
Host: localhost:8080
```

#### HTTP response

```
HTTP/1.1 200 OK
Content-Type: application/json
{
  "classes" : [ {
    "id" : 1,
    "title" : "바닐라 자바스크립트 스터디",
    "leader" : "홍길동",
  }, {
    "id" : 2,
    "title" : "리액트 스터디",
    "leader" : "홍길순",
  } ]
}
```

| Path           | Type   | Description    |
| -------------- | ------ | -------------- |
| classes[]      | Array  | 메인 전체 목록 |
| classes.id     | Number | 수업 ID        |
| classes.title  | String | 수업제목       |
| classes.leader | String | 수업장 이름    |

### 세션 검색

`GET /api/main/search?query= `

| Parameter | Description |
| --------- | ----------- |
| query     | 검색어      |

#### HTTP Request

```
GET /api/main/search?query=%EC%A1%B0%A4 HTTP/1.1
Content-Type: application/json
Accept: application/json
Host: localhost:8080
```

#### HTTP Response

```
HTTP/1.1 200 OK
Content-Type: application/json
{
  "classes" : [ {
    "id" : 1,
    "title" : "바닐라 자바스크립트 세션",
    "leader" : "홍길동",
    "category" : "session",
    "difficulty" : "초급",
    "credit" : 1
  }, {
    "id" : 2,
    "title" : "바닐라 자바스크립트 스터디",
    "leader" : "홍길동",
    "category" : "study"
  } ]
}
```

## Session

### 세션 상세 조회

`GET /api/sessions/{sessionId}`

| Parameter | Description |
| --------- | ----------- |
| sessionId | 세션 ID     |

#### HTTP Request

```
GET /api/sessions/1 HTTP/1.1
Content-Type: application/json
Accept: application/json
Host: localhost:8080
```

#### HTTP Response

```
HTTP/1.1 200 OK
Content-Type: application/json
{
  "id" : 1,
  "title" : "바닐라 자바스크립트 세션",
  "leader" : {"id":0, "name":"홍길동", "comment":"안녕하세요. 꿈꿨던 개발자 홍길동입니다."},
  "explain" : "1. 리액트를 이용해 페이지 만드는 법을 배울 예정입니다.\n 2. 간단한 프론트엔드 작업을 구현하고 다른 모듈을 활용할 수 있습니다.\n 3. 프론트엔드 작업이 처음이신 분이 듣기 좋습니다.",
  "goal" : "익숙해지는 것이 우선이라 생각해 리액트에 대한 깊은 이해보다는 가볍게 배운 것을 활용하여 자신만의 페이지를 만들어 내는 것이 목표입니다.",
  "difficulty" : "초급",
  "credit" : 1,
  "progress" : "매주 수 저녁 7시 / 동방 / 가벼운 난이도의 과제가 있을 예정.",
  "notice" : "해당 시간에 배운 내용을 다음 시간에 활용할 수 있도록 복습이 필요합니다.\n질문은 바로바로 해주시면 좋습니다.",
  "curriculum" : ["OT","","","","","","",""]
}
```

| Path          | Type   | Description |
| ------------- | ------ | ----------- |
| id            | Number | 세션 ID     |
| title         | String | 세션 제목   |
| leader        | String | 세션장 이름 |
| member        | Array  | 세션원 정보 |
| member[].id   | Number | 세션원 ID   |
| member[].name | String | 세션원 이름 |
| explain       | String | 세션 설명   |
| goal          | String | 세션 목표   |
| difficulty    | String | 세션 난이도 |
| credit        | Number | 비유 학점   |
| progress      | String | 세션 진행   |
| notice        | String | 유의사항    |

### 세션 등록

`PUT /api/sessions/{sessionId}/{userId}`

| Parameter | Description |
| --------- | ----------- |
| sessionId | 세션 ID     |
| userId    | 유저 ID     |

#### HTTP Request

```
PUT /api/sessions/1/1 HTTP/1.1
Content-Type: application/json
Accept: application/json
Host: localhost:8080
```

#### HTTP Response

```
HTTP/1.1 200 OK
Content-Type: application/json

{
  "message" : "세션 등록 완료"
}
```

### 세션 삭제

`DELETE /api/sessions/{sessionId}/{userId}`

#### HTTP Request

```
DELETE /api/sessions/1/1 HTTP/1.1
Content-Type: application/json
Accept: application/json
Host: localhost:8080
```

#### HTTP Response

```
HTTP/1.1 200 OK
Content-Type: application/json

{
  "message" : "세션 삭제 완료"
}
```

### 세션 출석 등록

`PUT /api/sessions/{sessionId}/{userId}/{week}`

| Parameter | Description    |
| --------- | -------------- |
| sessionId | 세션 ID        |
| userId    | 유저 ID        |
| week      | 출석 등록 일자 |

#### HTTP Request

```
PUT /api/sessions/1/1 HTTP/1.1
Content-Type: application/json
Accept: application/json
Host: localhost:8080

{
  attendance: {
    0:"출석",
    3:"출석",
    4:"지각",
  }
}
```

#### HTTP Response

```
HTTP/1.1 200 OK
Content-Type: application/json

{
  "message" : "세션 출석 등록 완료"
}
```

## Study

### 스터디 상세 조회

`GET /api/stuedies/{studyId}`

| Parameter | Description |
| --------- | ----------- |
| studyId   | 스터디 ID   |

#### HTTP Request

```
GET /api/stuedies/1 HTTP/1.1
Content-Type: application/json
Accept: application/json
Host: localhost:8080
```

#### HTTP Response

```
HTTP/1.1 200 OK
Content-Type: application/json
{
  "id" : 1,
  "title" : "바닐라 자바스크립트 스터디",
  "leader" : {"id":0, "name":"홍길동", "comment":"안녕하세요. 꿈꿨던 개발자 홍길동입니다."},
  "goal" : "익숙해지는 것이 우선이라 생각해 리액트에 대한 깊은 이해보다는 가볍게 배운 것을 활용하여 자신만의 페이지를 만들어 내는 것이 목표입니다.",
  "progress" : "매주 수 저녁 7시 / 동방 / 가벼운 난이도의 과제가 있을 예정.",
  "notice" : "해당 시간에 배운 내용을 다음 시간에 활용할 수 있도록 복습이 필요합니다.\n질문은 바로바로 해주시면 좋습니다."
}
```

| Path          | Type   | Description |
| ------------- | ------ | ----------- |
| id            | Number | 세션 ID     |
| title         | String | 세션 제목   |
| leader        | String | 세션장 이름 |
| member        | Array  | 세션원 정보 |
| member[].id   | Number | 세션원 ID   |
| member[].name | String | 세션원 이름 |
| goal          | String | 세션 목표   |
| progress      | String | 세션 진행   |
| notice        | String | 유의사항    |

### 스터디 등록

`PUT /api/stuedies/{studyId}/{userId}`

| Parameter | Description |
| --------- | ----------- |
| studyId   | 스터디 ID   |
| userId    | 유저 ID     |

#### HTTP Request

```
PUT /api/stuedies/1/1 HTTP/1.1
Content-Type: application/json
Accept: application/json
Host: localhost:8080
```

#### HTTP Response

```
HTTP/1.1 200 OK
Content-Type: application/json

{
  "message" : "스터디 등록 완료"
}
```

### 스터디 삭제

`DELETE /api/stuedies/{studyId}/{userId}`

#### HTTP Request

```
DELETE /api/stuedies/1/1 HTTP/1.1
Content-Type: application/json
Accept: application/json
Host: localhost:8080
```

#### HTTP Response

```
HTTP/1.1 200 OK
Content-Type: application/json

{
  "message" : "스터디 삭제 완료"
}
```

## Attendance

### 전체 출석 조회

`GET /api/attendance/:category/{classId}`

| Parameter | Description   |
| --------- | ------------- |
| classId   | 수업 ID       |
| category  | 수업 카테고리 |

#### HTTP Request

```
GET /api/attendance/stuedies/1/1/3 HTTP/1.1
Content-Type: application/json
Accept: application/json
Host: localhost:8080

```

#### HTTP Response

```
HTTP/1.1 200 OK
Content-Type: application/json

{
  1 : ["출석","출석","출석","출석","","",""],
  3 : ["결석","출석","지각","출석","","",""],
  11 : ["출석","지각","출석","결석","","",""],
}
```

### 출석 등록

`PUT /api/attendance/:category/{userId}/{classId}/{week}`
| Parameter | Description |
| --------- | -------------- |
| catogory | 수업카테고리 |
| userId | 유저 ID |
|classId|수업 ID|
| week | 출석 등록 일자 |

#### HTTP Request

```
PUT /api/attendance/stuedies/1/1/3 HTTP/1.1
Content-Type: application/json
Accept: application/json
Host: localhost:8080

{
  attendance: {
    0:"출석",
    3:"출석",
    4:"지각",
  }
}
```

#### HTTP Response

```
HTTP/1.1 200 OK
Content-Type: application/json

{
  "message" : "스터디 출석 등록 완료"
}
```
