# Refresh Token을 통한 인증 과정

![image](https://user-images.githubusercontent.com/28651727/200742608-30ef7b01-15aa-489d-bd70-f3d0b7a4b572.png)

- A. 사용자가 ID , PW를 통해 로그인합니다.
- A.1. 서버에서는 회원 DB에서 값을 비교합니다.
- B. 로그인이 완료되면 Access Token, Refresh Token을 발급합니다. 이때 회원DB에 Refresh Token을 저장해둡니다.
- B.1. 서버는 바디로 Acces Token, Refresh Token을 응답합니다.
- B.2. 사용자는 Access Token은 private변수에, Refresh Token은 쿠키에 저장해 둡니다.

- C. Access Token을 헤더에 실어 요청을 보냅니다.
- D. Access Token을 검증하여 이에 맞는 데이터를 보냅니다.
- E. (만료된)Access Token을 헤더에 실어 요청을 보냅니다.
- F. 서버는 Access Token이 만료됨을 확인하고 권한없음을 신호로 보냅니다.

> 사용자(프론트엔드)에서 Access Token의 Payload를 통해 유효기간을 알 수 있습니다. 따라서 프론트엔드 단에서 API 요청 전에 토큰이 만료됐다면 바로 재발급 요청을 할 수도 있습니다.

- G. 사용자는 Refresh Token을 서버로 보냅니다.
- G.1. 서버는 받은 Refresh Token과 사용자의 DB에 저장되어 있던 Refresh Token을 비교합니다.
H.Token이 동일하고 유효기간도 지나지 않았다면 새로운 Access Token을 발급하고, 헤더에 실어 응답합니다.

## Refresh token의 장점

- 짧은 만료시간으로 AccessToken이 탈취되었을때의 위험을 줄일 수 있습니다.
- Refresh Token의 경우 Access Token만료시에만 주고 받기 때문에 탈취 위험이 적습니다.
- Refresh Token이 탈취되었다고 판단했을때 refresh token을 삭제하여 위협을 줄일 수 있습니다.

## Refresh 토큰 보안

- http only, secure 쿠키를 사용하여 스크립트의 쿠키 접근을 막아 XSS 공격을 예방한다.

## Reference
- [JWT best practice](https://hasura.io/blog/best-practices-of-using-jwt-with-graphql/)
- [Refresh Token 적용하기](https://pomo0703.tistory.com/208)
- [HTTP Only와 Secure Cookie 이해하기](https://nsinc.tistory.com/121)