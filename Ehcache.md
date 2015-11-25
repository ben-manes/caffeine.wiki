[Ehcache](http://www.ehcache.org/) originated over 10 years ago when Java's concurrency features were immature. At that time coarse grained locking was an acceptable strategy and good performance came from not blocking the cache when a single entry was being loaded due to an in-flight database operation. In this era the product's features and integration into popular frameworks made it a good choice to adopt.

Ehcache 3.0 claims to be a cache on "steroids" by touting the many free and commercial features. Unfortunately the actual performance of the cache has decreased despite the numerous advances that the industry has made since the first release. The latest version has reduced both the hit rate and runtime performance.

#### Simulations
When analyzing different eviction policies, Ehcache showed surprising behavior. Both versions use a sampled LRU to provide a hit rate near that of a true LRU policy. For a small cache of `512` entries, the `multi1` trace shows that the quality of the distribution sampled from was reduced.

```
╔══════════════════╤══════════╤═══════╤════════╤══════════╤══════════╗
║ Policy           │ Hit rate │ Hits  │ Misses │ Requests │ Time     ║
╠══════════════════╪══════════╪═══════╪════════╪══════════╪══════════╣
║ linked.Lru       │ 46.66 %  │ 7,400 │ 8,458  │ 15,858   │ 10.80 ms ║
╟──────────────────┼──────────┼───────┼────────┼──────────┼──────────╢
║ sampled.Random   │ 42.09 %  │ 6,675 │ 9,183  │ 15,858   │ 12.09 ms ║
╟──────────────────┼──────────┼───────┼────────┼──────────┼──────────╢
║ product.Caffeine │ 54.89 %  │ 8,704 │ 7,154  │ 15,858   │ 94.21 ms ║
╟──────────────────┼──────────┼───────┼────────┼──────────┼──────────╢
║ product.Ehcache2 │ 46.61 %  │ 7,391 │ 8,467  │ 15,858   │ 68.58 ms ║
╟──────────────────┼──────────┼───────┼────────┼──────────┼──────────╢
║ product.Ehcache3 │ 36.46 %  │ 5,782 │ 10,076 │ 15,858   │ 111.7 ms ║
╚══════════════════╧══════════╧═══════╧════════╧══════════╧══════════╝
```

As the cache size increases the impact of the sample set decreases, raising the hit rate to that of a random policy. However the execution time explodes, taking over 4 minutes on the `P8` trace with a maximum size of `65536` entries. In comparison, a `LinkedHashMap` LRU cache takes only 4.5 seconds and provides a higher hit rate.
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

As the cache size increases so does the time spent finding random entries to sample from. The iteration of the entries becomes a visible bottleneck, as indicated in the JMH [benchmark](https://github.com/ben-manes/caffeine/blob/master/caffeine/src/jmh/java/com/github/benmanes/caffeine/cache/EvictionBenchmark.java) below. For all caches eviction is an expensive operation and a concurrent cache might favor increasing that penalty to favor reads. However, care is still required to avoid the cost of eviction from becoming prohibitively expensive.

```
╔══════════════════╤════════════╤════════════╤════════════╤════════════╗
║ cache-size-ops/s │     100    │   10,000   │ 1,000,000  │ 10,000,000 ║
╠══════════════════╪════════════╪════════════╪════════════╪════════════╣
║ LinkedHashMap    │ 16,533,853 │ 17,622,561 │ 11,584,697 │    673,023 ║
╠══════════════════╪════════════╪════════════╪════════════╪════════════╣
║ Caffeine         │  3,077,116 │  2,597,455 │  1,485,374 │    516,874 ║
╠══════════════════╪════════════╪════════════╪════════════╪════════════╣
║ Ehcache 2.10     │    462,582 │    614,581 │    257,784 │      1,566 ║
╠══════════════════╪════════════╪════════════╪════════════╪════════════╣
║ Ehcache 3.0m4    │    673,023 │    516,874 │    181,803 │        299 ║
╚══════════════════╧════════════╧════════════╧════════════╧════════════╝
````

#### Benchmarks
... concurrency ...