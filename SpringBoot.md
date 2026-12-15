*Q1. Auto-configuration and startup internals. How does @SpringBootApplication work (@EnableAutoConfiguration, @ComponentScan, @Configuration)? How are auto-configs discovered (AutoConfiguration.imports) and made conditional (@ConditionalOnClass, @ConditionalOnMissingBean, @ConditionalOnProperty)? How do you debug why a bean was or wasn't created (--debug condition report), and how would you write your own starter?*

# Spring Boot Auto-Configuration and Startup Internals

## 1. How does `@SpringBootApplication` work?

`@SpringBootApplication` is a convenience annotation that combines three important annotations:

```java
@SpringBootApplication
public class MyApplication {
    public static void main(String[] args) {
        SpringApplication.run(MyApplication.class, args);
    }
}
```

It is equivalent to:

```java
@SpringBootConfiguration
@EnableAutoConfiguration
@ComponentScan
```

### A. `@Configuration` / `@SpringBootConfiguration`

- Marks the class as a source of Spring bean definitions.
- Allows us to define beans using `@Bean`.
- `@SpringBootConfiguration` is a specialized form of `@Configuration`.

Example:

```java
@Configuration
public class AppConfig {

    @Bean
    public UserService userService() {
        return new UserService();
    }
}
```

### B. `@ComponentScan`

- Scans the package containing the main application class and its subpackages by default.
- Detects classes annotated with `@Component`, `@Service`, `@Repository`, and `@Controller`.
- Registers detected components as Spring beans.

**Interview point:** If the main class is in the wrong package, Spring might not discover components located outside its scan scope. You can customize scanning with `scanBasePackages`.

### C. `@EnableAutoConfiguration`

- Enables Spring Boot's automatic configuration mechanism.
- Attempts to configure beans based on the dependencies available on the classpath, existing beans, and application properties.
- Avoids manually configuring common infrastructure such as databases, web servers, and JSON serialization.

For example, when Spring Boot detects Spring MVC dependencies, it can configure web-related infrastructure automatically.

---

## 2. How are auto-configurations discovered?

Spring Boot uses auto-configuration classes to provide default configurations.

In modern Spring Boot versions (2.7+ and 3.x), auto-configuration classes are registered through:

`META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports`

Example file content:

```text
com.example.config.MyDatabaseAutoConfiguration
com.example.config.MySecurityAutoConfiguration
```

When the application starts:

1. `@EnableAutoConfiguration` imports the auto-configuration selector.
2. Spring Boot discovers candidate auto-configuration classes from the `AutoConfiguration.imports` files.
3. It evaluates their conditions.
4. Matching configurations are processed and their bean definitions are registered.

**Important:** Older Spring Boot versions commonly used `META-INF/spring.factories` for auto-configuration registration. Modern Spring Boot uses `AutoConfiguration.imports` for this purpose.

---

## 3. How do conditional annotations work?

Spring Boot uses conditional annotations to decide whether an auto-configuration or bean should be created.

### A. `@ConditionalOnClass`

Creates configuration only when a particular class is available on the classpath.

```java
@Configuration
@ConditionalOnClass(name = "com.mysql.cj.jdbc.Driver")
public class MySqlAutoConfiguration {
}
```

**Use case:** Configure MySQL-related functionality only when the MySQL driver dependency is present.

### B. `@ConditionalOnMissingBean`

Creates a bean only when the application has not already defined a matching bean.

```java
@Bean
@ConditionalOnMissingBean
public PaymentService paymentService() {
    return new DefaultPaymentService();
}
```

**Use case:** Provide a default implementation while allowing developers to override it with their own bean.

### C. `@ConditionalOnProperty`

Creates configuration based on an application property.

```java
@Configuration
@ConditionalOnProperty(
    prefix = "app.payment",
    name = "enabled",
    havingValue = "true",
    matchIfMissing = false
)
public class PaymentAutoConfiguration {
}
```

