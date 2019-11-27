[Spring Initializr](https://start.spring.io/#!type=gradle-project&language=java&platformVersion=2.2.1.RELEASE&packaging=jar&jvmVersion=1.8&groupId=io.github.de314&artifactId=services&name=services&description=Api.Camp%3A%3AServiceRegistry&packageName=io.github.de314.services&dependencies=actuator,lombok,cloud-eureka-server)

**Application.java**
```java
@SpringBootApplication
@EnableEurekaServer
public class EurekaServerApplication {
    public static void main(String[] args) {
        SpringApplication.run(EurekaServerApplication.class, args);
    }
}
```

**application.yml**
```yaml
server.port = 8761
```

## Resources

- https://stackabuse.com/spring-cloud-service-discovery-with-eureka/