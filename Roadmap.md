Development notes for pending tasks.

* Do not use read buffer if only `expireAfterWrite`, `refreshAfterWrite`
* Improve write buffer algorithm
  * Use a multiple producer / single consumer unbounded queue (replacing `ConcurrentLinkedQueue`)
* Collections
  * Add combining arena to existing implementations
  * Investigate mpsc based on linked, reusable arrays
* Profile and code audit
* Simulator
  * Add weight and expiration support
  * Advanced eviction policies (2Q, LIRS, TinyLFU, etc)