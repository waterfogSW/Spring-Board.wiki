# 토큰 발급 과정 전체 로직

<img width="740" alt="image" src="https://user-images.githubusercontent.com/28651727/202851592-60da01fc-806c-4694-bf44-991fdd991dc0.png">

## Resource Server 토큰 발급

1. 클라이언트 : OAuth 클라이언트 정보와 OAuth 제공자를 기반으로 OAuth인증 서버에 Authorization 코드 요청.
2. 클라이언트 : Authorization 코드를 스프링 서버로 전달.
3. 스프링서버 : Authorization코드를 기반으로 OAuth ResourceServer에 대한 AccessToken을 OAuth인증 서버에 발급요청
4. 스프링서버 : AccessToken을 기반으로 OAuth ResourceServer에 유저 정보 요청
5. 스프링서버 : 유저정보를 기반으로 클라이언트를 위한 AccessToken, RefreshToken 발급

### 서블릿기반 스프링에서 RestTemplate대신 Webclient를 사용한 이유

- RestTemplate과 달리 WebClient의 경우 Non-Blocking, Asynchronous호출이 가능
- 스프링 4.0에서 RestTemplate의 비동기 문제를 해결하기 위해 AsyncRestTemplate을 잠깐 사용하긴 했지만, 현재 deprecated 된 상태이며, RestTemplate은 Spring 5부터 deprecated된 상태
- 물론 현재 프로젝트에서 비동기 호출을 사용할 필요는 없지만, 굳이 deprecated될 resttemplate을 사용하여 버전 업데이트에 따른 수정을 감수할 필요는 없으므로 webclient를 사용

> As of 5.0 this class is in maintenance mode, with only minor requests for changes and bugs to be accepted going forward. Please, consider using the WebClient which has a more modern API and supports sync, async, and streaming scenarios.
>