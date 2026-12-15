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

# Spring Transaction Management (`@Transactional`) – In Depth

## 1. What is `@Transactional`?

`@Transactional` is a Spring annotation used to manage database transactions declaratively.

A transaction groups multiple database operations into one logical unit of work. It follows the ACID properties:

- **Atomicity:** All operations succeed or the transaction rolls back.
- **Consistency:** Data remains valid according to defined constraints.
- **Isolation:** Concurrent transactions do not interfere beyond the selected isolation guarantees.
- **Durability:** Committed changes persist.

Example:

```java
@Service
public class TransferService {

    private final AccountRepository accountRepository;

    public TransferService(AccountRepository accountRepository) {
        this.accountRepository = accountRepository;
    }

    @Transactional
    public void transfer(Long fromId, Long toId, BigDecimal amount) {

        Account sender = accountRepository.findById(fromId).orElseThrow();
        Account receiver = accountRepository.findById(toId).orElseThrow();

        sender.setBalance(sender.getBalance().subtract(amount));
        receiver.setBalance(receiver.getBalance().add(amount));

        accountRepository.save(sender);
        accountRepository.save(receiver);
    }
}
```

If an unchecked exception occurs, Spring rolls back the transaction by default. Both account updates are rolled back instead of leaving only one account updated.

---

## 2. How does `@Transactional` work internally?

Spring generally implements declarative transactions using AOP proxies.

The flow is:

1. A client calls a Spring-managed service bean.
2. The call passes through the transactional proxy.
3. The transaction interceptor checks the transaction configuration.
4. Spring starts a new transaction or joins an existing one.
5. The target method executes.
6. Spring commits or rolls back based on the outcome.

Conceptually:

```text
Client
  |
  v
Transactional Proxy
  |
  v
Begin / Join Transaction
  |
  v
Service Method
  |
  v
Commit or Rollback
```

Spring typically uses a `PlatformTransactionManager` implementation, such as `JpaTransactionManager` or `DataSourceTransactionManager`, to manage transactions.

**Interview point:** `@Transactional` is not magic built into the method itself. It works through Spring's transaction infrastructure and, in the default proxy mode, calls must pass through the proxy.

---

## 3. What is transaction propagation?

Propagation defines what happens when a transactional method is called while another transaction already exists.

### A. REQUIRED (Default)

- If a transaction already exists, join it.
- If no transaction exists, create a new one.
- Multiple methods participate in the same physical transaction.

Example:

```java
@Transactional
public void placeOrder() {
    orderRepository.save(new Order());

    paymentService.processPayment();
}
```

```java
@Transactional(propagation = Propagation.REQUIRED)
public void processPayment() {
    paymentRepository.save(new Payment());
}
```

Both methods participate in the same transaction.

If `processPayment()` throws an unchecked exception and it propagates out, the entire transaction rolls back.

**Use case:** Most normal service-layer operations.

### B. REQUIRES_NEW

- Always creates a new physical transaction.
- Suspends the existing transaction temporarily, if one exists.
- The inner transaction commits or rolls back independently.

Example:

```java
@Transactional
public void placeOrder() {

    orderRepository.save(new Order());

    auditService.recordEvent();
}
```

```java
@Transactional(propagation = Propagation.REQUIRES_NEW)
public void recordEvent() {
    auditRepository.save(new AuditLog());
}
```

Suppose the order transaction later fails:

- The order transaction rolls back.
- The audit transaction can still commit.

**Use case:** Independent audit logging or operations that must persist even if the outer transaction rolls back.

**Important:** `REQUIRES_NEW` usually needs another database connection while the outer transaction is suspended. Excessive use can exhaust the connection pool.

### C. NESTED

- Executes within an existing transaction using a savepoint when supported.
- If the nested operation fails and the failure is handled appropriately, Spring can roll back to the savepoint without rolling back the entire outer transaction.
- The outer transaction can continue.

Example:

```java
@Transactional
public void processOrder() {

    orderRepository.save(new Order());

    try {
        inventoryService.reserveStock();
    } catch (RuntimeException ex) {
        // Handle nested operation failure.
    }

    orderRepository.save(new OrderHistory());
}
```

```java
@Transactional(propagation = Propagation.NESTED)
public void reserveStock() {
    inventoryRepository.updateStock();
}
```

If the nested operation fails, its changes can be rolled back to the savepoint while the outer transaction continues.

**Important:** `NESTED` support depends on the transaction manager and underlying resource. It is commonly associated with JDBC savepoints. Do not assume that JPA supports nested transactions in the same way as JDBC.

### Propagation comparison

| Propagation | Existing transaction | New transaction |
|---|---|---|
| REQUIRED | Joins it | Yes, if none exists |
| REQUIRES_NEW | Suspends it | Always |
| NESTED | Uses savepoint if supported | Creates a transaction if none exists |

Other propagation options include:

- `SUPPORTS`: Joins an existing transaction; otherwise executes without one.
- `MANDATORY`: Requires an existing transaction; otherwise throws an exception.
- `NOT_SUPPORTED`: Suspends an existing transaction and executes without one.
- `NEVER`: Rejects execution if a transaction already exists.

---

## 4. What is transaction isolation?

Isolation controls how concurrent transactions interact with each other's data.

Consider two users updating the same bank account simultaneously. Isolation determines which concurrent database changes are visible and what anomalies can occur.

### Four standard isolation levels

| Isolation | Dirty reads | Non-repeatable reads | Phantom reads |
|---|---|---|---|
| READ_UNCOMMITTED | Possible | Possible | Possible |
| READ_COMMITTED | Prevented | Possible | Possible |
| REPEATABLE_READ | Prevented | Prevented | Possible under standard SQL guarantees |
| SERIALIZABLE | Prevented | Prevented | Prevented |

Database implementations can provide stronger guarantees than the SQL minimum. For example, MySQL InnoDB's REPEATABLE READ uses MVCC and locking mechanisms that affect phantom-read behavior.

### A. Dirty Read

Transaction A reads data modified by Transaction B before B commits.

If B rolls back, A has read data that never became committed.

### B. Non-repeatable Read

Transaction A reads a row twice and gets different values because Transaction B updated and committed that row between the reads.

### C. Phantom Read

Transaction A executes the same range query twice but gets a different set of rows because another transaction inserted or deleted matching rows.

### Setting isolation in Spring

```java
@Transactional(isolation = Isolation.READ_COMMITTED)
public void updateAccount() {
    // Database operations
}
```

Available values include:

