Development notes for pending tasks.

* Collections
  * Add combining and padding to `EliminationStack`
  * Investigate mpsc based on linked, reusable arrays
* Profile and code audit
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