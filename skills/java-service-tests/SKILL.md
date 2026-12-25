---
name: java-service-tests
description: Test rules for this Java Spark service - JUnit 5, Mockito, WireMock, and mock-server integration tests, plus layout, naming, and coverage gate. Use when writing or reviewing tests.
---

# Java Service Tests

Tests follow the same layout as main code.
Base package in examples: `com.example.service`.

Read `java-service-external-calls` for the Feign client and Redis repository these tests target.
Read `java-service-metrics` for metric assertions.

---

## Testing

---

### Layout

- Mirror `src/main/java` packages under `src/test/java`.
- Shared builders live in `testdata/` (e.g., `TestData`, `TestConstants`).
- Request and response fixtures live in `src/test/resources/requests/` and `responses/`.

### Rules

- JUnit 5 + Mockito. Use `@ExtendWith(MockitoExtension.class)`.
- Test names: `method_shouldExpected_whenCondition`.
- Test both paths: success and each error branch.
- Group related tests with `@Nested`.
- Use real objects for value types (`Result`, DTOs). Mock only collaborators.
- Coverage gate: 95% JaCoCo. Excluded: `factory`, `Main`, `Server`, `contracts`, `constants`, `annotations`.

### Controller test

```java
@ExtendWith(MockitoExtension.class)
class ItemControllerTest {

    @Mock private ItemService itemService;
    @Mock private ItemValidator itemValidator;
    @Mock private Request sparkRequest;

    private ItemController controller;

    @BeforeEach
    void setUp() {
        controller = new ItemController(itemService, itemValidator);
    }

    @Test
    void create_shouldReturnSuccess_whenValidRequestAndServiceSucceeds() {
        String body = "{\"item_id\":\"abc\"}";
        when(sparkRequest.body()).thenReturn(body);
        when(itemValidator.validate(body)).thenReturn(ValidationResult.success());
        when(itemService.create(any())).thenReturn(Result.success(TestData.createItemResponse()));

        Result<ItemResponse> result = controller.create(sparkRequest);

        assertFalse(result.hasErrors());
        verify(itemService).create(any(ItemRequest.class));
    }

    @Test
    void create_shouldReturnError_whenValidationFails() {
        String body = "{bad";
        when(sparkRequest.body()).thenReturn(body);
        when(itemValidator.validate(body)).thenReturn(new ValidationResult(
                new ValidationError(List.of(TestData.malformedError()), "bad json")));

        Result<ItemResponse> result = controller.create(sparkRequest);

        assertTrue(result.hasErrors());
        verifyNoInteractions(itemService);
    }
}
```

### Repository test (mock the pool)

```java
@Nested
class GetTest {

    @Test
    void get_shouldReturnValue_whenKeyExists() {
        when(redisPoolManager.withRedis(any())).thenAnswer(invocation -> {
            Function<Jedis, Result<String>> fn = invocation.getArgument(0);
            when(jedis.get("k")).thenReturn("v");
            return fn.apply(jedis);
        });

        Result<String> result = repository.get("k");

        assertEquals("v", result.getData());
        verifyNoInteractions(statsDClient);
    }
}
```

### Client test (WireMock + env vars)

```java
class ItemApiClientTest {

    private static WireMockServer wireMock;
    private static ItemApiClient client;

    @BeforeAll
    static void startServer() throws Exception {
        wireMock = new WireMockServer(wireMockConfig().dynamicPort());
        wireMock.start();

        withEnvironmentVariable("ITEM_API_BASE_URL", wireMock.baseUrl()).execute(() -> {
            AppConfig config = AppConfig.fromEnv(Collections.emptySet());
            client = new ItemApiClient(
                    ItemApiFactory.makeItemApi(new MetricRegistry(), config),
                    mock(InstrumentationService.class));
        });
    }

    @AfterAll
    static void stopServer() {
        wireMock.stop();
    }

    @Test
    void search_shouldMapUpstreamError_when500() {
        wireMock.stubFor(post(urlPathEqualTo("/v1/items/search")).willReturn(aResponse().withStatus(500)));

        Result<ItemSearchResponse> result = client.search(TestData.searchRequest());

        assertTrue(result.hasErrors());
        assertEquals(GENERIC_SERVER_ERROR_CODE, result.getErrors().getFirst().code());
    }
}
```

Rules:
- Use `dynamicPort()` so tests never collide.
- Stub env vars with `system-stubs` (`withEnvironmentVariable`). Never edit real env.
- Verify metrics calls with `verify(instrumentationService)...` when the metric is part of the behavior.

### Integration tests (mock server)

Place them in `src/test/java/.../integration/`, named `<Feature>ApiIntegrationTest`. They run the real HTTP stack (real `Server`, Spark routes, filters, controllers, services, validators) against a mock server. Repositories and the cache are Mockito mocks. No Docker, no database, no Redis.

Mock server factory:
- One `MockServerFactory` per service in `src/test/java/.../integration/`. It exposes `public static` mock fields, so tests can `verify` against them.
- `createServer(int port)` builds the mocks and returns a `Server`. Wire the same classes `ServerFactory` wires, but pass mocks instead of the real repository, cache, Jedis pool, and Hikari data source.
- Back mock calls with an in-memory map through `thenAnswer` or `doAnswer`, so create, read, update, and delete behave like a real store.
- Mock the `HikariDataSource` with `mock(HikariDataSource.class)`. `Server.stopServer()` closes it.
- Keep `MockServerFactory` in sync with `ServerFactory`. A new route dependency means a new mock here.

Test class:
- `@BeforeAll`: `server = MockServerFactory.createServer(freePort())`, then `server.start()`. Use a free port from `new ServerSocket(0)`. Never hardcode it.
- `@AfterAll`: `server.stopServer()`.
- Call the server with `java.net.http.HttpClient`. Do not build Spark requests by hand.
- Assert the HTTP status, the `success` flag, and the `data` or `errors` fields. Parse the body with Gson `JsonParser`.
- Cover the CRUD path, cache invalidation (`verify(MockServerFactory.mockRedisCacheRepository).delete(...)`), validation (400), not found (404), `/ping` returning `UP`, and the `Correlation-ID` echo.
- Create data inside each test with a fresh UUID or a fresh create call. Tests must not depend on order.

Rules:
- One Spark server per JVM. Keep all integration tests for one service in one class, or stop Spark between classes.
- Do not assert on log output here. Log fields are covered by unit tests on the filter and MDC classes.
- WireMock is only for external HTTP upstreams (Feign clients). It is not used for the service's own routes.
- Repository tests mock `Jdbi` and `<X>DBInterface` (or the Redis pool). No real Postgres, Redis, or Testcontainers in any test. See `java-service-bootstrap` section 8a.

Sample: `src/test/java/com/example/service/integration/` (`MockServerFactory.java`, `ItemApiIntegrationTest.java`).


---

## Checklist

- [ ] Tests cover success and each error branch. Coverage stays at or above 95%.
- [ ] Each feature with an HTTP route has an `*ApiIntegrationTest` covering its CRUD path against `MockServerFactory` (mocked repository and cache, no Docker).
