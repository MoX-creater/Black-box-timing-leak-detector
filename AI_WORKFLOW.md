# AI Workflow Log

## 1. Overview

This is a solo four-day hackathon build.
The agent used was omnirush with GPT 6 Astra.
The workflow was to write planning documents first, one at a time.
Each implementation task was handled in its own session and commit.
Human approval gates were used before implementation and scope changes.

## 2. The workflow loop

- **Planning:** The agent wrote `PRD.md`, `AGENTS.md`, `PLAN.md`, and
  `TASKS.md` one at a time; I reviewed each before the next document.
- **Per task:** The agent re-read `AGENTS.md` and the relevant `TASKS.md`
  entry, showed a plan, waited for my OK, implemented, ran acceptance checks,
  pasted real output, and made one commit.
- **Human verification:** I checked `git status`, `git log`, and `npm test`
  before starting the next task.

## 3. Rules the agent works under

- Never invent benchmark numbers, thresholds, timings, or detection claims;
  benchmark results come only from real scripts in `/bench`.
- Route every random choice through the shared seeded PRNG; never use
  `Math.random()` or an unseeded random source.
- Keep the public web/API path demo-only; never accept arbitrary target URLs.
- Run `npm test` after changes, use reference-value tests for statistical code,
  count discarded/errors, and redact sensitive metadata.
- Ask before adding dependencies, changing the statistical approach or verdict
  semantics, or deleting/renaming files.
- Make small, focused conventional commits with one task per commit; keep
  pinned versions, lockfiles, Docker, and Compose aligned.

## 4. Log

<details>
<summary><b>Step 0 (context prompt)</b></summary>
<br>

**What the agent proposed**

- Asked five clarifying questions before writing anything.

**What I changed or caught**

- I answered public site scope, CLI scope, sensitivity threshold, deployment target, and demo app behavior.

**Outcome**

- Product scope was clarified before `PRD.md`.

</details>

<details>
<summary><b>T1.1 (bootstrap)</b></summary>
<br>

**What the agent proposed**

- Proposed Node `22.23.3`, `express@5.3.0`, and `undici@8.12.2`.

**What I changed or caught**

- I required verification that every version existed before pinning and required `.gitignore` in the same commit.

**Outcome**

- No version changed: local Node was `v22.23.3`; npm verified Express `5.3.0` and undici `8.12.2`.
- `.gitignore` was added in commit `0dfe7df`.

</details>

<details>
<summary><b>T1.2</b></summary>
<br>

**What the agent proposed**

- Added the `src/`, `public/`, `bench/`, and `test/` structure, a minimal ESM web health route, and stub service entrypoints for packaging tests.

**What I changed or caught**

- No changes needed.

**Outcome**

- Committed as `1cd8495`; `npm test` and the health smoke tests passed.

</details>

<details>
<summary><b>T1.3 (Dockerfile)</b></summary>
<br>

**What the agent proposed**

- Added the production Dockerfile and `.dockerignore`.

**What I changed or caught**

- The command sandbox crashed after writing files (`sandbox is not reachable`).
- The agent refused to claim checks passed, did not tick the task, and did not commit.
- I ran `npm test`, `docker build`, `docker run`, and `curl /healthz`, then pasted the output.

**Outcome**

- The agent verified both files against my output, ticked T1.3, and committed `548a8ce`.

</details>

<details>
<summary><b>T1.4 (Compose)</b></summary>
<br>

**What the agent proposed**

- Proposed a three-service Compose skeleton with `web`, `vulnerable`, and `fixed`, internal demo ports, and only the web port published.

**What I changed or caught**

- I required verification of `process.env.PORT`, service-specific healthcheck ports, explicit staging paths, and parsed port mappings.
- The Docker engine was down during the agent-side startup check, so I ran the startup checks myself after Docker Desktop was running.

**Outcome**

- `npm test`, Compose config, parsed port mappings, `/healthz`, and healthy `docker compose ps` output passed; only `web` published port 3000; `docker compose down -v` removed the containers and network.

</details>

<details>
<summary><b>T1.5 (Render skeleton)</b></summary>
<br>

**What the agent proposed**

- Proposed a launcher that starts web on `process.env.PORT`, vulnerable/fixed demos on ports 3001/3002, supervises child processes, and a Render Docker service with `/healthz`.

**What I changed or caught**

- I required no new dependency, no `.gitattributes` change, explicit staging paths, and exit-on-child-failure behavior.

**Outcome**

- `npm test` passed 5 tests; `render.yaml` validation, Docker build, launcher container health, child-failure test, and clean shutdown passed.

</details>

<details>
<summary><b>T1.6 (PRNG and clock)</b></summary>
<br>

**What the agent proposed**

- Proposed Mulberry32 with splitmix-style seed expansion, rejection-sampled bounded integers, half-open floats, and per-instance monotonic clocks.

**What I changed or caught**

