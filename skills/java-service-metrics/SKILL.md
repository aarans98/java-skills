---
name: java-service-metrics
description: Metrics rules for this Java Javalin service - StatsD and Prometheus setup, InstrumentationService, HTTP metrics filter, circuit breaker metrics, and AspectJ annotation tracking for external calls. Use when adding or changing metrics.
---

# Java Service Metrics

Metrics go through `InstrumentationService`.
Base package in examples: `com.example.service`.

Read `java-service-errors-and-logging` for error and logging rules.
Read `java-service-external-calls` for the external calls being measured.

---

## 1. Metrics

Two systems run side by side:
- **StatsD** (`com.timgroup.statsd.StatsDClient`) for counters and timers that go to the metrics agent.
- **Micrometer + Prometheus** for JVM metrics and the `/actuator/prometheus` scrape endpoint.

### Naming

| Kind | Pattern | Example |
|---|---|---|
| Counter (request) | `http.requests.total` | total per route |
| Counter (outcome) | `http.requests.success` / `.failure` | with `status_code` tag |
| Timer | `http.requests.resp_time_ms` | per route + method + status |
| External call | `external_service_latency` | tags `external_service`, `external_method` |
| Domain event | `<domain>_<event>_<outcome>` | `kafka_analytics_success` |

Tags are `key:value` strings. Keep cardinality low: route templates, not raw paths. Never tag with user ids.

### Constants

```java
public final class MetricConstants {

    private MetricConstants() {
    }

    public static final String ITEM_API_SUCCESS = "external.item_api_success";
    public static final String ITEM_API_FAILURE = "external.item_api_failure";
    public static final String KAFKA_PUBLISH_SUCCESS = "kafka_publish_success";
    public static final String KAFKA_PUBLISH_FAILURE = "kafka_publish_failure";
    public static final String REDIS_EXCEPTION_COUNTER = "redis.connection.exception.error";
}
```

### InstrumentationService (single metrics entry point)

Other classes call `InstrumentationService`, never `StatsDClient` directly.
That keeps tag names in one place.

```java
public record InstrumentationService(StatsDClient statsDClient, String appName) {

    private static final String SERVICE_TAG = "service:%s";
    private static final String METHOD_TAG = "method:%s";
    private static final String URI_TAG = "uri:%s";
    private static final String STATUS_TAG = "status_code:%s";
    private static final String ERROR_CODE_TAG = "error_code:%s";
    private static final String EXTERNAL_SERVICE_TAG = "external_service:%s";
    private static final String EXTERNAL_METHOD_TAG = "external_method:%s";

    public void incrementRequestCounter(String httpMethod, String uri) {
        statsDClient.increment("http.requests.total",
                SERVICE_TAG.formatted(appName), METHOD_TAG.formatted(httpMethod), URI_TAG.formatted(uri));
    }

    public void incrementFailureCounter(String httpMethod, String uri, int status, String errorCode) {
        statsDClient.increment("http.requests.failure",
                SERVICE_TAG.formatted(appName), METHOD_TAG.formatted(httpMethod),
                URI_TAG.formatted(uri), STATUS_TAG.formatted(status), ERROR_CODE_TAG.formatted(errorCode));
    }

    public void trackResponseTime(String httpMethod, long ms, String uri, int status) {
        statsDClient.recordExecutionTime("http.requests.resp_time_ms", ms,
                SERVICE_TAG.formatted(appName), METHOD_TAG.formatted(httpMethod),
                URI_TAG.formatted(uri), STATUS_TAG.formatted(status));
    }

    public void incrementExternalSuccessCounter(String metric, String method) {
        statsDClient.increment(metric, SERVICE_TAG.formatted(appName), METHOD_TAG.formatted(method));
    }

    public void incrementExternalFailureCounter(String metric, String method, String errorCode) {
        statsDClient.increment(metric, SERVICE_TAG.formatted(appName),
                METHOD_TAG.formatted(method), ERROR_CODE_TAG.formatted(errorCode));
    }

    public void recordExternalLatency(String externalService, String method, long ms) {
        statsDClient.time("external_service_latency", ms,
                EXTERNAL_SERVICE_TAG.formatted(externalService), EXTERNAL_METHOD_TAG.formatted(method));
    }

    public void increment(String metric, String... tags) {
        statsDClient.increment(metric, tags);
    }
}
```