- `Isolation.DEFAULT`
- `Isolation.READ_UNCOMMITTED`
- `Isolation.READ_COMMITTED`
- `Isolation.REPEATABLE_READ`
- `Isolation.SERIALIZABLE`

**Interview point:** I generally use the database default unless the business requirement demands stronger isolation. Higher isolation can reduce concurrency and increase locking or transaction conflicts.

Also, isolation settings generally apply when Spring starts a new transaction. When joining an existing transaction, the inner method's isolation setting is normally not applied automatically.

---

## 5. Why do checked exceptions not cause rollback by default?

By default, Spring rolls back on:

- `RuntimeException`
- `Error`

It does not automatically roll back on checked exceptions.

Example:

```java
@Transactional
public void createOrder() throws IOException {

    orderRepository.save(new Order());

    throw new IOException("File processing failed");
}
```

By default, Spring may commit the transaction despite the checked exception.

This behavior follows Spring's traditional transaction rollback rules.

### How to roll back for checked exceptions?

Use `rollbackFor`:

```java
@Transactional(rollbackFor = Exception.class)
public void createOrder() throws IOException {

    orderRepository.save(new Order());

    throw new IOException("File processing failed");
}
```

You can also specify exceptions that should not trigger rollback:

```java
@Transactional(
    rollbackFor = Exception.class,
    noRollbackFor = BusinessWarningException.class
)
public void processOrder() {
    // Business logic
}
```

**Interview point:** If a checked exception represents a business failure that must undo database changes, I explicitly configure `rollbackFor`.

---

## 6. What are the proxy-based pitfalls?

This is one of the most important Spring transaction interview topics.

### A. Self-invocation

Consider:

```java
@Service
public class OrderService {

    public void createOrder() {
        saveOrder();
    }

    @Transactional
    public void saveOrder() {
        // Database operations
    }
}
```

Here, `createOrder()` calls `saveOrder()` directly within the same object.

The call does not pass through the Spring proxy, so the transactional interceptor is bypassed. The annotation on `saveOrder()` will not activate a transaction in the default proxy mode.

**Solution:** Move the transactional method into another Spring-managed service and call that service through its injected bean.

```java
@Service
public class OrderService {

    private final OrderTransactionService transactionService;

    public OrderService(OrderTransactionService transactionService) {
        this.transactionService = transactionService;
    }

    public void createOrder() {
        transactionService.saveOrder();
    }
}
```

```java
@Service
public class OrderTransactionService {

    @Transactional
    public void saveOrder() {
        // Database operations
    }
}
```

### B. Private methods

In Spring's default proxy-based transaction management, private methods cannot be intercepted as transactional entry points.

Example:

```java
@Transactional
private void saveOrder() {
}
```

This will not work as expected.

**Solution:** Put `@Transactional` on a public method called through the Spring proxy.

### C. Final methods and classes

- Class-based CGLIB proxies cannot override final methods.
- CGLIB cannot subclass final classes.
- JDK dynamic proxies work through interfaces, so calls through the interface can be intercepted even if the implementation method is final, subject to normal proxy invocation rules.

For predictable behavior, avoid final transactional methods and classes when using class-based proxies.

### D. Transactions on controllers

Technically, Spring can apply `@Transactional` to controller methods, but it is generally not recommended.

Why?

- Controllers should handle HTTP requests and responses.
- Business transaction boundaries belong in the service layer.
- Keeping transactions in services improves reuse, testing, and separation of concerns.
- Long-running HTTP processing can unnecessarily hold database resources.

**Best practice:** Put transaction boundaries around business operations in service classes.

---

## 7. What does `readOnly = true` do?

Example:

```java
@Transactional(readOnly = true)
public List<Order> getOrders() {
    return orderRepository.findAll();
}
```

It tells the transaction infrastructure that the operation is intended to be read-only.

Possible benefits include:

- Hibernate can use optimizations such as reduced dirty checking in applicable configurations.
- Some transaction managers or databases can apply read-only hints.
- It communicates the method's intent clearly.

**Important:** `readOnly = true` is generally a hint, not a universal guarantee that writes are impossible. Its effect depends on the transaction manager, ORM, and database.

Use it for read-only service operations, but do not rely on it as a security mechanism to prevent writes.

---

## 8. Why are long transactions dangerous?

A transaction can hold database connections, locks, and persistence-context resources until it completes.

Consider:

```java
@Transactional
public void processOrder() {

    orderRepository.save(new Order());

    callExternalPaymentApi();

    sendEmail();

    updateInventory();
}
```

This is problematic because the external API or email service might take several seconds.

During that time:

- A database connection remains occupied.
- Locks may remain held.
- Other requests may wait for connections.
- Connection-pool exhaustion becomes possible.
- Deadlocks and transaction timeouts become more likely.

### Better approach

Keep database transactions short:

```java
@Service
public class OrderService {

    public void processOrder() {

        Order order = createOrderTransaction();

        PaymentResponse response = callPaymentApi(order);

        updatePaymentTransaction(order.getId(), response);
    }

    @Transactional
    public Order createOrderTransaction() {
        // Persist order
        return new Order();
    }

    @Transactional
    public void updatePaymentTransaction(
        Long orderId,
        PaymentResponse response
    ) {
        // Update payment status
    }
}
```

**Important:** The example above only works transactionally if these methods are invoked through a Spring proxy. In a real implementation, put the transactional methods in a separate Spring-managed service.

---

## 9. What happens when calling external APIs inside a transaction?

A database transaction cannot automatically include an external HTTP API call.

For example:

1. Start database transaction.
2. Save order.
3. Call payment gateway.
4. Payment gateway successfully charges the customer.
5. Database transaction fails.

Now the payment succeeded, but the order transaction rolled back.

This creates an inconsistency between two independent systems.

### Recommended approaches

**A. Keep external API calls outside database transactions**

Use short transactions for database changes and perform network calls separately.

**B. Use the Saga pattern**

For distributed workflows, divide the process into smaller transactions. If a later step fails, execute compensating actions.

Example:

```text
Create Order
    |
    v
Process Payment
    |
    v
Reserve Inventory
    |
    v
Confirm Order
```

If inventory reservation fails after payment, the application can initiate a refund as a compensating action.

**C. Use the Transactional Outbox pattern**

1. Save the business entity and an outbox event in the same database transaction.
2. A background worker reads pending outbox events.
3. It publishes the event or calls the external service.
4. It marks the event as processed.

This avoids losing an event between committing database changes and publishing a message.

**D. Use idempotency keys**

For payment APIs and other operations that may be retried, use idempotency keys to prevent duplicate processing.

---

## 10. Common interview questions

**Q1. Does `REQUIRES_NEW` commit independently?**