- I required known seed-42 outputs, number/string seed tests, 10,000 float-range samples, fake-clock isolation, and a `src/`-only `Math.random`/`Date.now` check.

**Outcome**

- PRNG, clock, focused tests, and `npm test` passed; `rg` was unavailable, so an equivalent Node source scan passed.

</details>

<details>
<summary><b>T1.7 (request builder)</b></summary>
<br>

**What the agent proposed**

- Proposed a paired request builder for shared method/path/body shape/header sets, JSON/form serialization, cookies, overrides, warnings, and parsed hostnames.

**What I changed or caught**

- I required strict A/B compatibility checks, body-length warnings, normalized safe headers, automatic content types, value-free errors, hostname output, and tests for each rule.

**Outcome**

- Focused request-builder tests and `npm test` passed with 20 total tests; no dependencies or hosting actions were used.

</details>

<details>
<summary><b>T1.8 (authorization and redaction)</b></summary>
<br>

**What the agent proposed**

- Proposed a hostname authorization gate for both A/B requests, no-redirect transport options, redirect discard classification, safe-field redaction, and tests.

**What I changed or caught**

- I required exact URL hostname parsing, 127/8/::1/localhost rules, one warning before requests, credential/query stripping, explicit file modes, and the future README limitation line: `authorization gate is hostname-based and does not resolve DNS`.

**Outcome**

- Focused authorization tests and `npm test` passed with 28 total tests; no dependencies or hosting actions were used.

</details>

<details>
<summary><b>T1.9 (undici transport)</b></summary>
<br>

**What the agent proposed**

- Proposed direct `undici.request` with an injected shared dispatcher, monotonic timing, full body consumption, timeout/error classification, and safe result shapes.

**What I changed or caught**

- I required checking the installed v8.12.2 redirect API before coding, a local 302 server test, no `durationMs` on discarded results, whitelisted error codes, and explicit 100644 staging.

**Outcome**

- Focused transport tests and `npm test` passed with 33 total tests; direct undici request behavior returned one 302 without a second request.

</details>

<details>
<summary><b>T1.10 (statistics)</b></summary>
<br>

**What the agent proposed**

- Proposed Type 7 percentiles, tie-aware midranks, continuity-corrected tie-corrected Mann-Whitney normal p-values, and a high-accuracy direct-tail erfc implementation.

**What I changed or caught**

- I required independent SciPy/NumPy references, high-accuracy erfc, zero-variance handling, symmetry/edge/non-mutation/negative-duration tests, and explicit 100644 staging.

**Outcome**

- SciPy 1.16.3 / NumPy 2.1.3 reference values are recorded in `test/stats.test.js`; focused stats tests passed 8 tests and `npm test` passed 41 tests.

</details>

<details>
<summary><b>T1.11 (inference and detector)</b></summary>
<br>

**What the agent proposed**

- Proposed separate bootstrap/inference/verdict modules and an HTTP-independent seeded detector loop.

**What I changed or caught**

- I required one fixed warmup pair, no `warmupPairs` config, baseline classification without expected status, AS241 quantiles, conditional MDE, per-group discard gates, consecutive transport-failure handling, abort/progress support, fixed seed domains, final-look records, enum verdicts, typed pre-request config errors, and explicit inconclusive edge cases.

**Outcome**

- Focused inference/detector tests passed 13 tests; full `npm test` passed 54 tests; PLAN.md records the warmup and bootstrap semantics; no hosting actions or dependencies were used.

</details>

<details>
<summary><b>T1.12 (report envelope)</b></summary>
<br>

**What the agent proposed**

- Proposed a caller-timestamped, versioned configuration/observation/inference JSON report with allowlist redaction, validated counts/samples/statistics, stop/verdict consistency, and structured warnings.

**What I changed or caught**

- I required cross-field consistency rules, a visible provenance label per section, no `Date.now()`, bounded samples, a noise allowlist, and rejection of injected cookie/authorization/body/URL fields.
- I also required the detector's stop-reason constants to be exported before report implementation.

**Outcome**

- Added `src/report/index.js` and `test/report.test.js`; warning output is allowlisted to `BODY_LENGTH_DIFFERENCE` (`differenceBytes`) and `DISCARD_RATE_DIFFERENCE` (`rateA`, `rateB`) with no free text.
- The approved mechanical `STOP_REASON` export/literal replacement in `src/detector/index.js` is staged in this task's commit as the requested deviation.
- Focused report tests passed 12 tests; full `npm test` passed 66 tests.

</details>

<details>
<summary><b>Planning correction (A/B symmetry and healthz)</b></summary>
<br>

**What the agent proposed**

- The agent had documented a CLI example with a form body for B and proposed wording that treated `/healthz` as local-only.

**What I changed or caught**

- I caught that the plan's example contradicted the T1.7 A/B symmetry rule, and the agent made an unrequested password change that I had reverted; I also required healthz wording compatible with Render's health check.

