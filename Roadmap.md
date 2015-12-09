### Version 2.1
* Maintain zero weight entries in a dedicated queue
* Understand why fastpath (disabled) was slower when enabled
* Profile JCache extension (has not been optimized)

### Future

* Collections
  * [MPSC linked array queue](http://citeseerx.ist.psu.edu/viewdoc/download;jsessionid=1DDF2867D1B7ECFE894700B9178E11E6?doi=10.1.1.309.6202&rep=rep1&type=pdf) [[slides](http://www.adm.hb.se/~AGD/Presentations/CacheAwareQueue_OPODIS.pdf)]
  * Review ConcurrentLinkedStack for promotion out of Beta status