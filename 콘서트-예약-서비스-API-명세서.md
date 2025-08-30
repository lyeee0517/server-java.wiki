# 사용자

1. 회원가입 API 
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

2. 로그인 API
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
    "expiresAt": 3600
  }
}
```

- Redis
```
Key: access:token:{userMngId}
Value: { "accessToken": "{JWT}", "expiresAt": 3600초 후 }
TTL: 3600 (1시간)
```

# 대기

1. 대기열 토큰 발급 API
- POST /waiting/token

- Request Body
```json
{
  "userMngId": "550e8400-e29b"
}
```

- Response
```json
{
  "status": 200,
  "response": {
    "waitingToken": "WAT-ABCD1234XYZ",
    "position": 1042,
    "estimatedWaitTime": "7m 20s"
  }
}
```

- Redis
```
Key: waiting:queue
Type: List
Value: [ userId-123, userId-456, userId-789, ... ]

Key: waiting:token:{waitingToken}
Value: { "userMngId": "550e8400-e29b", "position": 42 }
TTL: 600 (10분)
```

2. 대기열 상태 조회 API
- POST /waiting/status?waitingToken=WAT-ABCD1234XYZ

- Response
```json
{
  "status": 200,
  "response": {
    "waitingToken": "WAT-ABCD1234XYZ",
    "position": 120,
    "estimatedWaitTime": "2m 15s",
    "isActive": false
  }
}
```

3. Active Token 발급 API
- POST /waiting/active

- Request
```json
{
  "waitingToken": "WAT-ABCD1234XYZ"
}
```

- Response
```json
{
  "status": 200,
  "response": {
    "activeToken": "ACT-XYZ98765",
    "expiresAt": 300
  }
}
```

- Redis
```
Key: waiting:active:{userMngId}
Value: { "activeToken": "ACT-XYZ98765" }
TTL: 300 (5분)
```

# 예약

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
- POST /rsc/seat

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
      "expiresAt": "2025-09-01T12:05:00Z"
  }
}
```

# 결제

1. 결제 API
- POST /pay

- Request
```json
{
  "reservationMngId": "resv-123456"
}
```

- Response
```json
{
  "status": 200,
  "message": "결제가 완료되었습니다.",
  "response": {
    "paymentMngId": "pay-987654"
  }
}
```

- Redis
```
DEL reservation:hold:{date}:{time}:{seatNum}
DEL waiting:token:{waitingToken}
```

# 페이 포인트

1. 페이 포인트 조회 API
- GET /pay/point?userMngId=550e8400-e29b

- Response
```json
{
  "totalAmount": 75000
}
```

2. 페이 포인트 충전 API
- POST /pay/point/charge

- Request Body
```json
{
  "userMngId": "550e8400-e29b",
  "amount": 100000
}
```

- Response
```json
{
  "status": 200,
  "message": "충전이 완료되었습니다."
}
```