### HTTP metrics filter

`HttpMetricsService.trace(route)` wraps each route. It counts the request, times it, and records failures, including `HaltException` from interceptors.

```java
public Route trace(Route route) {
    return (request, response) -> {
        StopWatch watch = StopWatch.createStarted();
        String uri = RequestHelper.getUriFragment(request);
        String method = request.requestMethod();
        request.attribute(MATCHED_PATH_ATTR, uri);
        instrumentationService.incrementRequestCounter(method, uri);
        try {
            return route.handle(request, response);
        } catch (HaltException e) {
            trackFailure(uri, method, e.statusCode(), e.body());
            throw e;
        } finally {
            watch.stop();
            instrumentationService.trackResponseTime(method, watch.getTime(TimeUnit.MILLISECONDS), uri, response.status());
        }
    };
}
```

Wire it in `Server.start()` for every business route (see scaffold skill).

### Prometheus endpoint

Registry setup happens in a factory (`MetricsFactory`):

```java
public static PrometheusMeterRegistry buildPrometheusMeterRegistry(AppConfig config, String appName) {
    PrometheusMeterRegistry registry = new PrometheusMeterRegistry(PrometheusConfig.DEFAULT);
    registry.config().commonTags(
            "env", config.getString("APP_ENVIRONMENT"),
            "service", config.getString("APP_NAME", appName),
            "app_pod_id", config.getString("APP_NODE_ID"));
    Metrics.addRegistry(registry);
    new JvmMemoryMetrics().bindTo(registry);
    new JvmGcMetrics().bindTo(registry);
    new JvmThreadMetrics().bindTo(registry);
    new ProcessorMetrics().bindTo(registry);
    return registry;
}
```

Expose it in `Server`:

```java
get("/actuator/prometheus", (request, response) -> {
    response.type("text/plain; version=0.0.4; charset=utf-8");
    response.header("Cache-Control", "no-store, max-age=0");
    return prometheusMeterRegistry.scrape();
}, Object::toString);
```

### Circuit breaker metrics

Resilience4j circuit breakers bind to the global Micrometer registry in `CircuitBreakerFactory`. Every breaker gets a name = upstream name. Config keys are `<PREFIX>_CIRCUIT_BREAKER_*`.

---

## 2. Annotation-driven tracking (AspectJ)

Use an annotation when the same metric applies to many methods. Use `InstrumentationService` for one-off metrics.

Annotation:

```java
@Target(ElementType.METHOD)
@Retention(RetentionPolicy.RUNTIME)
public @interface TrackExternalCall {
    String serviceName();
    String methodName() default "";
}
```

Aspect:

```java
@Aspect
public class TrackExternalCallAspect {

    private static volatile InstrumentationService instrumentationService;

    public static synchronized void setInstrumentationService(InstrumentationService service) {
        instrumentationService = service;
    }

    @Around("@annotation(trackExternalCall)")
    public Object track(ProceedingJoinPoint joinPoint, TrackExternalCall trackExternalCall) throws Throwable {
        InstrumentationService service = instrumentationService;
        if (service == null) {
            return joinPoint.proceed();
        }
        long start = System.nanoTime();
        try {
            return joinPoint.proceed();
        } finally {
            long ms = TimeUnit.NANOSECONDS.toMillis(System.nanoTime() - start);
            UpstreamMdc.logUpstreamLatency(ms, trackExternalCall.serviceName());
            String method = trackExternalCall.methodName().isEmpty()
                    ? ((MethodSignature) joinPoint.getSignature()).getMethod().getName()
                    : trackExternalCall.methodName();
            service.recordExternalLatency(trackExternalCall.serviceName(), method, ms);
        }
    }
}
```

Usage:

```java
@TrackExternalCall(serviceName = "item_api", methodName = "search")
public Result<ItemSearchResponse> search(ItemSearchRequest request) { ... }
```

Rules:
- Aspects are static-configured. The factory calls `setInstrumentationService(...)` once at startup.
- Weaving is compile-time through the AspectJ post-compile plugin. Nothing else to configure.
- The aspect never changes the return value or swallows exceptions.


---

## Checklist

- [ ] New metrics follow the naming table. Tags are low-cardinality.
- [ ] Metrics go through `InstrumentationService`, not raw `StatsDClient`.
- [ ] External calls have latency tracking (annotation or Feign metrics).
