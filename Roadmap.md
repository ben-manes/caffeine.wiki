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
* Improve write buffer algorithm
  * Use a multiple producer / single consumer unbounded queue (replacing `ConcurrentLinkedQueue`)
* Collections
  * Add combining arena to existing implementations
  * Investigate mpsc based on linked, reusable arrays
* Profile and code audit
* Review weak/soft collection periodic cleaning
  * When transitioning to codegen, we may have lost periodic cleanup as previously we were relying on the always present read buffer. It should codegen a lossy counter if reads are not buffered. Regardless we need to review, test, and fix if an oversight occurred.
* Simulator
  * Add weight and expiration support
  * Advanced eviction policies (2Q, LIRS, TinyLFU, etc)