**Outcome**

- `PLAN.md` now uses matching JSON body types with only identity values differing, and `TASKS.md` defines `/healthz` as a static readiness response that never probes or accepts a destination.

</details>

<details>
<summary><b>T2.1 (demo contract and scrypt helper)</b></summary>
<br>

**What the agent proposed**

- Proposed a shared byte-identical login response, deterministic in-memory users, async injectable scrypt, and one policy switch for the vulnerable/fixed work difference.

**What I changed or caught**

- I required the password-match result to stay out of the response, fixed-policy dummy hashing plus `timingSafeEqual`, precomputed stored/dummy hashes, exact counting-scrypt parity tests, fixed invalid-input output, and a demo-only comment for fixed credentials.

**Outcome**

- Added `src/demos/auth.js` and `test/demo-contract.test.js`; focused demo-contract tests passed 8 tests and full `npm test` passed 74 tests.
- A separate real-machine scrypt timing measurement was run and was not written into code or docs.
- T2.2 was not started.

</details>

<details>
<summary><b>T2.2 (vulnerable and fixed demo processes)</b></summary>
<br>

**What the agent proposed**

- Proposed replacing the stub process behavior with shared auth routes while preserving the existing `stub.js` entrypoint, Compose ports, launcher process names, and healthcheck contract.

**What I changed or caught**

- I required one serialized response path with explicit content headers, disabled `x-powered-by` and ETags, fixed parse/size/invalid/500 bodies, strict mode validation, no request logging, and real-listener smoke coverage.
- The existing health test used `serviceName: "stub"`; because unknown modes now throw, it was minimally updated to pass an explicit valid fixed mode while retaining its health label.

**Outcome**

- Updated `src/demos/stub.js` and added `test/demos.test.js`; vulnerable/fixed call-count parity, response/header equivalence, parser/size errors, fixed 500 handling, mode validation, health behavior, and real-listener requests passed.
- Focused demo/health tests passed 11 tests; full `npm test` passed 83 tests.
- T2.3 was not started.

</details>

<details>
<summary><b>T2.3 (seeded demo noise)</b></summary>
<br>

**What the agent proposed**

- Proposed a pre-authentication middleware using a domain-separated seeded PRNG, bounded SHA-256 work, named environment-selected presets, and a serializable noise configuration for later reports.

**What I changed or caught**

- I required on-machine SHA-256 measurements before tuning, heavy-tail spike fields, a synchronous per-process draw counter, independent streams across auth policy and user identity, explicit upper bounds, a `jitter` maximum-rounds field, and all preset tuning marked TBD.
- The existing report envelope therefore received the minimal allowlist/copy support for `spikeProbability`, `spikeMultiplier`, and benchmark status.

**Outcome**

- Added `src/demos/noise.js` and `test/noise.test.js`; updated `src/demos/stub.js`, `src/report/index.js`, and `test/report.test.js`.
- Focused noise/report tests passed 21 tests; the focused demo/health/noise set passed 19 tests; full `npm test` passed 92 tests.
- T2.4 was not started.

</details>

<details>
<summary><b>T2.4 (Compose and internal demo wiring)</b></summary>
<br>

**What the agent proposed**

- Proposed environment-only internal target configuration, explicit demo noise propagation, launcher loopback binding, and Docker acceptance checks without adding a web reachability route.

**What I changed or caught**

- I required a standalone validated target-map module with exactly `vulnerable` and `fixed`, no route, noise variables only on demo services, Compose/launcher parity tests, and host-access checks for refused/timeout demo ports.

**Outcome**

- Implemented the code and non-Docker checks; focused wiring/target/launcher/health tests passed 9 tests and full `npm test` passed 97 tests.
- User-run Docker acceptance passed: Compose config had only web published, all three services became healthy, web-container requests reached both demos with HTTP 200, host curl to ports 3001/3002 returned exit 7, and `docker compose down -v` removed the stack.

</details>

<details>
<summary><b>T2.5 (CLI detector command)</b></summary>
<br>

**What the agent proposed**

- Proposed `npm run detect` with built-in `parseArgs`, explicit TBD detector inputs, request-builder/authorization/transport/detector/report wiring, redacted stdout or atomic `--out` output, and tested local/external fixtures.

**What I changed or caught**

- I required removal of `--body`, config-only A/B bodies, env/cookie-file secret references, no flag-value echoing, final report validation, overwrite protection, SIGINT abort/dispatcher cleanup, mandatory seed, and injected-only authorized external testing.

**Outcome**

- Added `src/cli/index.js`, `test/cli.test.js`, and local/non-localhost fixture templates; added the `detect` npm script.
- Focused CLI tests passed 8 tests; full `npm test` passed 105 tests.
- T2.6 was not started.

</details>

<details>
<summary><b>T2.6 (reproducible benchmark runner)</b></summary>
<br>

**What the agent proposed**

