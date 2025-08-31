[MemoryBenchmark][benchmark]的估算基于[Java Agent for Memory Measurements][jamm]和[Java Object Layout][jol]计算运行时大小。该大小可能受JVM确定的压缩引用、对象填充等因素影响。

通过分叉Java 5的[ConcurrentHashMap][concurrenthashmap]，Guava凭借逐条目优化略占优势。当使用弱引用和软引用缓存时，这种优势尤为显著。由于装饰了Java 8的[ConcurrentHashMap][concurrenthashmap]，Caffeine必须保留额外字段才能移除被回收的条目。

Caffeine可能根据使用情况延迟初始化或动态调整其内部数据结构的大小。这减少了内存占用，仅在满足使用需求（如吞吐量）时才分配额外内存。

### 无界

|   Cache   | Baseline (MemoryMeter) | Per Entry (MemoryMeter) | Baseline (ObjectLayout) | Per Entry (ObjectLayout) |
|:---------:|:----------------------:|:-----------------------:|:-----------------------:|:-------------------------:|
| Caffeine  |       128 bytes        |   32 bytes (32 aligned)  |       200 bytes         |   32 bytes (32 aligned)  |
|   Guava   |       928 bytes        |   48 bytes (48 aligned)  |      1,120 bytes        |   48 bytes (48 aligned)  |

### 容量有界

|   Cache   | Baseline (MemoryMeter) | Per Entry (MemoryMeter) | Baseline (ObjectLayout) | Per Entry (ObjectLayout) |
|:---------:|:----------------------:|:-----------------------:|:-----------------------:|:-------------------------:|
| Caffeine  |      1,248 bytes       |   64 bytes (64 aligned)  |      1,368 bytes        |   64 bytes (64 aligned)  |
|   Guava   |      1,280 bytes       |   64 bytes (64 aligned)  |      1,528 bytes        |   64 bytes (64 aligned)  |

### 容量有界 & 根据访问时间过期

|   Cache   | Baseline (MemoryMeter) | Per Entry (MemoryMeter) | Baseline (ObjectLayout) | Per Entry (ObjectLayout) |
|:---------:|:----------------------:|:-----------------------:|:-----------------------:|:-------------------------:|
| Caffeine  |      1,280 bytes       |   72 bytes (72 aligned)  |      1,424 bytes        |   72 bytes (72 aligned)  |
|   Guava   |      1,280 bytes       |   64 bytes (64 aligned)  |      1,528 bytes        |   64 bytes (64 aligned)  |

### 容量有界 & 根据写入时间过期

|   Cache   | Baseline (MemoryMeter) | Per Entry (MemoryMeter) | Baseline (ObjectLayout) | Per Entry (ObjectLayout) |
|:---------:|:----------------------:|:-----------------------:|:-----------------------:|:-------------------------:|
| Caffeine  |      1,312 bytes       |   80 bytes (80 aligned)  |      1,456 bytes        |   80 bytes (80 aligned)  |
|   Guava   |      1,440 bytes       |   80 bytes (80 aligned)  |      1,696 bytes        |   80 bytes (80 aligned)  |

### 容量有界 & 根据写入时间刷新

|   Cache   | Baseline (MemoryMeter) | Per Entry (MemoryMeter) | Baseline (ObjectLayout) | Per Entry (ObjectLayout) |
|:---------:|:----------------------:|:-----------------------:|:-----------------------:|:-------------------------:|
| Caffeine  |      1,288 bytes       |   72 bytes (72 aligned)  |      1,432 bytes        |   72 bytes (72 aligned)  |
|   Guava   |      1,296 bytes       |   80 bytes (80 aligned)  |      1,576 bytes        |   80 bytes (80 aligned)  |

### 权重有界

|   Cache   | Baseline (MemoryMeter) | Per Entry (MemoryMeter) | Baseline (ObjectLayout) | Per Entry (ObjectLayout) |
|:---------:|:----------------------:|:-----------------------:|:-----------------------:|:-------------------------:|
| Caffeine  |      1,288 bytes       |   72 bytes (72 aligned)  |      1,336 bytes        |   72 bytes (72 aligned)  |
|   Guava   |      1,296 bytes       |   64 bytes (64 aligned)  |      1,520 bytes        |   64 bytes (64 aligned)  |

### 根据访问时间过期

|   Cache   | Baseline (MemoryMeter) | Per Entry (MemoryMeter) | Baseline (ObjectLayout) | Per Entry (ObjectLayout) |
|:---------:|:----------------------:|:-----------------------:|:-----------------------:|:-------------------------:|
| Caffeine  |      1,112 bytes       |   72 bytes (72 aligned)  |      1,256 bytes        |   72 bytes (72 aligned)  |
|   Guava   |      1,280 bytes       |   64 bytes (64 aligned)  |      1,528 bytes        |   64 bytes (64 aligned)  |

