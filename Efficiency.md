__Work in Progress__
***

`Least Recently Used` is a popular eviction policy due to its simplicity and good hit rate in common scenarios. However, in typical workloads LRU is not optimal and has a poor hit rate in cases like full scans. The following sections compare the best alternatives after an extensive evaluation. For brevity only the top three performing O(1) eviction policies are discussed. This excludes `Clock` based policies that trade O(n) worst case time complexity in order to be more amenable to concurrent implementations.

For __Caffeine 2.0__ the `Window TinyLfu` policy was chosen due to its optimal hit rate, low memory footprint, and simplicity.

#### Adaptive Replacement Cache
[ARC][arc-code] uses a queue for items that are seen once, a queue for items seen multiple times, and non-resident queues for evicted items that are being monitored. The maximum size of the queues is adjusted dynamically based on the workload patterns and effectiveness of the cache. 

The policy is simple to implement, but requires that the cache size is doubled in order to retain evicted keys. The algorithm is presented for comparison but cannot be used without a patent license agreement with IBM.

#### Low Inter-reference Recency Set
[LIRS][lirs-code] organizes blocks by their inter-reference recency (IRR) and groups entries as either having a low (LIR) or high (HIR) recency. A LIR entry is preferable to retain in the cache and evicted HIR entries may be retained as non-resident HIR entries. This allows a non-resident HIR entry to be promoted to a LIR entry shortly after a cache miss.

The policy complicated to implement and it achieves its maximum efficiency when the cache size is tripled in order to retain evicted keys.

#### Window TinyLfu
[W-TinyLfu][wtlfu-code] uses a small admission `LRU` queue that evicts to a large `LRU` queue if accepted by the `TinyLfu` admission policy. `TinyLfu` is a frequency sketch to probabilistically estimate the historic usage of an entry. The window allows the policy to have a high hit rate in when entries exhibit a high temporal, low frequency pattern which would otherwise be rejected by the admission policy. This configuration allows the cache to estimate the frequency and recency of an entry with low overhead.

This implementation uses a [4-bit CountMinSketch][freq-sketch], growing at 8 bytes per cache entry to be accurate. Unlike `ARC` and `LIRS` it does not retain non-resident keys.

#### Simulations
The eviction policies are compared against [Bélády's optimal][optimal-code] for the theoretical upper bound. A subset of the traces evaluated are described to provide a range of workloads.

##### Wikipedia
[WikiBench][wikibench] provides a trace of 10% of all user requests issued to Wikipedia. This workload follows a [Zipf distribution](https://en.wikipedia.org/wiki/Zipf%27s_law), which is the pattern that most application exhibit.

[[ https://raw.githubusercontent.com/ben-manes/caffeine/master/wiki/efficiency/wikipedia.png | height = 400px ]]

##### Glimpse
This trace is provided by the authors of the LIRS algorithm and exhibits a looping access pattern.

[[ https://raw.githubusercontent.com/ben-manes/caffeine/master/wiki/efficiency/glimpse.png | height = 400px ]]

##### Database
This trace is provided by the authors of the ARC algorithm and is described as _"a database server running at a commercial site running an ERP application on top of a commercial database."_

[[ https://raw.githubusercontent.com/ben-manes/caffeine/master/wiki/efficiency/database.png | height = 400px ]]

##### Search
This trace is provided by the authors of the ARC algorithm and is described as _"disk read accesses initiated by a large commercial search engine in response to various web search requests."_

[[ https://raw.githubusercontent.com/ben-manes/caffeine/master/wiki/efficiency/search.png | height = 400px ]]

##### OLTP
This trace is provided by the authors of the ARC algorithm and _"contains references to a CODASYL database for a one hour period."_

[[ https://raw.githubusercontent.com/ben-manes/caffeine/master/wiki/efficiency/oltp.png | height = 400px ]]

#### Conclusions
`Window TinyLfu` provides a near optimal hit rate and is competitive with `ARC` and `LIRS`. It does so while remaining simple, not requiring non-resident entries, and has a low memory footprint. The policy provides a substantial improvement to `LRU` across a variety of workloads, making it a good choice for a general purpose cache.

* [ARC: A Self-Tuning, Low Overhead Replacement Cache][arc-paper]
* [LIRS: An Efficient Low Inter-reference Recency Set Replacement Policy to Improve Buffer Cache Performance][lirs-paper]
* [TinyLFU: A Highly Efficient Cache Admission Policy][tinylfu-paper]

[arc-code]: https://github.com/ben-manes/caffeine/blob/master/simulator/src/main/java/com/github/benmanes/caffeine/cache/simulator/policy/adaptive/ArcPolicy.java
[arc-paper]: https://www.usenix.org/event/fast03/tech/full_papers/megiddo/megiddo.pdf
[lirs-code]: https://github.com/ben-manes/caffeine/blob/master/simulator/src/main/java/com/github/benmanes/caffeine/cache/simulator/policy/irr/LirsPolicy.java
[lirs-paper]: http://web.cse.ohio-state.edu/hpcs/WWW/HTML/publications/papers/TR-02-6.pdf]
[wtlfu-code]: https://github.com/ben-manes/caffeine/blob/master/simulator/src/main/java/com/github/benmanes/caffeine/cache/simulator/policy/sketch/WindowTinyLfuPolicy.java
[tinylfu-paper]: http://www.cs.technion.ac.il/~gilga/TinyLFU_PDP2014.pdf
[optimal-code]: https://github.com/ben-manes/caffeine/blob/master/simulator/src/main/java/com/github/benmanes/caffeine/cache/simulator/policy/opt/ClairvoyantPolicy.java
[freq-sketch]: https://github.com/ben-manes/caffeine/blob/master/caffeine/src/main/java/com/github/benmanes/caffeine/cache/FrequencySketch.java
[wikibench]: http://www.wikibench.eu