Yes. It creates an independent physical transaction. Its commit is not rolled back if the outer transaction later rolls back.

**Q2. Can a transaction be rolled back after commit?**

No. Once committed, the database transaction is complete. You need a separate compensating operation to reverse the business effect.

**Q3. Does `readOnly = true` prevent database writes?**

Not universally. It is primarily an optimization hint and depends on the underlying transaction infrastructure.

**Q4. Does calling a transactional method from another method in the same class work?**

Not in default proxy mode, because self-invocation bypasses the proxy.

**Q5. Can we use multiple transaction managers?**

Yes. For example, an application can have separate transaction managers for different databases. You can select one using:

```java
@Transactional(transactionManager = "ordersTransactionManager")
public void saveOrder() {
}
```

However, a normal local transaction manager does not provide atomic commits across independent databases. Distributed coordination requires a different architecture.

---

## 11. Interview Summary

`@Transactional` provides declarative transaction management through Spring's AOP proxy and transaction manager infrastructure. Propagation controls how transactions are created or joined: REQUIRED joins or creates, REQUIRES_NEW creates an independent transaction, and NESTED uses savepoints when supported.

Isolation controls visibility between concurrent transactions. By default, Spring rolls back on unchecked exceptions but not checked exceptions, so I use `rollbackFor` when necessary.

I keep transactional methods in the service layer, avoid self-invocation and long-running transactions, and use `readOnly = true` for read operations where appropriate. I never assume a database transaction can atomically cover an external API call. For distributed workflows, I consider Saga, Transactional Outbox, and idempotency patterns.

*Q4. JPA/Hibernate performance. Explain the persistence context, entity states, dirty checking and flush modes. How do you fix N+1 (JOIN FETCH, @EntityGraph, batch fetching, DTO projections), why is FetchType.EAGER risky, how do LazyInitializationException and Open-Session-in-View happen, and what are the costs of bidirectional relations and equals/hashCode on entities?*

# JPA/Hibernate Performance – Interview Answer

**1. What is Persistence Context?**

It is Hibernate's first-level cache that manages entity objects within a session. It tracks entity states and changes made to managed entities.

**2. What are the entity states?**

- **Transient:** New object, not saved.
- **Managed:** Tracked by Hibernate.
- **Detached:** No longer tracked by the persistence context.
- **Removed:** Marked for deletion.

**3. What is Dirty Checking and Flush?**

Dirty checking automatically detects changes in managed entities and generates UPDATE queries.

Flush synchronizes pending changes with the database, but does not commit the transaction.

**4. What is the N+1 problem?**

It happens when Hibernate executes one query to fetch parent records and additional queries for each associated entity.

For example, fetching 100 orders and then loading each customer's details separately can result in 101 queries.

Solutions:
- `JOIN FETCH`
- `@EntityGraph`
- `@BatchSize`
- DTO projections

**5. Why is EAGER fetching risky?**

EAGER loads relationships even when they are not needed. It can cause unnecessary queries, memory usage, and N+1 problems. I generally prefer LAZY fetching and explicitly load required relationships.

**6. What is LazyInitializationException?**

It occurs when we access a lazy relationship after the Hibernate session or persistence context has closed.

I solve it by fetching required relationships inside the service transaction or converting entities into DTOs.

**7. What is Open-Session-in-View (OSIV)?**

OSIV keeps the Hibernate session open throughout an HTTP request, allowing lazy loading even after the service method finishes.

I generally prefer disabling it using:

```properties
spring.jpa.open-in-view=false
```

This encourages database access to remain inside the service layer.

**8. What are the problems with bidirectional relationships?**

They require maintaining both sides, can cause infinite JSON serialization recursion, trigger unnecessary queries, and increase mapping complexity.

**9. Why are equals() and hashCode() tricky in entities?**

Database-generated IDs may not exist when an entity is created. If hashCode changes after insertion into a HashSet, collection behavior can break. I avoid including relationships in these methods and avoid blindly using Lombok `@Data` on entities.

### Final Interview Answer

Hibernate performance mainly depends on managing the persistence context, fetching strategies, and transaction boundaries correctly. I use LAZY fetching by default, solve N+1 problems with JOIN FETCH, EntityGraph, batch fetching, or DTO projections, and avoid unnecessary entity relationships. I also avoid relying on OSIV, return DTOs from service methods, and implement equals() and hashCode() carefully to prevent unexpected queries and collection issues.

*Q5. Spring Security architecture. How does the filter chain work (SecurityFilterChain, AuthenticationManager, UserDetailsService, SecurityContext)? Implement stateless JWT authentication with refresh tokens, method-level security (@PreAuthorize), CORS and CSRF decisions for APIs, password encoding with BCrypt/Argon2, and avoid common mistakes like trusting client-supplied roles?*

## 1. How the filter chain works
Request → `FilterChainProxy` → first matching `SecurityFilterChain` → its filters in order (CORS, CSRF, auth filters, `ExceptionTranslationFilter`, `AuthorizationFilter`) → controller.

- **`SecurityFilterChain`**: a bean that defines the filters and URL rules.
- **`AuthenticationManager`** (`ProviderManager`): delegates to `AuthenticationProvider`s. `DaoAuthenticationProvider` calls `UserDetailsService.loadUserByUsername()` and then `PasswordEncoder.matches()`.
- **`SecurityContext`**: holds the `Authentication` in `SecurityContextHolder` (`ThreadLocal`). In stateless mode the JWT filter rebuilds it on every request.

## 2. Config

```java
@Configuration @EnableMethodSecurity
class SecurityConfig {
  @Bean SecurityFilterChain chain(HttpSecurity http, JwtAuthFilter jwt) throws Exception {
    return http
      .csrf(c -> c.disable())                       // stateless + Bearer header
      .cors(Customizer.withDefaults())
      .sessionManagement(s -> s.sessionCreationPolicy(SessionCreationPolicy.STATELESS))
      .authorizeHttpRequests(a -> a
          .requestMatchers("/auth/**").permitAll()
          .requestMatchers("/admin/**").hasRole("ADMIN")
          .anyRequest().authenticated())
      .addFilterBefore(jwt, UsernamePasswordAuthenticationFilter.class)
      .build();
  }
  @Bean PasswordEncoder encoder() { return new BCryptPasswordEncoder(12); }
  @Bean AuthenticationManager am(AuthenticationConfiguration c) throws Exception {
    return c.getAuthenticationManager();
  }
}
```

