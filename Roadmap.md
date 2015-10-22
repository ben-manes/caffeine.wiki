### Current

* Optimize on 16/32-way machine
  * Compare arena spacing vs padding for better false sharing avoidance
  * Evaluate impact of fast-path
  * Publish v2 numbers
* Release v2

### Version 2.1
* Maintain zero weight entries in a dedicated queue
* Use segmented lru for w-tinylfu's main queue

### Version 2.0
A major revision that includes API incompatible changes.

* __DONE:__ Replace LRU with W-TinyLfu eviction policy
* __DONE:__ Inspect whether stats are enabled in the `Policy`
* __DONE:__ Rename JCache CopyStrategy to Copier
* __DONE:__ Removed Tracing package
* __DONE:__ Remove NonReentrantLock (embed usage)
* __DONE:__ Remove RemovalNotification (friendlier lambda syntax for listener)
* __DONE:__ CacheLoader support for checked exceptions (rethrown as `CompletionException`)
* __DONE:__ Avoid excessive scheduling of the maintenace task
* __DONE:__ Fast path hot reads if compatible policy

### Future

* Collections
  * [MPSC linked array queue](http://citeseerx.ist.psu.edu/viewdoc/download;jsessionid=1DDF2867D1B7ECFE894700B9178E11E6?doi=10.1.1.309.6202&rep=rep1&type=pdf) [[slides](http://www.adm.hb.se/~AGD/Presentations/CacheAwareQueue_OPODIS.pdf)]
  * Review ConcurrentLinkedStack for promotion out of Beta status
* Consider encoding the linked lists as arrays
  * 64-bit reference becomes 32-bit int (only if compressed OOPS is not enabled)
  * Better caching effects due to contiguous data
  * Cons: Limits the size (2B entries), cost is minimal due to maintenance done using ForkJoinPool