Application properties:

```properties
app.payment.enabled=true
```

**Use case:** Enable or disable a feature through configuration without changing application code.

Other useful conditional annotations:

- `@ConditionalOnBean`: A matching bean must already exist.
- `@ConditionalOnMissingClass`: A particular class must not exist.
- `@ConditionalOnWebApplication`: Application must be a web application.
- `@ConditionalOnResource`: A specified resource must exist.

---

## 4. How do you debug why a bean was or wasn't created?

Spring Boot provides a **Condition Evaluation Report** that explains which auto-configuration conditions matched and which did not.

### Method 1: Use `--debug`

Run the application:

```bash
java -jar myapplication.jar --debug
```

Or enable it in `application.properties`:

```properties
debug=true
```

The startup logs include a condition evaluation report containing:

- Positive matches: Conditions that matched.
- Negative matches: Conditions that did not match.
- Exclusions: Auto-configurations explicitly excluded from consideration.

For example, if a database auto-configuration was not applied because a required JDBC class was missing, the report helps identify that condition.

### Method 2: Enable Actuator conditions endpoint

If Spring Boot Actuator is configured and the endpoint is exposed:

```properties
management.endpoints.web.exposure.include=conditions
```

You can inspect:

```text
/actuator/conditions
```

This provides information about condition evaluation.

**Interview point:** When a bean is missing, I first check component scanning, then conditional annotations, classpath dependencies, application properties, auto-configuration exclusions, and finally the condition evaluation report.

---

## 5. How would you write your own Spring Boot starter?

A Spring Boot starter is a reusable module that provides dependencies and optionally automatic configuration for a particular feature.

For example, imagine creating a custom starter for a notification service.

A typical structure is:

```text
notification-spring-boot-starter/
│
├── pom.xml
│
└── src/main/
    ├── java/
    │   └── com/example/notification/
    │       ├── NotificationService.java
    │       └── NotificationAutoConfiguration.java
    │
    └── resources/
        └── META-INF/spring/
            └── org.springframework.boot.autoconfigure.AutoConfiguration.imports
```

### Step 1: Create the service

```java
public class NotificationService {

    public void send(String message) {
        System.out.println("Notification: " + message);
    }
}
```

### Step 2: Create auto-configuration

```java
@AutoConfiguration
@ConditionalOnProperty(
    prefix = "notification",
    name = "enabled",
    havingValue = "true",
    matchIfMissing = true
)
public class NotificationAutoConfiguration {

    @Bean
    @ConditionalOnMissingBean
    public NotificationService notificationService() {
        return new NotificationService();
    }
}
```

Here:

- `@AutoConfiguration` marks the class as an auto-configuration class.
- `@ConditionalOnProperty` controls whether notification functionality is enabled.
- `@ConditionalOnMissingBean` allows the application to provide its own implementation.

### Step 3: Register the auto-configuration

Create:

`META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports`

Add:

```text
com.example.notification.NotificationAutoConfiguration
```

### Step 4: Add the starter dependency to another application

```xml
<dependency>
    <groupId>com.example</groupId>
    <artifactId>notification-spring-boot-starter</artifactId>
    <version>1.0.0</version>
</dependency>
```

Now the application can use the notification service without manually defining its bean.

```java
@Service
public class OrderService {

    private final NotificationService notificationService;

    public OrderService(NotificationService notificationService) {
        this.notificationService = notificationService;
    }

    public void placeOrder() {
        notificationService.send("Order placed successfully");
    }
}
```

In a production-quality starter, I would generally separate the auto-configuration module from the starter dependency aggregator, use `@ConfigurationProperties` for external configuration, and add tests with `ApplicationContextRunner`.

---

## 6. What is the difference between a starter and auto-configuration?

