## 💽 스프링에서 영속성 레이어 테스트를 위한 방법

- 인메모리 DB(h2)
	- 테스트를 위한 쿼리가 프로덕션에서 사용하는 실제 DB와 쿼리가 일치하지 않을 수 있습니다.
	- 테스트 DB의 성공이 프로덕션 DB의 성공을 보장하지 못합니다.
- 로컬 테스트 DB서버
	- DB환경을 변경하면 로컬의 환경도 바꿔주어야 합니다.
	- 단위 테스트 수행 전후로 테스트 DB를 매번 초기화 시켜야 합니다.
- 임베디드 DB
	- 인메모리 DB와 동일한 방식으로 구현가능하며 DB 불일치 문제를 해결할 수 있습니다.
	- 특정 OS를 지원하지 않는 경우가 종종 발생합니다.
- 테스트 컨테이너
	- 자바 코드로 테스트 환경을 구축할 수 있습니다.
	- 컨테이너를 띄우는 과정으로 인해 테스트 수행시간이 길어집니다.

## 🧳 테스트 컨테이너 도입
영속성 레이어가 존재하는 core 모듈에 다음과 같은 의존성을 추가합니다.
```groovy
// TestContainers
testRuntimeOnly('com.mysql:mysql-connector-j:8.0.31')
testImplementation("org.testcontainers:mysql:1.17.6")
testImplementation("org.testcontainers:junit-jupiter:1.17.6")
```

core모듈은 `@SpringBootApplication`어노테이션이 붙은 클래스가 존재하지 않아 component scan이 동작하지 않으므로 테스트 폴더에  다음과 같이 클래스를 작성하여 component scan을 동작시킵니다.

```java
@SpringBootApplication
public class TestConfig {
}
```

**테스트 프로파일 설정**
```yaml
spring:
  datasource:
    driver-class-name: org.testcontainers.jdbc.ContainerDatabaseDriver
    url: jdbc:tc:mysql:8:///
  jpa:
    properties:
      hibernate:
        format_sql: true
        show_sql: true
```

host, username,  password와 같은 데이터베이스와 관련한 설정들은 자바 코드로 정의할 수 있으니 따로 프로파일에 적어두지 않아도 됩니다.

**BaseRepositoryTest.java**
```java
@SpringBootTest
@Testcontainers
@ActiveProfiles("test")
public class BaseRepositoryTest {

  @Container
  private static final GenericContainer<?> MY_SQL_CONTAINER =
      new GenericContainer<>("mysql/mysql-server:8.0");

}
```
테스트 컨테이너 사용을 위한 클래스를 따로 정의하여 테스트 클래스마다 상속하여 사용할 수 있도록 정의하였습니다. 이때 테스트 컨테이너는 static으로 선언하여 단위테스트간 테스트컨테이너를 공유하도록 설정하였습니다.

### 🛟 TestContainer LifeCycle
이때 테스트 컨테이너의 LifeCycle은 다음과 같이 세가지 형태가 존재합니다.

**RestartedContainer**
```
@Testcontainers
class MixedLifecycleTests {

    // will be started before and stopped after each test method
    @Container
    private PostgreSQLContainer postgresqlContainer = new PostgreSQLContainer()
        .withDatabaseName("foo")
        .withUsername("foo")
        .withPassword("secret");

```
테스트 컨테이너를 인스턴스 필드로 선언하여 사용하게 되면 매 단위테스트마다 컨테이너를 재시작합니다.  매번 컨테이너를 재시작하기 때문에 테스트 속도가 떨어진다는 단점이 있습니다.

**SharedContainer**
```java
@Testcontainers
class MixedLifecycleTests {

    // will be shared between test methods
    @Container
    private static final MySQLContainer MY_SQL_CONTAINER = new MySQLContainer();
```

static 키워드를 붙여 선언하게 되면 해당 클래스의 모든 단위테스트에서 테스트 컨테이너를 공유합니다. 단위테스트마다 테스트 컨테이너를 재시작 하지 않기 때문에 테스트 시간을 단축 시킬수 있지만 각 테스트가 컨테이너를 공유하는 만큼 테스트의 격리수준이 떨어진다는 단점이 있습니다.

**SingletonContainer**
```java
abstract class AbstractContainerBaseTest {

    static final MySQLContainer MY_SQL_CONTAINER;

    static {
        MY_SQL_CONTAINER = new MySQLContainer();
        MY_SQL_CONTAINER.start();
    }
}

class FirstTest extends AbstractContainerBaseTest {

    @Test
    void someTestMethod() {
        //test
    }
}
```

추상클래스를 통해 테스트 컨테이너를 시작하고 해당 추상 클래스를 상속하는 테스트 클래스들이 테스트 컨테이너를 공유하게 할 수 있습니다.

## TestContainerReuse
하지만 테스트 컨테이너를 사용함에 있어 무엇보다도 가장 큰 병목은 도커 이미지파일을 가져와 빌드하는 과정에 있습니다. 테스트를 실행할때마다 이러한 과정이 반복되어 테스트 속도가 크게 저하되는데, TestContainer 재사용 옵션을 통해 기존 도커이미지를 재사용하여 병목을 없앨 수 있습니다.

**application-test.yml**
```yaml
spring:
  datasource:
    driver-class-name: org.testcontainers.jdbc.ContainerDatabaseDriver
    url: jdbc:tc:mysql:8:///TC_REUSABLE=true
  jpa:
    hibernate:
      ddl-auto: create
    properties:
      hibernate:
        format_sql: true
        show_sql: true
        jdbc:
          lob:
            non_contextual_creation: true
```
datasource 의 url에는 `TC_REUSABLE=true`옵션을 반드시 붙여주어야합니다.

**BaseRepositoryTest.java**
```java
@SpringBootTest
@ActiveProfiles("test")
public abstract class BaseRepositoryTest {

  @Autowired
  protected EntityManager entityManager;

  static final MySQLContainer<?> MY_SQL_CONTAINER;

  static {
    //코드에 재사용 설정을 명시하여 응집도 있게 구성하였다.
    TestcontainersConfiguration.getInstance().updateUserConfig("testcontainers.reuse.enable", "true");
    //프로덕션 환경과 도커 이미지를 일치시켰다.
    MY_SQL_CONTAINER = new MySQLContainer<>("mysql:8").withReuse(true);
  }

}
```

위와 같이 구성할 경우 테스트 컨테이너를 새로 빌드하는 병목은 없앨 수 있지만, 테스트를 사용하지 않을때에도 테스트 서버가 동작하게 되므로 로컬 환경의 메모리가 걱정되면 매번 종료시켜줘야 합니다. 번거롭지만, 병목을 크게 줄여주는 만큼 가장 좋은 방법이라 생각합니다.
