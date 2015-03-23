Caffeine is a Java 8 based concurrency library that provides specialized data structures not provided by the excellent [standard library](http://docs.oracle.com/javase/8/docs/api/java/util/concurrent/package-summary.html).

### Collections
 * `EliminationStack:` A lock-free stack that employs an elimination backoff arena to cancel operations with reverse semantics.
 * `SingleConsumerQueue:` A lock-free queue that supports concurrent producers and is restricted to a single consumer.

### Caches
A [high performance cache](Benchmarks) with a [Google Guava][2] inspired API. This implementation draws on the author's experience designing [ConcurrentLinkedHashMap][2] and co-authoring [Guava's Cache][3]. The API is extended to include an asynchronous cache and to expose low-level options like changing the maximum size, expiration timeouts, and traversing in retention order.

Cache extensions include [tracing](Tracing), [simulation](Simulator), [JSR-107 JCache](JCache) integration, and [Guava](Guava) adapters.

[1]: https://github.com/google/guava
[2]: https://code.google.com/p/concurrentlinkedhashmap
[3]: https://code.google.com/p/guava-libraries/wiki/CachesExplained