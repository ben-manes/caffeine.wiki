The benchmarks use [Java microbenchmark harness](http://openjdk.java.net/projects/code-tools/jmh/) to provide an accurate analysis. To be fair when judging the throughput, Guava was configured with a concurrency level of `64`. The default, `4`, reduces memory usage at a cost of 2-3x performance. Run on a MacBook Pro i7-4870HQ CPU @ 2.50GHz (4 core) 16 GB Yosemite. 

### [Compute](https://github.com/ben-manes/caffeine/blob/master/caffeine/src/jmh/java/com/github/benmanes/caffeine/cache/ComputeBenchmark.java)
In this benchmark the caches are unbounded, initially empty, and the computation returns a constant value. This benchmark demonstrates the overhead due to locking. Caffeine performs a lock-free prescreening before falling back to an atomic compute if absent call.

[[ https://raw.githubusercontent.com/ben-manes/caffeine/master/wiki/compute.png | height = 400px ]]

### [Read (100%)](https://github.com/ben-manes/caffeine/blob/master/caffeine/src/jmh/java/com/github/benmanes/caffeine/cache/GetPutBenchmark.java)
In this benchmark **8 threads** concurrently read from a cache configured with a maximum size.

[[ https://raw.githubusercontent.com/ben-manes/caffeine/master/wiki/read.png | height = 400px ]]

### [Write (100%)](https://github.com/ben-manes/caffeine/blob/master/caffeine/src/jmh/java/com/github/benmanes/caffeine/cache/GetPutBenchmark.java)
In this benchmark **8 threads** concurrently write to a cache configured with a maximum size.

[[ https://raw.githubusercontent.com/ben-manes/caffeine/master/wiki/write.png | height = 400px ]]

### [Read (75%) / Write (25%)](https://github.com/ben-manes/caffeine/blob/master/caffeine/src/jmh/java/com/github/benmanes/caffeine/cache/GetPutBenchmark.java)
In this benchmark **6 threads** concurrently read from and **2 threads** write to a cache configured with a maximum size.

[[ https://raw.githubusercontent.com/ben-manes/caffeine/master/wiki/readwrite.png | height = 400px ]]
