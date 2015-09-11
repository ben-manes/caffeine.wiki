### Current

* Evaluate eviction policies that improve upon LRU
  * Acquire traces from production workloads to understand the trade-offs
    * [SNIA](http://iotta.snia.org/)
    * [Internet Traffic Archive](http://ita.ee.lbl.gov/html/traces.html)
    * [UMass Trace Repository](http://traces.cs.umass.edu/index.php)
    * Contributions appreciated!
  * Decide between [LIRS](https://github.com/ben-manes/caffeine/blob/master/simulator/src/main/java/com/github/benmanes/caffeine/cache/simulator/policy/irr/LirsPolicy.java) and [EdenQueue](https://github.com/ben-manes/caffeine/blob/master/simulator/src/main/java/com/github/benmanes/caffeine/cache/simulator/policy/two_queue/EdenQueuePolicy.java)
    * Comparable hit rates across all traces
    * LIRS: Complexity with high non-resident memory usage
    * EQ: Optimize sketch algorithm to reduce memory and cpu cost
      * Reducing to 1/16th is straightforward; to 1/64th is possible
      * Doug Lea supports adopting this approach if memory can be tamed
* Benchmark arena spacing vs padding for better false sharing avoidance
* Explore better fork-join scheduling for maintenance (["chewing up threads"](https://github.com/tootedom/herdcache/commit/3ae87bc1f5ca98e5512e2773b2ad3527207804c0))
  * This only happened on a synthetic load test so FJ was thrashing
  * To combat that, our benchmarks use a single-threaded FJ pool
  * A little smarter scheduling should resolve this quirk

### Version 2.0
A major revision that includes API incompatible changes.

* Potentially adopt alternative eviction policy
  * Based on simulation analysis and algorithm compatibilities
  * Allow hot reads to skip maintenance work (maybe 2-3x speedup?)
* RemovalListener
  * Use friendlier typed lambda syntax to chain as `(k, v, cause) -> ...`
  * RemovalNotification retained as helper, but not used in the API
* AsyncLocalCache
  * Consider extending Cache\<K, CompletableFuture\<V>> interface
    * Cache: Conflict on get(k, k -> v) with get(k, k -> future<v>)
    * LoadingCache: Conflicts on getAll returning future\<map> vs map\<k, future>
  * Add asMap() view of key -> future
* Stats
  * Show disabled stats as either `-1` or provide a flag on `Policy`
* Tracing
  * Remove deprecated methods
  * Use snake case for system properties (consistency with Typesafe Config library)
  * This package may be removed entirely after integrating a optimal replacement policy
* CacheLoader
  * Revisit having loads throw checked exceptions (forgot why it was decided against)
* JCache
  * Rename CopyStrategy to Copier
* Misc
  * Remove NonReentrantLock (embed usage)
  * Consider removal of UnsafeAccess (or wait until VarHandles rewrite?)
  * Review ConcurrentLinkedStack for promotion out of Beta status

### Future

* Collections
  * [MPSC linked array queue](http://citeseerx.ist.psu.edu/viewdoc/download;jsessionid=1DDF2867D1B7ECFE894700B9178E11E6?doi=10.1.1.309.6202&rep=rep1&type=pdf) [[slides](http://www.adm.hb.se/~AGD/Presentations/CacheAwareQueue_OPODIS.pdf)]
* Simulator
  * Add weight and expiration support
* Consider encoding the linked lists as arrays
  * 64-bit reference becomes 32-bit int (only if compressed OOPS is not enabled)
  * Better caching effects due to contiguous data
  * Cons: Limits the size (2B entries), cost is minimal due to maintenance done using ForkJoinPool