```java
@Component
class JwtAuthFilter extends OncePerRequestFilter {
  protected void doFilterInternal(HttpServletRequest req, HttpServletResponse res, FilterChain chain)
      throws IOException, ServletException {
    String h = req.getHeader("Authorization");
    if (h != null && h.startsWith("Bearer ")) {
      try {
        Claims c = jwtService.parse(h.substring(7));   // verifies signature + exp
        var auth = new UsernamePasswordAuthenticationToken(c.getSubject(), null, authorities(c));
        SecurityContextHolder.getContext().setAuthentication(auth);
      } catch (JwtException ignored) { }               // stays unauthenticated -> 401
    }
    chain.doFilter(req, res);
  }
}
```

## 3. Refresh token flow
- **Login**: authenticate via `AuthenticationManager`. Return a short-lived **access JWT** (~15 min) and a long-lived **refresh token** (~7 days).
- **Storage**: make the refresh token an opaque random value, and store only its **hash** in the DB with user and expiry.
- **`/auth/refresh`**: validate the token, then **rotate** it (delete the old one, issue a new pair).
- **Reuse detection**: if an already-used refresh token appears, revoke all of that user's tokens.
- **Logout**: delete the refresh token.
- **Delivery**: send the refresh token as an `HttpOnly; Secure; SameSite` cookie for web. Keep the access token in memory, not `localStorage`.

## 4. Method-level security
Requires `@EnableMethodSecurity`.

```java
@PreAuthorize("hasRole('ADMIN')")
@PreAuthorize("#userId == authentication.name or hasRole('ADMIN')")
@PreAuthorize("@orderAuth.isOwner(#id, authentication)")
```

It works through proxies, so **self-invocation bypasses it**.

## 5. CORS and CSRF
- **CSRF**: disable for pure Bearer-header APIs, because browsers don't auto-attach that header. **Keep it on** if auth or refresh uses cookies.
- **CORS**: use a `CorsConfigurationSource` bean with **explicit origins**. Never use `*` with `allowCredentials(true)`. CORS only controls browser behavior, so it is not authorization.

## 6. Password encoding
- **BCrypt**, cost 10-12, is the common default.
- **Argon2** is memory-hard and better against GPU attacks: `Argon2PasswordEncoder.defaultsForSpringSecurity_v5_8()`.
- Use `DelegatingPasswordEncoder` to migrate between algorithms.
- Never use MD5, SHA-1, or plain SHA-256.

## 7. Common mistakes
- **Trusting client-supplied roles.** Never accept `role` from the request body, headers, or query. Assign it server-side at registration, and take authorities only from your **signed** token or the DB. Use DTOs to prevent mass assignment.
- Skipping signature verification, accepting `alg=none`, or using a weak or hardcoded secret.
- Long-lived access tokens, or no `exp` claim.
- Only role checks and no object-level checks (**IDOR**). Always verify ownership.
- Storing tokens in `localStorage`, which exposes them to XSS.
- Wrong `requestMatchers` order. The first match wins, so put specific rules before `anyRequest()`.
- Different error messages for "user not found" and "wrong password", which allows user enumeration.

**One-liner:** Stateless JWT filter populates the `SecurityContext`, roles come only from server-signed tokens, short access plus rotating refresh tokens, CSRF off for header-based auth, explicit CORS, BCrypt or Argon2, and `@PreAuthorize` for fine-grained checks.

*Q6. Validation and global error handling. How do Bean Validation (@Valid, @Validated, groups, custom constraints) and @ControllerAdvice with ProblemDetail (RFC 7807) produce consistent error responses? How do you map domain exceptions to HTTP status codes, avoid leaking stack traces or internal messages, and validate at the right layer (DTO vs service vs database constraint)?*

## 1. Bean Validation basics
- **`@Valid`**: triggers validation of a `@RequestBody` DTO and cascades into nested objects. Failure throws `MethodArgumentNotValidException`.
- **`@Validated`** (Spring): on a class it enables method-level validation of `@PathVariable` and `@RequestParam` constraints, and it supports **groups**. Failure throws `ConstraintViolationException` (Spring 6.1+: `HandlerMethodValidationException` for controller params).
- **Groups**: apply different rules per use case, such as `Create` vs `Update`.
- **Custom constraint**: an annotation plus a `ConstraintValidator`.

```java
public record CreateUserRequest(
    @NotBlank @Size(max = 50) String name,
    @Email @NotBlank String email,
    @NotNull @Valid Address address) {}

@PostMapping("/users")
ResponseEntity<UserDto> create(@Valid @RequestBody CreateUserRequest req) { ... }

// groups
interface OnCreate {} interface OnUpdate {}
@PostMapping void create(@Validated(OnCreate.class) @RequestBody UserDto dto) {}
```

```java
@Target(FIELD) @Retention(RUNTIME)
@Constraint(validatedBy = UniqueEmailValidator.class)
public @interface UniqueEmail {
  String message() default "Email already registered";
  Class<?>[] groups() default {};
  Class<? extends Payload>[] payload() default {};
}

class UniqueEmailValidator implements ConstraintValidator<UniqueEmail, String> {
  private final UserRepository repo;   // injection works in validators
  public boolean isValid(String v, ConstraintValidatorContext c) {
    return v == null || !repo.existsByEmail(v);
  }
}
```

A uniqueness check in a validator is **only a UX hint**. It has a race condition, so the DB unique constraint is the real guard.

## 2. Global handler with `ProblemDetail` (RFC 7807 / 9457)
Enable `spring.mvc.problemdetails.enabled=true`, or extend `ResponseEntityExceptionHandler`, which already handles standard Spring MVC exceptions.

```java
@RestControllerAdvice
class GlobalExceptionHandler extends ResponseEntityExceptionHandler {

  @Override
  protected ResponseEntity<Object> handleMethodArgumentNotValid(
      MethodArgumentNotValidException ex, HttpHeaders h, HttpStatusCode s, WebRequest r) {
    var pd = ProblemDetail.forStatusAndDetail(HttpStatus.BAD_REQUEST, "Validation failed");
    pd.setTitle("Invalid request");
    pd.setProperty("errors", ex.getBindingResult().getFieldErrors().stream()
        .map(e -> Map.of("field", e.getField(), "message", e.getDefaultMessage())).toList());
    return ResponseEntity.badRequest().body(pd);
  }

  @ExceptionHandler(ResourceNotFoundException.class)
  ProblemDetail notFound(ResourceNotFoundException ex) {
    return ProblemDetail.forStatusAndDetail(HttpStatus.NOT_FOUND, ex.getMessage());
  }

  @ExceptionHandler(DataIntegrityViolationException.class)
  ProblemDetail conflict(DataIntegrityViolationException ex) {
    log.warn("Integrity violation", ex);
    return ProblemDetail.forStatusAndDetail(HttpStatus.CONFLICT, "Resource already exists or is in use");
  }

  @ExceptionHandler(Exception.class)          // catch-all
  ProblemDetail unexpected(Exception ex) {
    String id = UUID.randomUUID().toString();
    log.error("Unhandled error [{}]", id, ex);   // full stack trace only in logs
    var pd = ProblemDetail.forStatusAndDetail(HttpStatus.INTERNAL_SERVER_ERROR, "Something went wrong");
    pd.setProperty("traceId", id);
    return pd;
  }
}
```

