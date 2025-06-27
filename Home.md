# Configuration

### Default values

All properties live in `JpaCacheSettings` (builder pattern). Defaults are shown:

| Property | Type | Default | Meaning |
|----------|------|---------|---------|
| `evictionPolicy` | `EvictionPolicy` (`LRU`, `LFU`, `FIFO`) | `LRU` | Eviction strategy applied when maxSize is exceeded. |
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