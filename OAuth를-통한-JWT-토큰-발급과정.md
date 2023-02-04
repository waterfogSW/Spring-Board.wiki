## 토큰 발급 과정

<img width="740" alt="image" src="https://user-images.githubusercontent.com/28651727/202851592-60da01fc-806c-4694-bf44-991fdd991dc0.png">

1. 클라이언트 : OAuth 클라이언트 정보와 OAuth 제공자를 기반으로 OAuth인증 서버에 Authorization 코드 요청.
2. 클라이언트 : Authorization 코드를 스프링 서버로 전달.
3. 스프링서버 : Authorization코드를 기반으로 OAuth ResourceServer에 대한 AccessToken을 OAuth인증 서버에 발급요청
4. 스프링서버 : AccessToken을 기반으로 OAuth ResourceServer에 유저 정보 요청
5. 스프링서버 : 유저정보를 기반으로 클라이언트를 위한 AccessToken, RefreshToken 발급

## RestTemplate vs Webclient

- RestTemplate과 달리 WebClient의 경우 Non-Blocking, Asynchronous호출이 가능
- 스프링 4.0에서 RestTemplate의 비동기 문제를 해결하기 위해 AsyncRestTemplate을 잠깐 사용하긴 했지만, 현재 deprecated 된 상태이며, RestTemplate은 Spring 5부터 deprecated된 상태
- 물론 현재 프로젝트에서 비동기 호출을 사용할 필요는 없지만, 굳이 deprecated될 resttemplate을 사용하여 버전 업데이트에 따른 수정을 감수할 필요는 없으므로 webclient를 사용

> As of 5.0 this class is in maintenance mode, with only minor requests for changes and bugs to be accepted going forward. Please, consider using the WebClient which has a more modern API and supports sync, async, and streaming scenarios.

## Webclient : M1맥 webflux의존성 문제

m1맥에서 spring-boot-starter-webflux 의존성을 사용하여 스프링 애플리케이션을 구동하는 경우 다음과 같은 문제가 발생한다.

```bash
Caused by: java.lang.UnsatisfiedLinkError: could not load a native library: netty_resolver_dns_native_macos_aarch_64
	at io.netty.util.internal.NativeLibraryLoader.load(NativeLibraryLoader.java:239) ~[netty-common-4.1.84.Final.jar:4.1.84.Final]
```

이는 m1맥에서 native library를 로드하지 못해서 생기는 문제로 다음 의존성을 추가하면 해결할 수 있다.

```bash
implementation("io.netty:netty-resolver-dns-native-macos:4.1.79.Final:osx-aarch_64")
```

배포할때는 인텔맥 환경에 배포하는것이 아닌 이상 굳이 제외할 필요는 없다.

## 토큰에 권한 정보를 담을지 여부

**토큰에 권한정보를 담을경우**
- 매번 요청때마다 유저에 대한 권한을 DB에서 조회할 필요가 없다. -> 권한이 필요한 요청의 속도가 빨라진다.
- 만약 토큰 발급시 잘못된 권한을 부여할 경우 해당 토큰을 가진 사용자는 권한을 악의적으로 활용할 수 있게 된다.
  - 예를들어 어드민 토큰을 발급받은 사용자가 유저로 강등된 경우 어드민 토큰을 가진 시간동안 권한 남용 가능

**토큰에 권한정보를 담지 않을 경우**
- 매번 요청때마다 유저 권한을 DB에서 조회해야 한다. -> 권한이 필요한 요청의 속도가 느려진다.
- 유저의 권한을 서버에서 관리할 수 있게 된다. 

**결론**

**토큰에 권한 정보를 담기**

- refresh token까지 도입하여 access token의 만료시간을 짧게한 만큼 잘못된 권한 발급으로 인한 리스크가 크지 않을것
- 매번 DB에서 권한정보를 조회하는것보단 토큰에서 권한 정보를 가져오는것이 성능상 좋을것이다.

## Redis 설정

- 캐시서버를 한대만 둘 경우 단일 장애 지점이 될 가능성이 높다.
- master slave replication을 통해 쓰기 읽기작업의 부하를 분산시켰다.

**RedisConfig.java**
```java
  @Bean
  public RedisConnectionFactory redisConnectionFactory() {
    LettuceClientConfiguration clientConfig = LettuceClientConfiguration.builder()
                                                                        .readFrom(REPLICA_PREFERRED)
                                                                        .build();
    RedisProperties.RedisInfo masterInfo = redisProperties.master();
    RedisProperties.RedisInfo slaveInfo = redisProperties.slave();

    RedisStaticMasterReplicaConfiguration redisConfig =
        new RedisStaticMasterReplicaConfiguration(masterInfo.host(), masterInfo.port());

    redisConfig.addNode(slaveInfo.host(), slaveInfo.port());

    return new LettuceConnectionFactory(redisConfig, clientConfig);
  }
```

**docker-compose.yml**
```yml
  board-redis-master:
    container_name: board-redis-master
    image: redis:latest
    ports:
      - "6379:6379"
  board-redis-slave:
    container_name: board-redis-slave
    image: redis:latest
    ports:
      - "6479:6379"
    command: redis-server --slaveof board-redis-master 6379
```

## 한번 Access Token을 발급받은 Authorization code는 재사용이 가능할까?

정답은 PKCE에 있다.

When using Google's OAuth implementation, the authorization code is typically invalidated after it is exchanged for an access token. This is because Google implements the authorization code flow with PKCE.

In the PKCE flow, the authorization code is tied to a specific code verifier and code challenge, and can only be exchanged for an access token by the client that initiated the authorization request. After the authorization code is exchanged for an access token, it is no longer valid and cannot be used again. This helps to prevent various security threats, such as replay attacks, and ensures that the authorization code is only used by the intended party.