Response (`application/problem+json`):
```json
{ "type": "about:blank", "title": "Invalid request", "status": 400,
  "detail": "Validation failed", "errors": [{ "field": "email", "message": "must be a well-formed email address" }] }
```

## 3. Mapping domain exceptions to HTTP status

| Exception | Status |
|---|---|
| Validation failure | 400 |
| Not authenticated / not authorized | 401 / 403 |
| `ResourceNotFoundException` | 404 |
| Duplicate / state conflict / optimistic lock | 409 |
| Business rule violation | 422 |
| Unexpected | 500 |

- Keep the service layer **HTTP-agnostic**: it throws domain exceptions and never `ResponseEntity`.
- Option: annotate exceptions with `@ResponseStatus`, or better, map them centrally in `@RestControllerAdvice`.

## 4. Avoid leaking internals
- Never return `ex.getMessage()` for unexpected exceptions, since it can contain SQL, table names, or paths.
- Set `server.error.include-stacktrace=never`, `include-message=never`, and `include-binding-errors=never`.
- Log the full exception server-side and return a **generic message plus a correlation/trace ID**.
- Use the same error shape everywhere (`ProblemDetail`), including security errors (`AuthenticationEntryPoint` and `AccessDeniedHandler`).

## 5. Validate at the right layer

| Layer | What to validate | Why |
|---|---|---|
| **DTO** (controller) | Format and shape: not null, size, email, regex, ranges | Fail fast, cheap, gives 400 |
| **Service** | Business rules: "balance sufficient", "order not already shipped", cross-entity checks | Needs domain state, works for all callers (REST, jobs, queues) |
| **Database** | `NOT NULL`, `UNIQUE`, FK, `CHECK` | Final guarantee, race-safe, protects against bugs and other writers |

**Rule:** DTO validation is for UX and fast feedback. The service holds the business invariants. The DB constraint is the last line of defense, and its violations are mapped to 409.

## 6. Common mistakes
- Using entities as request bodies, which opens mass assignment and mixes layers.
- Forgetting `@Valid` on nested objects or on `List<@Valid Item>`.
- Relying only on DTO validation or only on a `@UniqueEmail`-style check.
- Returning raw `e.getMessage()` or stack traces.
- Inconsistent error formats between validation, security, and 500 errors.
- Catching `Exception` inside services and swallowing it, which also breaks `@Transactional` rollback.

**One-liner:** `@Valid` or `@Validated` at the boundary, business rules in the service, DB constraints as the final guard, and one `@RestControllerAdvice` returning `ProblemDetail` with generic messages and a trace ID, with full details only in logs.

*Q7. API design and DTO mapping. Why not expose entities directly, and how do you map with MapStruct vs manual mapping? How do you design pagination (Pageable, keyset), filtering and sorting safely (whitelisted sort fields, Specification/QueryDSL), versioning, idempotent POST/PUT, and document APIs with OpenAPI/Swagger without leaking internals?*

## 1. Why not expose entities directly
- **Security**: mass assignment (client sets `role`, `id`, `active`) and leaking fields (`passwordHash`, internal flags).
- **Coupling**: any DB or schema change breaks the API contract.
- **Lazy loading**: `LazyInitializationException`, N+1 queries, and infinite recursion on bidirectional relations during JSON serialization.
- **Different shapes**: create, update, and response DTOs need different fields and validation rules.

Use **separate request and response DTOs** (Java records work well).

```java
public record CreateUserRequest(@NotBlank String name, @Email String email) {}
public record UserResponse(Long id, String name, String email) {}
```

## 2. MapStruct vs manual mapping

| | MapStruct | Manual |
|---|---|---|
| How it works | Compile-time generated code, no reflection | Hand-written |
| Speed and type safety | Fast, compile errors on unmapped fields | Fast, but easy to forget a field |
| Boilerplate | Low | High |
| Best for | Many or large DTOs, standard mappings | Small projects, complex custom logic |

```java
@Mapper(componentModel = "spring", unmappedTargetPolicy = ReportingPolicy.ERROR)
interface UserMapper {
  UserResponse toResponse(User user);

  @Mapping(target = "id", ignore = true)
  @Mapping(target = "role", ignore = true)          // never map from client
  User toEntity(CreateUserRequest req);

  @Mapping(target = "id", ignore = true)
  void update(UpdateUserRequest req, @MappingTarget User user);   // PATCH/PUT
}
```

Tips: set `unmappedTargetPolicy = ERROR`, explicitly `ignore` sensitive fields, and avoid mapping lazy collections without fetching them first.

## 3. Pagination

**Offset (`Pageable`)**: simple, supports page numbers, but slow on deep pages because the DB scans and skips rows, and results can shift on concurrent inserts.

```java
@GetMapping
Page<UserResponse> list(@PageableDefault(size = 20) Pageable pageable) {
  return service.list(pageable).map(mapper::toResponse);
}
// cap size: spring.data.web.pageable.max-page-size=100
```

**Keyset (seek/cursor)**: uses the last seen value instead of an offset. It stays fast on large tables and is stable under inserts, but it has no random page jump and needs a unique, indexed sort key.

```sql
SELECT * FROM orders
WHERE (created_at, id) < (:lastCreatedAt, :lastId)
ORDER BY created_at DESC, id DESC
LIMIT 20;
```
Return an opaque `nextCursor` (Base64-encoded) to the client. Spring Data 3.1+ supports `ScrollPosition` and `Window` for this.

## 4. Safe filtering and sorting
- **Whitelist sort fields**. Never pass client input straight into `Sort`, because it allows sorting on sensitive columns, causes errors, and enables injection-like abuse.
- **Cap page size** and limit the number of filters.
- Build filters with `Specification` or QueryDSL, which use parameter binding. Never concatenate strings into JPQL or SQL.

