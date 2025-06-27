# Configuration

All knobs live in `JpaCacheSettings` (builder pattern). Defaults are shown:

| Property | Type | Default | Meaning |
|----------|------|---------|---------|
| `evictionPolicy` | `EvictionPolicy` (`LRU`, `LFU`, `FIFO`) | `LRU` | Which entries are removed when `maxSize` is exceeded |
| `maxSize` | `int` | `10 000` | Hard limit per region |
| `ttl` | `Duration` | `PT5M` | Time‑to‑live for an entry |
| `prefix` | `String` | `"jpa:"` | Region name prefix that targets `JpaCacheManager` |
| `leaderLeaseDuration` | `Duration` | `PT120S` | How long the leader lock is held |
| `leaderMaintenanceInterval` | `Duration` | `PT60S` | How often the leader renews lock & purges expired rows |
| `backoffMin` | `Duration` | `PT60S` | Minimum delay before re‑trying leader election |
| `backoffMax` | `Duration` | `PT240S` | Maximum delay before re‑trying leader election |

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