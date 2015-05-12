Development notes for pending tasks.

* Collections
  * [Lazy MPMC linked queue](http://people.csail.mit.edu/edya/publications/OptimisticFIFOQueue-journal.pdf)
  * [MPSC linked array queue](http://citeseerx.ist.psu.edu/viewdoc/download;jsessionid=1DDF2867D1B7ECFE894700B9178E11E6?doi=10.1.1.309.6202&rep=rep1&type=pdf) [[slides](http://www.adm.hb.se/~AGD/Presentations/CacheAwareQueue_OPODIS.pdf)]
* Code review
  * Add any missing guards for expiration (eligible but not evicted) on map methods
  * Add any missing guards for reference collection (eligible but not evicted) on map methods)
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