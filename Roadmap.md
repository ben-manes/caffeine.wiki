### Current
The focus is on helping users adopt the library or port its ideas into their custom solutions. In particular that means a keen interest in,
* Fixing bugs and listening to user feedback
* Integration into popular frameworks (e.g. Spring)
* Adoption by database and search products (e.g. Cassandra, Solr)
* Advisory role for porting into other systems (e.g. Postgres, Cassandra's off-heap)

### Version 2.1
* Maintain zero weight entries in a dedicated queue
* Evaluate incremental (instead of periodic) W-TinyLFU reset
* Explore a bounded write queue to throttle writes (for synthetic tests)
* __Done:__ Remove ConcurrentLinkedStack (`@Beta` opts out of semvar)
* __Done:__ Fast path when the cache is under 50% capacity

### Future

* Internalize `SingleConsumerQueue` (no longer a public api)
* Future JDKs
  * JDK 9: Migrate usages of `sun.misc.Unsafe` to [VarHandles](http://openjdk.java.net/jeps/193)
  * JDK 10: Determine how to best leverage [Value Types](http://openjdk.java.net/jeps/169)
* Google Guava
  * Work with the Google team as they embrace JDK 8 and determine the future of Guava's Cache (deprecated?)