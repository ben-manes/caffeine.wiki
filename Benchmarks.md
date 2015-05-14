The benchmarks use [Java microbenchmark harness](http://openjdk.java.net/projects/code-tools/jmh/) to provide an accurate analysis. Run on a MacBook Pro i7-4870HQ CPU @ 2.50GHz (4 core) 16 GB Yosemite.

Guava was configured with a concurrency level of `64` (defaults to `4` to reduces memory usage). Infinispan "old" is a Guava-like cache that buffers the eviction policy and "new" is a rewrite using a lock-free deque.

### Compute
In this [benchmark][1] the caches are unbounded, fully populated, and the computation returns a constant value. This benchmark demonstrates the overhead due to locking when the entry is present. Caffeine performs a lock-free prescreening before falling back to an atomic compute if absent call. The scenarios graphed are all threads retrieving a single entry ("sameKey") and threads retrieving different keys based on a [Zipf][2] distribution ("spread").

[[ https://raw.githubusercontent.com/ben-manes/caffeine/master/wiki/compute.png | height = 400px ]]

### Read (100%)
In this [benchmark][3] **8 threads** concurrently read from a cache configured with a maximum size.

[[ https://raw.githubusercontent.com/ben-manes/caffeine/master/wiki/read.png | height = 400px ]]

### Write (100%)
In this [benchmark][4] **8 threads** concurrently write to a cache configured with a maximum size.

[[ https://raw.githubusercontent.com/ben-manes/caffeine/master/wiki/write.png | height = 400px ]]

### Read (75%) / Write (25%)
In this [benchmark][5] **6 threads** concurrently read from and **2 threads** write to a cache configured with a maximum size.

[[ https://raw.githubusercontent.com/ben-manes/caffeine/master/wiki/readwrite.png | height = 400px ]]

[1]: https://github.com/ben-manes/caffeine/blob/master/caffeine/src/jmh/java/com/github/benmanes/caffeine/cache/ComputeBenchmark.java
[2]: http://en.wikipedia.org/wiki/Zipf%27s_law
[3]: https://github.com/ben-manes/caffeine/blob/master/caffeine/src/jmh/java/com/github/benmanes/caffeine/cache/GetPutBenchmark.java
[4]: https://github.com/ben-manes/caffeine/blob/master/caffeine/src/jmh/java/com/github/benmanes/caffeine/cache/GetPutBenchmark.java
[5]: https://github.com/ben-manes/caffeine/blob/master/caffeine/src/jmh/java/com/github/benmanes/caffeine/cache/GetPutBenchmark.java