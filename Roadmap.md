Development notes for pending tasks.

* Improved read buffer algorithm
  * Switch from PTL to Fast Flow based segments
* Dynamically grow read buffer segments
  * See Java 8's [Striped64](http://gee.cs.oswego.edu/cgi-bin/viewcvs.cgi/jsr166/src/jsr166e/Striped64.java?view=co) for example heuristic
  * Reduces clean up penalty in low contention usages
  * Reduces memory usage
* Use relaxed reads and writes
  * Reduces CPU stalls due to memory barriers
  * Reduces memory usage by replacing atomics with volatile fields
* Investigate & reconsider code generation of cache types
  * Reduce jar bloat
  * Appears to slow down as not inlining megamorphic methods
  * Initial class load is expensive due to byte code validation (is it loading all?)
* Improve write buffer algorithm
  * Use a multiple producer / single consumer unbounded queue (replacing `ConcurrentLinkedQueue`)
* Collections
  * Add combining arena to existing implementations
  * Investigate mpsc based on linked, reusable arrays
* Profile and code audit
  * Request external reviews
  * Implement atomic `merge` operation
  * Signal that incomplete async computations cannot expire
* Advanced eviction policies
  * Simulator implementations (2Q, LIRS, TinyLFU, etc)
  * Evaluate and adopt