[MemoryBenchmark][benchmark] estimates are performed using [Java Agent for Memory Measurements][jamm] and [Java Object Layout][jol] to calculate the runtime size. The size may be affected by compressed references, object padding, etc. as determined by the JVM.

By forking Java 5's [ConcurrentHashMap][concurrenthashmap], Guava has a slight advantage with per-entry optimizations. This is especially evident when weak and soft reference caching is used. Caffeine must retain additional fields to remove a collected entry due to decorating a Java 8 [ConcurrentHashMap][concurrenthashmap].

Caffeine may lazily initialize or dynamically resize its internal data structures based on usage. This reduces the footprint in favor of using additional memory only as required to meet usage demands (e.g. throughput).

### Unbounded

<table>
  <tr>
    <th rowspan="2">Cache</th>
    <th colspan="2">MemoryMeter</th>
    <th colspan="2">ObjectLayout</th>
  </tr>
  <tr>
    <th><em>Baseline</em></th>
    <th><em>Per Entry</em></th>
    <th><em>Baseline</em></th>
    <th><em>Per Entry</em></th>
  </tr>
  <tr>
    <td>Caffeine</td>
    <td align="right">128 bytes</td>
    <td align="right">32 bytes</td>
    <td align="right">200 bytes</td>
    <td align="right">32 bytes</td>
  </tr>
  <tr>
    <td>Guava</td>
    <td align="right">928 bytes</td>
    <td align="right">48 bytes</td>
    <td align="right">1,120 bytes</td>
    <td align="right">48 bytes</td>
  </tr>
</table>

### Maximum Size

<table>
  <tr>
    <th rowspan="2">Cache</th>
    <th colspan="2">MemoryMeter</th>
    <th colspan="2">ObjectLayout</th>
  </tr>
  <tr>
    <th><em>Baseline</em></th>
    <th><em>Per Entry</em></th>
    <th><em>Baseline</em></th>
    <th><em>Per Entry</em></th>
  </tr>
  <tr>
    <td>Caffeine</td>
    <td align="right">1,296 bytes</td>
    <td align="right">64 bytes</td>
    <td align="right">1,368 bytes</td>
    <td align="right">64 bytes</td>
  </tr>
  <tr>
    <td>Guava</td>
    <td align="right">1,280 bytes</td>
    <td align="right">64 bytes</td>
    <td align="right">1,528 bytes</td>
    <td align="right">64 bytes</td>
  </tr>
</table>

### Maximum Size & Expire after Access

<table>
  <tr>
    <th rowspan="2">Cache</th>
    <th colspan="2">MemoryMeter</th>
    <th colspan="2">ObjectLayout</th>
  </tr>
  <tr>
    <th><em>Baseline</em></th>
    <th><em>Per Entry</em></th>
    <th><em>Baseline</em></th>
    <th><em>Per Entry</em></th>
  </tr>
  <tr>
    <td>Caffeine</td>
    <td align="right">1,328 bytes</td>
    <td align="right">72 bytes</td>
    <td align="right">1,424 bytes</td>
    <td align="right">72 bytes</td>
  </tr>
  <tr>
    <td>Guava</td>
    <td align="right">1,280 bytes</td>
    <td align="right">64 bytes</td>
    <td align="right">1,528 bytes</td>
    <td align="right">64 bytes</td>
  </tr>
</table>

### Maximum Size & Expire after Write

<table>
  <tr>
    <th rowspan="2">Cache</th>
    <th colspan="2">MemoryMeter</th>
    <th colspan="2">ObjectLayout</th>
  </tr>
  <tr>
    <th><em>Baseline</em></th>
    <th><em>Per Entry</em></th>
    <th><em>Baseline</em></th>
    <th><em>Per Entry</em></th>
  </tr>
  <tr>
    <td>Caffeine</td>
    <td align="right">1,360 bytes</td>
    <td align="right">80 bytes</td>
    <td align="right">1,456 bytes</td>
    <td align="right">80 bytes</td>
  </tr>
  <tr>
    <td>Guava</td>
    <td align="right">1,440 bytes</td>
    <td align="right">80 bytes</td>
    <td align="right">1,696 bytes</td>
    <td align="right">80 bytes</td>
  </tr>
</table>

### Maximum Size & Refresh after Write

