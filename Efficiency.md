__Work in Progress__
***

`Least Recently Used` is a popular eviction policy due to its simplicity and good hit rate in common scenarios. However, in typical workloads LRU is not optimal and has a poor hit rate in cases like full scans. The following sections compare the best alternatives after an extensive evaluation. For brevity only the top three performing O(1) eviction policies are discussed. This excludes `Clock` based policies that trade O(n) worst case time complexity in order to be more amenable to concurrent implementations.

For Caffeine 2.0 the `Window TinyLfu` policy was chosen due to its optimal hit rate, low memory footprint, and simplicity.

#### Adaptive Replacement Cache
[ARC][arc-code]...

#### Low Inter-reference Recency Set
[LIRS][lirs-code]...

#### Window TinyLfu
[W-TinyLfu][wtlfu-code]...

#### Simulations
The eviction policies are compared against [Bélády's optimal][optimal-code] for the theoretical upper bound. A subset of the traces evaluated are described to provide a range of workloads.

##### Wikipedia
[WikiBench][wikibench] provides a trace of 10% of all user requests issued to Wikipedia. This workload follows a [Zipf distribution](https://en.wikipedia.org/wiki/Zipf%27s_law), which is the pattern that most application exhibit.

...

##### Glimpse
This trace is provided by the authors of the LIRS algorithm and exhibits a looping access pattern.

...

##### GZip
This trace is provided by UCSD CS-240a demonstrates a program access exhibiting high time locality and low frequency. 

...

For tiny caches Window TinyLfu mimics an LFU policy because the window is too small capture the highly temporal, low frequent entries. As the size increases, the window becomes large that the policy has an optimal hit rate. By requiring that the window is at least 1 the policy is able to perform optimally in this workload. The original TinyLfu policy is included to show the value of the window.

##### Database
This trace is provided by the authors of the ARC algorithm and is described as "a database server running at a commercial site running an ERP application on top of a commercial database."

...

##### OLTP
This trace is provided by the authors of the ARC algorithm and "contains references to a CODASYL database for a one hour period."

...

#### Conclusions


[arc-code]: https://github.com/ben-manes/caffeine/blob/master/simulator/src/main/java/com/github/benmanes/caffeine/cache/simulator/policy/adaptive/ArcPolicy.java
[lirs-code]: https://github.com/ben-manes/caffeine/blob/master/simulator/src/main/java/com/github/benmanes/caffeine/cache/simulator/policy/irr/LirsPolicy.java
[wtlfu-code]: https://github.com/ben-manes/caffeine/blob/master/simulator/src/main/java/com/github/benmanes/caffeine/cache/simulator/policy/two_queue/EdenQueuePolicy.java
[optimal-code]: https://github.com/ben-manes/caffeine/blob/master/simulator/src/main/java/com/github/benmanes/caffeine/cache/simulator/policy/opt/ClairvoyantPolicy.java
[wikibench]: http://www.wikibench.eu