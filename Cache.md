A Cache is similar to [ConcurrentMap][1], but not quite the same. The most fundamental difference is that a [ConcurrentMap][1] persists all elements that are added to it until they are explicitly removed. A `Cache` on the other hand is generally configured to evict entries automatically, in order to constrain its memory footprint. In some cases a `LoadingCache` or `AsyncLoadingCache` can be useful even if it doesn't evict entries, due to its automatic cache loading.

Caffeine provide flexible construction to create a cache with any combination of the following features:
 * automatic loading of entries into the cache, optionally asynchronously
 * least-recently-used eviction when a maximum size is exceeded
 * time-based expiration of entries, measured since last access or last write
 * keys automatically wrapped in [weak][2] references
 * values automatically wrapped in [weak][2] or [soft][3] references
 * notification of evicted (or otherwise removed) entries
 * accumulation of cache access statistics

| Interface | Description |
| --------- | ----------- |
| [Caffeine](caffeine/src/main/java/com/github/benmanes/caffeine/cache/Caffeine.java) | Builds cache instances based on a wide range of features |
| [Cache](caffeine/src/main/java/com/github/benmanes/caffeine/cache/Cache.java) | Synchronous cache that allows entries to be manually added |
| [LoadingCache](caffeine/src/main/java/com/github/benmanes/caffeine/cache/LoadingCache.java) | Synchronous cache that automatically loads entries when not present |
| [AsyncLoadingCache](caffeine/src/main/java/com/github/benmanes/caffeine/cache/AsyncLoadingCache.java) |Asynchronous cache that automatically loads entries when not present and returns a [CompletableFuture](https://docs.oracle.com/javase/8/docs/api/java/util/concurrent/CompletableFuture.html) |
| [CacheLoader](caffeine/src/main/java/com/github/benmanes/caffeine/cache/CacheLoader.java) | Computes or retrieves values, based on a key, for use in populating a cache |
| [Weigher](caffeine/src/main/java/com/github/benmanes/caffeine/cache/Weigher.java) | Calculates the size of entries relative to each other; used if a maximum weight is specified |
| [RemovalListener](caffeine/src/main/java/com/github/benmanes/caffeine/cache/RemovalListener.java) | Listens for notifications when an entry is removed from a cache |
| [CacheStats](caffeine/src/main/java/com/github/benmanes/caffeine/cache/stats/CacheStats.java) | Statistics about the performance of a cache |
| [Policy](caffeine/src/main/java/com/github/benmanes/caffeine/cache/Policy.java) | Access to inspect and perform low-level cache operations based on its constructed configuration |
| [CaffeinatedGuava](guava/src/main/java/com/github/benmanes/caffeine/guava/CaffeinatedGuava.java) | An adapter that exposes a Caffeine cache through Guava facades |

[1]: https://docs.oracle.com/javase/8/docs/api/java/util/concurrent/ConcurrentMap.html
[2]: http://docs.oracle.com/javase/8/docs/api/java/lang/ref/WeakReference.html
[3]: http://docs.oracle.com/javase/8/docs/api/java/lang/ref/SoftReference.html