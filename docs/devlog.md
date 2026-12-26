# CloudPilot Dev Log

My notes while building CloudPilot: what I built, what broke, and what I learned. Newest entry on top.

## 2026-11-15 — M11: Deployment, kill switches and rollback

**Built:** release workflow that pushes SHA-tagged images to GHCR after CI passes, a production
Spring profile, a production Compose stack behind Caddy (automatic HTTPS), feature flags with an
admin API, a deploy script with health-gated automatic rollback, a manual deploy workflow over
SSH, and an AWS EC2 guide (ADR-0011).

**Decisions and why:**
- One EC2 VM with Docker Compose instead of ECS + RDS or Kubernetes. The load is tiny and RDS
  alone would cost more than the whole VM. I wrote down what I would move to at real scale.
- Images are tagged with the commit SHA and never overwritten, so a rollback is just "run the
  previous SHA". `latest` is only a convenience, never deployed.
- Kill switches live in the database, not in environment variables, so turning Claude off takes
  one API call and no restart. An unknown flag name reads as off, so a typo fails safe.
- Migrations stay additive so the previous release still works with the new schema. Without
  that, a code rollback would not be possible.

**What broke / what confused me:**
- In the local production rehearsal, `/actuator/prometheus` answered 200. It was not the metrics:
  nginx's SPA fallback served index.html. I added an explicit 404 in Caddy so it is clear.
- My `.env.*` ignore rule also hid `.env.prod.example`; fixed with a negation rule.
- The deploy script runs `git checkout`, which can replace the script while bash is still reading
  it. Wrapping everything in a `main` function makes bash parse it fully before running.

**What I learned:**
- Caddy gets and renews certificates on its own; sslip.io gives a free host name for an IP.
- A health check that gates the deploy turns "the site is down" into "the deploy failed and
  rolled back".
- Feature flags separate deploying code from turning a feature on.

## 2026-11-15 — M10: Quality hardening

**Built:** OpenAPI docs with Swagger UI (generated from the controllers, JWT bearer scheme, public
endpoints marked), ArchUnit tests for the module rules in ADR-0001, a refactor that fixed the
violations they found, a frontend coverage gate in CI, and a k6 load test with recorded results.

**Decisions and why:**
- API docs generated from code (springdoc) rather than written by hand, so they can't drift.
- Architecture rules as tests: "modules don't touch each other's repositories" was only a sentence in
  an ADR until now. A rule nobody checks gets broken, and it had been.
- ArchUnit wrapped in plain JUnit tests instead of its own engine, so Surefire always counts them.
- Coverage gates set a bit below the measured numbers (frontend 94.6% lines when added, gate 85%):
  strict enough to catch a big untested feature, loose enough not to block small changes.
- The load test goes through nginx inside the Docker network, like a real browser, with the simulator
  writing in the background. Thresholds make k6 itself pass or fail.
- Results recorded with the machine they ran on: a laptop number is a regression baseline, not capacity.

**What broke / what confused me:**
- My first ArchUnit test "passed" with zero rules run. Surefire's `-Dtest` filter doesn't select
  ArchUnit's field-based rules, so nothing executed. I only noticed because the clean result was
  suspicious and the report said `tests="0"`. My RecruitFlow project had already hit this, and I
  reused its fix (plain JUnit tests).
- Once the rules ran, they failed: AlertEngine, AlertQueryService, SimulatorJob and ScenarioService
  used the resources module's repository and JPA entity directly, against ADR-0001. Code from M3–M4
  that nobody had caught. Fixed by using `ResourceService.topology()`, the module's public read model.
- The OpenAPI spec first said login needed a token (a global security requirement); marked login and
  ping as public.

**What I learned:**
- A green test that runs nothing is the most dangerous kind; check the test count, not just the colour.
- Architecture tests turn design decisions into guarantees.
- k6: scenarios, ramping VUs, tagged thresholds, `setup()` for shared login.

## 2026-11-15 — M9: Monitoring CloudPilot itself

