Development notes for pending tasks.

###  Version 2.0 ###

* RemovalListener
  * Delete `RemovalNotification` from public API
    * Instead use the friendlier lambda syntax of `(k, v, cause) -> ...`
  * Ensure all notifications are published after the computation completes
    * `BoundedLocalCache` appears to publish early
* AsyncLocalCache
  * Add `asMap()` view

###  Needs Code Review ###

* Expired entries (eligible but not evicted)
  * Do all map methods screen and behave as if no entry exists?
  * Are the statistics recorded as a miss?
* Reference collected values (eligible but not evicted)
  * Do all map methods screen and behave as if no entry exists?
  * Are the statistics recorded as a miss?
* Removal listener notification
  * Is the listener notified **after** the operation completes?
  * Is the listener sent the correct notification?

### Future ###

* Collections
  * [Lazy MPMC linked queue](http://people.csail.mit.edu/edya/publications/OptimisticFIFOQueue-journal.pdf)
  * [MPSC linked array queue](http://citeseerx.ist.psu.edu/viewdoc/download;jsessionid=1DDF2867D1B7ECFE894700B9178E11E6?doi=10.1.1.309.6202&rep=rep1&type=pdf) [[slides](http://www.adm.hb.se/~AGD/Presentations/CacheAwareQueue_OPODIS.pdf)]
* Simulator
  * Add weight and expiration support
  * Advanced eviction policies
    * [2Q][1] and [OpenBSD's adaption][2]
    * [LIRS][3]
    * [Clock-Pro][4]
    * [TinyLFU][5]

[1]: http://www.vldb.org/conf/1994/P439.PDF
[2]: http://www.tedunangst.com/flak/post/2Q-buffer-cache-algorithm
[3]: http://web.cse.ohio-state.edu/hpcs/WWW/HTML/publications/abs02-6.html
[4]: http://web.cse.ohio-state.edu/~zhang/clockpro-usenix-05.html
[5]: http://www.cs.technion.ac.il/~gilga/TinyLFU_PDP2014.pdf