<table>
  <tr>
    <th rowspan="2">Cache</th>
    <th colspan="2">MemoryMeter</th>
    <th colspan="2">ObjectLayout</th>
  </tr>
  <tr>
    <th><em>Baseline</em></th>
    <th><em>Per Entry</em></th>
    <th><em>Baseline</em></th>
    <th><em>Per Entry</em></th>
  </tr>
  <tr>
    <td>Caffeine</td>
    <td align="right">1,336 bytes</td>
    <td align="right">72 bytes</td>
    <td align="right">1,432 bytes</td>
    <td align="right">72 bytes</td>
  </tr>
  <tr>
    <td>Guava</td>
    <td align="right">1,296 bytes</td>
    <td align="right">80 bytes</td>
    <td align="right">1,576 bytes</td>
    <td align="right">80 bytes</td>
  </tr>
</table>

### Maximum Weight

<table>
  <tr>
    <th rowspan="2">Cache</th>
    <th colspan="2">MemoryMeter</th>
    <th colspan="2">ObjectLayout</th>
  </tr>
  <tr>
    <th><em>Baseline</em></th>
    <th><em>Per Entry</em></th>
    <th><em>Baseline</em></th>
    <th><em>Per Entry</em></th>
  </tr>
  <tr>
    <td>Caffeine</td>
    <td align="right">1,336 bytes</td>
    <td align="right">72 bytes</td>
    <td align="right">1,336 bytes</td>
    <td align="right">72 bytes</td>
  </tr>
  <tr>
    <td>Guava</td>
    <td align="right">1,296 bytes</td>
    <td align="right">64 bytes</td>
    <td align="right">1,520 bytes</td>
    <td align="right">64 bytes</td>
  </tr>
</table>

### Expire after Access

<table>
  <tr>
    <th rowspan="2">Cache</th>
    <th colspan="2">MemoryMeter</th>
    <th colspan="2">ObjectLayout</th>
  </tr>
  <tr>
    <th><em>Baseline</em></th>
    <th><em>Per Entry</em></th>
    <th><em>Baseline</em></th>
    <th><em>Per Entry</em></th>
  </tr>
  <tr>
    <td>Caffeine</td>
    <td align="right">1,160 bytes</td>
    <td align="right">72 bytes</td>
    <td align="right">1,256 bytes</td>
    <td align="right">72 bytes</td>
  </tr>
  <tr>
    <td>Guava</td>
    <td align="right">1,280 bytes</td>
    <td align="right">64 bytes</td>
    <td align="right">1,528 bytes</td>
    <td align="right">64 bytes</td>
  </tr>
</table>

### Expire after Write

<table>
  <tr>
    <th rowspan="2">Cache</th>
    <th colspan="2">MemoryMeter</th>
    <th colspan="2">ObjectLayout</th>
  </tr>
  <tr>
    <th><em>Baseline</em></th>
    <th><em>Per Entry</em></th>
    <th><em>Baseline</em></th>
    <th><em>Per Entry</em></th>
  </tr>
  <tr>
    <td>Caffeine</td>
    <td align="right">1,128 bytes</td>
    <td align="right">72 bytes</td>
    <td align="right">1,248 bytes</td>
    <td align="right">72 bytes</td>
  </tr>
  <tr>
    <td>Guava</td>
    <td align="right">1,088 bytes</td>
    <td align="right">64 bytes</td>
    <td align="right">1,336 bytes</td>
    <td align="right">64 bytes</td>
  </tr>
</table>

### Expire after Access & after Write

<table>
  <tr>
    <th rowspan="2">Cache</th>
    <th colspan="2">MemoryMeter</th>
    <th colspan="2">ObjectLayout</th>
  </tr>
  <tr>
    <th><em>Baseline</em></th>
    <th><em>Per Entry</em></th>
    <th><em>Baseline</em></th>
    <th><em>Per Entry</em></th>
  </tr>
  <tr>
    <td>Caffeine</td>
    <td align="right">1,208 bytes</td>
    <td align="right">88 bytes</td>
    <td align="right">1,304 bytes</td>
    <td align="right">88 bytes</td>
  </tr>
  <tr>
    <td>Guava</td>
    <td align="right">1,440 bytes</td>
    <td align="right">80 bytes</td>
    <td align="right">1,696 bytes</td>
    <td align="right">80 bytes</td>
  </tr>
</table>

### Weak Keys

