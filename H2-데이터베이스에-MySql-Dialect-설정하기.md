## application.yml

```java
spring:
  datasource:
    hikari:
      driver-class-name: org.h2.Driver
      jdbc-url: jdbc:h2:mem:hashtagmap;DB_CLOSE_DELAY=-1;DB_CLOSE_ON_EXIT=FALSE;
    username: sa
    password:
  jpa:
    hibernate:
      ddl-auto: create
    properties:
      hibernate:
        dialect: org.hibernate.dialect.MySQL5InnoDBDialect
        format_sql: true
    show-sql: true
    generate-ddl: true
```

- spring datasource → h2 를 적용하는 설정과 동일하게 설정한다.
- spring jpa

    properties:hibernate:dialect: org.hibernate.dialect.MySQL5InnoDBDialect 설정을 추가한다.

    Mysql 엔진을 명시하지 않으면 기본값으로 MyISAM 엔진이 사용된다.

![image](https://user-images.githubusercontent.com/39546083/88245240-774d3080-ccd1-11ea-8542-0dd43a77a7ff.png)

## build.gradle

```java
dependencies {
    implementation 'org.springframework.boot:spring-boot-starter-data-jpa'
    runtimeOnly 'com.h2database:h2:1.4.199'
}
```

- h2database 의 버전을 1.4.199로 명시적으로 낮춘다.
- 관련 이슈를 찾지는 못했다...

### 설정을 모두 따라했는데 hashtagmap-core 이외의 모듈에서 데이터베이스 관련 기능을 사용했을 때 오류가 난다?

데이터베이스 관련 기능을 사용하는 모듈의 ```build.gradle``` 에 ```runtimeOnly 'com.h2database:h2:1.4.199'``` 를 추가해준다.