### Version 2.0
A major revision that includes API incompatible changes.

* RemovalListener
  * Use friendlier typed lambda syntax to chain as `(k, v, cause) -> ...`
  * RemovalNotification retained as helper, but not used in the API
* AsyncLocalCache
  * Consider extending Cache\<K, CompletableFuture\<V>> interface
    * Cache: Conflict on get(k, k -> v) with get(k, k -> future<v>)
    * LoadingCache: Conflicts on getAll returning future\<map> vs map\<k, future>
  * Add asMap() view of key -> futures
* Tracing
  * Remove deprecated methods
  * Use snake case for system properties (consistency with Typesafe Config library)

### Future

* Collections
  * [MPSC linked array queue](http://citeseerx.ist.psu.edu/viewdoc/download;jsessionid=1DDF2867D1B7ECFE894700B9178E11E6?doi=10.1.1.309.6202&rep=rep1&type=pdf) [[slides](http://www.adm.hb.se/~AGD/Presentations/CacheAwareQueue_OPODIS.pdf)]
* Simulator
  * Add traces ([wikipedia][6], [pagecounts][7])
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
[6]: http://www.wikibench.eu/?page_id=60
[7]: http://dumps.wikimedia.org/other/pagecounts-raw/