# BiMonitor Framework — Development Skills

> Recipes for modifying the shared framework library.
> Changes here affect ALL downstream consumers (bimonitor, bi-consumer, analytics).
> Test changes by building dependent projects after framework modifications.

---

## Skill 1: Add a New Abstract Base Class for Entity Processing

**When to use:** A new processing pattern is needed that multiple consumers will share.

**Steps:**
1. Identify the package: `service/`, `transformer/`, or `service/parallel/`
2. Create abstract class with generics for type safety
3. Define the interface contract first (e.g., `I<Name>Service<T>`)
4. Register the implementing beans via `BeanInitializationService` if discovery is needed
5. Update `InitializerService` if new initialization hooks are required
6. Publish to Nexus: `./gradlew publish`
7. Update version in all consumer `build.gradle` files

**Template:**
```java
public abstract class Abstract<Name>Service<T extends IBiMonitorObject> {

    private static final Logger LOGGER = LogManager.getLogger(Abstract<Name>Service.class);

    public abstract String getServiceIdentifier();

    public void process(T inObject) {
        // default implementation
    }
}
```

---

## Skill 2: Add a New Exception Type

**When to use:** A new domain error condition needs a typed exception.

**Steps:**
1. Create class in `com.navis.framework.exception` (or `kafka.exception` for Kafka-specific)
2. Extend `RuntimeException`
3. Provide constructors: no-arg with message, `String inMsg`, `String inMsg + Throwable inCause`

**Template:**
```java
public class <Domain>Exception extends RuntimeException {
    public <Domain>Exception() {
        super("<fixed descriptive message>");
    }

    public <Domain>Exception(String inMsg) {
        super(inMsg);
    }

    public <Domain>Exception(String inMsg, Throwable inCause) {
        super(inMsg, inCause);
    }
}
```

---

## Skill 3: Add a New Kafka Message Processor

**When to use:** A new Kafka topic type needs a dedicated processing strategy.

**Steps:**
1. Create class in `kafka/processor/` extending `AbstractMessageProcessor<String, String>`
2. Override `process(KafkaEvent<String, String>)` with business logic
3. Register the processor bean in `topic.xml` of consuming applications
4. If new message type (non-JSON): extend `AbstractConsumer`, update `ConsumerFactory`

**Template:**
```java
@Component("<beanId>Processor")
public class <Name>TopicProcessor extends AbstractMessageProcessor<String, String> {

    private static final Logger LOGGER = LogManager.getLogger(<Name>TopicProcessor.class);

    @Override
    public void process(KafkaEvent<String, String> inEvent) {
        String value = inEvent.getValue();
        // processing logic
    }
}
```

---

## Skill 4: Add a New BeanInitializationService

**When to use:** A new registry or global startup hook is needed.

**Steps:**
1. Create `@Component` implementing `BeanInitializationService`
2. Implement `initializeOrder()` — use **6** or **8+** (avoid 1-5, 7 which are taken)
3. Implement `initialize()` for one-time global setup
4. `@Autowired(required = false) List<...>` for discovery if needed

**Template:**
```java
@Component
public class <Name>Registry implements BeanInitializationService {

    @Autowired(required = false)
    private List<I<Name>Service> services;

    private final Map<String, I<Name>Service> serviceMap = new ConcurrentHashMap<>();

    @Override
    public void initialize() {
        if (services != null) {
            for (I<Name>Service service : services) {
                serviceMap.put(service.getIdentifier(), service);
            }
        }
    }

    @Override
    public int initializeOrder() {
        return 8;
    }

    public I<Name>Service getService(String inIdentifier) {
        return serviceMap.get(inIdentifier);
    }
}
```

---

## Skill 5: Add a New MultiTenantInitializationService

**When to use:** Per-tenant initialization logic is needed at startup.

**Steps:**
1. Create `@Component` implementing `MultiTenantInitializationService`
2. Implement `initializeOrder()` for ordering within per-tenant loop
3. Implement `initialize()` — `TenantContext` is already set when called

**Template:**
```java
@Component
public class <Name>TenantInit implements MultiTenantInitializationService {

    @Override
    public void initialize() {
        String tenantId = TenantContext.getCurrentTenant();
        // per-tenant setup
    }

    @Override
    public int initializeOrder() {
        return 2;
    }
}
```

---

## Skill 6: Modify the REST Controller

**When to use:** New REST endpoints are needed across all consumers.

**Steps:**
1. Edit `MessageRecieveController` in `controller/`
2. Add new `@PostMapping` or `@GetMapping` method
3. Follow pattern: set `TenantContext`, process, clear in `finally`
4. All consumers will inherit the new endpoint via the framework JAR

**Existing endpoints:**
- `POST /bimonitor/event/process` — single entity
- `POST /bimonitor/event/distributed` — distributed/agg
- `POST /bimonitor/rest/file/upload/{clientId}/{name}` — CSV upload

---

## Skill 7: Add a New Enum

**When to use:** A new classification is needed (event types, transform operations, etc.).

**Steps:**
1. Create enum in `com.navis.framework.enums`
2. Follow existing patterns: `BusEventTypeEnum`, `TransformOperationEnum`, `DbTypeEnum`

---

## Skill 8: Publish a New Framework Version

**When to use:** Framework changes are ready for downstream consumers.

**Steps:**
1. Update `externalVersion` in `gradle.properties`
2. Run: `./gradlew clean build`
3. Publish: `./gradlew publish` (requires Nexus credentials in `gradle.properties`)
4. Update ALL consumer `build.gradle` files:
   - `bimonitor/bimonitor-app/build.gradle` → `bimonitor-framework:<new_version>`
   - `bi-consumer/build.gradle` → `bimonitor-framework:<new_version>`
   - `analytics/java/Analytics-Consumer/build.gradle` → `bimonitor-framework:<new_version>`
5. Build and test each consumer

---

## Skill 9: Add Multi-Tenant File Initialization

**When to use:** Per-tenant CSV/config files need to be loaded at startup.

**Steps:**
1. Create `@Component` implementing `MultiTenantFileInitializationService`
2. Implement `getDirectoryPath()` — use `{GROUP_ID}` placeholder for tenant substitution
3. Implement `initialize(String inPath)` — path has `{GROUP_ID}` replaced with actual group

**Template:**
```java
@Component
public class <Name>FileInit implements MultiTenantFileInitializationService {

    @Override
    public String getDirectoryPath() {
        return System.getProperty("<name>Location", "config/{GROUP_ID}/<Name>.csv");
    }

    @Override
    public void initialize(String inPath) {
        // parse CSV at inPath, load into DB or cache
    }

    @Override
    public int initializeOrder() {
        return 1;
    }
}
```

---

## Skill 10: Extend the Consumer Factory

**When to use:** A new message format (non-JSON) needs consumer support.

**Steps:**
1. Create new consumer class extending `AbstractConsumer<K, V>` in `kafka/consumer/`
2. Supply appropriate key/value deserializers
3. Update `ConsumerFactory.getConsumer()` to handle new `MessageTypeEnum`
4. Add new `MessageTypeEnum` value in `enums/`

---

## Quick Reference — Framework Version Dependency Map

| Consumer | build.gradle Location | Dependency Line |
|---------|----------------------|-----------------|
| bimonitor | `bimonitor-app/build.gradle` | `implementation 'com.navis.framework:bimonitor-framework:1.8'` |
| bi-consumer | `build.gradle` | `implementation 'com.navis.framework:bimonitor-framework:1.8'` |
| analytics | `java/Analytics-Consumer/build.gradle` | `implementation 'com.navis.framework:bimonitor-framework:1.8'` |
