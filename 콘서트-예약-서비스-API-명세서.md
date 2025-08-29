# 사용자
1. 대기열 토큰 발급 API 
- POST /user/token

- Request Body
```json
{ "userMngId": "550e8400-e29b" }
```

- Response
```json
{
  "waitingToken": "awsedrft87a6281hhh32",
  "seatNumber": 10,
  "limitTime": "00:03:39"
}
```

2. 회원가입 API 
- POST /user/join

- Request Body
```json
{
  "userId": "yelee",
  "name": "이예은",
  "email": "lyeee0517@gmail.com",
  "pwd": "pswd123!"
}
```

- Response
```json
{
  "status": 201,
  "message": "회원가입이 완료되었습니다."
}
```

3. 로그인 API
- POST /user/login

- Request Body
```json
{
  "userId": "yelee",
  "pwd": "pswd123!"
}
```

- Response
```json
{
  "status": 200,
  "response": {
    "userMngId": "550e8400-e29b",
    "accessToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9",
    "expiresIn": 3600
  }
}
```

##예약

1. 예약 가능 날짜 조회 API
- GET /rsv/dts?consertMngId=A9$2K-25AUG

- Request Body
```json
{
  "status": 200,
  "response": [
    {
      "schedulMngId": "R8%T5-15DEC",
      "date": "2025-09-01",
      "time": "19:00"
    },
    {
      "schedulMngId": "P6@Y4-12MAR",
      "date": "2025-09-01",
      "time": "21:00"
    },
    {
      "schedulMngId": "Z7!Q0-30SEP",
      "date": "2025-09-02",
      "time": "18:00"
    }
  ]
}
```

2. 예약 가능 좌석 조회 API
- GET /rsc/seats?consertMngId=A9$2K-25AUG&date=2025-09-01&time=19:00

- Request Body
```json
{
  "status": 200,
  "response": [
    {
      "seatMngId": "R8%T5-15DEC",
      "seatNum": 7
    },
    {
      "seatMngId": "P6@Y4-12MAR",
      "seatNum": 13
    }
  ]
}
```

3. 좌석 예약 요청 API
- POST /rsc

- Request Body
```json
{
  "seatMngId": "R8%T5-15DEC",
  "userMngId": "550e8400-e29b"
}
```

- Response
```json
{
  "status": 201,
  "response": {
      "reservationMngId": "resv-123456",
      "seatNum": 7,
      "holdExpiresAt": "2025-09-01T12:05:00Z"
  }
}
```


