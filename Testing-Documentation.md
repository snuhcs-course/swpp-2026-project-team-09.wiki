# SNU Now: Testing Documentation

**Team 9, Bonnie and Claude:** 김태현 · 안진영 · 윤유상 · 함재현
**Version:** 2.0 (Iteration 2), draft · **Last updated:** 2026-10-22

This page is the team's testing strategy and its results, kept separate from the [Design Documentation](Design-Documentation). Each activity has a **Plan** (what is tested, how, by whom, to what standard) and **Results** (what was measured, against the plan). Plans are commitments: once submitted, a goal is not rewritten; a revised goal is added next to the original with the reason in that iteration's Results.

| Section | First required | Status |
| --- | --- | --- |
| [1. Test Responsibility & Schedule](#1-test-responsibility--schedule) | Iteration 2 | Plan written |
| [2. Unit & Integration Testing](#2-unit--integration-testing) | Iteration 2 | Plan and first results |
| [3. AI Module Testing](#3-ai-module-testing) | Iteration 3 | To be completed in Iteration 3 |
| [4. Acceptance Testing](#4-acceptance-testing) | Iteration 3 (plan), 4 (results) | To be completed in Iteration 3 |
| [5. Alpha & Beta Testing](#5-alpha--beta-testing) | Iteration 5 | To be completed in Iteration 5 |

---

## 1. Test Responsibility & Schedule

### Who

SNU Now is a client–server system: one app, an admin site and four servers ([Design Documentation](Design-Documentation), section 2). Each component has an owner who keeps its tests healthy and reviews test changes in it.

| Component | What its tests cover | Owner |
| --- | --- | --- |
| main-server (NestJS) | REST API, auth, Quests and Parties, Friends, location sharing, timetable, menus, shuttle, Global Events, the AI Assistant | 윤유상 (the Assistant module: 함재현) |
| match-server | matching rounds and placement | 윤유상 |
| socket-server | live signals and positions over Socket.IO | 윤유상 |
| worker-server | Collections: menus, events, shuttle | 윤유상 |
| admin (Next.js) | the admin site's pages and its server calls | 김태현 |
| mobile (Expo / React Native) | screens, features, the API client, the map, on-device timetable OCR | 안진영, 함재현 |
| flow-tests | demo flows across the four running servers | 김태현 |
| infra (deploy and release scripts, k8s manifests, Terraform) | the Dev Server's deploy, Releases, Production on EKS | 김태현 |
| AI evaluation (`main-server/eval/`, from Iteration 3) | the Assistant's benchmark | 안진영 |

**Policy for new code.**
- The author of a change writes its tests and submits them **in the same pull request**. A feature PR without tests for its new behaviour is sent back in review.
- A bug fix comes with a test that fails before the fix and passes after it.
- Every PR to the main line (`2.0/Main` in Iteration 2) gets a review by another member before it is merged; the reviewer checks the tests as well as the code.
- Code written with an AI agent follows the same rules; the PR says how it was tested.

### When

| When | What runs | Where |
| --- | --- | --- |
| Every push to any branch, so every PR | per component: `pnpm lint`, `pnpm format:check`, `pnpm typecheck`, `pnpm test` (main-server, match-server, socket-server, worker-server, admin, mobile, flow-tests); `deploy-scripts` and `release-script` (shellcheck + bats); `terraform` (fmt, validate); `manifests` | GitHub Actions, [`.github/workflows/ci.yml`](https://github.com/snuhcs-course/swpp-2026-project-team-09/blob/2.0/Main/.github/workflows/ci.yml) |
| Before a merge to the main line | every CI job of the PR's head commit green, and an approving review | team rule (see below) |
| Before a deploy | the Dev Server deploys `development` only when the five server checks pass; a Production Release waits for every CI job of its commit | `infra/deploy`, `.github/workflows/release.yml` |
| End of each iteration | coverage of every component (section 2.2), recorded on this page | by hand, the commands in 2.1 |
| Manually, from Iteration 3 | the AI Assistant's benchmark (`pnpm eval`), which calls the real model and costs credit | `main-server/eval/` |

**Tests that must pass before a merge:** all CI jobs listed above. This is a team rule; GitHub does not enforce it yet (`2.0/Main` has no branch protection or required checks). A job that fails for a reason outside the code (for example a runner timing out while downloading pnpm) is re-run, and the PR is merged only once it is green.

---

## 2. Unit & Integration Testing

### 2.1 Plan

#### Test levels

| Level | Meaning in this project | Where |
| --- | --- | --- |
| Unit | one module, function or component in isolation; only boundaries (fetch, native modules, the clock) are faked | mobile and admin (`__tests__/`), the AI benchmark's scorer (`main-server/test/eval-*`) |
| Integration | a server started in-process (`startApp`) against **real** PostgreSQL and Redis containers, driven through its HTTP API or socket; outside services are stubbed | every server's `test/*.e2e-spec.ts` |
| System | the four servers running together in Docker Compose, driven like the app | `flow-tests/` |

The servers are tested mostly at the integration level on purpose: their logic lives in queries, transactions and Redis expiries, which a unit test with a mocked repository would not exercise. Internal parts are not mocked; only what is outside the system is (the Kakao and Google APIs, the AI model, the other servers).

#### Frameworks

| Component | Test framework | Mocks, fakes and test data | Coverage tool |
| --- | --- | --- | --- |
| main-server | Vitest 4.1 | Testcontainers 12 (PostgreSQL built from `test/`'s Dockerfile, `redis:8`); supertest; `ScriptedModel` on the AI SDK's `MockLanguageModelV4` in place of the model; `MatchServerStub`, `KakaoStub`; `vi.spyOn` on the clock | @vitest/coverage-v8 |
| match-server | Vitest 4.1 | Testcontainers (PostgreSQL); supertest; `MainServerStub` | @vitest/coverage-v8 |
| socket-server | Vitest 4.1 | Testcontainers (Redis); socket.io-client; supertest | @vitest/coverage-v8 |
| worker-server | Vitest 4.1 | saved HTML/JSON pages of the sources (`test/pages/`); `MainServerStub`; fake timers | @vitest/coverage-v8 |
| admin | Vitest 4.1 (jsdom pages; a built-site project over real HTTP) | Testing Library (React); `FakeMainServer`; fake Google sign-in; fake Kakao maps | @vitest/coverage-v8 (to be added to the package; see 2.2) |
| mobile | Jest 29 with jest-expo 57 | Testing Library (React Native); `jest.mock` for native modules (location, secure store, maps, ML Kit OCR, image picker), socket.io-client and Google sign-in; the in-app mock API (`src/api/mock`); fake timers; saved OCR outputs of reference screenshots | Jest coverage (babel / istanbul) |
| flow-tests | Vitest 4.1, one file at a time | none: the real stack, with stand-ins for every outside source | not measured |
| infra | bats; shell fakes for apt-get, git, systemctl, gh, docker | — | not measured |

#### Coverage goals

Targets are set per component, by how much of it is logic. They were fixed on 2026-10-22, before the run reported in 2.2.

| Component | Layer | Lines | Branches | Why |
| --- | --- | --- | --- | --- |
| main-server | API server (business logic) | ≥ 90 % | ≥ 80 % | holds the rules every client relies on |
| match-server, socket-server, worker-server | supporting services | ≥ 85 % | ≥ 75 % | small services, mostly glue around logic that is tested |
| admin | operator UI | ≥ 70 % | — | thin UI over main-server; map widgets are third-party |
| mobile: logic (`src/api`, `src/features`) | client model | ≥ 80 % | — | data shaping and rules on the phone |
| mobile: UI (`src/screens`, `src/design-system`) | client view | ≥ 60 % | — | screens are harder to test and partly checked on devices |
| mobile overall | client | ≥ 70 % | — | |
| flow-tests | system | every flow passes | — | no coverage: it runs the servers' built images |

#### Scope and exclusions

- **Counted:** every source file under `src/` of each component, including files no test loads, which then count as 0 %.
- **Excluded:** generated code (the Prisma client, `src/generated/`), type declarations (`*.d.ts`), tests and test support, configuration files, and third-party code in `node_modules`.
- **Counted although low on purpose** (kept in, so the numbers are honest): process entry points (`main.ts`, seed and demo scripts), the in-app mock API, and wrappers around native modules that only run on a phone.
- **Isolation:** databases and Redis are fresh containers per test run (Testcontainers), each test file creates its own data; outside services are stubs or saved pages; the clock is fixed where times matter; the AI model is a scripted stand-in, so no test calls OpenRouter.

#### Reproducible commands

Environment: **Node 24** (`.nvmrc`; `nvm use 24`), **pnpm 12.6.0** (`corepack enable`; every `package.json` pins `packageManager: pnpm@12.6.0`), **Docker** for main-server, match-server, socket-server and flow-tests. No `.env` is needed: the tests build their own settings. Install each component with `pnpm install --frozen-lockfile`.

```sh
# Tests only, as CI runs them (in each component's folder)
pnpm test

# Coverage, the four servers and admin (Vitest)
pnpm exec vitest run --coverage --coverage.provider=v8 \
  --coverage.include='src/**' --coverage.exclude='src/generated/**' \
  --coverage.reporter=text-summary --coverage.reporter=html --coverage.reportOnFailure

# Coverage, mobile (Jest)
pnpm exec jest --ci --coverage --coverageProvider=babel \
  --collectCoverageFrom='src/**/*.{ts,tsx}' --collectCoverageFrom='!src/**/*.d.ts' \
  --coverageReporters=text-summary --coverageReporters=html --coverageDirectory=/tmp/mobile-coverage

# System tests (Docker Compose v2)
cd flow-tests && pnpm test

# Infra
bats --recursive infra/deploy .github/release
infra/production/k8s/test/targets.sh
```

On a slow or busy machine add `--maxWorkers=2`. admin has no coverage provider installed yet: run `pnpm add -D @vitest/coverage-v8@4.1.11` in `admin/` first (to be committed in Iteration 3).

### 2.2 Results

#### Iteration 2

- **Date:** 2026-10-22, 16:44–18:30 KST
- **Commit:** [`d05aacb`](https://github.com/snuhcs-course/swpp-2026-project-team-09/commit/d05aacb7d889ac800b4a42d04cf5f06f792809ba) on `2.0/Main`
- **Machine:** WSL2, 8 cores, 9 GB; Node 24.21.0, pnpm 12.6.0
- **Commands:** as in 2.1, with `--maxWorkers=2`

| Component | Frameworks | Target (lines) | Actual: statements / branches / functions / **lines** | Tests (files) | Passed / failed / skipped | Command / report |
| --- | --- | --- | --- | --- | --- | --- |
| main-server | Vitest, Testcontainers, supertest, coverage-v8 | 90 % (branches 80 %) | 95.9 / 89.7 / 98.0 / **95.8 %** ✅ | 1694 (127) | 1694 / 0 / 0 in CI; locally 9 timeouts, see below | [report](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-2/testing/coverage-main-server.png) |
| match-server | Vitest, Testcontainers, coverage-v8 | 85 % (branches 75 %) | 96.0 / 83.3 / 97.3 / **96.1 %** ✅ | 73 (11) | 73 / 0 / 0 in CI; locally 1 | [report](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-2/testing/coverage-match-server.png) |
| socket-server | Vitest, Testcontainers, coverage-v8 | 85 % (branches 75 %) | 89.9 / 79.3 / 96.6 / **89.7 %** ✅ | 31 (6) | 31 / 0 / 0 in CI; locally 1 | [report](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-2/testing/coverage-socket-server.png) |
| worker-server | Vitest, coverage-v8 | 85 % (branches 75 %) | 93.8 / 87.4 / 96.8 / **93.8 %** ✅ | 141 (12) | 141 / 0 / 0 (previous commit in CI; see below) | [report](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-2/testing/coverage-worker-server.png) |
| admin | Vitest, Testing Library, coverage-v8 | 70 % | 67.4 / 70.0 / 74.3 / **66.6 %** ❌ | 85 (15) | 85 / 0 / 0 | [report](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-2/testing/coverage-admin.png) |
| mobile, logic (`api`, `features`) | Jest, jest-expo, Testing Library | 80 % | api 86.0 %, features 97.5 % (statements) ✅ | | | |
| mobile, UI (`screens`, `design-system`) | | 60 % | screens 94.7 %, design-system 99.1 % (statements) ✅ | | | |
| mobile overall | | 70 % | 93.6 / 86.2 / 93.8 / **93.9 %** ✅ | 1260 (143) | 1260 / 0 / 0 in CI; locally 1 timing test | [report](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-2/testing/coverage-mobile.png) |
| flow-tests | Vitest, Docker Compose | every flow passes | — | 11 (5) | 11 / 0 / 0 in CI | [summary](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-2/testing/coverage-flow-tests.png) |
| infra | bats, shell fakes | all pass | — | 40 bats + 45 manifest checks | 85 / 0 / 0 | [summary](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-2/testing/coverage-infra.png) |

No test is skipped in any component.

<details>
<summary>Coverage reports (screenshots)</summary>

![main-server coverage](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-2/testing/coverage-main-server.png)
![match-server coverage](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-2/testing/coverage-match-server.png)
![socket-server coverage](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-2/testing/coverage-socket-server.png)
![worker-server coverage](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-2/testing/coverage-worker-server.png)
![admin coverage](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-2/testing/coverage-admin.png)
![mobile coverage](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-2/testing/coverage-mobile.png)
![flow-tests results](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-2/testing/coverage-flow-tests.png)
![infra results](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-2/testing/coverage-infra.png)

</details>

**Breakdown worth noting.**
- main-server: every module is at 95 % statements or more; most are at 100 %. The weakest branch figures are `lobby` (50 %), `menus` (67 %), `demo` (74 %) and `shuttle` (78 %). The root folder (5 %) holds the entry and seed scripts, which no test starts. Every one of the server's 131 endpoints is called by at least one test (checked by hand during Iteration 2).
- mobile: the timetable OCR parser is at 97 %. `screens/me` (87 %) and `api` (86 %) are the lowest folders; within `api`, the in-app mock API (`src/api/mock`) pulls the number down, as it is test data rather than product code.

**Known failures and why.** In CI every test of every component passes. Locally, on the measuring machine:
- 4 startup tests (main-server 2, match-server 1, socket-server 1) time out: `Test timed out in 5000ms`. They connect to `127.0.0.1:1` and expect the connection to be refused at once; under WSL the connection hangs instead. They pass in CI.
- 7 more main-server tests, 8 worker-server tests and 1 mobile timing test (the OCR must read a screenshot in under 500 ms in Node; it took 528 ms) failed only under coverage instrumentation on a heavily loaded machine. Re-run alone, each passed.
- flow-tests could not reach the stack's ports from WSL; CI's last full run passed 11/11. The CI run of `d05aacb` itself failed in `worker-server` and `flow-tests` before any test ran, because the runner could not download pnpm (a network timeout); the previous commit, `be10903`, passed every job.

**Short of target: admin (66.6 % lines against 70 %).**
- The admin site's built-site tests run the site in another process, which coverage in the test process cannot see; the health routes and the main-server client (13 %) are covered there but not counted.
- The Kakao map components are replaced by fakes in tests and sit at 0–9 %.
- The `places` page is at 32 %.
- **Action for Iteration 3:** add `@vitest/coverage-v8` and a `test:cov` script to admin; collect coverage from the built-site project too (or move those checks into the jsdom project); add tests for the `places` page. The 70 % target stays.

**Next steps for Iteration 3.**
- Add a coverage job to CI so these numbers are produced on every push instead of by hand.
- Turn on required status checks for the main line.
- Raise main-server's branch coverage in `lobby`, `menus` and `shuttle`.

---

## 3. AI Module Testing

*To be completed in Iteration 3.*

The evaluation set and its runner already exist: 62 frozen cases in 13 categories for the AI Assistant, scored by fixed rules (no model as a judge) — `main-server/eval/cases/*.yaml`, run with `pnpm eval` ([P19 spec](https://github.com/snuhcs-course/swpp-2026-project-team-09/blob/2.0/Main/.scratch/iteration-2/P19-ai-metric/spec.md)). Thresholds will be declared and committed here before the first scored run.

## 4. Acceptance Testing

*Plan to be completed in Iteration 3; results in Iteration 4.*

## 5. Alpha & Beta Testing

*To be completed in Iteration 5.*