- Proposed a seeded target × noise × trial matrix with fresh demo processes, per-trial detector seeds, provenance-rich output, Wilson intervals, a naive mean-threshold baseline, and an explicit unavailable state.

**What I changed or caught**

- I required a fresh process per target/preset/trial, full-run request/time estimates gated by `--yes-full-run`, explicit baseline thresholds/notes and separate seeds, failed-trial denominators, Wilson edge tests, CPU count/free-text provenance notes, atomic validated output, and no full run or `bench/results.json` write in this task.

**Outcome**

- Added `bench/run.js` and `test/bench.test.js`; the runner supports tiny smoke output to a temporary file, full-run gating, unavailable output, per-cell process lifecycle, baseline records, and Wilson confidence intervals.
- Focused benchmark tests passed 7 tests and `npm test` passed 112 tests; `bench/results.json` was not created and T2.7 was not started.

</details>

<details>
<summary><b>T2.7 (deterministic demo/CLI integration coverage)</b></summary>
<br>

**What the agent proposed**

- Proposed real vulnerable/fixed CLI runs plus local status-mismatch, reset, timeout, redirect, redaction, accounting, and same-seed reproducibility scenarios using process-exec-path child processes and ephemeral listeners.

**What I changed or caught**

- The first shared real-demo configuration used 4 samples per group and was underpowered: the vulnerable run produced `INCONCLUSIVE` with final p-value `0.030382821976577514` against alpha `0.025`.
- I required a calculation before changing it; the best 8-vs-8 separated-sample p-value is `0.0009391056991171899`, below `0.025`.
- The fix was a larger sample budget, not a seed change.

**Outcome**

- Added `test/integration.test.js` with the shared `maxValidPerGroup: 8`, `lookBatchPerGroup: 4`, `minValidPerGroup: 4`, `maxAttempts: 20`, unchanged seed, and noise preset `none`.
- Focused T2.7 tests passed 7 tests; vulnerable produced `LEAK`, fixed produced `NO_LEAK_DETECTED`; full `npm test` passed 119 tests.
- T3.1 was not started.

</details>

<details>
<summary><b>Windows test-spawn compatibility</b></summary>
<br>

**What the agent proposed**

- The agent investigated a Windows-only `spawn EINVAL` failure in the CLI integration tests.

**What I changed or caught**

- The sandbox could not reproduce the failure because it runs in a Linux environment; the reported cause was spawning `npm.cmd` without a shell on Windows.

**Outcome**

- Renamed the CLI test helper to `runNodeDetect` and changed it to spawn `process.execPath` with `src/cli/index.js` directly and `shell: false`; bench and launcher tests had no npm/.cmd spawn pattern.

</details>

<details>
<summary><b>Windows timeout integration stability</b></summary>
<br>

**What the agent proposed**

- The real-socket timeout integration test was flaky on Windows in two observed ways: it once returned `data-quality-failure` and once produced empty stdout before report parsing.

**What I changed or caught**

- The deterministic detector unit test already covers consecutive-failure stopping; the real timeout path belongs in the transport tests rather than a timing-sensitive integration test.

**Outcome**

- Replaced only the timeout integration scenario with an injected transport returning `reason: "timeout"` and `errorCode: "UND_ERR_HEADERS_TIMEOUT"`; retained the real connection-reset integration test.
- Real timeout classification remains covered by `test/http-transport.test.js`.
- Three consecutive full `npm test` runs each passed 119 tests.

</details>

<details>
<summary><b>T3.1 (demo-only target API and start validation)</b></summary>
<br>

**What the agent proposed**

- Proposed a static public metadata route, exact JSON start schema, safe API errors, and a placeholder `202` response without starting detector work.

**What I changed or caught**

- I required the PLAN `status: "running"` shape to remain explicitly placeholder-only, a synchronous per-process run counter, route-local 1 KB strict JSON parsing, exact key and prototype-pollution rejection, fixed errors, no CORS, no-store API responses, query-agnostic health checks, and noise advertisement from validated `DEMO_NOISE_PRESET` without reading seed or jitter.

**Outcome**

- Added the allowlisted `/api/targets` and validation-only `/api/scans` routes plus `test/api-targets.test.js`; only public labels were added to `src/server/targets.js`.
- The focused API test passed 7/7.
- Default parallel `npm test` exposed the environment-sensitive launcher startup race; `UV_THREADPOOL_SIZE=1 npm test` passed 126/126.
- T3.2 scan execution was not started.

</details>

<details>
<summary><b>T3.2 (bounded run management, rate limiting, and cleanup)</b></summary>
<br>

**What the agent proposed**

- Proposed an in-memory run manager with server-owned demo requests, a shared keep-alive dispatcher, bounded lifecycle state, seeded run IDs, rate limiting, active-run limits, abortable deadlines, retention, disconnect cleanup, and shutdown cleanup.

**What I changed or caught**

