### For Users
The simulator allows for experimenting with different cache configurations to determine the best balance between the size and hit rate. [Tracing](Tracing) is required to capture a snapshot of the application's cache activity.

### For Developers
The simulator includes a family of eviction policies and distribution generators. As each policy is a decision of trade-offs, the simulator allows developers to determine which policy is best for their usage scenario. A general purpose cache, like the one provided by Caffeine, should evaluate policies that improve upon LRU. Specialized application-specific caches, such as off-heap, can utilize this infrastructure as well.

### Usage
The simulator is implemented using [Akka][akka] where each policy is an actor. The default [configuration][config] can be overridden by system properties or an `application.conf` file. It can be run locally using,

```gradle
# Run a simulation against a local trace file
gradlew simulator:run -Dcaffeine.simulator.source=file -Dcaffeine.simulator.file.path=trace.log

# Run a simulation against a generated data set
gradlew simulator:run -Dcaffeine.simulator.source=synthetic -Dcaffeine.simulator.synthetic.size=1000
```

A report can be printed to the console or file and displays the hit rate of the eviction policies that were evaluated. For example,

```
╔═════════════════════════════╤══════════╤══════════╤═══════════╤══════════╗
║ Policy                      │ Hit rate │ Requests │ Evictions │ Time     ║
╠═════════════════════════════╪══════════╪══════════╪═══════════╪══════════╣
║ linked.Clock                │ 36.81 %  │ 26,311   │ 16,125    │ 188.0 ms ║
╟─────────────────────────────┼──────────┼──────────┼───────────┼──────────╢
║ linked.Fifo                 │ 28.85 %  │ 26,311   │ 18,219    │ 191.4 ms ║
╟─────────────────────────────┼──────────┼──────────┼───────────┼──────────╢
║ linked.Lru                  │ 35.98 %  │ 26,311   │ 16,345    │ 115.4 ms ║
╟─────────────────────────────┼──────────┼──────────┼───────────┼──────────╢
║ opt.Clairvoyant             │ 53.62 %  │ 26,311   │ 11,703    │ 273.5 ms ║
╟─────────────────────────────┼──────────┼──────────┼───────────┼──────────╢
║ two-queue.TwoQueue          │ 37.53 %  │ 26,311   │ 15,299    │ 102.0 ms ║
╚═════════════════════════════╧══════════╧══════════╧═══════════╧══════════╝
```

[akka]: http://akka.io
[config]: https://github.com/ben-manes/caffeine/blob/master/simulator/src/main/resources/reference.conf