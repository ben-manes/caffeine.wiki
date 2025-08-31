[MemoryBenchmark][benchmark]的估算基于[Java Agent for Memory Measurements][jamm]和[Java Object Layout][jol]计算运行时大小。该大小可能受JVM确定的压缩引用、对象填充等因素影响。

通过分叉Java 5的[ConcurrentHashMap][concurrenthashmap]，Guava凭借逐条目优化略占优势。当使用弱引用和软引用缓存时，这种优势尤为显著。由于装饰了Java 8的[ConcurrentHashMap][concurrenthashmap]，Caffeine必须保留额外字段才能移除被回收的条目。

Caffeine可能根据使用情况延迟初始化或动态调整其内部数据结构的大小。这减少了内存占用，仅在满足使用需求（如吞吐量）时才分配额外内存。

### 无界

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

### 容量有界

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

### 容量有界 & 根据访问时间过期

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

### 容量有界 & 根据写入时间过期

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

### 容量有界 & 根据写入时间刷新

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

### 权重有界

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

### 根据访问时间过期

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

### 根据写入时间过期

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

### 根据访问时间 & 写入时间过期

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

### 弱引用Keys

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

### 弱引用Values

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

### 弱引用Keys &  Values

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

### 弱引用 Keys & 软引用 Values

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

### 软引用Values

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