- I required 8-vs-8 web detector settings with all rule constants marked TBD, the best-case p calculation against `alphaAtLook`, `TRUST_PROXY_HOPS` with `req.ip` and no direct forwarded-header parsing, a shared-key global bound of 3, fixed failure codes, bounded env-configurable durations, injected detector/scheduler tests, and no persistent history.
- The first full-suite verification was blocked by a crashed sandbox.
- After recovery, the launcher-equivalent web startup exposed a T3.2 startup regression: static detector/report/Undici imports delayed readiness beyond the existing 5-second launcher health wait.

**Outcome**

- Added `src/server/run-manager.js`, lazy-loaded the heavy detector/report/Undici graph on first scan to restore startup readiness, wired manager lifecycle into `src/server/app.js` and `src/server/index.js`, and added `test/run-manager.test.js`.
- Focused manager tests passed 12/12; API tests passed 8/8; three subsequent `npm test` runs each passed 139/139.
- `test/api-targets.test.js` existing assertions were preserved; only manager injection and the new admission-limit test were added.
- T3.3 was not started.

</details>

<details>
<summary><b>T3.3 (snapshot polling and SSE progress events)</b></summary>
<br>

**What the agent proposed**

- Proposed sanitized polling snapshots, native SSE event delivery, bounded shared-edge histograms, fixed safe failures, late-attach replay, keepalives, connection caps, and subscriber-aware grace cleanup.

**What I changed or caught**

- I required the exact run-ID gate, `text/event-stream` no-buffer headers, an injected 15-second keepalive scheduler, an eight-connection cap with a fixed 429 envelope, a five-second configurable last-subscriber grace period, two-subscriber isolation, finite-only histogram bins, no raw progress/event retention, and explicit privacy tests for seeds, keys, hosts, ports, and errors.

**Outcome**

- Added snapshot/SSE routes and lifecycle APIs in `src/server/run-manager.js` and `src/server/app.js`, added progress-only accepted samples in `src/detector/index.js`, and added `test/progress-api.test.js`.
- The focused T3.3 suite passed 11/11; serial `npm test -- --test-concurrency=1` passed 150/150 three times.
- Plain parallel `npm test` hit the repository's existing fixed-port launcher startup race; the launcher test passed alone and the serial suite passed.
- T3.4 was not started.

</details>

<details>
<summary><b>T3.4 (dashboard functional scan flow)</b></summary>
<br>

**What the agent proposed**

- Proposed browser-native controls, metadata-driven target/noise choices, exact scan-start payloads, EventSource with polling fallback, safe text rendering, and static Express serving.

**What I changed or caught**

- I required a behavioral fake-DOM/fetch test for the exact POST body and synchronous button disable, the exact self-only CSP, explicit static/API/health route order, ignored dotfiles and traversal rejection, one state object with run-ID filtering, terminal cleanup, five-poll failure stop, 429 cooldown, retained histogram bins, and the bounded NO LEAK sensitivity explanation.

**Outcome**

- Added `public/index.html`, `public/styles.css`, and `public/app.js`; added Express static serving and safe headers in `src/server/app.js`; added `test/dashboard.test.js` with static contract checks and fake-DOM behavior.
- The focused dashboard suite passed 5/5.
- Both requested plain `npm test` runs reached 154/155 with only the repository's existing parallel fixed-port launcher startup race failing; serial `npm test -- --test-concurrency=1` passed 155/155.
- T3.5 was not started.

</details>

<details>
<summary><b>Launcher reliability fix after T3.4</b></summary>
<br>

**What the agent proposed**

- Investigated the user's repeated plain-suite launcher failure and compared web startup against the T3.2 baseline at `effd825`.

**What I changed or caught**

- I required a real timing comparison, an ephemeral web port, and a generous health polling deadline without touching detector or verdict logic.

**Outcome**

- Five cold measurements of importing `src/server/app.js` plus first `/healthz` were current: 2976, 2520, 2116, 2339, and 2300 ms (median 2339 ms); `effd825`: 2282, 2445, 2423, 2347, and 2479 ms (median 2423 ms).
- The T3.4 static middleware did not make startup slower.
- Updated `test/launcher.test.js` to reserve a free web port and poll all health routes for up to 30 seconds.
- Three plain `npm test` runs passed 155/155; `node --test test/launcher.test.js` passed 2/2.
- No detector, verdict, hosting, Docker, or T3.5 changes.

</details>

<details>
<summary><b>T3.5 (SVG histograms and evidence details)</b></summary>
<br>

**What the agent proposed**

- Proposed bounded accepted-sample histograms, accessible evidence rendering, and a narrow additive evidence projection for completed snapshots and `scan:complete`.

**What I changed or caught**

- I required named-field server projection, allowlisted structured warnings, unchanged progress contracts, unavailable/null handling, empty-group and zero-range rendering, fixed SVG defs, responsive `viewBox`, scrollable data tables, and fake-DOM checks for progress-to-complete updates without `innerHTML`.