```java
private static final Set<String> SORTABLE = Set.of("name", "createdAt");

Pageable safe(Pageable p) {
  p.getSort().forEach(o -> {
    if (!SORTABLE.contains(o.getProperty()))
      throw new BadRequestException("Invalid sort field: " + o.getProperty());
  });
  return p;
}

static Specification<User> filter(UserFilter f) {
  return (root, q, cb) -> {
    var preds = new ArrayList<Predicate>();
    if (f.name() != null)   preds.add(cb.like(cb.lower(root.get("name")), "%" + f.name().toLowerCase() + "%"));
    if (f.active() != null) preds.add(cb.equal(root.get("active"), f.active()));
    return cb.and(preds.toArray(Predicate[]::new));
  };
}
```

`Specification` is built into Spring Data JPA. QueryDSL is type-safe and more readable for complex queries, but needs code generation.

## 5. Versioning

| Strategy | Example | Notes |
|---|---|---|
| URI | `/api/v1/users` | Most common and simple, easy to route and cache |
| Header / media type | `Accept: application/vnd.app.v2+json` | Cleaner URLs, harder to test |
| Query param | `?version=2` | Rarely preferred |

Best practices: prefer **additive, backward-compatible changes** (new optional fields) and bump the version only for breaking changes. Deprecate with `Deprecation` and `Sunset` headers, and keep old versions for a fixed period.

## 6. Idempotency
- **`GET`, `PUT`, `DELETE`** are idempotent by definition. Design `PUT` as a full replace, so repeating it gives the same state.
- **`POST`** is not idempotent. Use an **`Idempotency-Key`** header:
  1. The client sends a unique key per logical operation.
  2. The server stores the key with the response (or status) in a table with a **unique constraint**.
  3. On retry with the same key, return the stored response and do not execute again.
  4. Keys expire after a TTL.
- Backed by a DB unique constraint (or Redis `SETNX`) so concurrent duplicates are also caught.
- For `PUT` and `PATCH`, add **optimistic locking** (`@Version` with `ETag` and `If-Match`) to prevent lost updates.

## 7. OpenAPI/Swagger without leaking internals
- Use **springdoc-openapi** and document **DTOs only**, never entities.
- Annotate with `@Operation`, `@ApiResponse`, and `@Schema(description, example)`. Hide internal endpoints with `@Hidden`.
- Describe the standard error format (`ProblemDetail`) for 4xx and 5xx responses.
- **Disable or protect Swagger UI in production**: `springdoc.api-docs.enabled=false` and `springdoc.swagger-ui.enabled=false`, or secure it behind auth or a profile.
- Do not put internal hostnames, secrets, or stack traces in examples or server URLs.
- Document the security scheme (Bearer JWT) with `@SecurityScheme`.

## 8. Common mistakes
- Returning entities, or using one DTO for create, update, and response.
- Letting clients choose arbitrary sort fields or unbounded page sizes.
- Deep offset pagination on huge tables.
- Concatenating filter input into queries.
- `POST` retries creating duplicate orders or payments.
- Breaking the API in place without versioning.
- Leaving Swagger open in production.

**One-liner:** DTOs (MapStruct with strict unmapped policy) at the boundary, capped `Pageable` with whitelisted sort fields (keyset for large data), `Specification` for safe filters, URI versioning with additive changes, `Idempotency-Key` for `POST` plus `ETag` for `PUT`, and springdoc documenting DTOs only, locked down in production.

*Q8. Caching and async processing. How do @Cacheable, @CacheEvict and @CachePut work with Redis or Caffeine (key design, TTLs, serialization, the proxy self-invocation pitfall, stampede)? How do @Async, @Scheduled and thread pool configuration work, what breaks when multiple instances run the same scheduled job (ShedLock), and how do you propagate context to async threads?*

## 1. How Spring caching works
- Enable with `@EnableCaching`. Spring wraps beans in an **AOP proxy** that checks the cache before calling the method.
- **`@Cacheable`**: on a hit, return the cached value and skip the method. On a miss, run the method and store the result.
- **`@CachePut`**: always run the method and update the cache (used on updates).
- **`@CacheEvict`**: remove an entry (`key = ...`) or everything (`allEntries = true`).

```java
@Cacheable(cacheNames = "users", key = "#id", unless = "#result == null")
public UserDto get(Long id) { ... }

@CachePut(cacheNames = "users", key = "#result.id")
public UserDto update(Long id, UpdateUserRequest req) { ... }

@CacheEvict(cacheNames = "users", key = "#id")
public void delete(Long id) { ... }
```

## 2. Caffeine vs Redis

| | Caffeine (local) | Redis (distributed) |
|---|---|---|
| Speed | In-process, fastest | Network hop |
| Consistency across instances | No, each node has its own copy | Yes, shared |
| Best for | Small, hot, read-mostly data | Multi-instance apps, larger data, shared state |

Often used together as **L1 (Caffeine) + L2 (Redis)**.

## 3. Key design, TTL, serialization
- **Key**: stable and unique, such as `"users::" + id`. Include tenant, locale, or version where relevant. Avoid caching huge objects and keys built from large inputs.
- **TTL**: always set one, per cache.

```java
@Bean RedisCacheManager cacheManager(RedisConnectionFactory cf) {
  var base = RedisCacheConfiguration.defaultCacheConfig()
      .entryTtl(Duration.ofMinutes(10))
      .disableCachingNullValues()
      .serializeValuesWith(SerializationPair.fromSerializer(new GenericJackson2JsonRedisSerializer()));
  return RedisCacheManager.builder(cf).cacheDefaults(base)
      .withCacheConfiguration("users", base.entryTtl(Duration.ofMinutes(30))).build();
}
```

- **Serialization**: prefer **JSON** over JDK serialization, because it is readable and safer. Cache **DTOs, not entities**, since lazy proxies fail to serialize. Plan for class changes on deploy, since old cached payloads can fail to deserialize. Use a key prefix or version.

## 4. Pitfalls

**Self-invocation (proxy bypass):** calling `this.get(id)` from another method in the same class skips the proxy, so there is no caching. The same applies to `@Async`, `@Transactional`, and `@PreAuthorize`. Fix by moving the method to another bean, injecting self, or using AspectJ mode.

**`@Cacheable` on `private` or `final` methods** is ignored (proxy limitation).

**Cache stampede (thundering herd):** a hot key expires and many threads hit the DB at once.
- `@Cacheable(sync = true)` makes a per-key lock so only one thread loads it (local to one JVM).
- Add **TTL jitter** (random offset) so keys don't expire together.
- Use a distributed lock or request coalescing for Redis, or refresh-ahead (Caffeine `refreshAfterWrite`).
- Cache **null results** briefly to prevent *cache penetration*.

