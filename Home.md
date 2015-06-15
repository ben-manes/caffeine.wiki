Caffeine is a Java 8 based caching library that includes additional specialized data structures not provided by the excellent [standard library](http://docs.oracle.com/javase/8/docs/api/java/util/concurrent/package-summary.html).

### Collections
 * [ConcurrentLinkedStack](ConcurrentLinkedStack): A lock-free stack that employs elimination and combining to reduce contention.
 * [SingleConsumerQueue](SingleConsumerQueue): A lock-free queue that supports concurrent producers, is restricted to a single consumer, and employs combining to reduce contention.

### Caches
A [high performance cache](Benchmarks) with a [Google Guava][guava] inspired API. This implementation draws on the author's experience designing [ConcurrentLinkedHashMap][clhm] and co-authoring [Guava's Cache][guava-cache]. The API is extended to include an asynchronous cache and to expose low-level options like changing the maximum size, expiration timeouts, and traversing in retention order.

Cache extensions include [tracing](Tracing), [simulation](Simulator), [JSR-107 JCache](JCache) integration, and [Guava](Guava) adapters.

[guava]: https://github.com/google/guava
[clhm]: https://code.google.com/p/concurrentlinkedhashmap
[guava-cache]: https://code.google.com/p/guava-libraries/wiki/CachesExplained