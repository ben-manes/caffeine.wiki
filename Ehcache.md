
```
╔══════════════════╤══════════╤════════════╤════════════╤════════════╤═════════╗
║ Policy           │ Hit rate │ Hits       │ Misses     │ Requests   │ Time    ║
╠══════════════════╪══════════╪════════════╪════════════╪════════════╪═════════╣
║ linked.Lru       │ 36.10 %  │ 15,249,933 │ 26,993,852 │ 42,243,785 │ 4.493 s ║
╠══════════════════╪══════════╪════════════╪════════════╪════════════╪═════════╣
║ sampled.Random   │ 33.36 %  │ 14,093,695 │ 28,150,090 │ 42,243,785 │ 7.128 s ║
╠══════════════════╪══════════╪════════════╪════════════╪════════════╪═════════╣
║ product.Caffeine │ 50.43 %  │ 21,302,116 │ 20,941,669 │ 42,243,785 │ 16.18 s ║
╠══════════════════╪══════════╪════════════╪════════════╪════════════╪═════════╣
║ product.Ehcache2 │ 36.16 %  │ 15,275,313 │ 26,968,472 │ 42,243,785 │ 1.566 m ║
╠══════════════════╪══════════╪════════════╪════════════╪════════════╪═════════╣
║ product.Ehcache3 │ 33.07 %  │ 13,968,421 │ 28,275,364 │ 42,243,785 │ 4.187 m ║
╚══════════════════╧══════════╧════════════╧════════════╧════════════╧═════════╝
```

#### Evictions
A cache with a high hit rate is read heavy and writes are expensive due to mutating the data structures. As evictions will occur, a cache should try to minimize the penalty and keep it constant as the maximum size grows.  As the size of the cache grows the underlying the cost incurred by the hash table increases, as can be seen by `LinkedHashMap` and `Caffeine`. In `Ehcache`, though, the cost is prohibitively expensive by spending all of its time determining which victim to remove.

| _Maximum_ | LinkedHashMap | Caffeine | Ehcache v2 | Ehcache v3 | |
|--:|--:|--:|--:|--:|--:|
| 100 | 16,533,853 | 3,077,116 | 462,582 | 673,023 | ops/s
| 10,000 | 17,622,561 | 2,597,455 | 614,581 | 516,874 | ops/s
| 1,000,000 | 11,584,697 | 1,485,374 | 257,784 | 1,566 | ops/s
| 10,000,000 | 5,475,066 | 1,061,159 | 181,803 | 299 | ops/s