**Outcome**

- Added sanitized `evidence` fields to completed snapshots/events in `src/server/run-manager.js`, inline SVG histogram/table rendering and evidence fields in `public/index.html`, `public/styles.css`, and `public/app.js`, plus `test/t35-evidence.test.js` and dashboard behavior coverage.
- Existing `test/progress-api.test.js` was not modified and passed unchanged.
- Focused dashboard/evidence/progress tests passed 19/19.
- Three plain `npm test` runs passed 158/158 each.
- T3.6 was not started.

</details>

<details>
<summary><b>T3.6 (report download and Benchmarks page)</b></summary>
<br>

**What the agent proposed**

- Proposed a retention-bounded report route with fixed download headers, package/git-supplied build metadata, a fixed read-only benchmark artifact route, and a CSP-safe unavailable/complete static page.

**What I changed or caught**

- I required no placeholder `bench/results.json`, explicit missing/unavailable benchmark state, provenance/measured rendering with Wilson intervals and baseline comparison, dashboard link visibility only for the matching completed run, fixed 404/410 report errors, and no T4.1 work.

**Outcome**

- Added `GET /api/scans/:runId/report`, retention-aware `getReport()`, package/git build metadata, dashboard JSON download action, `/benchmarks`, fixed `/bench/results.json`, `public/benchmarks.html`, and DOM-only `public/benchmarks.js`.
- Added report retention/header tests, unavailable/complete benchmark page tests, and static CSP/route tests.
- Focused report/dashboard/benchmark tests passed; plain `npm test` passed 163/163.
- `bench/results.json` remains absent and no benchmark numbers were created; T4.1 was not started.

</details>

<details>
<summary><b>T3.x warmup reliability fix</b></summary>
<br>

**What the agent proposed**

- Reproduced the first-scan path with real demo listeners, an ephemeral web listener, immediate API starts, and printed report warmup records including duration.

**What I changed or caught**

- The controlled cold run produced accepted HTTP 200 warmups (about 224–363 ms for the slower first requests), not a timeout; the suspected 5-second timeout was not observed and the existing timeout remains env-configurable at 5 seconds.
- I required the fix to address the verified cold path without weakening detector logic or changing timeout semantics.

**Outcome**

- Added shared runtime warming for detector/report imports and the lazy undici Agent after web `listening`; the first scan awaits that same promise to close the startup race.
- Added `test/web-integration.test.js` using real demos, real web app, real sockets, first-scan assertions, warmup-record assertions, and vulnerable `LEAK`/fixed non-`LEAK` checks.
- T3.6 was not started.

</details>

<details>
<summary><b>T3.6 (report download and strict Benchmarks artifact)</b></summary>
<br>

**What the agent proposed**

- Implemented the approved retention-bounded report download and benchmark page without touching Docker or creating `bench/results.json`.

**What I changed or caught**

- I required validated run IDs with fixed 404/410 envelopes, a bounded oldest-first expired-ID marker set, a fixed attachment filename, no-store headers, same-run report validation/redaction, package/env-only build metadata, an explicit fixed benchmark artifact route, full provenance/trial/aggregate/baseline type validation, stored Wilson intervals, missing numeric values as `unavailable`, and no `innerHTML`.

**Outcome**

- Added the report route, web-only report projection, package/GIT_COMMIT metadata, strict benchmark artifact validation, CSP-safe DOM rendering, a synthetic fixture under `test/fixtures`, and focused route/page/build tests.
- Focused tests passed 35/35; plain `npm test` passed 177/177.
- `bench/results.json` remains absent, the Dockerfile was not touched, and T4.1 was not started.

</details>

<details>
<summary><b>T3.7 (dashboard accessibility and responsive polish)</b></summary>
<br>

**What the agent proposed**

- Proposed small browser-native improvements for labels, keyboard reachability, responsive layout, verdict contrast, reduced motion, and histogram text alternatives without changing inference, report schemas, or histogram data.

**What I changed or caught**

- I approved implementation only after requiring WCAG AA contrast reporting, a dependency-free real-render regression using a fixed report fixture, a polite progress live region that does not announce every sample, shared styling on `/benchmarks` without changing its wording or numbers, and no inline CSS/scripts or `innerHTML`.

**Outcome**

