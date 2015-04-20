Note that these collections are currently in **Beta**. They are fully tested and supported, but the APIs and implementations have not yet been finalized.

#### ConcurrentLinkedStack
A lock-free stack that employs an elimination and combining backoff arena to reduce contention. Elimination cancels opposite operations (pushes and pops) while combinining batches similar operations (pushes). Both techniques reduce the contention on the top of the stack and together offer high performance in symmetric and asymmetric workloads. The benefit of using an arena is demonstrated by adapting this [benchmark][1] where the backoff strategy was manually disabled.

[[ https://raw.githubusercontent.com/ben-manes/caffeine/master/wiki/concurrent_linked_stack.png | height = 400px ]]

[1]: https://github.com/ben-manes/caffeine/blob/master/caffeine/src/jmh/java/com/github/benmanes/caffeine/ConcurrentLinkedStackBenchmark.java