**Stale data / consistency:** evict or put on writes, and keep the DB as the source of truth. With transactions, evict **after commit**, or you may cache pre-commit data.

## 5. `@Async`
- Enable with `@EnableAsync`. The method runs on another thread via a proxy, returning `void`, `Future`, or `CompletableFuture`.
- **Never rely on the default executor.** Spring Boot's auto-configured `applicationTaskExecutor` is fine for simple cases, but define your own with a bounded queue and a rejection policy.

```java
@Bean("taskExecutor")
ThreadPoolTaskExecutor taskExecutor() {
  var e = new ThreadPoolTaskExecutor();
  e.setCorePoolSize(8);
  e.setMaxPoolSize(16);
  e.setQueueCapacity(200);                        // bounded
  e.setThreadNamePrefix("async-");
  e.setRejectedExecutionHandler(new ThreadPoolExecutor.CallerRunsPolicy());  // backpressure
  e.setWaitForTasksToCompleteOnShutdown(true);
  e.setAwaitTerminationSeconds(30);
  e.initialize();
  return e;
}

@Async("taskExecutor")
public CompletableFuture<Void> sendEmail(...) { ... }
```

Gotchas:
- A `void` `@Async` method **swallows exceptions**. Implement `AsyncUncaughtExceptionHandler`, or return `CompletableFuture`.
- Pool order matters: threads grow only after the **queue is full**, so an unbounded queue means max size is never reached.
- `@Transactional` does not carry into the async thread (new thread, new transaction).
- Self-invocation breaks it (see above).

## 6. `@Scheduled`
- Enable with `@EnableScheduling`. Options: `fixedRate`, `fixedDelay`, `cron`.
- By default there is **a single scheduler thread**, so one slow job delays the others. Configure `spring.task.scheduling.pool.size` or a `TaskScheduler` bean.
- **Multiple instances run the same job**, so with N pods it fires N times: duplicate emails, double billing.

**Fix with ShedLock** (a DB, Redis, or similar lock per job name):

```java
@Scheduled(cron = "0 0 * * * *")
@SchedulerLock(name = "dailyReport", lockAtMostFor = "10m", lockAtLeastFor = "1m")
public void runReport() { ... }
```

