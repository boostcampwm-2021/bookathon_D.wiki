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

## Timer

### Post /timers 
타이머 시간 기록 api입니다. 

requests

```json
{"time":12333,"task":"부캠 미션1"}
```

response

```json
body
{
  "total": 212333,
  "today": 212333,
  "timelog": [
    {
      "2021-09-23T22:45:52.672Z": {
        "time": 100000,
        "task": null
      }
    },
    {
      "2021-09-23T22:47:37.486Z": {
        "time": 100000,
        "task": null
      }
    },
    {
      "2021-09-23T22:47:59.765Z": {
        "time": 12333,
        "task": "부캠 미션1"
      }
    }
  ]
}
```

### Get /timers 
타이머 시간 api입니다. 

response

```json
body
{
  "total": 212333,
  "today": 212333,
  "timelog": [
    {
      "2021-09-23T22:45:52.672Z": {
        "time": 100000,
        "task": null
      }
    },
    {
      "2021-09-23T22:47:37.486Z": {
        "time": 100000,
        "task": null
      }
    },
    {
      "2021-09-23T22:47:59.765Z": {
        "time": 12333,
        "task": "부캠 미션1"
      }
    }
  ]
}
```

### Get /timers/top?limit={n}
토탈 누적시간 상위 n명의 total time을 반환하는 api입니다. 
ex) http://localhost:30000/timers/top?limit=6
response

```json
body
[
  {
    "name": "test",
    "total": 224666
  },
  {
    "name": "usertest",
    "total": 12333
  },
  {
    "name": "name1",
    "total": 0
  },
  {
    "name": "name2",
    "total": 0
  },
  {
    "name": "aaaa",
    "total": 0
  },
  {
    "name": "user6",
    "total": 0
  }
]
```

### Get /timers/daily
잔디 랜더링용 타이머 로그입니다.

response

```json
body
[
  {
    "2021-09-23T22:45:52.672Z": {
      "time": 100000,
      "task": null
    }
  },
  {
    "2021-09-23T22:47:37.486Z": {
      "time": 100000,
      "task": null
    }
  },
  {
    "2021-09-23T22:47:59.765Z": {
      "time": 12333,
      "task": "부캠 미션1"
    }
  }
]
```

## Tasks

### POST /tasks
작업 종류 추가 api

requests

```json
{"task":"부캠미션5"}
```

response

```json
{
  "tasklist": [
    "부캠미션4",
    "부캠미션5"
  ]
}
```

### GET /tasks

response

```json
{
  "tasklist": [
    "부캠미션4",
    "부캠미션5"
  ]
}
```
### DELETE /tasks
requests

```json
{"task":"부캠미션5"}
```

response

```json
{
  "msg": "success"
}
```
