### For Users
The simulator allows for experimenting with different cache configurations to determine the best balance between the size and hit rate. [Tracing](Tracing) is required to capture a snapshot of the application's cache activity.

### For Developers
The simulator includes a family of eviction policies and distribution generators. As each policy is a decision of trade-offs, the simulator allows developers to determine which policy is best for their usage scenario. A general purpose cache, like the one provided by Caffeine, should evaluate policies that improve upon LRU. Specialized application-specific caches, such as off-heap, can utilize this infrastructure as well.

### Usage
The simulator is implemented using [Akka][1] where each policy is an actor. The default [configuration][2] can be overridden by system properties or an `application.conf` file. It can be run locally using,

```gradle
# Run a simulation against a local trace file
gradlew simulator:run -Dcaffeine.simulator.source=file -Dcaffeine.simulator.file.path=trace.log

# Run a simulation against a generated data set
gradlew simulator:run -Dcaffeine.simulator.source=synthetic -Dcaffeine.simulator.synthetic.size=1000
```

[1]: http://akka.io
[2]: https://github.com/ben-manes/caffeine/blob/master/simulator/src/main/resources/reference.conf