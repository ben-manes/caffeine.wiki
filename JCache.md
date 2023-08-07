JSR-107 JCache is a standardized caching API for Java 6 compatible that became inactive after it was rejected by both JEE and Jarkata. Caffeine provides a local in-memory implementation that is configured using [Typesafe's Config][config] library. See the [reference.conf][conf] for more details. A [FactoryCreator][creator] may be configured to delegate instantiation to a dependency injection framework. Hibernate users may refer to this [example](https://github.com/ben-manes/caffeine/tree/master/examples/hibernate) to configure Caffeine as the second-level cache.

### Annotation support
Be weary of anonymous caches, which are created using the specification's defaults settings. This means a cache that never expires and stores by value (serialization).

#### Spring
See the Spring [documentation][spring-jcache].

Prefer using [Spring Cache][spring-cache], which includes support for Caffeine as of Spring Framework 4.3 and Spring Boot 1.4.

#### Guice
The JSR provides an integration module that delegates to the JCache provider. Note that this requires `javax.inject`, which is [no longer supported](https://github.com/google/guice/wiki/Guice700#jee-jakarta-transition) as of Guice 7.0.

```gradle
implementation 'org.jsr107.ri:cache-annotations-ri-guice:1.1.0'
```

```java
Injector injector = Guice.createInjector(new CacheAnnotationsModule());
```

#### CDI
The JSR provides an extension that delegates to the JCache provider. Note that this requires `javax.inject` which may no longer be supported by your resolver.

```gradle
implementation 'org.jsr107.ri:cache-annotations-ri-cdi:1.1.0'
```

[config]: https://github.com/typesafehub/config
[conf]: https://github.com/ben-manes/caffeine/blob/master/jcache/src/main/resources/reference.conf
[expiry]: http://static.javadoc.io/javax.cache/cache-api/1.0.0/javax/cache/expiry/ExpiryPolicy.html
[resolver]: https://github.com/jsr107/RI/blob/master/cache-annotations-ri/cache-annotations-ri-common/src/main/java/org/jsr107/ri/annotations/DefaultCacheResolverFactory.java#L73
[caffeine-config]: https://github.com/ben-manes/caffeine/blob/master/jcache/src/main/java/com/github/benmanes/caffeine/jcache/configuration/TypesafeConfigurator.java#L59
[spring-jcache]: https://spring.io/blog/2014/04/14/cache-abstraction-jcache-jsr-107-annotations-support
[spring-cache]: http://docs.spring.io/spring/docs/current/spring-framework-reference/html/cache.html
[creator]: https://github.com/ben-manes/caffeine/blob/a95ae264b0efff0519f3a6fab759b18a8fb7909a/jcache/src/main/java/com/github/benmanes/caffeine/jcache/configuration/TypesafeConfigurator.java#L108-L117