### 根据写入时间过期

|   Cache   | Baseline (MemoryMeter) | Per Entry (MemoryMeter) | Baseline (ObjectLayout) | Per Entry (ObjectLayout) |
|:---------:|:----------------------:|:-----------------------:|:-----------------------:|:-------------------------:|
| Caffeine  |      1,080 bytes       |   72 bytes (72 aligned)  |      1,248 bytes        |   72 bytes (72 aligned)  |
|   Guava   |      1,088 bytes       |   64 bytes (64 aligned)  |      1,336 bytes        |   64 bytes (64 aligned)  |

### 根据访问时间 & 写入时间过期

|   Cache   | Baseline (MemoryMeter) | Per Entry (MemoryMeter) | Baseline (ObjectLayout) | Per Entry (ObjectLayout) |
|:---------:|:----------------------:|:-----------------------:|:-----------------------:|:-------------------------:|
| Caffeine  |      1,160 bytes       |   88 bytes (88 aligned)  |      1,304 bytes        |   88 bytes (88 aligned)  |
|   Guava   |      1,440 bytes       |   80 bytes (80 aligned)  |      1,696 bytes        |   80 bytes (80 aligned)  |

### 弱引用Keys

|   Cache   | Baseline (MemoryMeter) | Per Entry (MemoryMeter) | Baseline (ObjectLayout) | Per Entry (ObjectLayout) |
|:---------:|:----------------------:|:-----------------------:|:-----------------------:|:-------------------------:|
| Caffeine  |      1,096 bytes       |   72 bytes (72 aligned)  |      1,216 bytes        |   88 bytes (88 aligned)  |
|   Guava   |      1,136 bytes       |   40 bytes (40 aligned)  |      1,400 bytes        |   56 bytes (56 aligned)  |

### 弱引用Values

|   Cache   | Baseline (MemoryMeter) | Per Entry (MemoryMeter) | Baseline (ObjectLayout) | Per Entry (ObjectLayout) |
|:---------:|:----------------------:|:-----------------------:|:-----------------------:|:-------------------------:|
| Caffeine  |      1,088 bytes       |   64 bytes (64 aligned)  |      1,208 bytes        |   80 bytes (80 aligned)  |
|   Guava   |      1,136 bytes       |   48 bytes (48 aligned)  |      1,400 bytes        |   64 bytes (64 aligned)  |

### 弱引用Keys &  Values

|   Cache   | Baseline (MemoryMeter) | Per Entry (MemoryMeter) | Baseline (ObjectLayout) | Per Entry (ObjectLayout) |
|:---------:|:----------------------:|:-----------------------:|:-----------------------:|:-------------------------:|
| Caffeine  |      1,136 bytes       |   80 bytes (80 aligned)  |      1,256 bytes        |  112 bytes (112 aligned) |
|   Guava   |      1,312 bytes       |   40 bytes (40 aligned)  |      1,504 bytes        |   72 bytes (72 aligned)  |

### 弱引用 Keys & 软引用 Values

|   Cache   | Baseline (MemoryMeter) | Per Entry (MemoryMeter) | Baseline (ObjectLayout) | Per Entry (ObjectLayout) |
|:---------:|:----------------------:|:-----------------------:|:-----------------------:|:-------------------------:|
| Caffeine  |      1,136 bytes       |   88 bytes (88 aligned)  |      1,256 bytes        |  120 bytes (120 aligned) |
|   Guava   |      1,312 bytes       |   48 bytes (48 aligned)  |      1,576 bytes        |   80 bytes (80 aligned)  |

### 软引用Values

|   Cache   | Baseline (MemoryMeter) | Per Entry (MemoryMeter) | Baseline (ObjectLayout) | Per Entry (ObjectLayout) |
|:---------:|:----------------------:|:-----------------------:|:-----------------------:|:-------------------------:|
| Caffeine  |      1,088 bytes       |   72 bytes (72 aligned)  |      1,208 bytes        |   88 bytes (88 aligned)  |
|   Guava   |      1,136 bytes       |   56 bytes (56 aligned)  |      1,400 bytes        |   72 bytes (72 aligned)  |

[benchmark]: https://github.com/ben-manes/caffeine/blob/master/caffeine/src/jmh/java/com/github/benmanes/caffeine/cache/MemoryBenchmark.java
[concurrenthashmap]: https://docs.oracle.com/javase/8/docs/api/java/util/concurrent/ConcurrentHashMap.html
[jamm]: https://github.com/jbellis/jamm
[jol]: https://github.com/openjdk/jol/tree/master/jol-core