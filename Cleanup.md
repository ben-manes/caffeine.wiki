Caffeine caches do not perform cleanup and evict values "automatically" or instantly after a value expires. Instead, it performs small amounts of maintenance after write operations or occasionally after read operations if writes are rare. This maintenance is delegated to the background [Executor][executor], by default [ForkJoinPool.commonPool()][fork-join], and can be overridden via `Caffeine.executor(Executor)`.

The reason for this is as follows: if we wanted to perform cache maintenance continuously we would need to lock the data structure on every operation or create a thread. Some environments restrict the creation of threads, which would make Caffeine unusable there.

Instead, we put the choice in your hands. If your cache is high-throughput then you don't have to worry about performing cache maintenance to clean up expired entries and the like. If your cache is read and written to rarely, you may wish to create your own maintenance thread that calls `cache.cleanUp()` at regular intervals.

If you want to schedule regular cache maintenance for a cache which is only rarely operated on, just schedule the maintenance using [ScheduledExecutorService][scheduled].

[executor]: https://docs.oracle.com/javase/8/docs/api/java/util/concurrent/Executor.html
[fork-join]: https://docs.oracle.com/javase/8/docs/api/java/util/concurrent/ForkJoinPool.html
[scheduled]: http://docs.oracle.com/javase/8/docs/api/java/util/concurrent/ScheduledExecutorService.html