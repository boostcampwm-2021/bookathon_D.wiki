## users

회원가입, 로그인, 로그아웃에 대한 API 입니다.

### POST users/register

유저의 이름, 비밀번호를 사용해서 회원가입을 합니다.

requests

```
{
    'name': <유저 이름>,
    'password': <유저 비밀번호>
}
```

response

```
body
{
    'status': 'success'
}
```

```
{
    'status': 'fail',
    'message': <오류 메세지, ex) 이미 존재하는 유저입니다... 등등>
}
```

### POST users/login

세션을 사용하여 로그인합니다.

requests

```
body
{
    'name': <유저 이름>,
    'password': <유저 비밀번호>
}
```

response

```
{
    'status': 'success'
}
```

```
{
    'status': 'fail',
    'message': <오류 메세지, ex) 존재하지 않는 유저입니다... 등등>
}
```

### POST users/logout

requests

```
{
    'name': <유저 이름>,
    'password': <유저 비밀번호>
}
```

response

```
body
{
    'status': 'success'
}
```

```
{
    'status': 'success'
}
```

로그아웃합니다. 세션 정보도 삭제합니다.

## 타이머 입력 POST

- 타이머 정지시 누적시간 받기

