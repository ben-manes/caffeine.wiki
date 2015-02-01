1. Improve buffer management
  * Benchmark different approaches
  * Cache implementation
2. Dynamically grow buffers
  * See Java 8's [Striped64](http://gee.cs.oswego.edu/cgi-bin/viewcvs.cgi/jsr166/src/jsr166e/Striped64.java?view=co) for example heuristic
  * Reduces clean up penalty in low contention usages
  * Reduces memory usage
3. Code generate policy configurations
  * Reduces the memory overhead for caches by only retaining the required fields
4. Use relaxed reads and writes
  * Reduces memory usage by replacing atomics with volatile fields
  * Reduces CPU stalls due to memory barriers
5. Tracing
  * Instrument the caches to capture tracing data
6. Profile and code audit
  * Request external reviews
  * Extra care needed to review weak/soft value race conditions
7. Implement JCache (jsr107) adapters
  * May be delayed until after initial release
8. Release 1.0
9. Advanced eviction policies
  * Simulator implementations (2Q, LIRS, TinyLFU, etc)
  * Evaluate and adopt