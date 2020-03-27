# 문서의 목적
* 회원가입 4팀 프로젝트 API를 안내하는 문서입니다.
* API의 메인 링크는 다음과 같습니다. https://codesquad-signup4-featureapis.herokuapp.com/
* API의 상태를 업데이트 하는 자동화 문서의 링크는 다음과 같습니다. https://codesquad-signup4-featureapis.herokuapp.com/swagger-ui.html

# API 문서 안내
* 이번 API에서 제공되는 기능은 다음과 같습니다. 현재 API 배포 준비 중입니다.
	- [x] 회원가입 기능
	- [x] 회원가입 시 중복 아이디 체크 기능
	- [x] 회원가입 시 중복 이메일 체크 기능
	- [x] 회원가입 시 중복 휴대폰 번호 체크 기능
	- [x] 로그인 기능
	- [x] 세션 사용자 정보 확인 기능

## 데이터베이스 상에 미리 등록된 유저


|키|설명|기본값|타입
|------|------|--------------------|---|
|userID|사용자의 아이디|'testUserId'|String|
|password|사용자의 비밀번호|'abc!@12A'|String|
|email|사용자의 이메일|'testEmail@google.com'|String|
|gender|사용자의 성별, ```"male"``` 와 ```"female"``` 만 받을 수 있습니다.|'female'|String|
|userName|사용자의 이름|'testUserName'|String|
|birthDate|사용자의 생년월일|'2020-01-01'|String|
|mobile|사용자의 휴대폰 번호. 010-XXXX-XXXX의 형태로 받습니다.|'01012341234'|String|
|interest|사용자의 관심사. ```"축구"```, ```"야구"``` 형태로 받습니다. 관심사 간에는 컴마로 구분되어야 합니다.|설정되지 않음(null)|String|

## 회원가입 기능
* 사용자의 회원가입 요청을 전송하는 API입니다.

```
POST /api/users/create HTTP/1.1
Host: https://codesquad-signup4-featureapis.herokuapp.com/
Authorization: none
```

사용자의 가입정보를 Body에 담아 전송합니다.

#### Request
|키|설명|필수(기본값)|타입
|------|------|--------------------|---|
|userID|사용자의 아이디|O|String|
|password|사용자의 비밀번호|O|String|
|email|사용자의 이메일|O|String|
|gender|사용자의 성별, ```"male"``` 와 ```"female"``` 만 받을 수 있습니다.|O|String|
|userName|사용자의 이름|O|String|
|birthDate|사용자의 생년월일|O|String|
|mobile|사용자의 휴대폰 번호. 010-XXXX-XXXX의 형태로 받습니다.|O|String|
|interest|사용자의 관심사. ```"축구"```, ```"야구"``` 형태로 받습니다. 관심사 간에는 컴마로 구분되어야 합니다.|O|String|

#### Response
응답바디로 JSON 객체는 다음의 메시지를 포함합니다.

|키|설명|타입
|------|------|--------------------|
|valid|처리 여부를 반환합니다.|boolean|
|errorMessage|에러 메시지를 반환합니다.|boolean|

#### 예시
* 올바르게 처리되었을 경우 다음의 메시지를 출력합니다.
```
{
    "valid": true,
    "errorMessage": null
}
```

## 로그인 테스트 기능
* 로그인 기능을 제공하는 API입니다.
* 회원가입을 통해 가입된 회원만 로그인을 하실 수 있습니다.

```
POST /api/auth/login HTTP/1.1
Host: https://codesquad-signup4-featureapis.herokuapp.com/
Authorization: none
```
로그인 시 아이디와 비밀번호를 Body에 담아 요청을 보냅니다.

|키|설명|값(예시)
|------|------|--------------------|
|userId|입력받은 유저 아이디|"honux"|
|password|입력받은 유저 비밀번호|"testPassword"|

## 로그인된 사용자의 개인 정보 출력 기능
* 로그인된 사용자의 개인정보가 별도의 Value Object에 담겨 JSON 형태로 반환됩니다.

```
POST /api/users/checkmyinfo HTTP/1.1
Host: https://codesquad-signup4-featureapis.herokuapp.com/
Authorization: none
```

