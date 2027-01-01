# Java Service Skills

Rules for building the Java 21 Javalin microservice. Read in this order when starting a new service.

| Skill | Use when |
|---|---|
| java-service-bootstrap | creating a new service: layout, build.gradle, `Main`/server setup, env config |
| java-service-components | adding a controller, service, enricher, validator, or DTO |
| java-service-external-calls | adding an HTTP client (Feign), Redis repository, or Kafka publisher |
| java-service-errors-and-logging | handling errors (`Result`) or writing logs (Logback JSON, MDC) |
| java-service-helpers | adding a JSON util, schema validator, constant, or `RequestContext` |
| java-service-metrics | adding StatsD/Prometheus metrics or AspectJ tracking |
| java-service-tests | writing JUnit/Mockito/WireMock tests and integration tests |
| java-service-rule-engine | adding validation rules or new workflows (Rule, WorkFlow, RuleWorkFlowProvider, RuleExecutor) |