- Added a skip link, semantic progress live-region behavior that announces look milestones rather than each sample, an exact histogram text alternative derived from rendered bins, `:focus-visible` styles, narrow-screen layout/touch-target rules, reduced-motion handling, and shared palette variables for both pages.
- The fixed fixture is rendered through `createDashboard` using the existing dependency-free `FakeDocument`/`FakeElement` DOM harness; the test asserts exact fixture-derived verdict text and histogram text/data.
- WCAG ratios are: body/page 15.14:1, body/panel 16.27:1, eyebrow/page 6.10:1, muted/page 5.75:1, muted/panel 6.17:1, heading/panel 10.09:1, link/page 7.73:1, link/panel 8.31:1, button/action 8.31:1, error/panel 7.41:1, idle 5.45:1, running 6.40:1, leak 5.97:1, safe 6.16:1, warning 5.84:1, subtle labels 5.64:1, warning/panel 6.22:1; all meet 4.5:1.
- The first regression assertion incorrectly expected lowercase fixture keys; after confirming the UI's uppercase A/B label logic was unchanged from HEAD, it was corrected to build and compare the exact uppercase fixture-derived string.
- Targeted dashboard tests passed 8/8; plain `npm test` passed 189/189.
- No T4.6 work was started.

</details>

<details>
<summary><b>T4.1 (real benchmark matrix)</b></summary>
<br>

**What the agent proposed**

- Proposed and ran one real 8-vs-8 matrix with vulnerable/fixed targets, none/low/high noise, one master seed, and 30 trials per cell.

**What I changed or caught**

- I approved the revised budget and count, supplied the Windows run output, accepted the explicit Node v24.13.1 versus pinned Node 22.23.3 runtime deviation, and confirmed the run must not be repeated because the deviation is an environment matter rather than a result.
- The artifact scanner's single hostname hit was a false positive from relative filenames in `provenance.runnerCommand` (`run.js`, `config.json`, `results.json`); no real hostname, path, username, URL, or port was present.

**Outcome**

- Stage-1 fixes `e1d9621` (master/derived seed provenance and dual-validator smoke coverage) and `e2bee6f` (hermetic unavailable benchmark assertion) preceded the run.
- The real artifact validated with both validators: 180 trials, 6 cells x 30, 0 failed trials, 180 derived seeds, all baselines `unavailable`, and all Wilson denominators retained.
- `provenance.benchmarkStatus` remains `TBD until a real full run is completed`; baseline `samplesPerGroup` is 20 while entries are unavailable; both observations are flagged for T4.2.
- Future runs and T4.6 use Node 22.23.3.
- T4.2 was not started.

</details>

<details>
<summary><b>T4.2 (scoped calibration and evidence wording)</b></summary>
<br>

**What the agent proposed**

- Proposed calibrating defaults only when a value was traceable to committed benchmark evidence and the selection rule did not overclaim.

**What I changed or caught**

- I approved aligning future full-run defaults to the tested 8-vs-8/30-trial matrix, correcting future benchmark-status wording, exposing recorded OS/CPU/Node/commit provenance, labeling sensitivity as a measured run-specific MDE, and documenting the tested scope.
- I required no result-artifact edits, no full rerun, no threshold calibration, and no statistical or verdict semantic changes.

**Outcome**

- Updated runner defaults and future status labels with regression tests; added committed-artifact invariant/aggregate/Wilson tests; updated Benchmarks/dashboard wording and provenance display; narrowed PRD/PLAN TBD language.
- Most defaults remain TBD because T4.1 varied neither candidate values nor failure boundaries; the default sensitivity threshold remains TBD, noise values remain tested presets rather than guarantees, and the unavailable baseline's `samplesPerGroup: 20` remains nominal configuration only.
- The Windows Node v24.13.1 versus pinned Node 22.23.3 disclosure still applies; future runs and T4.6 use Node 22.23.3.
- T4.2 did not run the full benchmark or edit `bench/results.json`.

</details>

<details>
<summary><b>T4.3 (launcher/Docker code and local verification complete)</b></summary>
<br>

**What the agent proposed**

- Proposed preserving the Compose web-only Docker default while using Render's explicit `node src/launcher.js` command for the three-process image.

**What I changed or caught**

- I required the first scan immediately after web readiness with no separate warm-up request, both vulnerable/fixed scan results, SIGTERM orphan verification, and no Render/host actions.
- I approved adding `TRUST_PROXY_HOPS=1` to `render.yaml`.
- I will enter Render settings by hand, and they must match `render.yaml`: free plan, Docker command `node src/launcher.js`, health path `/healthz`, and `TRUST_PROXY_HOPS=1`.

**Outcome**

- Added a launcher startup gate so the Render web child does not listen until both loopback demo health checks pass; Compose behavior remains unchanged because its web service still uses the Dockerfile's default `node src/server/index.js` and separate demo services.
- Added launcher regression coverage for immediate vulnerable/fixed scans and no `warmup-failed`.
- The user-supplied Docker verification passed: the pinned Node 22.23.3 image built, the explicit launcher command started, `/healthz` and `/` returned 200, the immediate vulnerable/fixed scans returned `LEAK` and `NO_LEAK_DETECTED` without `warmup-failed`, and `docker stop` exited 0 with no running container remaining.
- Live Render checks remain **pending user confirmation**; T4.3 is not ticked and T4.4 was not started.

</details>

<details>
<summary><b>T4.4 (README and operational runbook)</b></summary>
<br>

**What the agent proposed**