**Built:** a Prometheus metrics endpoint with latency histograms, product metrics (alerts fired and
grouped, incidents opened and active, time to resolve, AI analysis latency and fallbacks, engine
run time, failed logins), a request-id filter, JSON logs in Docker, Prometheus and Grafana in
Compose with five alert rules and a provisioned 10-panel dashboard, a CI job that validates them,
and a runbook section for every alert.

**Decisions and why:**
- Histograms, not client-side percentiles: Prometheus can compute p95 from buckets across many
  instances; percentiles computed inside each instance can't be averaged.
- Product metrics where the events happen (the alert engine counts alerts, grouping counts saved
  pages). They answer "is CloudPilot doing its job?", which JVM metrics can't.
- Actuator on a private port in Docker instead of protecting `/actuator/prometheus` with a token:
  Prometheus inside the network scrapes freely, nothing outside can reach it.
- The request id comes from the caller only if it's short and plain; anything else is replaced, so a
  header can't inject fake lines into the logs.
- Failed logins are logged and counted, without the email address.
- Dashboard and alert rules live in the repository and are provisioned at start-up, so they're
  reviewed and versioned like code, and CI rejects invalid rules.

**What broke / what confused me:**
- `management.server.port: ${server.port}` broke the health test: in tests the port is 0, which for
  actuator means "a separate random port". I committed before noticing because my test and commit
  commands were chained with `;` instead of `&&`. Fixed in a follow-up commit; now I only chain with `&&`.
- `/actuator/prometheus` returned 404 in tests even with the dependency: `@SpringBootTest` turns
  metrics exporters off by default. `@AutoConfigureObservability` turns them on for that test.
- My first PromQL checks with `curl` returned nothing: curl treats `{}` and `[]` as URL patterns.
  `curl -G --data-urlencode` fixed it.
- No log line showed my test request id: a failed login logged nothing at all. That was a real gap,
  so I added the security log line.
- Right after a restart, `rate()` is 0 and p95 is NaN until Prometheus has two scrapes.

**What I learned:**
- Micrometer counters, timers and gauges; how they appear in Prometheus (`_total`, `_seconds_bucket`).
- PromQL: `rate`, `increase`, `histogram_quantile`, ratios for error rates.
- MDC: per-thread logging context, and why it must be cleared in `finally` (threads are reused).
- Grafana provisioning: datasources and dashboards as files.

## 2026-11-15 — M8: Postmortems and reliability reports

**Built:** postmortems (Flyway V11) drafted by Claude or a template after an incident is resolved,
edited and approved by an SRE or admin, then locked; a timeline built only from recorded events; a
pure `ReportCalculator` for MTTA, MTTR, SLA compliance, recurring failures and responder stats; a
reports API. Frontend: a postmortem panel on resolved incidents (draft, edit, approve, read-only
view) and a Reports page with KPI tiles and tables.

**Decisions and why:**
- The timeline never comes from the model. It's the factual backbone of a postmortem, so it's
  built from what was recorded; the AI only drafts the narrative around it (ADR-0009).
- Human approval locks the document and records who approved it, the same idea as ADR-0002: the
  AI drafts, people decide.
- I generalised the Claude gateway to any structured output type (`complete(system, user, Class<T>)`)
  instead of writing a second client: postmortems reuse the same SDK setup, timeouts and fallbacks.
- The Claude gateway became an optional Spring bean, so features ask for it with `ObjectProvider`
  and work without a key.
- Every metric definition is written down and unit-tested. "MTTR" means different things in
  different teams; mine starts at the first alert and says so.
- "No data" instead of 0 when nothing was resolved: a 0-minute MTTR would look like a great result.
- Report tiles follow stat-tile rules: label, big number, plain ink colours. Status in the SLA table
  is an icon plus a word, never colour alone.

**What broke / what confused me:**
- `GET /postmortem` on an unresolved incident returned 409 instead of 404: I built the facts (which
  require resolution) before checking whether a postmortem existed. The order matters.
