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

## Server-class

The read/write benchmarks were run on an Azure G4 instance, the highest available during a free trial of the major cloud providers. The machine is reported as a single socket Xeon E5-2698B v3 @ 2.00GHz (16 core, hyperthreading disabled), 224 GB, Ubuntu 15.04.



#### Read (100%)
| Unbounded | ops/s (8 threads) | ops/s (16 threads) |
|:-:|:-:|:-:|
| ConcurrentHashMap (v8) | 560,367,163 | 1,171,389,095 |
| ConcurrentHashMap (v7) | 301,331,240 | 542,304,172 |
| NonBlockingHashMap | 301,824,521 | 549,604,030 |
| | | |
| **Bounded** |  |  |
| LinkedHashMap_Lru | 9,209,065 | 13,598,576 |
| Caffeine | 181,703,298 | 365,508,966 |
| ConcurrentLinkedHashMap | 154,771,582 | 313,892,223 |
| Guava | 24,533,922 | 43,101,468 |
| Ehcache2_Lru | 11,252,172 | 20,750,543 |
| Ehcache3_Lru | 11,415,248 | 17,611,169 |
| Infinispan_Old_Lru | 29,073,439 | 49,719,833 |
| Infinispan_New_Lru | 4,888,027 | 4,749,506 |

#### Read (75%) / Write (25%)
| Unbounded | ops/s (8 threads) | ops/s (16 threads) |
|:-:|:-:|:-:|
| ConcurrentHashMap (v8) | 441,965,711 | 790,602,730 |
| ConcurrentHashMap (v7) | 196,215,481 | 346,479,582 |
| NonBlockingHashMap | 322,356,479 | 544,853,766 |
| | | |
| **Bounded** |  |  |
| LinkedHashMap_Lru | 8,668,785 | 12,779,625 |
| Caffeine | 112,622,075 | 235,178,775 |
| ConcurrentLinkedHashMap | 63,968,369 | 122,342,605 |
| Guava | 22,782,431 | 37,332,090 |
| Ehcache2_Lru | 9,472,810 | 8,471,016 |
| Ehcache3_Lru | 10,958,697 | 17,302,523 |
| Infinispan_Old_Lru | 22,663,359 | 37,270,102 |
| Infinispan_New_Lru | 4,753,313 | 4,885,061 |

#### Write (100%)
| Unbounded | ops/s (8 threads) | ops/s (16 threads) |
|:-:|:-:|:-:|
| ConcurrentHashMap (v8) | 60,477,550 | 50,591,346 |
| ConcurrentHashMap (v7) | 46,204,091 | 36,659,485 |
| NonBlockingHashMap | 289,579,490 | 516,362,366 |
| | | |
| **Bounded** |  |  |
| LinkedHashMap_Lru | 10,179,891 | 10,859,549 |
| Caffeine | 55,281,751 | 47,482,019 |
| ConcurrentLinkedHashMap | 23,819,597 | 39,797,969 |
| Guava | 8,128,024 | 7,483,986 |
| Ehcache2_Lru | 4,205,936 | 4,697,745 |
| Ehcache3_Lru | 10,051,020 | 13,939,317 |
| Infinispan_Old_Lru | 7,538,859 | 7,332,973 |
| Infinispan_New_Lru | 4,797,502 | 5,086,305 |

[1]: https://github.com/ben-manes/caffeine/blob/master/caffeine/src/jmh/java/com/github/benmanes/caffeine/cache/ComputeBenchmark.java
[2]: http://en.wikipedia.org/wiki/Zipf%27s_law
[3]: https://github.com/ben-manes/caffeine/blob/master/caffeine/src/jmh/java/com/github/benmanes/caffeine/cache/GetPutBenchmark.java
[4]: https://github.com/ben-manes/caffeine/blob/master/caffeine/src/jmh/java/com/github/benmanes/caffeine/cache/GetPutBenchmark.java
[5]: https://github.com/ben-manes/caffeine/blob/master/caffeine/src/jmh/java/com/github/benmanes/caffeine/cache/GetPutBenchmark.java