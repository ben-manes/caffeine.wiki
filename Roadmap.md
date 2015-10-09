### Current

* Better handling of weights with W-TinyLfu policy
* Allow hot reads to skip maintenance work (maybe 2-3x speedup?)
* W-TinyLfu improvements through queue management experimentations
  * Segmented-Lru for MAIN queue improves hit rate by choosing a better victim
  * Larger window improves OLTP (becomes top performer)

### Version 2.0
A major revision that includes API incompatible changes.

* DONE: Replace LRU with W-TinyLfu eviction policy
* RemovalListener
  * Use friendlier typed lambda syntax to chain as `(k, v, cause) -> ...`
  * RemovalNotification retained as helper, but not used in the API
* AsyncLocalCache
  * Consider extending Cache\<K, CompletableFuture\<V>> interface
    * Cache: Conflict on get(k, k -> v) with get(k, k -> future<v>)
    * LoadingCache: Conflicts on getAll returning future\<map> vs map\<k, future>
  * Add asMap() view of key -> future
* Stats
  * Show disabled stats via a new flag on `CacheStats`
* Tracing
  * This package may be removed entirely after integrating a optimal replacement policy
* CacheLoader
  * Revisit having loads throw checked exceptions (forgot why it was decided against)
  * Should rethrow a checked exception as a `CompletionException` (document)
* JCache
  * Rename CopyStrategy to Copier
* Misc
  * Remove NonReentrantLock (embed usage)
  * Consider removal of UnsafeAccess (or wait until VarHandles rewrite?)
  * Review ConcurrentLinkedStack for promotion out of Beta status
  * Explore better fork-join scheduling for maintenance (["chewing up threads"](https://github.com/tootedom/herdcache/commit/3ae87bc1f5ca98e5512e2773b2ad3527207804c0))
    * This only happened on a synthetic load test so FJ was thrashing
    * To combat that, our benchmarks use a single-threaded FJ pool
    * A little smarter scheduling should resolve this quirk
  * Document `asMap` view supports atomic versions of the compute methods
  * Add `AsyncLoadingCache` versions to `RefreshAfterWriteTest`

### Future

* Collections
  * [MPSC linked array queue](http://citeseerx.ist.psu.edu/viewdoc/download;jsessionid=1DDF2867D1B7ECFE894700B9178E11E6?doi=10.1.1.309.6202&rep=rep1&type=pdf) [[slides](http://www.adm.hb.se/~AGD/Presentations/CacheAwareQueue_OPODIS.pdf)]
* Simulator
  * Add weight and expiration support
* Consider encoding the linked lists as arrays
  * 64-bit reference becomes 32-bit int (only if compressed OOPS is not enabled)
  * Better caching effects due to contiguous data
  * Cons: Limits the size (2B entries), cost is minimal due to maintenance done using ForkJoinPool
* Benchmark arena spacing vs padding for better false sharing avoidance
