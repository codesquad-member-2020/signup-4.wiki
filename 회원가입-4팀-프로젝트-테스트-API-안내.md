# 문서의 목적
* 회원가입 4팀 프로젝트의 테스트 API 사용을 안내하기 위한 문서입니다.
* API의 메인 링크는 다음과 같습니다. https://codesquad-signup4-testapis.herokuapp.com/
* API의 상태를 업데이트 하는 자동화 문서의 링크는 다음과 같습니다. https://codesquad-signup4-testapis.herokuapp.com/swagger-ui.html

# 테스트 API
* 프론트엔드 및 iOS의 원활한 개발 지원을 위해 백엔드 서버에서 가상의 데이터(dump data)를 제공합니다.
* 테스트 API에서 제공되는 기능은 다음과 같습니다. 실제 기능은 개발 중에 있습니다.
	- [x] 회원가입 기능
	- [x] 회원가입 시 중복 아이디 체크 기능
	- [x] 회원가입 시 중복 이메일 체크 기능
	- [x] 회원가입 시 중복 휴대폰 번호 체크 기능
	- [x] 로그인 기능
	- [ ] 세션 사용자 정보 확인 기능 [지원 예정]

## 회원가입 테스트 기능
* 사용자의 회원가입 요청이 정상적으로 동작하는 지 테스트할 수 있는 기능입니다.
* 실제로 데이터베이스에 회원의 정보가 저장되지 않습니다.

```
POST /api/users/create HTTP/1.1
Host: https://codesquad-signup4-testapis.herokuapp.com/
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

## 로그인 및 개인정보 출력 테스트(예정) 덤프 데이터 유저 설명
* 로그인 및 개인정보 출력 테스트(예정) 기능에 공통적으로 사용되는 테스트 유저를 설명합니다.
* 위에 명시된 기능을 테스트하고자 할 경우, 반드시 해당 유저의 데이터로만 테스트하셔야 합니다.

|키|설명|값
|------|------|--------------------|
|userId|테스트 유저 아이디|"javajigi"|
|password|테스트 유저 비밀번호|"password"|
|email|테스트 유저 이메일|"javajigi@gmail.com"|
|gender|테스트 유저 성별|"female"|
|username|테스트 유저 이름|"testUserName"|
|birthDate|테스트 유저 생년월일|"2020-01-01"|
|mobile|테스트 유저 휴대폰 번호|"01012341234"|

#### JSON 형태
```
{ 
    userId: "javajigi", 
    password: "password", 
    email: "javajigi@gmail.com", 
    gender: "female", 
    username: "testUserName", 
    birthDate: "2020-01-01", 
    mobile: "01012341234"
}
```

## 로그인 테스트 기능
* 로그인 기능을 테스트할 수 있는 API입니다.
* 로그인 처리가 정상적으로 이루어지고 싶은 경우 위의 자바지기 테스트 데이터를 이용하셔야 합니다.
* 실제 로그인이 이루어져 세션이 유지되지 않습니다.

```
POST /api/auth/login HTTP/1.1
Host: https://codesquad-signup4-testapis.herokuapp.com/
Authorization: none
```
로그인 시 아이디와 비밀번호를 Body에 담아 요청을 보냅니다.

|키|설명|값(예시)
|------|------|--------------------|
|userId|입력받은 유저 아이디|"honux"|
|password|입력받은 유저 비밀번호|"testPassword"|

## 로그인된 사용자의 개인 정보 출력 기능(구현 진행 중)
* 현재 구현 중입니다.
* 테스트 유저인 자바지기의 개인 정보가 별도의 Value Object에 담겨 JSON 형태로 반환됩니다.

```
POST /api/users/checkmyinfo HTTP/1.1
Host: https://codesquad-signup4-testapis.herokuapp.com/
Authorization: none
```

#### [Response]
* 자바지기 유저의 덤프 데이터와 동일한 필드값이 출력됩니다.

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
### 중복 체크용 덤프 데이터 설명
* 중복 아이디 체크, 중복 이메일 체크, 중복 휴대폰 번호 체크에는 다음의 덤프 데이터를 사용합니다.

|키|설명|값
|------|------|--------------------|
|userId|입력받은 유저 아이디|"testUserId"|
|password|입력받은 유저 비밀번호|"testPassword"|
|email|입력받은 유저 이메일|"testEmail@gmail.com"|
|gender|입력받은 유저 성별|"feamle"|
|username|입력받은 유저 이름|"testUserName"|
|birthDate|입력받은 유저 생년월일|"2020-01-01"|
|mobile|입력받은 유저 휴대폰 번호|"01012341234"|

### 중복 아이디 체크 테스트 기능
* 회원가입 시 중복 아이디가 이미 저장되어 있는 지 체크하는 기능입니다.

```
GET /api/users/duplicate/checkId HTTP/1.1
Host: https://codesquad-signup4-testapis.herokuapp.com/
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
|userId|중복 체크를 하고 싶은 아이디|"honux"|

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
Host: https://codesquad-signup4-testapis.herokuapp.com/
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
Host: https://codesquad-signup4-testapis.herokuapp.com/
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