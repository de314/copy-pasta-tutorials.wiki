# Server

- `Gateway`
- `Eureka Discovery Client`

**build.gradle**
```groovy
implementation 'org.springframework.cloud:spring-cloud-starter-gateway'
implementation 'org.springframework.cloud:spring-cloud-starter-netflix-eureka-client'
```

**Application.java**
```java
@EnableEurekaClient
```

**application.yml**
```yml
spring.application.name: gateway
server.port: 16000

eureka.client.serviceUrl.defaultZone: http://localhost:8761/eureka/

spring.cloud.gateway.discovery.locator:
  enabled: true
  lowerCaseServiceId: true
```

# Client

See [[Spring Eureka Service Registry]] client section.

**application.yml**
```yml
spring.application.name: my-service
server.port: 0
```

## Resources

- https://stackabuse.com/spring-cloud-routing-with-zuul-and-gateway/
- [Pre-populated Spring Initializr](https://start.spring.io/#!type=gradle-project&language=java&platformVersion=2.2.1.RELEASE&packaging=jar&jvmVersion=1.8&groupId=io.github.de314&artifactId=services&name=services&description=Api.Camp%3A%3AServiceRegistry&packageName=io.github.de314.services&dependencies=actuator,lombok,cloud-eureka,cloud-gateway)