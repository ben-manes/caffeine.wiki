#### Weigher

[ConcurrentLinkedHashMap][1] requires a minimum weight of 1. Like Guava, Caffeine allows a minimum weight of 0 to indicate that the entry will not be evicted due to a size-based policy.

#### Asynchronous notifications

[ConcurrentLinkedHashMap][1] processes eviction notifications from a queue that any calling thread may take from. Caffeine delegates to the configured executor (default: [ForkJoinPool.commonPool()][2]).

#### Serialization

[ConcurrentLinkedHashMap][1] retains the entries and discards the eviction order when serializing. Caffeine, like Guava, retains only the configuration and no data.

[1]: https://code.google.com/p/concurrentlinkedhashmap
[2]: https://docs.oracle.com/javase/8/docs/api/java/util/concurrent/ForkJoinPool.html