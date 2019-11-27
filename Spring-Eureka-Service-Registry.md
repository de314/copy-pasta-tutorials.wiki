# Server

- `Eureka Server`

**build.gradle**
```groovy
implementation 'org.springframework.cloud:spring-cloud-starter-netflix-eureka-server'
```

**Application.java**
```java
@EnableEurekaServer
```

**application.yml**
```yaml
server.port: 8761
```

## Client

- Eureka Discovery Client

**build.gradle**
```groovy
implementation 'org.springframework.cloud:spring-cloud-starter-netflix-eureka-client'
```

**Application.java**
```java
@EnableEurekaClient
```

**application.yml**
```yaml
spring.application.name: my-client-service
eureka.client.serviceUrl.defaultZone: http://localhost:8761/eureka/
```

## Resources

- https://stackabuse.com/spring-cloud-service-discovery-with-eureka/
- [Pre-populated Spring Initializr](https://start.spring.io/#!type=gradle-project&language=java&platformVersion=2.2.1.RELEASE&packaging=jar&jvmVersion=1.8&groupId=io.github.de314&artifactId=services&name=services&description=Api.Camp%3A%3AServiceRegistry&packageName=io.github.de314.services&dependencies=actuator,lombok,cloud-eureka-server)