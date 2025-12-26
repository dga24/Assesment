## Code Review

You are reviewing the following code submitted as part of a task to implement an item cache in a highly concurrent
application. The anticipated load includes: thousands of reads per second, hundreds of writes per second, tens of
concurrent threads.
Your objective is to identify and explain the issues in the implementation that must be addressed before deploying the
code to production. Please provide a clear explanation of each issue and its potential impact on production behaviour.

```kotlin

import java.util.concurrent.ConcurrentHashMap

class SimpleCache<K, V> {
    private val cache = ConcurrentHashMap<K, CacheEntry<V>>()
    private val ttlMs = 60000 // 1 minute

    data class CacheEntry<V>(val value: V, val timestamp: Long)

    fun put(key: K, value: V) {
        cache[key] = CacheEntry(value, System.currentTimeMillis())
    }

    fun get(key: K): V? {
        val entry = cache[key]
        if (entry != null) {
            if (System.currentTimeMillis() - entry.timestamp < ttlMs) {
                return entry.value
            }
        }
        return null
    }

    fun size(): Int {
        return cache.size
    }
}
```

## Critical Issues

### 1. **Memory Leak - Expired Entries Never Removed**

**Problem**: Expired entries remain in the `ConcurrentHashMap` indefinitely. The `get()` method returns `null` for
expired entries but never removes them from memory.

**Impact**:

- With hundreds of writes/second, the map grows continuously
- Inevitable `OutOfMemoryError` and application crash
- Progressive performance degradation as the map size increases

**Solution**: Implement:
- Lazy cleanup during `get()`/`put()` operations or Active cleanup via scheduled background thread

### 2. Unbounded Growth (No Size Limit)

**Problem**  
The cache has no maximum size. Even with TTL-based cleanup, a high rate of unique keys can cause the cache to grow
beyond acceptable memory limits.

**Impact**

- Memory usage is unbounded under high write throughput
- Risk of `OutOfMemoryError` remains even if expired entries are cleaned
- Cache stability depends entirely on traffic patterns

**Solution**: 
Introduce a maximum cache size with an eviction policy (e.g. LRU or LFU).  
TTL-based cleanup can complement this but should not be relied on as the only memory-bound mechanism.

### 3. **Race Condition - Check-Then-Act Pattern in get()**

```kotlin
fun get(key: K): V? {
    val entry = cache[key]  // Read
    if (entry != null) {
        if (System.currentTimeMillis() - entry.timestamp < ttlMs) {
            return entry.value  // Value could expire between check and return
        }
    }
    return null  // Expired entry not removed - contributes to memory leak
}
```

**Problem**: Non-atomic check-then-act. Entry validation and retrieval aren't atomic.

**Impact**:

- Potential to return stale data in edge cases
- Contributes to memory leak (expired entries not cleaned)

**Solution**: 
Atomic removal of expired entries using `compute()` or `computeIfPresent()`.


## Non-critical Issues / Improvements

### 4. Time Measurement for TTL

**Problem**: The cache uses `System.currentTimeMillis()` to measure elapsed time for TTL expiration. This method depends on the system wall clock, which can change due to clock adjustments (e.g. NTP synchronization, VM pauses, or manual time changes).

**Impact**:
- Cache entries may expire earlier or later than expected
- Entries may never expire if the system clock moves backwards
- Non-deterministic expiration behaviour under certain production conditions

**Solution**: 
Use a monotonic time source to measure elapsed time for TTL evaluation.  
On the JVM, this can be achieved by using `System.nanoTime()` directly or `Duration`, both of which rely on monotonic time and are not affected by clock changes.

### 5. **Hardcoded, Non-configurable TTL**

**Problem**: 60-second TTL is hardcoded.

**Impact**:

- No flexibility for different use cases
- Cannot tune for production without code changes
- All cache entries have same lifetime regardless of use case

**Solution**: 
Accept TTL as constructor parameter and set 60-seconds as default.