- `lockAtMostFor`: safety release if the node dies mid-job (must exceed the job's expected duration).
- `lockAtLeastFor`: prevents a rerun on another node due to clock skew or a very fast job.
- Alternatives: Quartz clustered mode, or a leader election approach. Also make jobs **idempotent**, because ShedLock is not an exactly-once guarantee.

## 7. Propagating context to async threads
`ThreadLocal`-based context (`SecurityContext`, MDC logging, request attributes, tenant ID) is **lost** on pool threads. Use a `TaskDecorator`:

```java
e.setTaskDecorator(task -> {
  var ctx = SecurityContextHolder.getContext();
  var mdc = MDC.getCopyOfContextMap();
  return () -> {
    try {
      SecurityContextHolder.setContext(ctx);
      if (mdc != null) MDC.setContextMap(mdc);
      task.run();
    } finally {
      SecurityContextHolder.clearContext();     // always clean up, pool threads are reused
      MDC.clear();
    }
  };
});
```

Alternatively, wrap the executor with `DelegatingSecurityContextAsyncTaskExecutor` for security context. With Micrometer, use `ContextPropagatingTaskDecorator` (context-propagation library) for tracing, MDC, and more. With **virtual threads** (Java 21, `spring.threads.virtual.enabled=true`), pooling concerns shrink, but ThreadLocal propagation still needs care.

## 8. Common mistakes
- Caching entities or lazy collections, with no TTL, or evicting before commit.
- Self-invocation with `@Cacheable`, `@Async`, or `@Transactional`.
- Unbounded queues or the default executor under load.
- Silent exceptions in `void` `@Async` methods.
- Running `@Scheduled` on every instance without ShedLock.
- Forgetting to clear propagated context, which leaks user data between requests.

**One-liner:** Cache DTOs with a TTL, jitter, and `sync = true` against stampede, and avoid self-invocation. Use a bounded custom executor with a `TaskDecorator` for context, a ShedLock-protected idempotent `@Scheduled` job for multi-instance safety, and a proper exception handler for `@Async`.

*Q9. Messaging and resilience. How do you integrate Kafka or RabbitMQ (@KafkaListener, consumer groups, retries and dead-letter topics, idempotent consumers, transactional outbox)? How do you use Resilience4j (circuit breaker, retry with backoff, bulkhead, time limiter) around RestClient/WebClient/Feign calls, and set sensible timeouts everywhere?*

## 1. Kafka vs RabbitMQ (quick view)

| | Kafka | RabbitMQ |
|---|---|---|
| Model | Distributed log, consumers pull and track offsets | Broker pushes messages to queues via exchanges |
| Strength | High throughput, replay, ordering per partition, event streaming | Flexible routing, per-message ack, task queues |
| Message after consume | Retained (by retention policy) | Removed after ack |

## 2. Kafka with Spring

```java
@KafkaListener(topics = "orders", groupId = "billing-service")
public void handle(OrderEvent event, Acknowledgment ack) {
  service.process(event);
  ack.acknowledge();                 // manual ack after successful processing
}
```

- **Consumer groups**: consumers in the same `groupId` **share partitions**. Each partition goes to one consumer in the group, so max parallelism = number of partitions. Different groups each get all messages.
- **Ordering**: guaranteed **per partition only**. Use a **key** (such as `orderId`) so related events land in the same partition.
- **Offsets**: commit **after** processing (at-least-once). Auto-commit before processing can lose messages.
- **Producer settings**: `acks=all`, `enable.idempotence=true`, and retries enabled to avoid loss and duplicates.
- **Rebalances**: keep processing fast and tune `max.poll.interval.ms` and `max.poll.records`.

## 3. Retries and dead-letter topics

```java
@Bean DefaultErrorHandler errorHandler(KafkaTemplate<Object, Object> template) {
  var recoverer = new DeadLetterPublishingRecoverer(template);          // -> orders.DLT
  var backoff = new ExponentialBackOffWithMaxRetries(3);
  backoff.setInitialInterval(1000);
  backoff.setMultiplier(2);
  var handler = new DefaultErrorHandler(recoverer, backoff);
  handler.addNotRetryableExceptions(IllegalArgumentException.class);    // poison messages: skip retry
  return handler;
}
```

- Retry **transient** errors (DB or network). Send **non-retryable** errors (bad payload, validation) straight to the **DLT**.
- Alternative: `@RetryableTopic` for non-blocking retries through retry topics, so one bad message doesn't block the partition.
- Monitor and alert on the DLT, and provide a way to replay from it.
- Use `ErrorHandlingDeserializer` so a deserialization failure doesn't cause an infinite loop.
- RabbitMQ equivalent: DLX (dead-letter exchange), TTL queues for delayed retry, and a limited retry count.

## 4. Idempotent consumers
Delivery is **at-least-once**, so duplicates will happen (retries, rebalances, producer resends). Consumers must handle the same message twice safely.

- **Dedup table**: store `eventId` (unique constraint) in the **same transaction** as the business change. A duplicate insert fails, so skip it.
- Or make the operation naturally idempotent (upsert, "set status = PAID", version checks).
- Don't rely on "exactly-once" as a magic fix. Kafka transactions cover Kafka-to-Kafka only, not your DB.

```java
@Transactional
public void process(OrderEvent e) {
  if (processedRepo.existsById(e.eventId())) return;
  processedRepo.save(new ProcessedEvent(e.eventId()));   // unique PK
  applyBusinessLogic(e);
}
```

## 5. Transactional outbox
**Problem (dual write):** saving to the DB and publishing to Kafka are two systems, so one can succeed while the other fails, leaving state inconsistent.

**Solution:**
1. In **one local DB transaction**, write the business data **and** an `outbox` row (`id`, `aggregate_id`, `type`, `payload`, `status`).
2. A separate **relay** publishes outbox rows to Kafka and marks them sent. It can be a polling job (with ShedLock or `SELECT ... FOR UPDATE SKIP LOCKED`), or **CDC with Debezium**, which reads the DB log.
3. Consumers are idempotent, because the relay is at-least-once.

```java
@Transactional
public void placeOrder(Order o) {
  orderRepo.save(o);
  outboxRepo.save(OutboxEvent.of("OrderPlaced", o.getId(), toJson(o)));
}
```

Never call `kafkaTemplate.send()` inside the transaction and assume it is atomic with the commit.

## 6. Resilience4j patterns

| Pattern | Purpose |
|---|---|
| **Retry + backoff** | Recover from transient failures, with exponential backoff plus jitter |
| **Circuit breaker** | Stop calling a failing dependency (CLOSED, OPEN, HALF_OPEN) so it can recover and you fail fast |
| **Bulkhead** | Limit concurrent calls so one slow dependency can't exhaust all threads |
| **Time limiter** | Cap how long an async call can take |
| **Rate limiter** | Cap call rate to a dependency |

```java
@CircuitBreaker(name = "payment", fallbackMethod = "paymentFallback")
@Retry(name = "payment")
@Bulkhead(name = "payment")
public PaymentResponse charge(PaymentRequest req) {
  return restClient.post().uri("/charge").body(req).retrieve().body(PaymentResponse.class);
}

PaymentResponse paymentFallback(PaymentRequest req, Throwable t) {
  return PaymentResponse.pending();    // degrade gracefully
}
```

```yaml
resilience4j:
  circuitbreaker.instances.payment:
    slidingWindowSize: 20
    failureRateThreshold: 50
    waitDurationInOpenState: 30s
    permittedNumberOfCallsInHalfOpenState: 3
  retry.instances.payment:
    maxAttempts: 3
    waitDuration: 500ms
    enableExponentialBackoff: true
    exponentialBackoffMultiplier: 2
    retryExceptions: [java.io.IOException, org.springframework.web.client.ResourceAccessException]
    ignoreExceptions: [org.springframework.web.client.HttpClientErrorException]
  bulkhead.instances.payment:
    maxConcurrentCalls: 20
```

Key rules:
- **Aspect order** (default): Retry → CircuitBreaker → RateLimiter → TimeLimiter → Bulkhead. The retry wraps the breaker.
- Retry only **idempotent** calls, or use idempotency keys. Never retry 4xx.
- The same **proxy pitfall** applies: self-invocation skips the annotations.
- `@TimeLimiter` works with `CompletableFuture` or reactive types. For blocking calls, use **HTTP client timeouts** as the real limit.
- Always provide a meaningful **fallback** (cache, default, queue for later) where it makes sense.
- Works the same around `RestClient`, `WebClient`, or Feign (Spring Cloud OpenFeign can integrate with circuit breakers).

## 7. Timeouts everywhere
No timeout means a hung dependency eats all threads. Set them at every boundary and make **inner timeouts shorter than outer ones**.

```java
// RestClient with real timeouts
var factory = new JdkClientHttpRequestFactory(HttpClient.newBuilder()
    .connectTimeout(Duration.ofSeconds(2)).build());
factory.setReadTimeout(Duration.ofSeconds(5));
RestClient client = RestClient.builder().requestFactory(factory).build();
```

- **HTTP clients**: connect timeout (~1-3s) and read/response timeout (~3-10s). WebClient: Reactor Netty `responseTimeout`.
- **Connection pool**: max connections, acquire timeout, and idle eviction.
- **DB**: Hikari `connectionTimeout`, plus a query/statement timeout (`@Transactional(timeout = 5)`, JPA `jakarta.persistence.query.timeout`).
- **Server**: `server.tomcat.connection-timeout`, and async request timeout.
- **Kafka**: `request.timeout.ms`, `delivery.timeout.ms`, `max.poll.interval.ms`.
- **Redis**: command timeout.
- **Budget**: total request deadline > sum of retries and timeouts of downstream calls. Don't let retries multiply across layers (retry storms).

## 8. Common mistakes
- Auto-commit offsets, or committing before processing finishes.
- Non-idempotent consumers, so duplicates corrupt data.
- Dual write (DB plus Kafka) without an outbox.
- Infinite retries on poison messages, with no DLT.
- No timeouts, or retrying non-idempotent `POST`s blindly.
- Retries at several layers at once (client, gateway, service), causing amplification.
- Circuit breaker with no fallback or no metrics and alerts.
- Assuming ordering across partitions.

**One-liner:** Kafka at-least-once with manual commit after processing, DLT plus backoff for failures, idempotent consumers via a dedup table, transactional outbox to avoid dual writes, Resilience4j (retry with backoff, circuit breaker, bulkhead) around outbound calls, and explicit timeouts at every boundary.

*Q10. Testing, observability and production readiness. How do you choose between @SpringBootTest, @WebMvcTest, @DataJpaTest and Testcontainers (real databases, not H2 for everything), and test security and transactions? How do you use Actuator (health groups, readiness and liveness probes, metrics via Micrometer), structured logging with MDC, graceful shutdown, JVM tuning in containers, and migrations with Flyway or Liquibase?*