- The approve button saves the screen first (so what's approved is what you see); the test hadn't
  mocked that save, so approval looked broken.
- A login test failed at 5.2 s on a loaded machine (Vitest's default limit is 5 s). Raised the
  per-test limit to 15 s; fast tests are unaffected.
- The template wrote "…most likely cause. (from the analysis…)": the analysis text already ended with
  a full stop. Found it in the live run, fixed it test-first.
- `pgrep` doesn't exist in Git Bash on Windows, which made one of my wait loops misbehave.

**What I learned:**
- Blameless postmortems: describe systems and decisions, not people.
- MTTA vs MTTR vs time-to-detect, and why the definition has to be written down.
- Spring `ObjectProvider` for optional dependencies, and `@ConditionalOnExpression` for beans that
  only exist when a setting is present.

## 2026-11-15 — M7: AI root-cause analysis

**Built:** a numbered evidence bundle per incident (alerts, distinct logs, all recent deployments,
retrieved runbook sections), a rule-based analyser, a Claude analyser (official Anthropic Java SDK,
`claude-opus-5-5`, structured outputs, effort high), an `AnalysisRunner` that falls back to the rule
-based answer on errors or refusals, guardrails that check every answer, JSONB storage of each answer
with its evidence (Flyway V10), and an ask/latest API. Frontend: an AI analysis panel on each incident
with the cause, a confidence bar, clickable citations, "Needs approval" badges and the evidence list.

**Decisions and why:**
- The model gets only the evidence bundle, and every item has an id it must cite (ADR-0008). That
  turns "trust me" into "check A2 and L1".
- The guardrails don't trust the model to follow the prompt. They check the output: fake citations are
  removed, an uncited cause loses confidence, destructive steps are flagged. They run on the rule-based
  answer too.
- A rule-based analyser that always works. It's the fallback when the API is down or refuses, the
  default without a key, and the baseline the LLM has to beat.
- Structured outputs instead of "please answer in JSON": the SDK derives the schema from a Java record,
  the API enforces it, and there's no fragile text parsing.
- All deployments go in the evidence, not only related ones, so the analysis can explicitly rule out
  the unrelated catalog-api release in the DB scenario.
- Log text is escaped and wrapped in `<untrusted_log>`. A log line can contain anything, including
  "ignore your instructions"; a test proves it can't break out of its element.
- The system prompt never changes between incidents, so it's a cacheable prefix.
- The Claude call sits behind a tiny `ClaudeGateway` interface, so everything else is tested with a fake.
- Same question within 30 s returns the stored answer: no duplicate cost from double-clicks.

**What broke / what confused me:**
- Docker Desktop stopped between sessions again; the integration tests and the stack both need it.
- A prompt test expected `checkout-api -> orders-db` but the code correctly escaped it to `-&gt;`.
- Adding the analysis panel broke five incident-page tests: their mock answered *every* URL starting
  with `/api/v1/incidents/i1`, including the new `/analysis` call, with the incident itself.
- I couldn't call the real Claude API without a key. The request shape and the JSON schema are
  tested offline (building the request runs the SDK's schema check), but answer quality isn't.

**What I learned:**
- Structured outputs with the Java SDK: `StructuredOutputConfig` + a record class, typed response.
- Claude Opus 5.5 always thinks; you tune depth with `effort`, not by turning thinking off.
- Handle `stop_reason: refusal` before reading the content.
- Prompt injection is defended in layers: escaping, labelling untrusted data, and validating output.

## 2026-11-15 — M6: Runbook knowledge base and retrieval

**Built:** runbooks and searchable chunks (Flyway V9), a Markdown chunker that keeps heading paths,
an injection-safe search query builder, full-text search with ranking and highlighted snippets,
five seeded runbooks, upload/delete for admins, runbook suggestions for incidents, and a retrieval
evaluation test. Frontend: runbooks list with search, runbook page (rendered Markdown), admin
upload form, and a "Suggested runbooks" panel on every incident.

**Decisions and why:**
- Full-text search before embeddings (ADR-0007). Our queries are exact error strings
  (`too many clients already`, `OOMKilled`), which keyword search is best at. It needs no API key,
  costs nothing and is deterministic, so I can test retrieval quality. I changed the original
  plan (pgvector embeddings) after looking at what the queries actually are.
- Chunk by heading and keep the path. "Verify" alone means nothing; "Orders DB connection
  exhaustion > Verify" can be cited.
- Heading words weigh more than body words (`setweight` A vs B).
- The `tsvector` is a generated column: PostgreSQL keeps it in sync, Java never writes it.
- At most two sections per runbook in results, so one long runbook can't crowd out the rest.
- Queries are built from plain words only. Log lines are untrusted text; they must not be able to
  inject `to_tsquery` operators.
- Snippets come back with `[[match]]` markers and are rendered as text. Runbooks are user content,
  so no HTML from them is ever rendered. `react-markdown` also ignores raw HTML by default.

**What broke / what confused me:**
- One frontend test failed about one run in three, only in the full suite. Cause: the default
  1-second timeout for `findBy`/`waitFor` was too tight when many test files run in parallel on a
  cold start, and some tests read the mocked request before the mutation had sent it. Fixed both:
  helpers now wait for the request, and the async timeout is 3 s.
- Seeded runbook slugs come from the title, not the file name, so my test expected the wrong slugs.
- `"for"` used up a slot in the capped query; added a small stop-word list in the builder.
- `ts_headline` strips `<service>` from snippets because it looks like an HTML tag. Known limit,
  written in the ADR.
- react-markdown pushed the main bundle to 459 kB; lazy-loading the runbook page brought it back to 340 kB.

**What I learned:**
- RAG is two separate problems: retrieval (finding the right text) and generation. Retrieval can
  be built and measured on its own, before any LLM is involved.
- PostgreSQL full-text search: `to_tsvector`, `to_tsquery`, `@@`, GIN indexes, `ts_rank_cd`, `ts_headline`.
- A flaky test is a bug in the test. Re-running until green hides it; find the race.

## 2026-11-15 — M5: Incidents, grouping and timeline

**Built:** log events and deployments (Flyway V7) written by the simulator during scenarios;
incidents, incident alerts and timeline entries (V8); a pure `AlertGrouper`; an `Incident`
aggregate with a strict state machine and optimistic locking; event listeners that open and grow
incidents; lifecycle, assignment and comment commands; list, detail (with probable origin) and a
merged, filterable timeline. Frontend: incidents list, incident detail with next-step actions,
assignment, resolution form, grouped alerts with reasons, timeline filters, comment box, nav badge.

**Decisions and why:**
- Group along the dependency graph plus a 10-minute window (ADR-0006). Time alone merges unrelated
  failures; resource alone splits one failure into many incidents.
- Each grouped alert stores a plain-English reason. If engineers can't see why alerts were
  grouped, they stop trusting the grouping.
- Alerts → incidents via events after commit, in a new transaction. Alert creation can never be
  blocked by an incident bug. Handling is idempotent because listeners can run twice.
- The `Incident` aggregate owns its rules (`acknowledge`, `resolve`...), so no service can skip a step.
- Alerts recovering doesn't auto-resolve the incident: a person confirms the fix and writes what
  fixed it, which is what the postmortem (M8) needs.
- `@Version` optimistic locking: two SREs clicking "acknowledge" at once get one success and one 409,
  not a silent overwrite.
- `UserDirectory` and `ResourceService.topology()` are the public faces of auth and resources; the
  incidents module never touches their repositories.
- The simulator's DB scenario records an unrelated catalog-api deployment just before the failure:
  a red herring the M7 AI analysis must not blame. Deployments of services an affected resource
  *calls* show in the timeline for the same reason.

**What broke / what confused me:**
- Assigning from the dropdown sent an empty user id. The select is controlled, so React resets
  its value right after the change event, and my mutation read `e.target.value` later inside a
  closure. Fix: copy the value into a variable first. A real bug caught by a test.
- A test couldn't find the grouping reason because "Why grouped: " and the reason were one text
  node. Gave the reason its own element (also nicer for styling).
- `@TransactionalEventListener` only fires inside a transaction by default. Events published
  outside one (tests, some code paths) would be silently dropped, so I set `fallbackExecution = true`.
- The incident number comes from a database sequence; `@Generated` tells Hibernate to read it back
  after insert instead of expecting Java to set it.

**What I learned:**
- Aggregates: put invariants inside the entity, not in services, so they can't be bypassed.
- Domain events keep modules decoupled; the cost is eventual consistency and a delivery gap that
  an outbox pattern would close.
- `@TransactionalEventListener(AFTER_COMMIT)` + `REQUIRES_NEW` is how you react to committed data in Spring.

## 2026-11-15 — M4: Alert rules engine

**Built:** `alert_rules` and `alerts` tables (Flyway V5) with ten default rules (V6), a pure
`RuleEvaluator`, a `windowStats` SQL query, an `AlertEngine` that runs every 30 s, `AlertFired` /
`AlertResolved` events, rule CRUD for admins, alert list and summary endpoints. Frontend: alerts
page (Firing / All tabs, durations), alert rules page with an admin form, firing-count badge in the nav.

**Decisions and why:**
- "For 5 minutes" means every sample in the window breaches *and* the data covers the window
  (ADR-0005). Averages would let a short spike fire; the coverage check stops 2 minutes of data
  from counting as 5.
- Resolve needs a full minute of normal values, so a struggling service doesn't flap.
- Missing data never resolves an alert. Silence is not recovery.
- Duplicate protection twice: the engine checks for a firing alert, and a partial unique index
  (`WHERE status = 'FIRING'`) makes duplicates impossible even if two runs overlap.
- The engine takes `now` as a parameter instead of reading the clock, so integration tests can
  insert samples at exact times and run the engine "five minutes later" without waiting.
- Alerts publish events instead of calling the incidents module. Alerts don't depend on incidents;
  M5 just adds a listener. That's how the modular monolith keeps its boundaries.
- Severity is copied onto the alert when it fires, so editing a rule later doesn't rewrite history.
- Shared `NotFoundException` / `ConflictException` → one place maps them to 404 / 409.

**What broke / what confused me:**
- The whole integration suite failed with `ExceptionInInitializerError` in the test base class.
  Docker Desktop had stopped, so Testcontainers couldn't start Postgres. A static initializer
  failure shows up as a confusing error in *every* test class.
- Vitest passed, but `npm run build` failed: Vitest strips types without checking them, and
  `tsc` found an implicit `any` in a test helper. CI runs `typecheck` separately for this reason.
- Deciding the "observed value" for the message: the window's min looks better for the rule
  but the latest value is what an engineer sees on the chart, so I used the latest.

**What I learned:**
- PostgreSQL partial indexes: a unique constraint that only applies to rows matching a `WHERE`.
- `(array_agg(value order by recorded_at desc))[1]` gets the latest value inside a `GROUP BY`.
- `@RecordApplicationEvents` lets a Spring test assert which events were published.

## 2026-11-15 — M3: Resources, metrics and the failure simulator

**Built:** resources + dependency graph + metric samples (Flyway V3), a seeded 7-resource checkout
topology (V4), `MetricStore` on JDBC, health status per resource, a simulator that writes metrics
every 10 s and backfills an hour on startup, four failure scenarios that admins can start, a
nightly retention job. Frontend: live dashboard (cards sorted worst-first, health summary,
scenario panel) and a detail page with five Recharts charts, dependencies and a time-range picker.

**Decisions and why:**
- Plain JDBC for metrics, JPA for everything else (ADR-0004). Hibernate can't batch inserts into a
  `BIGSERIAL` table, and the reads are aggregations SQL is good at: `DISTINCT ON` for the newest
  value, `date_bin` + `avg` for chart buckets.
- The database aggregates, not the browser: a 24-hour chart gets 120 points per metric, not 8,640.
- Scenarios follow the dependency graph: the root cause gets hit hardest, its dependents show
  symptoms. That's the realistic "one failure, many alerts" problem the incident module solves next.
- Fixed UUIDs for seeded resources: docs, tests and demos can refer to `orders-db` reliably.
- Scenario state in memory (`AtomicReference`), not the database: it's demo state and there's one
  instance. With several instances it would move to Postgres or Redis.
- Card status (snapshot) is not the same as an alert (condition held for N minutes). One noisy
  sample changes a colour; it shouldn't page anyone. That's M4.
- TanStack Query for polling and caching instead of hand-written `useEffect` loops: refetch
  interval, shared cache between dashboard and detail page, loading/error states for free.
- Lazy-loaded the chart page: the main bundle went from about 680 kB to 309 kB.

**What broke / what confused me:**
- Mockito's strict stubs failed a test with `UnnecessaryStubbingException`: when recent data
  exists, the backfill never loads resources, so my stub was unused. The fix was to stub only
  in the tests that need it. The error actually confirmed the code skips work correctly.
- The first `docker compose up --build` didn't recreate the containers, so I tested old code and
  got a 404 on the new endpoint. Always check the container "Up" time after a rebuild.
- jsdom has no `ResizeObserver`, which Recharts' `ResponsiveContainer` needs; added a stub in the
  test setup.
- Random data in tests is a recipe for flaky tests. Fixed: a seeded `Random(42)`, plus a
  property-style test that runs 500 ticks and asserts every resource stays healthy.

**What I learned:**
- `DISTINCT ON (a, b) ... ORDER BY a, b, time DESC` is the Postgres way to get the latest row per group.
- `date_bin(interval, ts, origin)` buckets timestamps to any interval (Postgres 14+).
- Index design follows queries: `(resource_id, metric, recorded_at DESC)` serves both the latest
  value and range reads; a separate `recorded_at` index serves retention deletes.

## 2026-11-15 — M2: Authentication and roles

**Built:** `users` table (Flyway V2), BCrypt passwords, JWT login (`/api/v1/auth/login`),
`/auth/me`, admin-only `/users`, three roles with `@PreAuthorize`, demo users seeded on
startup, a prod startup safety check. Frontend: API client, auth context, login page with demo
buttons, route guard, layout with role badge and sign out.

**Decisions and why:**
- Spring Security's resource server + Nimbus instead of a JWT library like jjwt: validation
  (signature, expiry, issuer) is done by battle-tested framework code, not by me.
- HS256 with one secret: the API issues and validates its own tokens. RS256 would only help if
  other services needed to verify them (ADR-0003).
- Same 401 message for unknown email and wrong password, and a dummy BCrypt check for unknown
  emails so the response time doesn't leak which emails exist.
- Role lives in the token, so `/auth/me` needs no database call. Downside: a role change only
  takes effect when the user's token expires (max 1 hour).
- The React route guard is only UX. Real protection is the backend rejecting requests.
- `ProductionSafetyCheck` crashes startup in prod if the dev secret is still set. A failed
  deploy is safer than a running app where anyone can forge tokens.

**What broke / what confused me:**
- Adding Spring Security made every endpoint require login, including `/ping`. `@WebMvcTest`
  slices also don't load my `SecurityConfig`, so I had to `@Import` it into the test.
- My `/users` RBAC test failed with a Jackson error: the endpoint returns a JSON *array* and the
  test read it as a `Map`. Bug in the test, not the code.
- Setting `JWT_SECRET=` (empty) in Compose didn't fall back to the `application.yml` default.
  Spring treats an empty env var as a real value. Moved the dev default into Compose.
- The demo user seeder put users into the test database and clashed with tests that create
  their own users. Disabled seeding for integration tests.

**What I learned:**
- How a JWT is built: header + claims + signature, Base64URL-encoded. Anyone can *read* the
  claims; the signature only proves nobody *changed* them. Never put secrets in claims.
- `@PreAuthorize("hasRole('ADMIN')")` checks for the authority `ROLE_ADMIN`; the converter adds
  the `ROLE_` prefix.
- 401 = "who are you?" (not authenticated), 403 = "I know who you are, but no" (not allowed).

## 2026-11-14 — M1: Walking skeleton

**Built:** Spring Boot 3.5 API on Java 21 with `/api/v1/ping` and Actuator health, PostgreSQL
(pgvector image) with Flyway, React + TypeScript + Vite + Tailwind web app with an API status
badge, Dockerfiles for both, Docker Compose for the full stack, GitHub Actions CI.

**Decisions and why:**
- Built the pipeline before any features (walking skeleton). Every later feature goes through
  tests, CI and Docker from day one, instead of trying to bolt them on at the end.
- Injected a `Clock` bean instead of calling `Instant.now()`. Tests can freeze time, which
  matters a lot later for alert rules like "error rate > 5% for 5 minutes".
- Used the `pgvector/pgvector:pg16` image from the start, even though embeddings come in M6,
  so I never have to switch databases halfway through.
- Testcontainers instead of H2 for integration tests: H2 is not PostgreSQL, so migrations
  could pass in tests and fail in production. Testcontainers runs the same image as Compose.
- Vite proxy in dev and nginx proxy in Docker, so the browser always sees one origin and the
  backend needs no CORS config.
- `/api/v1/ping` (no DB) and `/actuator/health` (checks DB) are separate: one answers "is the
  process alive?", the other "can it actually serve requests?".

**What broke / what confused me:**
- Testcontainers failed because Docker Desktop wasn't running. Integration tests need Docker.
- `@WebMvcTest` didn't find my `Clock` bean: test slices only load web components, not normal
  `@Configuration` classes. Fixed by giving the test its own fixed clock with `@TestConfiguration`,
  which also made the timestamp assertion exact.
- Docker Engine 29 rejects the API version used by older Testcontainers, so the version is
  pinned to 1.21.4 in the pom.

**What I learned:**
- Multi-stage Docker builds: the JDK and Maven are only in the build stage, the final image
  has just a JRE and the jar, and runs as a non-root user.
- Copying `pom.xml` before `src` in the Dockerfile caches dependency downloads between builds.
- JaCoCo can fail the build when coverage drops below a limit (80% here).

## 2026-11-14 — M0: Project setup and design

**Built:** GitHub repo, README, design doc (problem, scope, architecture, data model, API),
two ADRs, user stories with acceptance criteria, definition of done.

**Decisions and why:**
- Modular monolith instead of microservices (ADR-0001). The app has a few users and a few
  hundred metric samples per second. Microservices would add network calls, more deployments
  and distributed transactions without solving a real problem. Modules with clear boundaries
  give me the same separation, and I can still pull one out later if it needs to scale alone.
- AI only recommends, never executes commands (ADR-0002). An LLM can be confidently wrong, and
  a log line could contain text that tricks it (prompt injection). If it could run commands,
  one bad answer during an outage could make the outage worse. So it gives steps, a human runs them.
- Simulated AWS resources instead of a real account. Free, no risk of a surprise bill, and the
  same failure can be replayed every time I demo it. The ingestion side is designed so real
  metrics could replace the simulator later.

**What broke / what confused me:**
- The Mermaid architecture diagram had the same id (`API`) for a node and a subgraph, which
  breaks rendering. Fixed by pointing the arrow at the subgraph directly.
- Had to understand the difference between a design doc (what and how) and an ADR (one
  decision, the options, and why I picked one).

**What I learned:**
- An ADR records *why* a decision was made, so later nobody has to guess or repeat the debate.
- Acceptance criteria turn a user story into something testable: each AC becomes at least one test.
- Writing the out-of-scope list early stops the project from growing forever.
