# Quick start

### 1 — Add the dependency Gradle

#### Add the dependency Maven

```xml
<dependency>
    <groupId>io.github.admiralxy</groupId>
    <artifactId>jpa-cache-core</artifactId>
    <version><!-- actual version --></version>
</dependency>
```

#### Add the dependency Gradle

```groovy
implementation "io.github.admiralxy:jpa-cache-core:1.0.7"
```

### 2 — Minimal Spring configuration

```java
@Configuration
@EnableCaching
@EntityScan("io.github.admiralxy.cache.jpa.api.entity")
class JpaCacheConfig {

  @Bean CacheSerializer serializer(ObjectMapper m) {
    return new JacksonSerializer(m);           // JSON (de)serializer
  }

  @Bean JpaCacheSettings settings() {
    return JpaCacheSettings.builder().build(); // accept all defaults
  }

  @Bean JpaCacheManager jpaCacheManager(
          EntityManager em,
          PlatformTransactionManager tx,
          CacheSerializer ser,
          JpaCacheSettings st) {
    return new JpaCacheManager(em, tx, ser, st);
  }

  @Bean(destroyMethod = "close")               // cleans TTL‑expired rows
  LeaderTtlCleaner cleaner(EntityManager em,
                           PlatformTransactionManager tx,
                           JpaCacheManager mgr,
                           JpaCacheSettings st) {
    return new LeaderTtlCleaner(em, tx, mgr, st);
  }

  /* Optional: in‑memory fallback */
  @Primary
  @Bean CacheManager cacheManager(JpaCacheManager jdbc,
                                  CaffeineCacheManager caffeine) {
    return new CompositeCacheManager(jdbc, caffeine);
  }
}
```

*The built‑in Liquibase changelog `classpath:/db/changelog/jdbc-cache-changelog.yaml` creates the tables automatically.*

### 3 — Use it

```java
@Cacheable(value = "jpa:users", key = "#userId")
public User findUser(String userId) { … }
```

That’s it—no further code changes are required.

# Configuration

### Values

All properties live in `JpaCacheSettings` (builder pattern). Defaults are shown:

| Property | Type | Default | Meaning |
|----------|------|---------|---------|
| `evictionPolicy` | `EvictionPolicy` | `LRU` | Eviction strategy applied when maxSize is exceeded. |
| `maxSize` | `int` | `10 000` | Hard limit for entries per region |
| `ttl` | `Duration` | `5 minutes` | Time‑to‑live for an entry |
| `prefix` | `String` | `"jpa:"` | Region name prefix that targets `JpaCacheManager` |
| `leaderLeaseDuration` | `Duration` | `120 seconds` | How long the leader lock is held |
| `leaderMaintenanceInterval` | `Duration` | `60 seconds` | How often the leader renews lock & purges expired rows |
| `backoffMin` | `Duration` | `60 seconds` | Minimum delay before re‑trying leader election |
| `backoffMax` | `Duration` | `240 seconds` | Maximum delay before re‑trying leader election |

### Common tweaks

```java
// Change eviction algorithm
JpaCacheSettings lfu = JpaCacheSettings.builder()
        .evictionPolicy(EvictionPolicy.LFU)
        .build();

// 1‑hour TTL and custom prefix
JpaCacheSettings custom = lfu.toBuilder()
        .ttl(Duration.ofHours(1))
        .prefix("my-jpa-cache:")
        .build();
```

Remember to use the same prefix in Cacheable annotations:

```java
@Cacheable("my-jpa-cache:orders")
```

This covers every setting the library exposes; everything else works out of the box.