- Proposed documenting exact setup, development, testing, benchmark, Docker, Compose, CLI, environment, and Render workflows without adding dependencies or fabricating evidence.

**What I changed or caught**

- I approved creating `README.md` and `.env.example`, documenting shell-based environment injection without implying automatic `.env` loading, keeping the committed benchmark artifact untouched, using `docker compose down` without `-v`, and recording qualitative cold-start guidance without unprovided timing numbers.
- `render.yaml` exists and remains the source of truth; no Render configuration deviation was needed.

**Outcome**

- Added `README.md` with the receptionist analogy, live demo link, exact commands, CLI schema and authorization gate, A/B symmetry, safety/redaction boundaries, committed benchmark observations and reproduction rules, limitations, and the Render Docker Command trap.
- Added `.env.example` containing only source-read environment names with safe values; the existing `.gitignore` already excludes `.env` and `.env.*` while allowing `.env.example`.
- Verified `npm ci`, `npm test` (182/182), `npm run bench` estimate-only behavior, `npm run dev` with `/healthz` 200, and `npm run detect -- --help`/`npm run bench -- --help`; Docker build/run and Compose commands were **not run here** because Docker is unavailable.
- `bench/results.json` was not run or modified, `--yes-full-run` was not used, and T4.5 was not started.

</details>

<details>
<summary><b>T4.5 (final safety, determinism, and scope audit)</b></summary>
<br>

**What the agent proposed**

- Audited repository hygiene, deterministic randomness and monotonic timing, web/API and CLI safety, redaction, tests, Docker/Compose statically, dependency pins, portability, secrets, and honesty wording before making scoped fixes.

**What I changed or caught**

- I accepted the read-only findings and approved the Dockerfile healthcheck, authorization edge tests, forwarded-IP integration coverage, final generic web error handling, and the deterministic real-timing test fix.
- Docker commands remain my responsibility; npm pinning is deferred until I report what the base image bundles.
- No benchmark run or dependency change was approved.

**Outcome**

- Corrected the Dockerfile `HEALTHCHECK` and added a static `vm.Script` regression test; changed `npm test` to use `--test-concurrency=1`; kept one structural real end-to-end smoke per demo while removing real-timing verdict assertions from integration/launcher/web tests; preserved all three verdict paths in injected detector fixtures.
- The ten-run post-fix sequential check passed 10/10 with 0 failures at 13.8–14.1 seconds per run on Node v24.13.1; the pre-change sequential check also passed 10/10, with one cold 14.3-second run and subsequent runs around 5 seconds.
- The observed contention-induced fixed-demo `LEAK` is documented as informal smoke evidence, not a benchmark result, with a future load/contention gate noted as needing approval.
- Plain `npm test` passes 187/187.
- Docker/Compose runtime verification and npm base-image version verification remain pending user-provided output.
- T4.5 is complete; T4.6 was not started.

</details>

<details>
<summary><b>T4.6 (clean-clone release path)</b></summary>
<br>

**What the agent proposed**

- Proposed a disposable clean-clone verification covering `npm ci`, plain `npm test`, the Compose build/start/health path, both demo scans, dashboard routes, published-port scope, and teardown.

**What I changed or caught**

- I ran the verification from a fresh GitHub clone under `/c/tmp/clean-check/clean-checkout` outside OneDrive and supplied the complete output.
- The host reported Node v24.13.1/npm 11.8.0, so npm emitted the expected pinned-engine warning; this did not fail the checks.

**Outcome**

- The clean clone passed `npm ci`, plain `npm test` with 187/187 tests, `docker compose up --build -d`, and the `/healthz` wait.
- The vulnerable scan returned `LEAK` with `leak-detected`; the fixed scan returned `NO_LEAK_DETECTED` with `max-samples-no-leak`.
- `/` and `/benchmarks` both returned 200.
- `docker compose ps` showed only host port 3000 published, with demo ports internal, and `docker compose down -v` passed.
- An initial helper attempt had a Git Bash Node/TTY wrapper issue and was not accepted; the corrected rerun passed all runtime checks.
- T4.6 is complete; no T3.7 work was started.

</details>

## 5. Where the agent helped vs. where I intervened

**The agent helped by:**

- Asking clarifying questions before drafting the product requirements.
- Turning the approved scope into reviewed planning documents and task-sized
  implementation steps.
- Implementing T1.1 and T1.2 with acceptance checks, then reviewing T1.3
  against the verification output I supplied.

**I intervened by:**

- Supplying the product decisions that resolved the five initial questions.
- Requiring version verification and same-commit `.gitignore` coverage for T1.1.
- Running T1.3 verification by hand after the sandbox failure and supplying
  the real output before the task was ticked and committed.

## 6. Honest limitations

- The agent's command sandbox failed once during T1.3.
- I ran some T1.3 verification by hand and supplied its output.
- All benchmark numbers will come from scripts in `/bench`, never from the
  agent's memory.
