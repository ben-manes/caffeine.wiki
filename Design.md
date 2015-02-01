A brief overview of the design and optimizations.

### Access and Write order queues
Used for LRU, expire-after-read, and expire-after-write.

### Read Buffers
Avoids lock contention by delaying and batching read ordering updates to the access queue.

### Write Buffer
Avoids lock contention by not blocking to update the access and write order queues after a write occurs.

### Code generation
Minimizes cache and per-entry memory usage by generating classes with the minimum required fields.

### Relaxed reads and writes
Avoids CPU stalls due to memory barriers when reading or writing to volatile fields. A relaxed read may be safe under a lock or when skew acceptable. A relaxed write may be acceptable under a lock to piggyback on the unlock barrier or when best-effort writes are acceptable.

### Entry state transitions
An entry transitions from `alive` -> `retired` -> `dead`. These atomic transitions avoids race conditions on writes when entries are manipulated by the hash table and the page replacement policy.