#### [Response]
* 회원가입 시 입력했던 데이터와 동일한 필드값이 출력됩니다.

|키|설명|값
|------|------|--------------------|
|userId|테스트 유저 아이디|"javajigi"|
|password|테스트 유저 비밀번호|"password"|
|email|테스트 유저 이메일|"javajigi@gmail.com"|
|gender|테스트 유저 성별|"female"|
|username|테스트 유저 이름|"testUserName"|
|birthDate|테스트 유저 생년월일|"2020-01-01"|
|mobile|테스트 유저 휴대폰 번호|"01012341234"|


## 중복 체크 테스트 기능
### 중복 아이디 체크 테스트 기능
* 회원가입 시 중복 아이디가 이미 저장되어 있는 지 체크하는 기능입니다.

```
GET /api/users/duplicate/checkID HTTP/1.1
Host: https://codesquad-signup4-featureapis.herokuapp.com/
Authorization: none
```

* 올바르게 처리되었을 경우 다음의 메시지를 출력합니다.
```
{
    "valid": true,
    "errorMessage": null
}
```
* 올바르게 처리되지 않았을 경우 다음의 메시지를 출력합니다.
```
{
    "valid": false,
    "errorMessage": 중복된 아이디입니다.
}
```

#### Request
|키|설명|값(예시)|
|------|------|--------------------|
|id|중복 체크를 하고 싶은 아이디|"honux"|

#### 예시
* 올바르게 처리되었을 경우 다음의 메시지를 출력합니다.
```
{
    "valid": true,
    "errorMessage": null
}
```
* 올바르게 처리되지 않았을 경우 다음의 메시지를 출력합니다.
```
{
    "valid": false,
    "errorMessage": 중복된 아이디입니다.
}
```
* 다음과 같이 요청을 보낼 경우 올바르게 처리되지 않았다는 의미로 ```"valid": fail```을 출력합니다.
```
{
  user_id: ‘testUserId’,
  …
}
```


### 중복 이메일 체크 기능
* 회원가입 시 중복 이메일이 이미 저장되어 있는 지 체크하는 기능입니다.

```
GET /api/users/duplicate/checkEmail HTTP/1.1
Host: https://codesquad-signup4-featureapis.herokuapp.com/
Authorization: none
```

#### Request
|키|설명|값(예시)|
|------|------|--------------------|
|email|중복 체크를 하고 싶은 이메일|"honux@gmail.com"|

#### 예시
* 올바르게 처리되었을 경우 다음의 메시지를 출력합니다.
```
{
    "valid": true,
    "errorMessage": null
}
```
* 올바르게 처리되지 않았을 경우 다음의 메시지를 출력합니다.
```
{
    "valid": false,
    "errorMessage": 중복된 이메일입니다.
}
```
* 다음과 같이 요청을 보낼 경우 올바르게 처리되지 않았다는 의미로 ```"valid": fail```을 출력합니다.
```
{
  email: ‘testEmail@gmail.com’,
  …
}
```

### 중복 휴대폰 번호 체크 기능
* 회원가입 시 중복 휴대폰 번호가 이미 저장되어 있는 지 체크하는 기능입니다.

```
GET /api/users/duplicate/checkMobile HTTP/1.1
Host: https://codesquad-signup4-featureapis.herokuapp.com/
Authorization: none
```

#### Request
|키|설명|값(예시)|
|------|------|--------------------|
|mobile|중복 체크를 하고 싶은 휴대폰 번호|"01023482372"|

##### 예시
* 올바르게 처리되었을 경우 다음의 메시지를 출력합니다.
```
{
    "valid": true,
    "errorMessage": null
}
```
* 올바르게 처리되지 않았을 경우 다음의 메시지를 출력합니다.
```
{
    "valid": false,
    "errorMessage": 중복된 번호입니다.
}
```
* 다음과 같이 요청을 보낼 경우 올바르게 처리되지 않았다는 의미로 ```"valid": fail```을 출력합니다.
```
{
  mobile: ‘01012341234’,
  …
}
```