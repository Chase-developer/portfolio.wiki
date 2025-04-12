To streamline development and deployment, profile-based configuration was introduced for both **Spring Boot application properties** and **JUnit testing**. This removes the need to constantly toggle settings manually when switching between environments or test types. It also contributes to a more DevOps-friendly and CI-compatible setup.

---

## ⚙️ Spring Boot Profile Configuration

Spring Boot uses profile-specific configuration files to define settings for different environments. By default, `application.properties` is used for development, while `application-prod.properties` is activated on the production server. 

This reduces manual toggling of ports and SSL configurations during deployments.

### 📄 application.properties (Development Profile)
```
spring.application.name=portfolio
server.port=80
spring.thymeleaf.prefix=classpath:/templates/
spring.thymeleaf.suffix=.html
logging.level.org.springframework.web=DEBUG
logging.level.org.springframework.web.servlet.resource=TRACE
server.error.include-message=always
management.endpoints.web.exposure.include=*
management.endpoint.mappings.enabled=true
spring.devtools.restart.exclude=resources/**
server.shutdown=graceful
```

### 🔐 application-prod.properties (Production Profile)
```
spring.application.name=portfolio
server.port=443
spring.thymeleaf.prefix=classpath:/templates/
spring.thymeleaf.suffix=.html
logging.level.org.springframework.web=DEBUG
logging.level.org.springframework.web.servlet.resource=TRACE
server.error.include-message=always
management.endpoints.web.exposure.include=*
management.endpoint.mappings.enabled=true
server.ssl.enabled=true
server.ssl.protocol=TLS
logging.level.org.apache.tomcat.util.net=DEBUG
spring.devtools.restart.enabled=false
```

By isolating ports and security layers between environments, you avoid the need to reconfigure for every test/deploy cycle. Local development can stay light while production maintains full security (e.g., TLS).

---

## ✅ JUnit Profile-Based Test Separation

JUnit tests were also split into different profiles for flexibility and control over test execution, especially when some tests (like integration tests) are resource-intensive.

### 🧪 Types of Tests

- **Unit Tests:** Fast, local logic verification.
- **Integration Tests:** Involve Spring Boot context and endpoint interactions.
- **Normal Tests:** Run both unit and integration tests.

### 🧠 Conditional Annotations for Integration Tests

To prevent heavy integration tests from running during lightweight test passes, a custom annotation was created:

```
@Target({ElementType.METHOD, ElementType.TYPE})
@Retention(RetentionPolicy.RUNTIME)
@DisabledIf(
    expression = "#{systemProperties['spring.profiles.active'] != 'test' && systemProperties['spring.profiles.active'] != 'int-test'}",
    reason = "Test disabled for non-unit-test and non-integration-test profiles"
)
public @interface IntegrationTest {
}
```

This ensures integration tests only run if the profile is explicitly set to `test` or `int-test`.

---

### 🧱 Example Usage

#### ✔️ Unit Test
These run by default unless otherwise skipped.

```
class BadgeSkillTests {
    // pure logic tests
}
```

#### ✔️ Integration Test

```
@IntegrationTest
@SpringBootTest
@AutoConfigureMockMvc
public class HomeControllerTest {
    // endpoint and context testing
}
```

---

## 🧪 Gradle Test Profiles

To trigger these specific test types, Gradle tasks are created using `systemProperty` to set the active profile at runtime.

```
task unittest(type: Test) {
    testLogging {
        events "PASSED", "FAILED", "SKIPPED"
    }
    systemProperty 'spring.profiles.active', 'unit-test'
    useJUnitPlatform()
}

task inttest(type: Test) {
    testLogging {
        events "PASSED", "FAILED", "SKIPPED"
    }
    systemProperty 'spring.profiles.active', 'int-test'
    useJUnitPlatform()
}

test {
    testLogging {
        events "PASSED", "FAILED", "SKIPPED"
    }
    systemProperty 'spring.profiles.active', 'test'
    useJUnitPlatform()
}
```

You can run specific test profiles with:
- `./gradlew unittest`
- `./gradlew inttest`
- `./gradlew test`

---

## ✅ Summary

By combining Spring Boot profiles and custom JUnit testing annotations, this setup:
- Enables seamless switching between dev and prod without config rewrites
- Allows fast logic testing without waiting for full app context loads
- Improves CI/CD efficiency by splitting test responsibilities across jobs

This modular approach to configuration and testing reflects a clean, maintainable, and scalable development workflow.