| Spring Boot Starter | Auto-Configuration |
|---|---|
| Mainly provides dependency management and dependencies. | Provides automatic bean configuration. |
| Simplifies adding libraries to a project. | Simplifies configuring those libraries. |
| Example: `spring-boot-starter-web`. | Example: Web MVC auto-configuration. |

A starter commonly brings in the dependencies required by a feature, while its associated auto-configuration configures the feature automatically.

## Interview Summary

`@SpringBootApplication` combines configuration, component scanning, and auto-configuration. Spring Boot discovers auto-configuration classes through `AutoConfiguration.imports`, evaluates conditional annotations, and registers matching beans. If a bean is unexpectedly missing, I use the condition evaluation report with `--debug` or `/actuator/conditions` to identify why. To create a custom starter, I provide the required dependencies, write an auto-configuration class, register it in `AutoConfiguration.imports`, and make its beans conditional so application developers can override the defaults.

*Q2. Configuration management and profiles. How does the property source precedence work (env vars, application.yml, profile-specific files, command-line args, config server)? How do @ConfigurationProperties (with validation and records) and @Value compare, how do you keep secrets out of git, and how do you structure dev, test and prod config safely?*

# Spring Boot Configuration Management and Profiles

## 1. What is externalized configuration?

Externalized configuration means keeping application settings outside the Java source code so the same application can run in different environments without code changes.

For example, database URLs, API keys, server ports, and feature flags should be configurable externally.

Spring Boot supports:
- `application.properties` and `application.yml`
- Environment variables
- Java system properties
- Command-line arguments
- External configuration files
- Spring Cloud Config Server

Example:

```yaml
server:
  port: 8080

spring:
  datasource:
    url: jdbc:mysql://localhost:3306/mydb
    username: root
```

The application reads these values through Spring's `Environment`, `@Value`, or `@ConfigurationProperties`.

---

## 2. How does property source precedence work?

Spring Boot follows a defined property-source precedence. When the same property exists in multiple sources, the higher-priority source wins.

For commonly used sources, the practical precedence from higher to lower is:

| Priority | Configuration source |
|---|---|
| 1 | Command-line arguments (`--server.port=9090`) |
| 2 | `SPRING_APPLICATION_JSON` |
| 3 | Java system properties (`-Dserver.port=9090`) |
| 4 | OS environment variables |
| 5 | Profile-specific external configuration |
| 6 | External `application.yml` |
| 7 | Profile-specific configuration packaged inside JAR |
| 8 | Packaged `application.yml` |
| 9 | Default properties |

This is a simplified view of the complete ordering; test-specific sources and some other sources also exist.

### Example

Suppose we have:

In `application.yml`:

```yaml
server:
  port: 8080
```

In `application-prod.yml`:

```yaml
server:
  port: 8081
```

Environment variable:

```bash
SERVER_PORT=8082
```

Command-line argument:

```bash
java -jar app.jar --server.port=9090
```

The final port will be **9090**, because command-line arguments have higher precedence.

### What about Config Server?

Spring Cloud Config Server provides centralized configuration management.

A Spring Boot application can import remote configuration using:

```yaml
spring:
  config:
    import: "optional:configserver:http://localhost:8888"
```

The remote configuration is loaded through Spring Boot's Config Data mechanism. Its effective precedence depends on how configuration is imported and the applicable Spring Cloud Config override settings. Do not assume that every Config Server property automatically overrides environment variables or command-line arguments.

**Interview point:** I would use environment variables and external configuration for deployment-specific settings, and command-line arguments for temporary overrides.

---

## 3. What are Spring Profiles?

Profiles allow us to maintain different configurations for different environments without changing application code.

Common profiles:

- `dev`: Local development.
- `test`: Automated testing.
- `prod`: Production deployment.

Typical file structure:

```text
src/main/resources/
│
├── application.yml
├── application-dev.yml
├── application-test.yml
└── application-prod.yml
```

### application.yml

Contains common configuration:

```yaml
spring:
  application:
    name: employee-service

server:
  port: 8080
```

### application-dev.yml

```yaml
spring:
  datasource:
    url: jdbc:mysql://localhost:3306/employee_dev
    username: root
    password: ${DB_PASSWORD}

logging:
  level:
    root: DEBUG
```

### application-test.yml

```yaml
spring:
  datasource:
    url: jdbc:h2:mem:testdb

logging:
  level:
    root: WARN
```

### application-prod.yml

```yaml
spring:
  datasource:
    url: ${DB_URL}
    username: ${DB_USERNAME}
    password: ${DB_PASSWORD}

logging:
  level:
    root: INFO
```

Activate a profile:

```bash
java -jar app.jar --spring.profiles.active=prod
```

Or through an environment variable:

```bash
SPRING_PROFILES_ACTIVE=prod
```

You can also activate a profile using:

```java
@Profile("dev")
@Component
public class DevDataInitializer {
}
```

This component will only be registered when the `dev` profile is active.

**Important:** Profile-specific configuration overrides common configuration. If multiple profiles are active, later profiles generally take precedence when they define the same property.

---

## 4. `@ConfigurationProperties` vs `@Value`

Both annotations inject external configuration, but they serve different purposes.

### A. `@Value`

Used to inject individual property values.

```java
@Component
public class PaymentService {

    @Value("${payment.api-url}")
    private String apiUrl;

    @Value("${payment.timeout:5000}")
    private int timeout;
}
```

Here, `5000` is the default value if the timeout property is missing.

Advantages:
- Simple for individual values.
- Supports property placeholders and SpEL.
- Useful for small configuration requirements.

Limitations:
- Becomes difficult to maintain with many properties.
- Does not provide the same structured binding and metadata support.
- Validation and type-safe grouping require more manual work.

### B. `@ConfigurationProperties`

Used to bind a group of related properties into a Java class.

Configuration:

```yaml
payment:
  api-url: https://api.example.com
  timeout: 5000
  enabled: true
```

Java class:

```java
@ConfigurationProperties(prefix = "payment")
@Validated
public class PaymentProperties {

    @NotBlank
    private String apiUrl;

    @Min(1000)
    private int timeout;

    private boolean enabled;

    // Getters and setters
}
```

Register it using:

```java
@Configuration
@EnableConfigurationProperties(PaymentProperties.class)
public class PaymentConfiguration {
}
```

Inject it:

```java
@Service
public class PaymentService {

    private final PaymentProperties properties;

    public PaymentService(PaymentProperties properties) {
        this.properties = properties;
    }
}
```

Advantages:
- Type-safe configuration binding.
- Groups related properties together.
- Supports validation using Jakarta Bean Validation.
- Supports nested configuration objects and collections.
- Easier to maintain as application configuration grows.

### Comparison

| Feature | `@Value` | `@ConfigurationProperties` |
|---|---|---|
| Individual property injection | Yes | Yes |
| Grouped configuration | Less suitable | Excellent |
| Type safety | Basic conversion | Structured binding |
| Validation | Manual or custom | Bean Validation support |
| Nested properties | Less convenient | Supported |
| SpEL support | Yes | No |
| Recommended for | Few individual values | Application configuration groups |

**Interview point:** In production applications, I generally prefer `@ConfigurationProperties` for grouped configuration because it provides cleaner structure, type safety, and validation.

---

## 5. How do you use records with `@ConfigurationProperties`?

Java records provide a concise way to define immutable configuration objects.

Example:

```java
@ConfigurationProperties(prefix = "payment")
@Validated
public record PaymentProperties(
    @NotBlank String apiUrl,
    @Min(1000) int timeout,
    boolean enabled
) {
}
```

Register it:

```java
@Configuration
@EnableConfigurationProperties(PaymentProperties.class)
public class PaymentConfiguration {
}
```

Configuration:

