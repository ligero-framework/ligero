# Changelog

All notable changes to this project are documented in this file.
The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/)
and the project adheres to [Semantic Versioning](https://semver.org/).

## [Unreleased]

## [0.9.1] — 2026-12-17

### Changed

- Dependency updates: JUnit Jupiter 6.1.3, HikariCP 7.1.0, Micrometer 1.18.0,
  Expressly 6.0.0 and Jakarta Persistence API 3.2.0.
- CI actions updated: `actions/checkout` v7, `codecov/codecov-action` v7 and
  `github/codeql-action` v4.

## [0.9.0] — 2026-12-06

### Hardening of the new features

- `Messages` caches a bounded number of locales.
- Kafka consumers restart after a failed commit or dead-letter, and leave records uncommitted on shutdown instead of dead-lettering them early.
- Unreadable JMS messages move to `<queue>.DLQ` instead of being discarded.
- AMQP `send` fails when the broker does not accept the message.
- `RestClient` keeps default headers on the base URL's origin, forwards only safe headers across origins, and applies the timeout to the response body.

### Added
- **API versioning** (`com.ligero.versioning`): `ApiVersioning` reads the
  requested version from a header, query parameter, path segment or media type
  parameter, refuses unsupported or malformed versions with a `400` problem and
  marks deprecated ones with `Deprecation` (RFC 9745), `Sunset` (RFC 8594) and
  `Link` headers. `ApiVersioning.handlers()` serves one route with a handler per
  version (`"2"` exactly, `"2+"` and later); `@ApiVersion` on typed controller
  methods (or the class) generates the same dispatch at compile time.
- **Problem Details** (RFC 9457): `ProblemDetail`, `ProblemException` and
  `ctx.problem(...)`. `app.problemDetails(true)` renders every framework error —
  `HttpException`s, validation failures (with an `errors` array), 404/405 and
  unexpected exceptions — as `application/problem+json`.
- **`ligero-http-client`**: `RestClient` on the JDK's `java.net.http` with
  JSON bodies, encoded path values, size-limited responses, Problem Details on
  error statuses (`HttpStatusException.problem()`), and redirects followed by
  the client itself so every hop is checked and credentials are dropped when a
  redirect changes origin. `AddressFilter.publicOnly()` protects against
  server-side request forgery: loopback, private, link-local (cloud metadata),
  CGNAT, multicast and reserved addresses are refused, including IPv6 forms
  that embed an IPv4 address.
- **Declarative HTTP clients**: annotate an interface with `@ClientApi` and the
  same `@Get` / `@PathParam` / `@QueryParam` / `@HeaderParam` / `@Body`
  annotations as typed controllers; `ligero-processor` generates the
  implementation (`<Interface>Client`) at compile time, with compile errors for
  mistakes.
- **Concurrency limits**: `ConcurrencyLimit` in `ligero-resilience` caps
  concurrent calls to a dependency (bulkhead); `ConcurrencyLimitMiddleware`
  caps requests in flight and answers `503` with `Retry-After`.
- **Internationalisation**: `Messages` over UTF-8 resource bundles,
  `LocaleMiddleware` (Accept-Language, query parameter or cookie among the
  supported locales, `Content-Language` and `Vary` in the response),
  `ctx.locale()` and `ctx.message(key, args)`.
- **`Forwarded` header** (RFC 7239): `TrustedProxyMiddleware...withForwardedHeader()`
  reads the standard header from trusted proxies, including the original scheme
  and host.
- **OpenTelemetry metrics and logs**: `OtelMetricsCollector` records
  `http.server.request.duration` with the HTTP semantic conventions;
  `OtelRequestLogs` emits one log record per request joined to its trace.
  The new **`ligero-otel-otlp`** module exports traces, metrics and logs over
  OTLP/HTTP in one call (`Otlp.instrument(app)`), configured with the standard
  `OTEL_*` variables and flushed on stop.
- **`ligero-graphql`**: GraphQL APIs on graphql-java as a normal route, with
  query length, token, depth and complexity limits, JSON-only `POST` and
  query-only `GET` (no cross-site mutations), internal errors hidden from
  clients, and optional introspection.
- **`ligero-grpc`**: gRPC services on their own port with the app's lifecycle,
  each call on a virtual thread, safe limits, `HttpException` mapped to gRPC
  status codes, health checks and optional reflection.
- **Messaging**: `ligero-kafka` (idempotent producer, consumers with retries and
  a `<topic>.DLT` dead-letter topic), `ligero-jms` (Jakarta Messaging,
  transacted at-least-once delivery, never deserializes `ObjectMessage`) and
  `ligero-amqp` (AMQP 1.0 via Qpid ProtonJ2, accept / modified / reject).
  All three use JSON payloads, run consumers on virtual threads and start and
  stop with the app (`attach(app)`).

### Changed
- `ctx.vary(header)` adds a `Vary` entry once; `LocaleMiddleware` and
  `ApiVersioning` use it so they do not repeat each other.
- Spans are named `METHOD /route` once the route is known (`Tracer.Span.updateName`),
  and the OpenTelemetry span is current for the whole request so logs and
  outgoing calls join the trace.

### Security
- `MetricsMiddleware` reports requests that matched no route as `UNMATCHED`
  instead of their raw path, and `TracingMiddleware` no longer names spans after
  the raw path: made-up URLs could otherwise create an unbounded number of
  metric series and span names.

- **Benchmark against Spring Boot 4.2.** The `perf/` harness and the PR gate
  now compare with the latest Spring Boot (4.2.0, on Spring Framework 7.1 and
  Tomcat 11) instead of 3.4. `perf/run.py --spring-extras` also measures
  Spring Boot 4.2 on virtual threads and Spring Boot 3.5.

### Documentation
- READMEs for `ligero-openapi` (#88, @Raj-dina005) and `ligero-validation`
  (#91, @KTH1007).
- Links to documentation files that do not exist now point to real targets
  (#92, @KTH1007).

## [0.8.0] — 2026-11-21

> Version 0.7.0 was tagged but never published to Maven Central. Everything
> that was meant for 0.7.0 ships as part of 0.8.0.

### Security
- **CORS**: `allowCredentials(true)` together with the wildcard origin used to
  echo *any* `Origin` back with `Access-Control-Allow-Credentials: true`,
  letting every website read authenticated responses. `build()` now refuses
  that combination — pass an explicit `allowOrigins(...)` list. `Vary: Origin`
  is only sent when the answer actually depends on the origin.
- **WebSockets** (`ligero-server-jetty`): handshakes carrying a foreign
  `Origin` are refused with `403` (cross-site WebSocket hijacking). Override
  `WsHandler.acceptOrigin(origin, host)` to trust additional origins.
- **MCP** (`ligero-mcp`): the HTTP endpoint validates `Origin` as the MCP
  specification requires (DNS-rebinding protection) — only loopback origins
  and those passed to `McpServer.allowedOrigins(...)` are accepted. Internal
  failures no longer echo exception messages to the client.
- **Devtools**: the dashboard and its API now answer **only to loopback
  clients** by default (opt out with `Devtools.allowRemote(true)` or
  `LIGERO_DEVTOOLS_REMOTE=true`), and trace ids taken from request headers are
  restricted to an identifier alphabet — a crafted `X-Ligero-Dev` /
  `X-Request-Id` header could previously inject script into the dashboard.
- **Sessions** (`ligero-auth`): `InMemorySessionStore` now expires idle
  sessions (30 min, sliding) and caps how many it holds — previously every
  cookie-less request left a session in memory forever. New
  `SessionMiddleware.regenerate(ctx)` (call it on login to defeat session
  fixation), `SessionMiddleware.invalidate(ctx)` (logout) and
  `.secureCookie(true)`.
- **JWT** (`ligero-auth`): the `alg` header is parsed and compared exactly
  instead of by substring; a non-numeric `exp`/`nbf` is rejected instead of
  being treated as "no expiry"; malformed ES256 signatures answer `401` instead
  of crashing with a `500`.
- **Rate limiting**: `TokenBucketStore` reclaims idle buckets and caps the
  number of tracked keys, so cycling through keys cannot exhaust memory.
- **Cookies**: names, values and attributes are validated (no control
  characters or `;`), closing header/attribute injection through
  user-influenced cookie values; `SameSite=None` now implies `Secure`.
- **Request hygiene** (secure defaults): literal dot segments (`/../`, `/./`)
  and backslashes in the path are rejected like their percent-encoded forms.
- **Logging / request ids**: an incoming `X-Request-Id` is only reused when it
  is a short, plain identifier; the JSON access log escapes the method, path
  and request id, so crafted requests cannot forge log records.
- **Static files**: symlinks inside the served directory can no longer expose
  files outside it.
- **Uploads**: multipart bodies are limited to 1 000 parts, and
  `UploadedFile.safeFilename()` strips directories from the client-supplied
  name — use it instead of `filename()` when writing to disk.
- **OpenAPI**: the Swagger UI page pins `swagger-ui-dist` to an exact version
  with Subresource Integrity and escapes the title/spec path.
- **Pebble** (`ligero-template-pebble`): templates load from the classpath
  only (Pebble's default loader also reads the file system).

### Performance
- Request hygiene (on by default) is now a single allocation-free pass over
  the URI instead of three lower-cased copies and a split per request, and
  `PathNormalizer.normalize` returns already-normalized paths as they are.
- **`perf/` benchmark + `Benchmark` workflow.** Every pull request builds the
  PR and its target branch, serves the same API from both (plus Javalin and
  Spring Boot) and fails when the PR is more than 10 % slower in any scenario
  or loses ground against the other frameworks (`perf/thresholds.json`).

### Fixed
- Malformed percent-encoding in a query string, form body or path now answers
  `400` instead of `500`.
- Path parameters are percent-decoded (`/users/John%20Doe` →
  `"John Doe"`); previously handlers received the raw, encoded segment.
- `ctx.body(Type.class)` answers `400` for an empty body or a literal JSON
  `null` instead of handing the handler a `null` (→ `NullPointerException`).
- `ligero-server-jetty`: the request body can be read more than once
  (`bodyAsBytes()` then `body(...)`, middleware then handler), matching the
  JDK engine.
- `Jdbc.tx(...)` rolls back on any failure, including `Error`s — restoring
  auto-commit used to commit the partial transaction.

### Added
- **`ligero-server-pluma` — Ligero's own server engine.** HTTP/1.1 and
  WebSockets implemented from scratch on sockets (no `com.sun.net.httpserver`,
  no Jetty, no dependencies): one thread per connection with blocking I/O —
  dedicated platform threads for the first 256 concurrent connections, virtual
  threads beyond — keep-alive and pipelining, chunked requests, streaming
  responses, `Expect: 100-continue`, gzip, graceful shutdown and RFC 6455
  WebSockets with the same origin check as the Jetty engine. Parsing is
  strict by design: bounded head/headers/body/connections, a deadline for slow
  request heads, and ambiguous framing (`Content-Length` + `Transfer-Encoding`,
  conflicting lengths, folded headers, missing `Host`) is refused; response
  headers are validated against header injection. Opt in by depending on it
  instead of `ligero-server-jdk`.
- **HTTPS, HTTP/2 and more in `ligero-server-pluma`.**
  - **TLS** with the JDK's own implementation: `Tls.fromPem(cert, key)`,
    `Tls.fromKeyStore(...)`, or just `LIGERO_TLS_CERT` + `LIGERO_TLS_KEY`.
    TLS 1.3 and 1.2 only, and for 1.2 only ECDHE with AEAD cipher suites.
    Renewed certificate files are picked up without a restart; a renewal
    that cannot be loaded is logged and the previous certificate stays.
  - **HTTP/2** (RFC 9113), negotiated by ALPN on TLS and by prior knowledge
    on plain connections, with HPACK, multiplexing and flow control. Bounded
    against rapid reset (CVE-2023-44487), CONTINUATION and control-frame
    floods and HPACK bombs; malformed requests are refused, not repaired.
  - **Streaming request bodies**: `ctx.bodyStream()` /
    `ctx.bodyStream(maxBytes)` read an upload without holding it in memory.
  - **Compression for streamed responses**, and only for content types that
    benefit; `flush()` still delivers (Server-Sent Events).
  - **Write timeout** for clients that stop reading, and a **per-address
    connection limit**.
  - **WebSockets**: binary messages (`WsHandler.onBinary`,
    `WsSession.send(byte[])`, also on Jetty) and `permessage-deflate`.
- **`ligero-compress-brotli`** — Brotli responses through the new
  `ContentEncoder` SPI; preferred over gzip when the client accepts it.
- **`TrustedProxyMiddleware`** — `ctx.remoteAddress()` returns the client
  address forwarded by the reverse proxies you list; `X-Forwarded-For` is
  only believed from them and is read from the right.
- **Typed controllers** (`com.ligero.web` + `ligero-processor`). Declare
  endpoints as methods on a `@Controller("/prefix")` class with `@Get`,
  `@Post`, `@Put`, `@Patch`, `@Delete` (or `@Route(method = ..)`), bind inputs
  with `@PathParam`, `@QueryParam`, `@HeaderParam` and `@Body` (+ `@Valid`),
  and simply return the result — a record/collection (JSON), `String` (text),
  `Optional` (404 when empty), `void` (204) or a `Response<T>` for explicit
  status and headers (`@Status` for a fixed one). The processor generates a
  `<Controller>Routes` class with plain `app.route(...)` registrations at
  compile time — no reflection, native-image friendly — and reports mistakes
  (unknown path parameter, unsupported type, private method, generic body) as
  compile errors. The lambda style is unchanged and can be mixed in.
- `Context.respond(Object)` — the single place that turns a return value into
  a response — and the immutable `Response<T>` type.
- `RequestValidator` SPI; `ligero-validation` registers a Bean Validation
  implementation, used for `@Body @Valid` parameters.
- **`ligero-mcp`** — build **Model Context Protocol** servers: expose your app's
  capabilities as *tools* an LLM can call, over JSON-RPC 2.0 (Streamable HTTP).
  `McpServer.create(name, version).tool(name, description, schema, handler)` and
  `app.use(mcp.http("/mcp"))` — implements the `initialize` handshake, `ping`,
  and `tools/list` + `tools/call`, with tool failures surfaced as MCP error
  results. Dependency-free and reflection-free.
- **HTTP `QUERY` method** — `app.query(path, handler)` (and `RouteGroup.query`)
  register handlers for the [IETF QUERY method](https://datatracker.ietf.org/doc/draft-ietf-httpbis-safe-method-w-body/):
  a safe, idempotent method like GET but with a request body, for queries too
  large or structured for a URL. Read the body with `ctx.body(...)` as for POST.
  Verified end-to-end through the JDK engine.
- **Connection pooling** (`ligero-jdbc`). `DataSources.pooled(url, user, pass)`
  builds a HikariCP-backed `DataSource` (an `AutoCloseable`, closed by the
  `Beans` container on shutdown), with an optional `HikariConfig` customizer for
  pool size, timeouts and pool name.
- **Native-image support** — `ligero-core`'s GraalVM resource metadata now
  covers YAML config, templates, static files and migrations, so the
  reflection-free stack (core, `ligero-server-jdk`, scheduler, resilience, auth,
  jdbc) compiles to a native binary with no extra config. See
  `design/native-image.md` for the supported path and the boundaries around the
  reflective adapters (Jackson/Hibernate).
- **Asymmetric JWT + JWKS** (`ligero-auth`). `Jwt` now supports **RS256** and
  **ES256** (sign and verify) alongside HS256, and `Jwks.parse(json, mapper)`
  turns an OIDC provider's JWKS document into JDK public keys by `kid` — so a
  Ligero service can validate tokens issued by an external identity provider.
  The verifier pins the algorithm (defends against alg-confusion / `none`).
- **`ligero-resilience`** — dependency-free `Retry` (fixed or exponential
  backoff), `Timeout` (runs on a virtual thread, abandons overruns) and a
  `CircuitBreaker` (closed → open → half-open) for hardening outbound calls.
- **Application events + lifecycle hooks** (`ligero-core`). An in-process
  `Events` bus (typed publish/subscribe, supertype delivery, isolated handler
  failures) and `Ligero.onStart(...)` / `onStop(...)` hooks that run when the
  server starts and stops.
- **`ligero-scheduler`** — a tiny, dependency-free scheduler for background
  tasks (`fixedRate`, `fixedDelay`, `once`, `dailyAt`). Timing runs on a small
  daemon pool; each task runs on its own **virtual thread**, so a slow or
  throwing job never stalls the timer or cancels its own schedule.
- **Cache abstraction** — a `Cache<K,V>` SPI in `ligero-core` with a load-through
  helper and TTLs, plus an in-process `InMemoryCache` (lazy expiry). A
  distributed `RedisCache` (strings) ships in `ligero-redis`.
- **OpenAPI body schemas** — `OpenApi.model(Class)` and
  `OpenApi.describe(method, path, …)` generate `components/schemas` from your
  **record** types and reference them from request/response bodies (scalars,
  enums, temporals, arrays/collections and nested records). Schema generation
  uses reflection only at document-build time, never on the request path.

## [0.6.0] — 2026-07-11

### Added
- **Interactive devtools dashboard** (`ligero-devtools`). The `/ligero/dev`
  page is now a graph-centred workbench, not just a static viewer:
  - **Run any route from the browser** — a Postman-style request panel edits
    path params, query and a JSON body and sends the call, then shows the
    response (status, timing, JSON body).
  - **Bean graph with per-request highlighting** — selecting a request lights
    up its whole *dependency graph* (the transitive closure of beans it can
    reach); sending it then overlays the actual *execution path* in the HTTP
    method's colour (GET green, POST blue, …), so branches a run didn't take
    stay visible as dependencies but aren't part of the execution.
  - **Per-node detail** — clicking a bean shows, for the selected run, each of
    its invocations with **arguments and return value as real JSON** plus
    timing, and its stereotype/dependencies.
  - **Requests + History** tabs, live updates over SSE, and full **light/dark
    themes** with a toggle.
- **`JsonValue`** — a small, dependency-free reflective JSON serializer inside
  `ligero-devtools` that renders any layer's arguments and results as real
  JSON (records, beans, collections, maps) with depth/size caps and cycle
  guards, replacing the previous `toString` preview.
- **Correlation header `X-Ligero-Dev`** — when the dashboard fires a request it
  stamps this header; `TraceMiddleware` uses it as the trace id so the browser
  can match the trace it receives to the request it sent.

### Changed
- **`Context.json/text/html` remember the response body** under the
  `Context.RESPONSE_BODY_ATTRIBUTE` attribute (a single map put; no
  serialization unless something reads it) so devtools can show the
  controller's result as JSON. `RequestTrace` now also carries the matched
  route pattern and the request inputs.

## [0.5.0] — 2026-07-10

### Added
- **Startup banner**: `Ligero.start()` now prints a themed banner (the whale +
  wordmark in ANSI colors) followed by a Spring-Boot-style
  `Ligero started in Xs (JVM running for Ys) on http://… · engine · virtual threads`
  line. Colors auto-disable when stdout isn't a terminal or `NO_COLOR` is set;
  `LIGERO_BANNER=plain` forces no color and `LIGERO_BANNER=off` hides it.

### Changed
- **Maven coordinates**: the group id is **`com.ligeroframework`** (e.g.
  `com.ligeroframework:ligero-core:0.5.0`). The Java package is unchanged
  (`com.ligero`). Update your dependency coordinates when upgrading.

## [0.3.0] — 2026-07-09

First release published to Maven Central (`com.ligeroframework:*:0.3.0`).

### Fixed (performance)
- **JDK engine throughput ~8× higher**: `com.sun.net.httpserver` left Nagle's
  algorithm on, which on keep-alive connections combined with delayed ACK to
  add ~40 ms to every response (measured: p50 44 ms, ~350–1000 req/s). The
  engine now enables `sun.net.httpserver.nodelay` (TCP_NODELAY) by default —
  p50 drops to ~4 ms and throughput rises to ~8k req/s on the same hardware,
  putting the zero-dependency engine alongside Jetty/Javalin. Set the system
  property explicitly to override.

### Added (optional compile-time DI)
- **`ligero-processor`**: an *opt-in* annotation processor that reads the
  stereotype annotations and `@Provides` static methods at **compile time**
  and generates the same explicit `bind(...)` wiring you would write by hand
  — a `LigeroModule` per package plus a single `GeneratedModules.all()`. No
  classpath scanning, no runtime reflection: the generated code is byte-for-
  byte what the explicit style produces, so startup and native-image
  behavior are unchanged. Turn it on by adding the `annotationProcessor`
  dependency; remove it and you are back to hand-written wiring.
- Stereotypes gained an optional `as()` attribute (binding key when a class
  implements several interfaces); new `@Provides` (static bean factories,
  e.g. a `DataSource`) and `@Inject` (constructor disambiguation) markers,
  both `SOURCE`-retained (compile-time only).
### Fixed (JSON)
- **`ligero-json` now serializes `java.time`**: `Instant`, `LocalDate`,
  `LocalDateTime`, ... round-trip as ISO-8601 strings (the Jackson
  `jsr310` module is registered, `WRITE_DATES_AS_TIMESTAMPS` off). Unknown
  JSON fields are ignored on read (`FAIL_ON_UNKNOWN_PROPERTIES` off) — a
  friendlier default for evolving APIs.

### Added (data)
- **`ligero-jdbc`**: a tiny, explicit helper over a `DataSource` —
  `query`/`queryOne` map rows to your records via a `RowMapper`, `update`
  returns affected rows, `insert` returns the generated key, and `tx(...)`
  runs a unit of work (commit on success, rollback on any exception). No
  ORM, no reflection; failures wrap the SQL in a `JdbcException`. Verified
  against H2.

### Added (data)
- **`ligero-migrations`**: `Migrations.run(dataSource)` applies Flyway
  migrations from `classpath:db/migration` at startup — one call, before you
  serve traffic. Optional and unopinionated (bring Liquibase or run from CI
  instead). Verified against H2.

### Added (validation)
- **`ligero-validation`**: annotation-based request validation via Jakarta
  Bean Validation (Hibernate Validator). Annotate a request record with the
  standard constraints (`@NotBlank`, `@Email`, `@Min`, …) and
  `Validate.orThrow(ctx.body(T.class))` turns invalid input into a `400`
  listing every violation. Opt-in (Bean Validation uses reflection); the
  core's `ctx.bodyValidator(...)` remains for reflection-free checks.

### Added (HTTP/2)
- **HTTP/2 on the Jetty engine**: `ligero-server-jetty` now speaks HTTP/2
  cleartext (h2c) on the same port as HTTP/1.1 — h2c-capable clients
  negotiate HTTP/2 (upgrade or prior-knowledge), everyone else keeps HTTP/1.1,
  no code change. (The JDK engine can't do HTTP/2 — `com.sun.net.httpserver`
  is HTTP/1.1 only — so HTTP/2 apps use the Jetty engine.)
### Added (YAML config + profiles)
- **`ConfigSource` SPI + `Config`** in core: an optional, format-agnostic
  configuration source (discovered via `ServiceLoader`) plus a typed
  app-facing facade (`Config.load().get/getInt/getBoolean/profile`). The
  core stays dependency-free; framework settings now also read canonical
  `server.*` / `security.*` keys from any source.
- **`ligero-config-yaml`** (SnakeYAML): loads `ligero.yml` and a
  `ligero-<profile>.yml` overlay (profile from `LIGERO_PROFILE` or
  `-Dligero.profile`), flattens nested keys, and interpolates
  `${ENV:-default}`. Precedence stays small and predictable: **builder > env
  (`LIGERO_*`) > YAML (profile > base) > `ligero.properties` > defaults**.
  Pure microservices omit the module and nothing changes.
### Added (data)
- **`ligero-jpa`**: a thin, explicit helper over a JPA
  `EntityManagerFactory` — `Jpa.forUnit("app")`, `jpa.tx(em -> ...)` (commit
  on success, rollback on error), `jpa.read(em -> ...)` with a short-lived
  entity manager, `AutoCloseable`. No open-session-in-view, no thread-locals.
  Only the JPA API is a compile dependency; you bring the provider
  (Hibernate, EclipseLink, ...) and JDBC driver. Verified against Hibernate
  on in-memory H2. Prefer jOOQ/JDBC/Spring Data instead? Bind it as a bean —
  nothing here is mandatory.
### Added (distributed stores)
- **`ligero-redis`**: Redis-backed implementations of the store SPIs so
  rate limits and sessions are shared across app instances.
  `RedisRateLimiterStore` is an atomic fixed-window counter (`INCR` +
  `EXPIRE`); `RedisSessionStore` keeps each session as a Redis hash with a
  sliding TTL. Both sit behind a tiny `RedisOps` seam (Jedis adapter
  provided, fakeable in tests). A new `SessionStore.save(...)` hook (no-op
  default, called by `SessionMiddleware` after each request) lets
  distributed stores flush attribute changes; `Session`'s constructor is
  now public so out-of-package stores can rebuild sessions.

### Added (modules)
- **`LigeroModule` + `Modules.install(...)`**: feature modules Angular-style,
  without the magic — a module is a plain class declaring its beans and its
  routes; the app startup just lists modules. All modules share one `Beans`
  container (cross-module dependencies resolve naturally; duplicates fail
  fast) and wiring lives in the modules, never in the startup class.

### Added (devtools)
- **`ligero-devtools`**: visual debugger for development served at
  `/ligero/dev` — bean dependency graph colored by stereotype plus live
  per-request traces through the layers (controller -> service ->
  repository) with arguments, return values and timing per call, streamed
  over SSE. Interface-typed beans are spied with JDK proxies through the
  `BeanDecorator` hook; production carries zero overhead because the module
  simply isn't on the classpath (`LIGERO_DEVTOOLS=false` also disables it).
- `Beans.graph()` now tags nodes with the stereotype of the implementation
  class when the binding key is an unannotated interface.
### Added (dependency container)
- **`Beans` container** in core: explicit lambda bindings (compiler-verified,
  zero reflection), lazy memoized singletons, eager `start()` that validates
  the whole graph at startup, cycle detection with the full chain in the
  error, `all(supertype)`, reverse-order `close()` of AutoCloseable beans,
  and an instrumentation hook (`BeanDecorator`) for devtools.
- **Stereotype annotations** (`@Component`, `@Service`, `@Repository`,
  `@Controller`): pure metadata — they never drive injection. Together with
  dependency edges captured from real resolution, they produce
  `beans.graph()`, the typed graph that will power the devtools dashboard.
- `app.beans(beans)` exposes every bean to handlers via `ctx.get(type)`.

### Added (extensions batch)
- **`Tracer` SPI + `TracingMiddleware`** in core (vendor-neutral distributed
  tracing) and **`ligero-otel`**: OpenTelemetry adapter that joins incoming
  W3C traces, names spans by matched route and records status/errors. Other
  vendors (New Relic, Datadog, ...) plug in via the same SPI or an OTLP
  exporter.
- **Two more optional template adapters**: `ligero-template-freemarker` and
  `ligero-template-pebble` (HTML auto-escaping in all three; pure
  microservices simply omit them).
- **Secure by default (OWASP baseline)**: security headers plus request-path
  hygiene (null bytes, control characters, encoded traversal -> 400) applied
  automatically; opt out with `secureDefaults(false)` /
  `LIGERO_SECURE_DEFAULTS=false`.
- **OWASP dependency-check**: Gradle task `dependencyCheckAggregate`
  (fails on CVSS >= 7) plus a weekly/dispatchable CI workflow.

Execution of the full roadmap (phases 0–4); the only items left open depend
on external credentials/processes or future milestones.

### Added (second batch — roadmap completion)
- **JPMS**: `module-info.java` in every published module, with
  `provides`/`uses` for the SPIs.
- **`ligero-auth`**: JWT HS256 sign/verify (no external deps, rejects
  `alg=none`), `JwtAuthMiddleware` with role checks, stateless CSRF
  protection (double-submit cookie), and cookie sessions (HMAC-signed id,
  `SessionStore` SPI).
- **`ligero-server-jetty`**: second `ServerEngine` on Jetty 12 core —
  the integration suite runs unchanged on both engines, validating the SPI.
- **WebSockets**: engine-agnostic API in core (`app.websocket(path, handler)`,
  `WsHandler`/`WsSession`) implemented by the Jetty adapter; the JDK engine
  fails fast with guidance when WebSocket routes are registered.
- **`ligero-template-mustache`**: first `TemplateEngine` adapter (JMustache).
- **`ligero-test`**: fluent end-to-end test client (`LigeroTest`).
- **`ligero-openapi`**: OpenAPI 3 generation from registered routes plus
  opt-in Swagger UI.
- **`ligero-metrics-micrometer`**: `MetricsCollector` adapter for Micrometer.
- **Core**: `multipart/form-data` parsing (`ctx.multipart()`), `Accept`
  content negotiation (`ctx.accepts()`/`preferredType()`), Server-Sent
  Events (`ctx.sse()`), minimal DI (`app.register`/`ctx.get`),
  `HealthMiddleware`, `MetricsMiddleware` + in-memory collector,
  JSON access log, W3C `traceparent` propagation, `RateLimiterStore` SPI,
  matched-route pattern exposed to middleware.
- **Benchmarks**: JMH module for router matching (~140–215 ns/op with 301
  routes).
- **Quality/community**: GraalVM reachability metadata, `SECURITY.md`,
  `CONTRIBUTING.md`, code of conduct, issue/PR templates,
  dependency-review workflow, conditional snapshot-publishing CI job.

### Fixed
- **Path parameters now work end-to-end** (`{id}` was silently dropped by the
  real server because injection depended on a specific request subtype).
- Removed global `--enable-preview` compilation: published classes no longer
  require preview mode in consumer JVMs.
- Path normalization now collapses double slashes and lives in a single
  `PathNormalizer` (previously triplicated with diverging behavior).
- `redirect()` respects the committed state, supports 301/303/307/308 and no
  longer corrupts the response after a prior `send()`.
- Query parameters without value map to `""` instead of `null`; repeated
  keys are preserved (`getQueryParamValues`).
- HTTP request headers are case-insensitive (RFC 9110) and computed once.
- Internal errors no longer leak exception messages or stack traces to
  clients; details go to the log only.

### Added
- **Middleware pipeline** (`app.use(...)`, path-scoped variants) with
  built-ins: request id, access logging, CORS, security headers, rate
  limiting (token bucket), HTTP Basic auth and static file serving with
  path-traversal protection, ETag/304 and Cache-Control.
- **`Context` API** for handlers (`ctx.pathParam`, `ctx.body(Class)`,
  `ctx.json`, cookies, form params, attributes, typed path params with
  automatic 400). Legacy `(req, res)` handlers keep working.
- **SPIs**: `ServerEngine` (server adapters), `BodyMapper` (JSON) and
  `TemplateEngine` (templates), resolved via `ServiceLoader` or explicit
  injection.
- **Trie-based router** with static > parameter > wildcard priority,
  backtracking, duplicate-route detection, automatic 405 + `Allow` and
  automatic `OPTIONS`.
- **Exception mapping**: `HttpException` hierarchy, `app.exception(...)`,
  `app.error(status, ...)`, uniform JSON error bodies.
- **Route groups**: `app.group("/api/v1", ...)` with nesting and scoped
  middleware.
- **Typed configuration** `LigeroConfig` (record + builder) with precedence
  builder > env vars (`LIGERO_*`) > classpath `ligero.properties` > defaults.
- Request body size limit (413) and optional gzip compression.
- Virtual threads (Project Loom) as the default execution model.
- Body validation helper (`ctx.bodyValidator(...)` → 400 with all failures).
- Test suite (unit + end-to-end) with JaCoCo coverage gates and GitHub
  Actions CI.
- `LICENSE` (Apache 2.0).

### Changed
- Modules reorganized per the target architecture: API in `ligero-core`
  (zero dependencies except slf4j-api), Jackson isolated in `ligero-json`,
  JDK engine in `ligero-server-jdk`; `http` and `router` folded into core.
- Published artifacts renamed to `ligero-core`, `ligero-json`,
  `ligero-server-jdk` (previously the generic `core`, `json`, `server`).
- Debug `System.out.println` calls replaced with SLF4J logging.
- Dependencies: removed unused Javalin (and its Jetty tree) from the router
  and the 2007-era `com.sun.net.httpserver:http` artifact; Jackson updated
  to 2.18.x; versions managed via Gradle version catalog.

### Removed
- `examples` module is no longer published to Maven repositories.
