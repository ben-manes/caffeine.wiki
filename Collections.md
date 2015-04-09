Caffeine provides a specialized concurrent collections that are less applicable than [java.util.concurrent][1].

Note that these collections are currently in **Beta**. They are fully tested and supported, but the APIs and implementations have not yet been finalized.

#### EliminationStack
A lock-free stack that employs an elimination backoff arena to cancel operations with reverse semantics.

#### SingleConsumerQueue
A lock-free queue that supports concurrent producers and is restricted to a single consumer. This implementation employs a combining backoff arena, the inverse of elimination, to reduce contention caused by multiple producers. The benefit of using an arena is demonstrated by adapting this [benchmark][2] where the backoff strategy was manually disabled.

[[ https://raw.githubusercontent.com/ben-manes/caffeine/master/wiki/single_consumer_queue.png | height = 400px ]]

[1]: http://docs.oracle.com/javase/8/docs/api/java/util/concurrent/package-summary.html
[2]: https://github.com/ben-manes/caffeine/blob/master/caffeine/src/jmh/java/com/github/benmanes/caffeine/SingleConsumerQueueBenchmark.java