```yaml
payment:
  api-url: https://api.example.com
  timeout: 5000
  enabled: true
```

Inject it through the constructor:

```java
@Service
public class PaymentService {

    private final PaymentProperties properties;

    public PaymentService(PaymentProperties properties) {
        this.properties = properties;
    }
}
```

Records are useful because:
- They reduce boilerplate code.
- Their fields are final.
- They provide constructor-based binding.
- They work well with validation.

For validation, include the appropriate Jakarta Validation implementation, such as `spring-boot-starter-validation`.

---

## 6. How do you keep secrets out of Git?

Never commit sensitive information such as:
- Database passwords.
- JWT signing secrets.
- Payment gateway credentials.
- SMTP passwords.
- Cloud access keys.
- Third-party API tokens.

### Method 1: Environment variables

Instead of writing credentials directly:

```yaml
spring:
  datasource:
    password: mySecretPassword
```

Use placeholders:

```yaml
spring:
  datasource:
    password: ${DB_PASSWORD}
```

Set the environment variable on the server:

```bash
export DB_PASSWORD="your-secure-password"
```

### Method 2: Secret managers

For production environments, use dedicated secret-management solutions, such as:

- HashiCorp Vault.
- AWS Secrets Manager.
- Azure Key Vault.
- Kubernetes Secrets, with appropriate encryption and access controls.

These systems help centralize secrets, control access, and support rotation.

### Method 3: Git exclusion

Keep local secret files out of version control:

```gitignore
.env
application-local.yml
secrets.yml
```

Commit a safe template instead:

```text
application-example.yml
```

**Important:** Adding a secret to `.gitignore` does not remove it if it was already committed. If a secret reaches Git, rotate it immediately and remove it from repository history where appropriate.

---

## 7. How would you structure dev, test, and prod configuration safely?

I would follow these principles:

| Environment | Configuration strategy |
|---|---|
| Development | Local database, debug logging, local service endpoints |
| Testing | Isolated test database, mock services or Testcontainers |
| Production | Managed database, restricted logging, external secrets, HTTPS |

### Development
- Use local or disposable infrastructure.
- Enable useful debug logging.
- Never use real production credentials.

### Testing
- Use isolated databases, such as H2 or Testcontainers.
- Avoid connecting automated tests to production services.
- Override properties through `@SpringBootTest(properties = ...)` or `@TestPropertySource` where appropriate.

Example:

```java
@SpringBootTest(properties = {
    "payment.enabled=false"
})
class PaymentServiceTest {
}
```

### Production
- Inject secrets through a secret manager or secure deployment environment.
- Keep debug logging disabled unless temporarily required.
- Restrict Actuator endpoints and protect sensitive configuration information.
- Use least-privilege database credentials.
- Enable HTTPS and appropriate security controls.
- Validate mandatory configuration during application startup.

**One important practice:** Never make production depend on a developer's local configuration file. Production settings should be provided explicitly by the deployment environment.

---

## 8. Interview Summary

Spring Boot externalized configuration allows us to maintain separate settings for different environments without modifying application code. Property sources follow a precedence order, where command-line arguments and environment-level overrides can take precedence over file-based configuration.

I use profiles such as `dev`, `test`, and `prod` to separate environment-specific settings. For injecting configuration, I prefer `@ConfigurationProperties` over `@Value` when handling multiple related properties because it provides type-safe binding, validation, and cleaner organization. I use environment variables or dedicated secret managers to keep credentials out of Git. In production, I ensure secrets are protected, configuration is validated, logging is controlled, and access to sensitive management endpoints is restricted.

*Q3. @Transactional in depth. How do propagation (REQUIRED, REQUIRES_NEW, NESTED) and isolation work, and why do checked exceptions not roll back by default? Explain the proxy-based pitfalls (self-invocation, private/final methods, transactions on controllers), readOnly optimizations, long transactions holding connections, and transaction boundaries when calling external APIs.*