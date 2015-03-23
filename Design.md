A brief overview of the design, optimizations, and trade offs.

### Access order queue
Used for LRU and expire-after-read.

### Write order queue
Used for expire-after-write.

### Read buffer
Avoids lock contention by delaying and batching read ordering updates to the access queue.

### Write Buffer
Avoids lock contention by not blocking to update the access and write order queues after a write occurs.

### Lock amortization
Avoids lock contention by applying the buffer events in batches when maintenance work is detectably needed.

### Code generation
There are many different configuration options resulting in most fields being required only if a certain subset of features are enabled. If all fields are present by default, this can be wasteful by increasing the cache and per entry overhead. By code generating the optimal implementation, the runtime memory overhead is reduced at the cost of a larger binary on disk. 

This technique has potential to be used for algorithmic optimizations. Perhaps when constructing the cache the user could specify the characteristics optimal for their usage. A mobile application may prefer a higher hit rate over over concurrency, while a server application may desire a higher hit rate at a cost of a larger memory overhead. Instead of trying to find the optimal balance for all usages, intent could drive the algorithmic choices.

### Relaxed reads and writes
Avoids CPU stalls due to memory barriers when reading or writing to volatile fields. A relaxed read may be safe under a lock or when skew is acceptable. A relaxed write may be acceptable under a lock to piggyback on the unlock barrier or when best-effort writes are acceptable.

### Entry state transitions
An entry transitions from `alive` -> `retired` -> `dead`. These atomic transitions avoid race conditions on writes when entries are manipulated by the hash table and the page replacement policy.

### Decorated hash map
Cache implementations decorate [ConcurrentHashMap](https://docs.oracle.com/javase/8/docs/api/java/util/concurrent/ConcurrentHashMap.html) to add the desired features. The concurrent algorithms for caching and the hash table are individually complex. By keeping them separate, advancements in hash table design can easily be exploited and avoids coarsening locks to cover both the table and eviction concerns.

The cost of this approach is additional runtime overhead. Instead of wrapping the value to hold extra metadata, these fields could be inlined directly onto the table entries. The lack of encapsulation might provide fast paths through a single table operation rather than multiple map calls and short-lived object instances (e.g. lambdas).

The previous projects explored both approaches: the decorator style used by `ConcurrentLinkedHashMap` and forking the hash table by `Guava`. Not surprisingly, the motivations for forking rarely materialize due to the overwhelming engineering complexity of the resulting design.