<table>
  <tr>
    <th rowspan="2">Cache</th>
    <th colspan="2">MemoryMeter</th>
    <th colspan="2">ObjectLayout</th>
  </tr>
  <tr>
    <th><em>Baseline</em></th>
    <th><em>Per Entry</em></th>
    <th><em>Baseline</em></th>
    <th><em>Per Entry</em></th>
  </tr>
  <tr>
    <td>Caffeine</td>
    <td align="right">1,144 bytes</td>
    <td align="right">88 bytes</td>
    <td align="right">1,216 bytes</td>
    <td align="right">88 bytes</td>
  </tr>
  <tr>
    <td>Guava</td>
    <td align="right">1,136 bytes</td>
    <td align="right">56 bytes</td>
    <td align="right">1,400 bytes</td>
    <td align="right">56 bytes</td>
  </tr>
</table>

### Weak Values

<table>
  <tr>
    <th rowspan="2">Cache</th>
    <th colspan="2">MemoryMeter</th>
    <th colspan="2">ObjectLayout</th>
  </tr>
  <tr>
    <th><em>Baseline</em></th>
    <th><em>Per Entry</em></th>
    <th><em>Baseline</em></th>
    <th><em>Per Entry</em></th>
  </tr>
  <tr>
    <td>Caffeine</td>
    <td align="right">1,136 bytes</td>
    <td align="right">80 bytes</td>
    <td align="right">1,208 bytes</td>
    <td align="right">80 bytes</td>
  </tr>
  <tr>
    <td>Guava</td>
    <td align="right">1,136 bytes</td>
    <td align="right">64 bytes</td>
    <td align="right">1,400 bytes</td>
    <td align="right">64 bytes</td>
  </tr>
</table>

### Weak Keys & Weak Values

<table>
  <tr>
    <th rowspan="2">Cache</th>
    <th colspan="2">MemoryMeter</th>
    <th colspan="2">ObjectLayout</th>
  </tr>
  <tr>
    <th><em>Baseline</em></th>
    <th><em>Per Entry</em></th>
    <th><em>Baseline</em></th>
    <th><em>Per Entry</em></th>
  </tr>
  <tr>
    <td>Caffeine</td>
    <td align="right">1,184 bytes</td>
    <td align="right">112 bytes</td>
    <td align="right">1,256 bytes</td>
    <td align="right">112 bytes</td>
  </tr>
  <tr>
    <td>Guava</td>
    <td align="right">1,312 bytes</td>
    <td align="right">72 bytes</td>
    <td align="right">1,504 bytes</td>
    <td align="right">72 bytes</td>
  </tr>
</table>

### Weak Keys & Soft Values

<table>
  <tr>
    <th rowspan="2">Cache</th>
    <th colspan="2">MemoryMeter</th>
    <th colspan="2">ObjectLayout</th>
  </tr>
  <tr>
    <th><em>Baseline</em></th>
    <th><em>Per Entry</em></th>
    <th><em>Baseline</em></th>
    <th><em>Per Entry</em></th>
  </tr>
  <tr>
    <td>Caffeine</td>
    <td align="right">1,184 bytes</td>
    <td align="right">120 bytes</td>
    <td align="right">1,256 bytes</td>
    <td align="right">120 bytes</td>
  </tr>
  <tr>
    <td>Guava</td>
    <td align="right">1,312 bytes</td>
    <td align="right">80 bytes</td>
    <td align="right">1,576 bytes</td>
    <td align="right">80 bytes</td>
  </tr>
</table>

### Soft Values

<table>
  <tr>
    <th rowspan="2">Cache</th>
    <th colspan="2">MemoryMeter</th>
    <th colspan="2">ObjectLayout</th>
  </tr>
  <tr>
    <th><em>Baseline</em></th>
    <th><em>Per Entry</em></th>
    <th><em>Baseline</em></th>
    <th><em>Per Entry</em></th>
  </tr>
  <tr>
    <td>Caffeine</td>
    <td align="right">1,136 bytes</td>
    <td align="right">88 bytes</td>
    <td align="right">1,208 bytes</td>
    <td align="right">88 bytes</td>
  </tr>
  <tr>
    <td>Guava</td>
    <td align="right">1,136 bytes</td>
    <td align="right">72 bytes</td>
    <td align="right">1,400 bytes</td>
    <td align="right">72 bytes</td>
  </tr>
</table>

[benchmark]: https://github.com/ben-manes/caffeine/blob/master/caffeine/src/jmh/java/com/github/benmanes/caffeine/cache/MemoryBenchmark.java
[concurrenthashmap]: https://docs.oracle.com/javase/8/docs/api/java/util/concurrent/ConcurrentHashMap.html
[jamm]: https://github.com/jbellis/jamm
[jol]: https://github.com/openjdk/jol/tree/master/jol-core