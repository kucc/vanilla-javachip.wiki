# KUCC_GUIDANCE API Document
## User
### 회원가입
`` POST /api/user/signup ``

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
}
```
|Path|Type|Description|
|----|----|-----------|
|name|String|이름|
|email|String|아이디|
|password|String|비밀번호|
|comment|String|자기소개|


#### HTTP response
```
HTTP/1.1 200 OK
Content-Type: application/json

{
  "userId" : 1,
}
```


### 로그인
`` POST /api/user/login ``

#### HTTP request
``` 
POST /api/user/login HTTP/1.1
Content-Type: application/json
Accept: application/json
Host: localhost:8080

{
  "email" : "test@korea.ac.kr",
  "password" : "1234",
}
```
|Path|Type|Description|
|----|----|-----------|
|email|String|아이디|
|password|String|비밀번호|


#### HTTP response
```
HTTP/1.1 200 OK
Content-Type: application/json

{
  "userId" : 1,
  "name" : "홍길동",
  "email" : "test@korea.ac.kr",
  "token" : "Authorization token"
}
```

### 로그아웃
`` PUT /api/user/logout ``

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

`` GET /api/user/{userId} ``

#### HTTP request
``` 
GET /api/user/{userId}HTTP/1.1
Content-Type: application/json
Accept: application/json
Host: localhost:8080

{
  "userId" : 1,
}
```
|Path|Type|Description|
|----|----|-----------|
|userId|Number|유저 ID|


#### HTTP response
```
HTTP/1.1 200 OK
Content-Type: application/json

{
  "userId" : 1,
  "name": : "홍길동",
  "email" : "test@korea.ac.kr",
  "comment" : "안녕하세요. 꿈꾸는개발자 홍길동입니다.",
}
```

### 프로필 수정
`` PUT /api/user/{userId} ``

#### HTTP request
``` 
PUT /api/user/{userId} HTTP/1.1
Content-Type: application/json
Accept: application/json
Host: localhost:8080

{
  "userId" : 1,
  "name": : "홍길동",
  "email" : "test@korea.ac.kr",
  "comment" : "안녕하세요. 꿈꿨던 개발자 홍길동입니다.",
}
```
|Path|Type|Description|
|----|----|-----------|
|userId|Number|유저 ID|
|name|String|이름|
|email|String|아이디|
|comment|String|자기소개|


#### HTTP response
```
HTTP/1.1 200 OK
Content-Type: application/json

{
  "userId" : 1,
  "name": : "홍길동",
  "email" : "test@korea.ac.kr",
  "comment" : "안녕하세요. 꿈꿨던 개발자 홍길동입니다.",
}
```


### 회원탈퇴

`` DELETE /api/user/{userId} ``

#### HTTP request
``` 
POST /api/user/{userId}HTTP/1.1
Content-Type: application/json
Accept: application/json
Host: localhost:8080

{
  "userId" : 1,
}
```
|Path|Type|Description|
|----|----|-----------|
|userId|Number|유저 ID|


#### HTTP response
```
HTTP/1.1 200 OK
Content-Type: application/json

{
  "message" : "회원정보 삭제 완료",
}
```


