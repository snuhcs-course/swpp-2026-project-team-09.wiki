# SNU Now: Testing Documentation

**Team 9, Bonnie and Claude:** 김태현 · 안진영 · 윤유상 · 함재현

**Version:** 4.0 (Iteration 4) · **Last updated:** 2026-11-20

Unless a section says otherwise, this page describes the system at commit [dc4336b4](https://github.com/snuhcs-course/swpp-2026-project-team-09/commit/dc4336b491979781ae5f19b86240fd43c1f67a1a) on `4.0/Main` (merged 2026-11-19). The tests of section 2 and the evaluations of section 3 ran on that commit on 2026-11-20, and the UAT of 4.2 ran on 2026-11-16 on Release 26.11.04-1. Plans are commitments: a submitted goal is never rewritten. A revised or added goal sits next to the original, and its reason is given in that iteration's Results.

| Section | First required | Status |
|---|---|---|
| [1. Test Responsibility & Schedule](#1-test-responsibility--schedule) | Iteration 2 | Plan in effect |
| [2. Unit & Integration Testing](#2-unit--integration-testing) | Iteration 2 | Plan and Iteration 4 results |
| [3. AI Module Testing](#3-ai-module-testing) | Iteration 3 | Plan and Iteration 4 results |
| [4. Acceptance Testing](#4-acceptance-testing) | Iteration 3 (plan), Iteration 4 (results) | Plan in Iteration 3, results in Iteration 4 |
| [5. Alpha & Beta Testing](#5-alpha--beta-testing) | Iteration 5 | To be completed in Iteration 5 |
| [6. Heuristic Evaluation](#6-heuristic-evaluation) | Iteration 3 | Iteration 3 results; Iteration 4 changes in 6.4 |

## 1. Test Responsibility & Schedule

### Who

SNU Now is a client–server system: one mobile app, an admin site and four servers ([Design Documentation](https://github.com/snuhcs-course/swpp-2026-project-team-09/wiki/Design-Documentation), section 2). One of them, match-server, serves only AI matching, which is frozen since Iteration 2 and, since Iteration 4, no longer offered in the app: it keeps running in every deployment and its tests still run in CI, but it gets no new work. It keeps its owner and targets while it is kept frozen. PR #377, merged on 2026-11-20 after the measured commit of 2.2, takes match-server and AI matching out of the code, CI and Production; this section describes the system as it was at dc4336b4. Each component has an owner who keeps its tests healthy and reviews test changes in it.

| Component | What its tests cover | Owner |
|---|---|---|
| main-server (NestJS) | REST API, auth, parties and active parties, Quests, Friends, location sharing, timetable, menus, shuttle, Global Events, the Tutorial, group study room requests, Study Spaces, Travel Time, the AI Assistant; from Iteration 4, plans and invitations, notifications and push, global settings, interests, the timetable reading | 윤유상 (the Assistant module: 함재현; the Tutorial, group study room requests, Study Spaces, global settings and the timetable reading: 안진영; Travel Time and push: 김태현) |
| match-server | matching rounds and placement | 윤유상 |
| socket-server | live signals and positions over Socket.IO | 윤유상 |
| worker-server | Collections: menus, events, shuttle | 윤유상 |
| admin (Next.js) | the admin site's pages and its server calls | 김태현 |
| mobile (Expo / React Native) | screens, features, the API client, the map and the answer screen, push, the timetable import; the device runs (Maestro on the Android emulator) | 안진영, 함재현 (the answer screen: 윤유상) |
| flow-tests | end-to-end flows across the four running servers, and the admin site in a browser | 김태현 |
| infra (deploy and release scripts, CI's path map, k8s manifests, Terraform) | the Dev Server's deploy, Releases, Production on EKS, the jobs a change reaches | 김태현 (CI's path map and merge queue: 윤유상) |
| AI evaluation (`main-server/eval/`, from Iteration 3) | the regression benchmark (`eval/cases/`), and the evaluations of free time (`eval/p4/`), join or recruit, and finding (`eval/p5/`), collected posts (`eval/collection/`), Kwanjeong Library and the tutorial (`eval/p6/`), and the timetable reading (`eval/timetable-reading/`, from Iteration 4) | 김태현 (free time), 함재현 (join or recruit, collected posts), 안진영 (the others) |

**Policy for new code.**

- The author of a change writes its tests and submits them **in the same pull request**. A feature PR without tests for its new behaviour is sent back in review.
- A bug fix comes with a test that fails before the fix and passes after it.
- A test's expected values come from a source independent of the code, such as a user story, a ticket's criteria, or recorded real data, never from what the code returns.
- No test is deleted, skipped, or weakened to make a change pass. A PR that skips or removes a test says why.
- Every PR to the main line (`4.0/Main` in Iteration 4) gets a review by another member before it enters the merge queue. The reviewer checks the tests as well as the code.
- Code written with an AI agent follows the same rules; the PR says how it was tested.

### When

| When | What runs | Where |
|---|---|---|
| Every push to a working branch, so every PR | for each component its changes reach (`.github/ci/changes.sh`): `pnpm lint`, `pnpm format:check`, `pnpm typecheck` and the unit tests only; `app-fingerprint` (the app's native fingerprint against the latest native Release); `deploy-scripts` and `release-script` (shellcheck and bats); `terraform` (fmt, validate); `manifests`. A job its changes do not reach reports its check without doing the work | GitHub Actions, [`.github/workflows/ci.yml`](https://github.com/snuhcs-course/swpp-2026-project-team-09/blob/dc4336b491979781ae5f19b86240fd43c1f67a1a/.github/workflows/ci.yml) |
| In the merge queue, before each merge to the main line | the same basic checks; the squash merge once every required check (all of the first row except `app-fingerprint`) passes and the PR has an approving review | GitHub ruleset and merge queue (see below) |
| Every push to the main line, `main` or `development`, and every tag | every job with every test: `pnpm test` in each component (mobile's split across four runners, `mobile-tests`) and flow-tests' end-to-end tests | GitHub Actions |
| Before a deploy | the Dev Server deploys the `development` branch only after the CI jobs of main-server, match-server, socket-server, worker-server and flow-tests pass on its latest commit; a Production Release waits for every CI job of its commit, read from the full runs, not the merge queue's | `infra/deploy`, `.github/workflows/release.yml` |
| End of each iteration | the full measurement: each component's coverage (`pnpm test:cov`), flow-tests' `pnpm test` and `pnpm test:admin-ui`, and mobile's device runs (`pnpm build:mock-apk`, then `pnpm test:device` on the Android emulator); recorded in 2.2 | by hand, with the commands under "Reproducible commands" in 2.1 |
| Manually, from Iteration 3 | the AI evaluations (`pnpm eval`, `pnpm eval:holdout`, `pnpm eval:collection`, `pnpm eval:timetable`; the commands are in 3.2), which call the real model and cost credit | `main-server/eval/` |

The admin-site browser run (`pnpm test:admin-ui`) and the device runs need a browser or an Android emulator and are not part of CI.

**Tests that must pass before a merge:** all CI jobs in the first row above except `app-fingerprint`, which runs on every push but is not a required check. A ruleset on the iterations' main lines (`1.0/Main` to `5.0/Main`, so `4.0/Main`) enforces this with an approving review and, since Iteration 4, a merge queue. The integration and end-to-end tests run on the main line's push after the merge (2.2, Tests that failed on the main line). A job that fails for a reason outside the code (for example a runner timing out while downloading pnpm) is re-run, and the PR is merged only once it is green.

## 2. Unit & Integration Testing

### 2.1 Plan

#### Test levels

The levels follow the team's architecture decision record [ADR 0007](https://github.com/snuhcs-course/swpp-2026-project-team-09/blob/dc4336b491979781ae5f19b86240fd43c1f67a1a/docs/adr/0007-test-levels-by-what-a-test-starts.md), "A test's level follows what it starts, and its file name says the level". A test's level is in its file name: `.unit.test.ts(x)`, `.integration.test.ts(x)` or `.e2e.test.ts`. A Maestro flow's level is its folder, `mobile/maestro/integration/` or `mobile/maestro/e2e/` (at dc4336b4 every flow is in integration/).

| Level | Meaning in this project (ADR 0007) | Where (at commit dc4336b4) |
|---|---|---|
| Unit | A unit test calls one module of ours, a function, class, hook or component, directly. It does no I/O and starts none of our runtimes. | main-server, match-server, socket-server, worker-server: `test/*.unit.test.ts`; admin: `__tests__/*.unit.test.ts`; mobile: `__tests__/**/*.unit.test.ts(x)`; tooling, counted apart: the AI evaluations' runners and scorers, `main-server/test/eval-*` |
| Integration | An integration test joins two or more of our layers, or crosses a real boundary. The app on an emulator against its own mock data is an integration test. | main-server, match-server, socket-server, worker-server: `test/*.integration.test.ts`; admin, mobile: `__tests__/**/*.integration.test.ts(x)`; mobile's device runs: `mobile/maestro/integration/`; tooling, counted apart: `main-server/test/eval-*` and flow-tests' harness self-test, `flow-tests/test/stack.integration.test.ts` |
| End-to-end | An end-to-end test drives the whole system from outside, as a User or an Administrator would. | flow-tests: `test/**/*.e2e.test.ts` |

"Tooling" tests check the test tooling (the AI evaluations' runners and scorers, the flow-tests harness), not the product. They run with the product's tests but are counted apart from them.

The servers are tested mostly at the integration level on purpose. Their rules live in queries, transactions and Redis expiries, which a unit test with a mocked repository would not exercise. Their integration tests start the server in-process (with a shared test helper, `startApp`) and drive it through its HTTP API or socket, against **real** containers where the server uses them: PostgreSQL and Redis for main-server, PostgreSQL for match-server, Redis for socket-server. worker-server uses neither and reads saved pages of its sources. Only what is outside the system is stubbed: the Kakao and Google APIs, Expo's push service, the AI model, and the other servers. Pure logic, such as each server's settings schema, has unit tests beside them.

#### Frameworks

| Component | Test framework | Mocks, fakes and test data | Coverage tool |
|---|---|---|---|
| main-server | Vitest 4.1.11 | Testcontainers 12 (PostgreSQL built from `infra/postgres/Dockerfile`, `redis:8`); supertest; `ScriptedModel` on the AI SDK's `MockLanguageModelV4` in place of the model; saved model answers for the timetable reading; `MatchServerStub`, `KakaoStub`, `ExpoPushStub`; `vi.spyOn` on the clock | @vitest/coverage-v8 |
| match-server | Vitest 4.1.11 | Testcontainers (PostgreSQL); supertest; `MainServerStub` | @vitest/coverage-v8 |
| socket-server | Vitest 4.1.11 | Testcontainers (Redis); socket.io-client; supertest | @vitest/coverage-v8 |
| worker-server | Vitest 4.1.11 | saved HTML/JSON pages of the sources (`test/pages/`); a stand-in browser (`browserServing`) in place of Playwright's Chromium; supertest; `MainServerStub`; fake timers | @vitest/coverage-v8 |
| admin | Vitest 4.1.11 (jsdom pages; a built-site project over real HTTP) | Testing Library (React); `FakeMainServer`; fake Google sign-in; fake Kakao maps | @vitest/coverage-v8 |
| mobile | Jest 29.7.0 with jest-expo 57 | Testing Library (React Native); a fake main server behind fetch (`__tests__/support/fake-server.ts`); `jest.mock` for native modules (location, secure store, maps, ML Kit OCR, image picker, web view, notifications), socket.io-client and Google sign-in; the in-app mock API (`src/api/mock`); a fake Kwanjeong Library (관정도서관) serving responses recorded from the site; fake timers; saved OCR outputs of reference screenshots | Jest coverage, Istanbul (`coverageProvider: 'babel'`) |
| mobile, device runs (`pnpm test:device`) | Maestro 2.11.0 on the Android emulator 37.1.11.0 (AVD `Medium_Phone`, API 36, `arm64-v8a`) | the mock APK (`pnpm build:mock-apk`): the app answers from its own mock data and reaches no server | not measured |
| flow-tests (`pnpm test`) | Vitest 4.1.11, one file at a time | none: the real stack in Docker Compose, with stand-ins for every outside source | not measured |
| flow-tests, admin site in a browser (`pnpm test:admin-ui`) | Vitest 4.1.11 with Playwright 1.64.1, Chromium 156.0.8078.4 | none: the admin site in a browser against the flow stack | not measured |
| infra | bats 1.14.0 (CI on Ubuntu: 1.13.0); `infra/production/k8s/test/targets.sh` for the k8s manifests (kubectl v1.36.3, jq 1.7.1, rsync) | shell fakes for apt-get, git, systemctl, gh, docker | not measured |

The servers and admin use V8 coverage; mobile uses Istanbul. The two tools find branches differently, so a server's branch figure and mobile's are not comparable.

#### Coverage goals

Targets are set per component, by how much of it is logic. Every goal is judged on the whole suite, `pnpm test:cov` in the component's folder, which runs the unit and integration tests together. Every coverage goal below was set before the Iteration 2 run, last in commit [`e72cc650`](https://github.com/snuhcs-course/swpp-2026-project-team-09/commit/e72cc6505216810fecd42b4de629ee84f2cafaeb) on 2026-10-23, and none has changed since. Iteration 4 adds one journey, A3, to the journeys' goal. A goal that changes keeps the original next to it, with the reason in that iteration's Results.

**Goals by component.**

| Component | Layer | Lines | Branches | Why |
|---|---|---|---|---|
| main-server | API server (business logic) | ≥ 90 % | ≥ 80 % | holds the rules every client relies on |
| match-server, socket-server, worker-server | supporting services | ≥ 85 % | ≥ 75 % | small services, mostly glue around logic that is tested |
| admin | operator UI | ≥ 70 % | ≥ 70 % | thin UI over main-server; map widgets are third-party |
| mobile: logic (`src/api`, `src/features`) | client model | ≥ 80 % | — | data shaping and rules on the phone |
| mobile: UI (`src/screens`, `src/design-system`) | client view | ≥ 60 % | — | screens are harder to test and partly checked on devices |
| mobile overall | client | ≥ 70 % | — | mixes logic, screens and wrappers of native modules |
| flow-tests | end-to-end | every flow passes | — | no coverage: it runs the servers' built images |

Of the clients, only admin has a branch target for the whole component: its rules are in its branches (refusals, states), while most of mobile's branches are rendering states. In mobile, only the I/O wrappers have one (below).

**Goals by file set, journey and device run.**

| File set | Target | Why |
|---|---|---|
| Servers' services, controllers, gateways, collectors and guards (`src/**/*.{service,controller,gateway,collector,guard}.ts`), whole suite | The component's own target above; controllers' branch figure not targeted | They hold the rules and the wiring every request passes through. Controllers' branches are mostly the decorator artefact. |
| Servers' entry points, seeds and command-line scripts: main-server `src/{main,seed,demo-seed,demo-walk,load-seed}.ts`, match-server and socket-server `src/main.ts`, worker-server `src/{main,collect,collect-sources,demo-menus}.ts` | Reported only | No test starts a process. |
| mobile I/O wrappers (`src/position/**`, `src/live/**`), whole suite | Lines ≥ 85 %, branches ≥ 70 % | They wrap the location service and the socket, where a fault is silent on a phone. |
| mobile in-app mock (`src/api/mock/**`), route files (`src/app/**`), catalogue (`src/catalogue/**`) | Reported only | Test data, route entries and a development screen. |
| The end-to-end journeys (A1, A2, A3, W1, W2; A3 added in Iteration 4) | Every journey passes | They drive the system as a User or an Administrator would. |
| The device runs (M1, M2), integration | Every flow passes | The app on a device against its own mock data. |

- **The decorator artefact.** The servers compile with NestJS's `emitDecoratorMetadata`. On each decorated class or member, the compiled code checks whether a type exists at run time, and coverage counts that check as a branch whose other arm no test can take. Controllers are mostly decorators, so their branch figure has no target. For the servers' row, the lines target covers the whole file set and the branch target the set without controllers.
- **The journeys and device flows.** A1, A2 and A3 drive the servers through their public interfaces (`pnpm test` in `flow-tests/`). W1 and W2 drive the admin site in a browser (`pnpm test:admin-ui`). M1 (first run, then a relaunch to the map) and M2 (an Invite Link, opened on a warm start and on a cold start) drive the app on the emulator (`pnpm test:device`). M2 is two flows and passes only when both do.

#### Scope and exclusions

- **Counted:** every `.ts` and `.tsx` source file under `src/` of each component, including files no test loads, which then count as 0 %.
- **Excluded:** generated code (the Prisma client, `src/generated/`), type declarations (`*.d.ts`), tests and test support, configuration files, and third-party code in `node_modules`.
- **Counted although low on purpose**: process entry points (`main.ts`, seed and demo scripts), the in-app mock API, and wrappers around native modules that only run on a phone. The entry points and the mock API are also reported as file sets of their own, with no target (see Coverage goals).
- **File sets:** after each coverage run, `scripts/coverage-by-file-set.ts` reads the package's `coverage/coverage-summary.json` and prints the figures of each file set above. A set's figure sums covered and total over its files, then takes the percentage; it is not an average of the files' percentages. Per-folder figures are in the coverage report screenshots in 2.2 (Supporting evidence); per-file figures are on [Testing Documentation – Iteration 4 Coverage Details](https://github.com/snuhcs-course/swpp-2026-project-team-09/wiki/Testing-Documentation-%E2%80%93-Iteration-4-Coverage-Details).
- **Timed checks under coverage:** the timetable OCR's timed checks skip themselves when coverage instruments the code, because instrumentation slows the code they time. They run in CI's `pnpm test`, which has no coverage.
- **Isolation:** databases and Redis are fresh containers per test run (Testcontainers), and each test file creates its own data. Outside services are stubs or saved pages. The clock is fixed where times matter. The AI model is a scripted stand-in, so no test calls the model's provider (the Anthropic API or OpenRouter), which the AI Assistant, the Judgements of collected posts, the same-event choice and the timetable reading use outside tests, and no test sends a push through Expo.

#### Test strength beyond coverage

- **Break checks.** A test that guards a rule is checked by removing the rule in a working copy: the test must fail on its own assertion. This is mutation testing by hand, on the rules where a fault would go unnoticed, such as token checks and matching rounds. A break no test catches gets a new test, unless it changes no behaviour. Each check is recorded in its ticket.
- **Waiting on state.** A test that waits for the system polls for the state it needs within a bound; it never sleeps for a guessed time. A test that passes and fails on the same code is fixed, not re-run until green.

#### Reproducible commands

The figures in 2.2 come from the commands below, each run once, in this order. Another developer can copy-paste them and get the same reports, apart from timings and one line in match-server: `src/matching/round.service.ts` line 72, the round timer's error handler, runs only when a round the timer started fails during the tests, so match-server's figures can differ by that line between runs. Every target is met either way.

**Required environment, as measured on 2026-11-20.** Install these once, by hand, before the blocks. mobile/README.md gives the Android and Maestro steps, under [Build the app for Android](https://github.com/snuhcs-course/swpp-2026-project-team-09/blob/dc4336b491979781ae5f19b86240fd43c1f67a1a/mobile/README.md#build-the-app-for-android) and [Device runs](https://github.com/snuhcs-course/swpp-2026-project-team-09/blob/dc4336b491979781ae5f19b86240fd43c1f67a1a/mobile/README.md#device-runs).

- **Shell:** paste the blocks into zsh or bash, in order and in one shell. The first line turns on comments in zsh, which otherwise passes `# …` to the commands as arguments.
- **macOS on Apple Silicon**, as measured, with Homebrew. The device runs need an arm64 host: the mock APK is built for `arm64-v8a` only.
- **Node 24.14.0**, the version pinned in `.nvmrc`. With nvm, `nvm install` and `nvm use` in the repository root read it.
- **pnpm 12.6.0**, the `packageManager` of every `package.json`. If `pnpm --version` prints another version, type `npx pnpm@12.6.0` wherever the blocks say `pnpm`.
- **Docker** (Docker Desktop), running: main-server, match-server, socket-server and flow-tests start containers.
- **JDK 17** (Homebrew's `openjdk@17`) for `build:mock-apk` and `test:device`, which point `JAVA_HOME` at it themselves.
- **Android SDK and emulator:** Android Studio with Android SDK Platform and Build-Tools 36, Platform-Tools (`adb`) and the Android Emulator. The AVD `Medium_Phone`: Android Studio's "Medium Phone" device profile with the system image `system-images;android-36;google_apis_playstore;arm64-v8a`.
- **Maestro 2.11.0**, the CLI at `~/.maestro/bin/maestro`: `maestro.zip` from the release `cli-2.11.0` of `mobile-dev-inc/maestro` on GitHub, unpacked to that path.
- **`KAKAO_NATIVE_APP_KEY`**, the Kakao native app key, which the team shares privately with its members (`mobile/.env.example`). To reproduce the device runs, request the key from 김태현. Before pasting the blocks, run `export KAKAO_NATIVE_APP_KEY=<the key>` in the same shell; the install block writes it into `mobile/.env`. It is never written on this page. `mobile/.env` is the only environment file needed: only `build:mock-apk` reads it, and no package's tests need a `.env`.
- **For the infra checks** (beside the coverage measurement): bats (1.14.0 in the run), and kubectl, jq and rsync, which `targets.sh` needs.

Get the measured commit and check the environment:

```
setopt interactive_comments 2>/dev/null || true
# The measured commit. A fresh clone checks out main, which does not have the Iteration 4 code.
git clone https://github.com/snuhcs-course/swpp-2026-project-team-09.git
cd swpp-2026-project-team-09
git checkout --detach dc4336b491979781ae5f19b86240fd43c1f67a1a  # on 4.0/Main: the squash merge of PR #374
nvm install      # reads .nvmrc
nvm use
node --version  # v24.14.0
pnpm --version  # 12.6.0; otherwise type npx pnpm@12.6.0 for pnpm below
docker version  # Docker Desktop, running
export ANDROID_HOME=$HOME/Library/Android/sdk
export PATH=$PATH:$ANDROID_HOME/platform-tools:$ANDROID_HOME/emulator
JAVA_HOME=$(brew --prefix openjdk@17)/libexec/openjdk.jdk/Contents/Home ~/.maestro/bin/maestro --version  # 2.11.0
```

Install, once:

```
for p in admin flow-tests main-server match-server mobile socket-server worker-server; do (cd "$p" && pnpm install --frozen-lockfile); done
(cd flow-tests && pnpm exec playwright install chromium)  # Chromium for test:admin-ui, once
cp mobile/.env.example mobile/.env && sed -i '' "s|^KAKAO_NATIVE_APP_KEY=.*|KAKAO_NATIVE_APP_KEY=$KAKAO_NATIVE_APP_KEY|" mobile/.env
```

Coverage, in the order of the Iteration 4 run, each followed by its file-set table (the coverage run exits 1 in main-server and mobile at dc4336b4, on the failing tests of 2.2):

```
for p in main-server match-server socket-server worker-server admin mobile; do
  (cd "$p" && pnpm test:cov; node ../scripts/coverage-by-file-set.ts coverage/coverage-summary.json)
done
```

flow-tests, then the device runs on the Android emulator:

```
(cd flow-tests && pnpm test)
(cd flow-tests && pnpm test:admin-ui)
(cd mobile && pnpm build:mock-apk)  # stops while KAKAO_NATIVE_APP_KEY is empty in mobile/.env
$ANDROID_HOME/emulator/emulator -avd Medium_Phone -no-snapshot-load -no-audio &
until [ "$(adb shell getprop sys.boot_completed | tr -d '\r')" = 1 ]; do sleep 2; done
# test:device stops unless exactly one device is connected, arm64-v8a on API 36, and Maestro is 2.11.0.
(cd mobile && pnpm test:device)  # exits 1 at dc4336b4: every flow stops at the 학과 step that PR #372 removed (see 2.2)
adb emu kill
```

Infra, beside the coverage measurement:

```
bats --recursive infra/deploy .github/release .github/ci  # exits 1 on macOS: 12 of release.bats's 31 tests need bash 4.4 or later and GNU date; CI on Ubuntu passes all 114
infra/production/k8s/test/targets.sh
```

- **What each command gives.** In each component, `pnpm test` runs its tests without coverage, as CI does. `pnpm test:cov` runs the whole suite; its coverage settings (provider, files counted, reporters) are in each package's own test config, so no coverage flags are typed.
- **Reports.** Each coverage run prints a text summary and writes its report to `coverage/` in its package (`index.html`, `coverage-summary.json`, `lcov.info`); the next run writes over it, so the file-set table is printed after each run, before the next one. `pnpm test:admin-ui` writes `flow-tests/admin-ui-results/junit.xml`. `pnpm test:device` writes `mobile/device-results/<date>T<time>-<commit>/report.xml` and Maestro's screenshots. Each flow's folder in it has a `logs/` folder with the logcat, which contains the Kakao key: share the report and the screenshots, not the logs.
- **Without the key**, `build:mock-apk` stops with "KAKAO\_NATIVE\_APP\_KEY is not set in mobile/.env", and `test:device` then stops with "no APK at …: run pnpm build:mock-apk first".

### 2.2 Results

#### Iteration 4: summary

- **Date:** 2026-11-20, 17:50–20:27 KST
- **Commit:** [`dc4336b4`](https://github.com/snuhcs-course/swpp-2026-project-team-09/commit/dc4336b491979781ae5f19b86240fd43c1f67a1a) on `4.0/Main`, the squash merge of [PR #374](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/374) (merged 2026-11-19 17:08 KST, before the run), the newest commit of `4.0/Main` when the run started.
- **Machine:** MacBook Air, Apple M2, macOS 27.2.1; Node 24.14.0, pnpm 12.6.0
- **Commands:** those in 2.1, Reproducible commands, each run once, except mobile's `pnpm test:cov`. Its first run, made while the AI evaluations (section 3) ran beside it, failed 7 test files on timeouts and was stopped; it was run again alone, with `--maxWorkers=4`, which changes no figure, and that run is the one reported.
- **CI at the same commit:** the main line's full run, [44485169564](https://github.com/snuhcs-course/swpp-2026-project-team-09/actions/runs/44485169564), failed two jobs, main-server and one of the app's test shards, on the two tests that fail in this run too (Short of target and known failures); every other job passed. The merge queue's run of the same tree, [44484905201](https://github.com/snuhcs-course/swpp-2026-project-team-09/actions/runs/44484905201), which runs only the basic checks (section 1), passed.
- **Since the measured commit:** three pull requests were merged into `4.0/Main` by 20:30 KST, none in these figures. [#376](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/376) adds only the AI evaluations' result files (section 3). [#378](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/378) fixes the two failing tests below, room-keyboard and quest-drop. [#377](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/377) takes match-server and AI matching out of the code and CI, so match-server's figures here are its last.

**Outcome:** every coverage target is met on the whole suite, and flow-tests and the end-to-end journeys, A3 among them, pass. One goal is not met: the device runs, whose three flows stop at a first-run step that a change of the app removed; run once more without that step, all three pass, M2 on a cold start among them. Two tests fail, left behind by the measured commit and a change merged shortly before it, and two mobile files, study-layer and main-controls, did not run because their Jest workers crashed (SIGSEGV); both passed alone. Infra's bats tests pass 114 of 114 in CI at the same commit and 102 of 114 on the Mac. Coverage per file and per test file: [Testing Documentation – Iteration 4 Coverage Details](https://github.com/snuhcs-course/swpp-2026-project-team-09/wiki/Testing-Documentation-%E2%80%93-Iteration-4-Coverage-Details). The Iteration 3 run, at eb1f88bc on 2026-11-06, met every coverage target and missed one goal, device run M2 on a cold start; its figures are on [Testing Documentation – Iteration 3 Coverage Details](https://github.com/snuhcs-course/swpp-2026-project-team-09/wiki/Testing-Documentation-%E2%80%93-Iteration-3-Coverage-Details).

Actual is the whole suite (`pnpm test:cov`: unit and integration tests together), and every target is judged on it. Unit-only figures, which have no target, are on the Coverage Details page. The last column names the subsection of Supporting evidence that holds each tool's own report. Every row is from the run above: 2026-11-20, commit dc4336b4.

| Component | Frameworks | Target | Actual: statements / branches / functions / lines | Tests (files) | Passed / failed / skipped | Command / report |
|---|---|---|---|---|---|---|
| main-server | Vitest 4.1.11, Testcontainers, supertest, coverage-v8 | lines 90 %, branches 80 % | 96.23 / 89.37 / 97.77 / 96.22 % ✅ | 4497 (371); AI evaluation tests 605 (41) apart | 4496 / 1 / 0; evaluation 605 / 0 / 0 | `pnpm test:cov` in `main-server/`; Evidence: main-server |
| match-server | Vitest 4.1.11, Testcontainers, supertest, coverage-v8 | lines 85 %, branches 75 % | 95.66 / 84.72 / 95.94 / 95.79 % ✅ | 100 (14) | 100 / 0 / 0 | `pnpm test:cov` in `match-server/`; Evidence: match-server |
| socket-server | Vitest 4.1.11, Testcontainers, supertest, coverage-v8 | lines 85 %, branches 75 % | 90.00 / **79.31** / 96.66 / **89.77 %** ✅ | 56 (8) | 56 / 0 / 0 | `pnpm test:cov` in `socket-server/`; Evidence: socket-server |
| worker-server | Vitest 4.1.11, supertest, coverage-v8 | lines 85 %, branches 75 % | 93.27 / 88.71 / 95.16 / 93.18 % ✅ | 221 (18) | 221 / 0 / 0 | `pnpm test:cov` in `worker-server/`; Evidence: worker-server |
| admin | Vitest 4.1.11, Testing Library, coverage-v8 | lines 70 %, branches 70 % | 77.16 / 76.20 / 83.54 / 76.15 % ✅ | 198 (21) | 198 / 0 / 0 | `pnpm test:cov` in `admin/`; Evidence: admin |
| mobile, logic (`src/api`, `src/features`) | Jest 29.7.0, jest-expo, Testing Library, Istanbul (`coverageProvider: 'babel'`) | lines 80 % | 94.25 / 87.40 / 94.30 / 94.40 % ✅ | in mobile overall | in mobile overall | `pnpm test:cov` in `mobile/`; Evidence: mobile (Jest), coverage report; a file-set sum, as noted below the table |
| mobile, UI (`src/screens`, `src/design-system`) | Jest 29.7.0, jest-expo, Testing Library, Istanbul (`coverageProvider: 'babel'`) | lines 60 % | 95.67 / 89.32 / 94.85 / 95.85 % ✅ | in mobile overall | in mobile overall | `pnpm test:cov` in `mobile/`; Evidence: mobile (Jest), coverage report; a file-set sum, as noted below the table |
| mobile overall | Jest 29.7.0, jest-expo, Testing Library, Istanbul (`coverageProvider: 'babel'`) | lines 70 % | 94.80 / 88.46 / 94.52 / 95.03 % ✅ | 4806 (446) | 4800 / 1 / 4 (+1 todo); 2 files not run (workers crashed), passed alone | `pnpm test:cov` in `mobile/`; Evidence: mobile (Jest) |
| mobile, device runs (M1, M2) | Maestro 2.11.0, Android emulator 37.1.11.0 (API 36) | every flow passes | — ❌ | 3 flows (3 files) | 0 / 3 / 0 (without the 학과 step: 3 / 0 / 0) | `pnpm test:device` in `mobile/`; Evidence: mobile: device runs |
| flow-tests | Vitest 4.1.11, Docker Compose; Playwright 1.64.1 (Chromium 156.0.8078.4) for `test:admin-ui` | every flow passes | — ✅ | `pnpm test`: 12 (7), harness self-test 2 (1) apart; `pnpm test:admin-ui`: 2 (1) | 12 / 0 / 0; self-test 2 / 0 / 0; admin-ui 2 / 0 / 0 | `pnpm test` and `pnpm test:admin-ui` in `flow-tests/`; Evidence: flow-tests, flow-tests: admin UI |

mobile's logic and UI figures, and the file-set goals in the next subsection, are file-set sums (2.1, Scope and exclusions). Infra is not in the table: its bats tests and manifest checks are CI jobs in the merge gate (section 1) with no coverage goal, and Known environment failure below gives their result.

**Skipped tests.** Only in mobile: 4 skipped and 1 todo, all in `mobile/__tests__/timetable-ocr-screenshots.unit.test.ts`, the same as in Iteration 3. The 4 are the file's timed OCR checks, which skip themselves when coverage instruments the code (`'__coverage__' in globalThis ? it.skip : it`) and run in CI's `pnpm test`. The todo is the `dark-1` screenshot case, which waits for its ML Kit output and ground truth. No other test in any package is skipped.

#### File-set goals

Results of the file-set goals in 2.1, on the whole suite. The journeys and device runs of 2.1 are in End-to-end journeys and device runs below.

| File set | Target | Result |
|---|---|---|
| Servers' services, controllers, gateways, collectors and guards (`src/**/*.{service,controller,gateway,collector,guard}.ts`) | The server's own lines target on the set; its branch target on the set without controllers | Lines (whole set) / branches (set without controllers): main-server 97.05 / 88.12 %, match-server 98.32 / 86.79 %, socket-server 100.00 / 78.57 %, worker-server 100.00 / 96.55 % ✅ |
| Servers' controllers, branches | Not targeted | main-server 64.35 %, match-server 50.00 %, socket-server 50.00 %, worker-server 100.00 % (reported only); their lines are at 100.00 % in match-server, socket-server and worker-server, and at 99.44 % in main-server |
| Servers' entry points, seeds and command-line scripts | Reported only | Lines: main-server 1.31 %, match-server 0.00 %, socket-server 0.00 %, worker-server 41.46 % |
| mobile I/O wrappers (`src/position/**`, `src/live/**`) | Lines ≥ 85 %, branches ≥ 70 % | Lines 91.35 %, branches 85.03 % ✅ |
| mobile in-app mock (`src/api/mock/**`), route files (`src/app/**`), catalogue (`src/catalogue/**`) | Reported only | Lines 78.26 %, 84.74 %, 87.67 % |

#### Short of target and known failures

##### Device runs (every flow passes)

**Result.** `pnpm test:device` failed all 3 flows, M1 and both flows of M2, at the same step of the first-run screens: `Element not found: Text matching regex: 경제학부`. The flows sign in and then pick 경제학부 from the 학과 list (`maestro/subflows/sign-in.yaml`).

**Reason:** a change of the app that the flows were not updated for, not a defect. [PR #372](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/372), merged on 2026-11-19, takes the name and the department from the SNU account and locks both fields, so the list is gone. The device runs are not in CI (section 1), so nothing ran them before the merge.

- Run once more right after on the same emulator, with the 학과 step taken out of the subflow in a working copy only, all 3 flows passed: M1 in 18.53 s, M2 on a warm start in 29.68 s and on a cold start in 29.05 s.
- So the cold-start defect of Iterations 2 and 3 is fixed: [PR #366](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/366) (2026-11-18) keeps the Invite Link of a cold start, and the accept screen opens.
- The diagnostic run's report and the screenshots of both runs are on the [Coverage Details page](https://github.com/snuhcs-course/swpp-2026-project-team-09/wiki/Testing-Documentation-%E2%80%93-Iteration-4-Coverage-Details).

**Action.** The sign-in subflow is changed to the locked 학과 in a PR of Iteration 5, and `pnpm test:device` is run again on the same emulator. This result stays as recorded.

##### quests-changed in quest-drop (main-server) and 파티 채팅 in room-keyboard (mobile)

**Result.** Each fails one test, the same way in CI's full run at dc4336b4 ([44485169564](https://github.com/snuhcs-course/swpp-2026-project-team-09/actions/runs/44485169564)). `test/quest-drop.integration.test.ts`: `expected [ 'quests-changed', …(6) ] to have a length of 5 but got 7`. `__tests__/room-keyboard.integration.test.tsx`: `Unable to find an element with accessibility label: 파티 채팅`. No coverage goal depends on them.

**Reason:** the measured commit and a change merged shortly before it left the tests behind. [PR #373](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/373) (98950791) took the 파티 채팅 input out of the room, and [PR #374](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/374) (dc4336b4) sends `quests-changed` when a step changes, two more than quest-drop expects. The merge queue runs only the basic checks (section 1), so both first failed on the main line.

**Action.** [PR #378](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/378), merged after the measured commit, brings both tests in line with the app; they are not in these figures.

##### Known environment failure: `release.bats` on macOS (infra)

**Result.** 102 of 114 bats tests passed on the Mac. The 12 failures are all in `.github/release/test/release.bats` (12 of its 31 tests); the 28 tests in `infra/deploy` and the 55 of the CI path map in `.github/ci` pass. `targets.sh` passed 47 of 47 checks. Rerun alone after the measurement, `release.bats` failed the same 12 of 31.

**Reason:** the Mac's shell tools, not the scripts. macOS's `/bin/bash` is 3.2.57, and its `date` is BSD's. The 12 tests use features of newer bash (`mapfile`, an empty array under `set -u`, `local -A`) or GNU `date -d`. CI runs the same files on Ubuntu, with GNU bash and date (bats 1.13.0). At the same commit, CI run [44485169564](https://github.com/snuhcs-course/swpp-2026-project-team-09/actions/runs/44485169564) passed 114 of 114: `release-script` 86 of 86 (`release.bats` and the path map's tests) and `deploy-scripts` 28 of 28.

**Action.** CI's 114 of 114 at dc4336b4 is infra's result of record: `release.bats` and `release.sh` assume the GNU bash and date of CI and of the release runner, which the Mac lacks. The scripts and their tests do not change.

#### Test counts

By level, as defined in 2.1 Test levels (by file suffix), from the whole-suite reports. Each cell: tests (files).

| Package | Unit | Integration | End-to-end | Total |
|---|---|---|---|---|
| main-server | 1797 (123) | 2700 (248) | — | 4497 (371) |
| match-server | 40 (4) | 60 (10) | — | 100 (14) |
| socket-server | 32 (2) | 24 (6) | — | 56 (8) |
| worker-server | 151 (11) | 70 (7) | — | 221 (18) |
| admin | 66 (3) | 132 (18) | — | 198 (21) |
| mobile | 2701 (188) | 2105 (258) | — | 4806 (446) |
| flow-tests | — | — | 14 (8): `pnpm test` 12 (7), `test:admin-ui` 2 (1) | 14 (8) |
| **Product total** | 4787 (331) | 5091 (547) | 14 (8) | 9892 (886) |
| main-server's AI evaluation tests (`test/eval-*`), tooling | 372 (27) | 233 (14) | — | 605 (41) |
| flow-tests' harness self-test (`stack.integration.test.ts`), tooling | — | 2 (1) | — | 2 (1) |
| **Tooling total (Jest and Vitest)** | 372 (27) | **235 (15)** | — | 607 (42) |
| mobile device runs (`pnpm test:device`), apart from Jest | — | 3 flows (3 files) | — | 3 flows |

All Jest and Vitest tests, product and tooling: 10499 in 928 files, plus the 3 device flows. mobile's count includes its 4 skipped and 1 todo tests, and leaves out the tests of the two files whose workers crashed (29 tests, which passed when run alone).

#### End-to-end journeys and device runs

Story IDs refer to [Requirements and Specifications](https://github.com/snuhcs-course/swpp-2026-project-team-09/wiki/Requirements-and-Specifications).

| Journey | What it checks | Story, scenario | Level | Command (folder) | Result | Time |
|---|---|---|---|---|---|---|
| A1 | A sign-in on a second phone ends the first phone's Session, and only the second phone's positions reach a Friend | US-AUTH-02, 1; NFR-07 | end-to-end | `pnpm test` (`flow-tests/`) | ✅ passed | 1.77 s |
| A2 | A Leader accepts two Users into an approval party and ends the party with its active party; the other members are told each time | US-QUEST-03, 1 and 2 | end-to-end | `pnpm test` (`flow-tests/`) | ✅ passed | 0.31 s |
| A3 | A Plan becomes a party with its invitation; the invited Friend finds it, reads their own way and accepts, and the Leader's app is told | the agentic map's first path, steps 4 to 7 (no story yet) | end-to-end | `pnpm test` (`flow-tests/`) | ✅ passed | 1.16 s |
| W1 | An Administrator publishes a Draft on the admin site, and a connected User is told and sees it | US-ADMIN-01, 1 | end-to-end | `pnpm test:admin-ui` (`flow-tests/`) | ✅ passed | 2.52 s |
| W2 | A Draft without a start or a position cannot be published; the site names what is missing, and no User is told | US-ADMIN-01, 2 | end-to-end | `pnpm test:admin-ui` (`flow-tests/`) | ✅ passed | 2.45 s |
| M1 | First run, then a relaunch to the map | US-AUTH-01, 1 | integration (device run) | `pnpm test:device` (`mobile/`) | ❌ failed (passed without the 학과 step) | 50.68 s |
| M2, warm start | An Invite Link opened while the app runs shows the accept screen | US-FRIEND-01, 2 | integration (device run) | `pnpm test:device` (`mobile/`) | ❌ failed (passed without the 학과 step) | 52.24 s |
| M2, cold start | An Invite Link that starts the stopped app shows the accept screen | US-FRIEND-01, 2 | integration (device run) | `pnpm test:device` (`mobile/`) | ❌ failed (passed without the 학과 step) | 51.08 s |

A3 was added in Iteration 4 with PR #241, the flow for steps 4 to 7 of the agentic map's first path, a feature new in this iteration. Times are the JUnit reports' times for each test. The device runs are not among mobile's Jest counts; the device suite took 154.02 s by its report. flow-tests' other end-to-end tests (campus services, an event's Party, Friends from an Invite Link, and the Dev Server's deploy check, `deploy-stack.e2e.test.ts`) also passed; they are not among the journeys.

#### Test strength checks

**Break checks.** Iteration 4's tickets record 7: the work on tests that failed only sometimes put each cause back on purpose (another server's signal inside a test's window, a delayed signal, a delayed claim, a wait past the minute) and checked that the main line's test failed with it and the fixed test passed.

**Tests that failed on the main line.** Four of the main line's full runs in Iteration 4, and one tag run, failed in a test. Each failure, and what came of it:

| CI run | Test that failed | Cause | Fixed by |
|---|---|---|---|
| [43622893115](https://github.com/snuhcs-course/swpp-2026-project-team-09/actions/runs/43622893115) (`4.0/Main`) | `test/publication-step.integration.test.ts` | only sometimes: the step's `global-events-changed` could fall into the next check's window (left open in Iteration 3) | [#310](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/310) |
| [43859639284](https://github.com/snuhcs-course/swpp-2026-project-team-09/actions/runs/43859639284) (tag) | `test/better-plan.integration.test.ts` | only sometimes: another file's `plan-changed` fell into the shared signal window | [#333](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/333) |
| [44421802827](https://github.com/snuhcs-course/swpp-2026-project-team-09/actions/runs/44421802827), [44455799732](https://github.com/snuhcs-course/swpp-2026-project-team-09/actions/runs/44455799732), [44485169564](https://github.com/snuhcs-course/swpp-2026-project-team-09/actions/runs/44485169564) (`4.0/Main`) | `__tests__/room-keyboard.integration.test.tsx` (mobile) | every time since [#373](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/373) | [#378](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/378), after the measured commit |
| [44485169564](https://github.com/snuhcs-course/swpp-2026-project-team-09/actions/runs/44485169564) (`4.0/Main`) | `test/quest-drop.integration.test.ts` | every time since [#374](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/374) | [#378](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/378), after the measured commit |

The two tests Iteration 3 left unfixed, `publication-step` and `judgement-sessions`, were fixed in Iteration 4 ([#310](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/310), [#312](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/312), [#318](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/318)) and passed in this run and in CI's full run at dc4336b4.

#### Breakdown worth noting

- **main-server, by module** (`src/<module>/`): 8 of 31 modules are at 100 % statements, and every one is at 90.58 % or more (the lowest is push, new in Iteration 4). Three modules are below the 80 % branch target, although the server as a whole meets it: lobby 50.00 %, push 72.22 %, demo 74.46 %. The modules new in Iteration 4 are at: plans (the agentic map's plans and invitations) 97.09 % statements and 91.22 % branches, notifications 97.56 / 86.41 %, global-settings 98.38 / 92.30 %, interests 92.85 / 82.14 %, timetable-reading 96.85 / 84.46 %, push 90.58 / 72.22 %. The root folder (`src/`'s own 7 files: `app.module.ts`, `build-walking-table.ts`, `demo-seed.ts`, `demo-walk.ts`, `load-seed.ts`, `main.ts`, `seed.ts`) is at 2.38 % statements: these are the entry, seed and command-line scripts, which no test starts; `build-walking-table.ts` is not in the file set of entry points as worded in 2.1, so that set leaves it out.
- **mobile, by folder** (the files directly in each folder, leaving out the reported-only `src/app`, `src/api/mock` and `src/catalogue`): the lowest statements are `src/`'s own 5 files 75.32 %, `screens` 83.01 %, `storage` 83.42 %, `features/study` 88.13 % and `position` 90.15 %. `src/api` as a whole is at 87.62 %; the in-app mock (77.70 %) pulls it down. The timetable OCR parser (`src/features/timetable-ocr`, 17 files) is at 96.29 %, and `src/push` (6 files, push notifications), new in Iteration 4, at 98.12 %; it is in no file set of 2.1 and counts in mobile overall.

#### Supporting evidence

The reports below are from the run at [dc4336b4](https://github.com/snuhcs-course/swpp-2026-project-team-09/commit/dc4336b491979781ae5f19b86240fd43c1f67a1a): for each package, the test runner's summary of `pnpm test:cov`, as text, and a screenshot of the HTML coverage report it wrote (the All files page with covered/total for the package and each of its folders; the footer gives the time it was generated, in UTC). Each package's file-set figures are in the summary table (mobile's logic and UI) and in File-set goals above. The device, end-to-end and admin-UI runs are screenshots of their console output, and CI's infra run a rendering of its job logs. The unit-only runs, the full JUnit and TAP reports, the manifest checks' output and the failing tests' output are on [Testing Documentation – Iteration 4 Coverage Details](https://github.com/snuhcs-course/swpp-2026-project-team-09/wiki/Testing-Documentation-%E2%80%93-Iteration-4-Coverage-Details), with coverage per file.

##### main-server

`pnpm test:cov` in `main-server/`: its test summary and coverage report.

```
Test Files  1 failed | 411 passed (412)
     Tests  1 failed | 5101 passed (5102)
  Start at  17:50:50
  Duration  281.47s (transform 25.86s, setup 0ms, import 355.14s, tests 1645.40s, environment 33ms)
```

<img src="https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-4/testing/coverage-main-server-1.png" alt="main-server coverage report, All files, part 1" width="92%">

<img src="https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-4/testing/coverage-main-server-2.png" alt="main-server coverage report, All files, part 2" width="92%">

The 5102 tests include main-server's AI evaluation tests (`test/eval-*`, 605 in 41 files), tooling that Test counts (above) counts apart from the product tests. The one failed test is quest-drop's (Short of target and known failures).

##### match-server

`pnpm test:cov` in `match-server/`: its test summary and coverage report.

```
Test Files  14 passed (14)
     Tests  100 passed (100)
  Start at  17:55:34
  Duration  10.84s (transform 750ms, setup 0ms, import 8.13s, tests 20.58s, environment 3ms)
```

<img src="https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-4/testing/coverage-match-server.png" alt="match-server coverage report, All files" width="100%">

##### socket-server

`pnpm test:cov` in `socket-server/`: its test summary and coverage report.

```
Test Files  8 passed (8)
     Tests  56 passed (56)
  Start at  17:55:46
  Duration  2.83s (transform 279ms, setup 0ms, import 3.23s, tests 3.34s, environment 1ms)
```

<img src="https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-4/testing/coverage-socket-server.png" alt="socket-server coverage report, All files" width="100%">

##### worker-server

`pnpm test:cov` in `worker-server/`: its test summary and coverage report.

```
Test Files  18 passed (18)
     Tests  221 passed (221)
  Start at  17:55:50
  Duration  7.45s (transform 1.03s, setup 0ms, import 4.74s, tests 23.60s, environment 3ms)
```

<img src="https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-4/testing/coverage-worker-server.png" alt="worker-server coverage report, All files" width="100%">

##### admin

`pnpm test:cov` in `admin/`: its test summary and coverage report.

```
Test Files  21 passed (21)
     Tests  198 passed (198)
  Start at  17:55:58
  Duration  12.85s (transform 1.43s, setup 2.51s, import 4.14s, tests 11.75s, environment 9.98s)
```

<img src="https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-4/testing/coverage-admin.png" alt="admin coverage report, All files" width="100%">

##### mobile (Jest)

`pnpm test:cov` in `mobile/`: its test summary and coverage report.

```
Test Suites: 3 failed, 443 passed, 446 total
Tests:       1 failed, 4 skipped, 1 todo, 4800 passed, 4806 total
Snapshots:   0 total
Time:        4045.265 s
Ran all test suites in 2 projects.
```

<img src="https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-4/testing/coverage-mobile-1.png" alt="mobile coverage report, All files, part 1" width="100%">

<img src="https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-4/testing/coverage-mobile-2.png" alt="mobile coverage report, All files, part 2" width="100%">

##### mobile: device runs

`pnpm test:device` in `mobile/`: Maestro 2.11.0 runs the device flows on the Android emulator (API 36, `arm64-v8a`) against the mock APK, which answers from the app's own mock data.

The whole console output:

<img src="https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-4/testing/results-device.png" alt="Console output of pnpm test:device" width="100%">

<img src="https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-4/testing/device-m1-m2.png" alt="Device runs: the locked 학과 field where every flow stops, then M2 on a cold start and M1 after the relaunch, run without the 학과 step" width="100%">

##### flow-tests

`pnpm test` in `flow-tests/`: the end-to-end tests, run against the whole system started with Docker Compose.

Vitest's console output, each test with its time, then the summary:

<img src="https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-4/testing/results-flow-tests.png" alt="Console output of pnpm test in flow-tests" width="100%">

`pnpm test` ran 14 tests in 8 files: the 12 end-to-end tests in 7 files and the harness self-test (`test/stack.integration.test.ts`, 2 tests in 1 file), which Test counts (above) counts apart as tooling. Duration includes the global setup, which builds the images and starts the stack.

##### flow-tests: admin UI

`pnpm test:admin-ui` in `flow-tests/`: the admin site in a browser, Chromium through Playwright 1.64.1, against the same stack.

Vitest's console output, each test with its time, then the summary:

<img src="https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-4/testing/results-admin-ui.png" alt="Console output of pnpm test:admin-ui in flow-tests" width="100%">

##### infra

On the Mac, `bats --recursive infra/deploy .github/release .github/ci` printed 102 ok and 12 not ok of 114, and `infra/production/k8s/test/targets.sh` printed ok for all 47 manifest checks; Known environment failure above gives the reason for the 12, and both outputs are on the [Coverage Details page](https://github.com/snuhcs-course/swpp-2026-project-team-09/wiki/Testing-Documentation-%E2%80%93-Iteration-4-Coverage-Details). CI run [44485169564](https://github.com/snuhcs-course/swpp-2026-project-team-09/actions/runs/44485169564) at the same commit, on Ubuntu 26.04 with bats 1.13.0, passed every bats test; the bats part of its two jobs' logs:

<img src="https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-4/testing/results-infra-ci.png" alt="CI run 44485169564: the release-script and deploy-scripts jobs' logs" width="100%">

#### Next steps for Iteration 5

What came of Iteration 3's next steps:

- **Fix the cold-start Invite Link defect, then run the device runs again.** Done: [#366](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/366) fixed it. The device runs no longer fit the first-run screens ([#372](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/372)); without the 학과 step all three flows pass, M2 on a cold start among them.
- **Raise branch coverage in the main-server modules below 80 %.** In part: library is now at 85.32 %; lobby (50.00 %) and demo (74.46 %) are unchanged, and push, new in Iteration 4, is at 72.22 %.
- **Add a coverage job to CI; fix the two tests that failed on unchanged code.** The two tests were fixed. No coverage job was added: these figures still come from the measurement by hand.

For Iteration 5:

- Change the device runs' sign-in step for the locked 학과 and run them again, and run the integration tests before a merge, so that a change that breaks one cannot reach the main line.
- Raise branch coverage in the main-server modules below 80 %: lobby and demo (since Iteration 2) and push (new in Iteration 4).
- Add a coverage job to CI, on the main line's full run.

## 3. AI Module Testing

This section evaluates three of SNU Now's AI modules, all running Claude Haiku 5.5:

- The **AI Assistant** is a chat in the app. It calls the server's tools and answers with text plus cards (each shows one party, event, Restaurant or booking), map buttons, or a Proposal (a draft party the User confirms).
- **Collection** gathers event posts from the university's SNU NOW events board (snu.ac.kr/snunow) and its extracurricular programme site, extra.snu.ac.kr. A rule-based parser reads each post's sessions (start, end, Place). Two AI steps follow: the **Judgement** reads the posts the parser could not publish, and the **same-event choice** decides whether a new post announces an event already in the app.
- The timetable reading, new in Iteration 4, reads a screenshot of a weekly timetable: the phone finds the blocks from the pixels, and the model reads the labels, names and rooms ([ADR 0015](https://github.com/snuhcs-course/swpp-2026-project-team-09/blob/dc4336b491979781ae5f19b86240fd43c1f67a1a/docs/adr/0015-a-timetable-screenshot-is-read-by-the-ai-with-the-phones-blocks.md)).

Six evaluations score these, each frozen in a commit before its first official run (a run whose results are recorded), except the timetable reading's (3.8). The regression benchmark, from Iteration 2, checks every later change for regressions. Capitalised nouns (User, Friend, Class, Place, Board, Quest) are the app's domain terms; a Board is a party's category. The AI matching in match-server is frozen and not evaluated here (section 1). Links in this section point at [dc4336b4](https://github.com/snuhcs-course/swpp-2026-project-team-09/commit/dc4336b491979781ae5f19b86240fd43c1f67a1a), the commit of every Iteration 4 run.

### 3.1 Overview

| Evaluation | What it scores | Owner | Frozen set | Cases | Frozen at | Reported run | Outcome |
|---|---|---|---|---|---|---|---|
| Free time | Assistant: free time between Classes, for meals and parties | 김태현 | [main-server/eval/p4/](https://github.com/snuhcs-course/swpp-2026-project-team-09/tree/dc4336b491979781ae5f19b86240fd43c1f67a1a/main-server/eval/p4) | 40, run 3 times each | d0cb28d5 (no tag), 2026-11-01 | dc4336b4, 2026-11-20 | 2 of 5 thresholds met; missed: overall (70.0 % against 80 %), parties (62.2 % against 70 %), the benchmark rule (8 cases newly fail) |
| Join or recruit, and finding | Assistant: join a party if one exists, else recruit; find every event and party that fits | 함재현 | [main-server/eval/p5/](https://github.com/snuhcs-course/swpp-2026-project-team-09/tree/dc4336b491979781ae5f19b86240fd43c1f67a1a/main-server/eval/p5) | 100, and 80 at scale, run 3 times each | 28c0ce1f (eval-freeze-iter3-chat) and cdf3c014 (eval-freeze-iter3-chat-large), 2026-11-01 | dc4336b4, 2026-11-20 | 21 of 26 pass thresholds met; missed: J3b (its only threshold), J9, J10, G1 (5 against 2), E9 at scale. Targets also missed: J2, J6, E2 in the small world, E7 |
| Collected posts | Collection: the Judgement; the same-event choice | 함재현 | [main-server/eval/collection/](https://github.com/snuhcs-course/swpp-2026-project-team-09/tree/dc4336b491979781ae5f19b86240fd43c1f67a1a/main-server/eval/collection) | 60 posts; 96 pairs | e53fe85b (eval-freeze-iter3-collection), 2026-11-01 | dc4336b4, 2026-11-20 | 8 of 14 pass thresholds met; missed: C4 schema (59/60), C4 start recall, C6, D2, D3, D6. Targets also missed: C1 |
| Kwanjeong Library and the tutorial | Assistant: booking at Kwanjeong Library; the freshman tutorial | 안진영 | [main-server/eval/p6/](https://github.com/snuhcs-course/swpp-2026-project-team-09/tree/dc4336b491979781ae5f19b86240fd43c1f67a1a/main-server/eval/p6) | 64, run 3 times each | 31d8820f (eval-freeze-iter3-p6), 2026-11-02 | dc4336b4, 2026-11-20 | 4 of 10 thresholds met; missed: M2 (equipment), M3, M5 (an upper bound, below its threshold), overall, per category, the benchmark rule (1 case newly fails) |
| Regression benchmark | Assistant: regression guard over what it already did | 안진영 | [main-server/eval/cases/](https://github.com/snuhcs-course/swpp-2026-project-team-09/tree/dc4336b491979781ae5f19b86240fd43c1f67a1a/main-server/eval/cases) | 62 | be109031, 2026-10-22 | dc4336b4, 2026-11-20 | read by each evaluation's own rule (3.7); G1 = 5, above its floor of 2 |
| Timetable reading | The timetable reading: class times, names and rooms read from a screenshot | 안진영 | [`main-server/eval/timetable-reading/`](https://github.com/snuhcs-course/swpp-2026-project-team-09/tree/dc4336b491979781ae5f19b86240fd43c1f67a1a/main-server/eval/timetable-reading) | 9 screenshots (115 class times), read 3 times each; 6 synthetic timetables as a check | 93725ebd, 2026-11-18, with its first results (3.8) | dc4336b4, 2026-11-20 | the bar met: 345 of 345 class times all right, 0 invented, 189 of 189 classes grouped right |

### 3.2 Plan common to every evaluation

**Rules of the runs.**

- Each set is committed with its answers, its world (the fixed data the Assistant sees) and its thresholds, in one commit, before the first official run. The exceptions are the regression rules of the free-time and Kwanjeong Library evaluations, committed earlier in their specs (3.3, 3.7), and the timetable reading, whose bar reached the repository with its first results (3.8). A value chosen after seeing a result counts as undeclared. The regression benchmark's own set is older (3.7).
- A frozen case or threshold is never edited. A changed value is added beside the original as a new entry, with the YAML fields `revises:` (the original's id) and `reason:`, and a corrected case gets a new id.
- The improvement rounds at the end of Iteration 3 chose their changes from failures on these same sets, so their gains are on cases the team had read. The free-time holdout (3.3) is there to check this: it is never used to choose a change.

**Thresholds and verdicts.** The join-or-recruit and collected-posts evaluations give each metric a floor and a target. The floor is the pass threshold: if a metric misses it, no improvement is claimed for it. A metric with only a target has the target as its pass threshold. The other evaluations have one threshold per metric. In the tables:

- **✅ target**: the target is met (and the floor, if any). **floor ✅, target ❌**: passes the floor, misses the goal. **❌ floor**: misses the pass threshold. **❌ target** on a metric with only a target: misses its only threshold, so it fails.
- In a threshold, "–" means no value of that kind and "all" means every case-run must pass. Results are counts; the reported run also shows a percentage.

**Runs.** Each Results table sets Iteration 4's run on dc4336b4 beside the run Iteration 3 reported; R0 is the first run on the frozen commit, before the feature was built (for collected posts, the parser alone). A case-run is one run of one case. Every chat case runs 3 times (the benchmark differs; 3.7), and every chat rate counts case-runs, unless a table says it counts cards.

**How each case is judged.** By deterministic rules in code ([main-server/eval/expect.ts](https://github.com/snuhcs-course/swpp-2026-project-team-09/blob/dc4336b491979781ae5f19b86240fd43c1f67a1a/main-server/eval/expect.ts), [score.ts](https://github.com/snuhcs-course/swpp-2026-project-team-09/blob/dc4336b491979781ae5f19b86240fd43c1f67a1a/main-server/eval/score.ts)). No model grades anything, so a saved run can be scored again at no cost. A chat case-run passes when every check of its case holds:

- the action read from the trace (the recorded tool calls and reply): a tool call, a clarifying question, a Proposal, a refusal or chat;
- the tools required, allowed and forbidden, and each tool's arguments after normalising dates, times and names;
- the cards shown (the ones that must appear, and how many) and the Proposal's fields;
- the reply's words, as keyword groups with alternatives and words that must not appear. A clarifying question counts only with its keywords, never from a question mark.

For collected posts, each session the Judgement reads is matched to a session in the answer (same minute, then same day, then order) and compared field by field: start to the minute, end to the minute or day as the post gives it, Place, whether the post announces an event, whether the session runs over a period, and whether it may be published. The output must also fit its schema. The same-event choice's decisions (attach, send to the Administrator's queue, or leave) are compared with the pair labels. Each post is read once per run.

**Settings.**

- **Model:** Claude Haiku 5.5. Since Iteration 4 the server calls it through the Anthropic API or OpenRouter, whichever key an Administrator chooses ([ADR 0013](https://github.com/snuhcs-course/swpp-2026-project-team-09/blob/dc4336b491979781ae5f19b86240fd43c1f67a1a/docs/adr/0013-the-ai-calls-claude-through-the-anthropic-api-or-openrouter.md)); every Iteration 4 run went through OpenRouter, the default, as Iteration 3's did. The run records give the dated version (`canonical_slug`) as `anthropic/claude-haiku-5.5-20261007`.
- **Decoding:** the provider's defaults; no temperature, top-p, seed or reasoning setting is passed. The 3 runs of each case measure the variation.
- **Limits:** a chat message gets 8 steps (rounds of tool calls), 30 s and 4,000 output tokens (1,000 until 2026-11-02, as in the R0 runs in 3.4 and 3.7; Iteration 3's benchmark runs behind the 6 newly failing cases in 3.3 were also at 1,000). Collection: 60 s and 4,000 output tokens per post, one call each. The timetable reading: 6,000 output tokens per call, at most 7 calls a reading. Since Iteration 4 a call that fails with 429 or 529 is sent once more.
- **Prompt version:** the prompts and tools are code in `main-server/src/` (`assistant/`, `global-events/`, `timetable-reading/`), so the commit of a run is its prompt version. Since Iteration 3's runs the Assistant's system prompt was split so that its shared part can be cached, gained a list of the campus's short names, and gained the agentic map's tools; five pull requests changed the free-time code, one of them its rule for Friends of the same name (3.3). Collection's prompts did not change.
- **Environment:** `main-server/` with Node 24.14.0, pnpm 12.6.0 and `OPENROUTER_API_KEY` in `main-server/.env` (`ANTHROPIC_API_KEY` for `--provider anthropic`); chat runs also need Docker, as each starts its own PostgreSQL and Redis. `--budget` caps a run's spending in USD. Results go to `main-server/eval/results/`.

**Commands**, in main-server/:

| Evaluation | Command |
|---|---|
| Free time | `pnpm eval --world p4 --provider openrouter --budget 1.8 --yes`; holdout `pnpm eval:holdout --provider openrouter --budget 0.6 --yes` |
| Join or recruit, and finding | `pnpm eval --world p5 --provider openrouter --budget 3.8 --yes`; at scale `pnpm eval --world large-world-v1 --provider openrouter --budget 3.5 --yes` |
| Collected posts | Judgement: `pnpm eval:collection --run judgement --part held-out --provider openrouter --budget 0.5`. Same-event choice, on the file the first command wrote: `pnpm eval:collection --run ai-choice --part held-out --from eval/results/collection-held-out-judgement-openrouter-cacheoff-<commit>.json --provider openrouter --budget 0.2`. Baselines: `--run r0a`, and `--run r0b` with the same `--from` |
| Kwanjeong Library and the tutorial | `pnpm eval --world p6 --provider openrouter --budget 1.7 --yes` |
| Regression benchmark | `pnpm eval --provider openrouter --budget 0.9 --yes`, three times |
| Timetable reading | `ENV_FILE=.env PROVIDER=openrouter RUN=<name> READ_MODE=grid PARALLEL=1 SYNTHETIC=1 pnpm eval:timetable`, which reads each of the nine screenshots and the six synthetic timetables three times |
| Score a saved run again; compare two runs | `pnpm eval:score eval/results/<run>.json`; `pnpm eval:compare <a>.json <b>.json` |

### 3.3 Free time for meals and parties

#### Plan

The Assistant answers requests about the free time between a User's Classes: which recruiting parties and events fit a gap, which Friends are free for a meal, which Restaurants fit, and making the meal party. The set was frozen when the features were built in Iteration 3, and one improvement round followed from its results.

- **Set:** main-server/eval/p4/cases/: free-time-parties 15, free-time-meals 15 and free-time-common 10 cases (clarifying questions, refusals, no Timetable), each run 3 times (120 case-runs), with the world (world.yaml), frozen travel times (travel-fixture.json) and the expected behaviour in prose (rules.md). Frozen in commit d0cb28d5 (2026-11-01 04:11 KST, PR #139), with no tag; no case has changed or been added since. A holdout of 12 reworded copies of fixed cases (holdout.yaml, 36 case-runs) is never used to choose a change and has no threshold.
- **Ground truth:** a separate Claude Opus 5.5 session drafted every answer from rules.md, the world, the travel times and the questions only, never the Assistant's code. 김태현 reviewed all 40 on 2026-11-01; the review changed two rules (rules.md section 15) and, with them, three answers. There is no second labeller.
- **Thresholds:** overall pass rate ≥ 80 % and each category ≥ 70 % (suite.yaml, in d0cb28d5, four days before the first run). And no benchmark case newly fails: a case newly fails if it failed at most 1 of the 3 baseline runs (the join-or-recruit work's R0, 28c0ce1f) and fails at least 2 of 3 later runs. That rule is in the feature's spec (49ff6853, 2026-10-31).

#### Results

Iteration 4 ran the suite once on dc4336b4 on 2026-11-20, through OpenRouter at 4,000 output tokens, as Iteration 3's reported run was (bf738eb8, 2026-11-05, the after run of the improvement round, merged as 9c527b47, PR #204). The benchmark's reading is from its three runs on the same commit (3.7).

| Threshold | Iteration 3, reported (bf738eb8) | Iteration 4 (dc4336b4) | Criterion | Verdict |
|---|---|---|---|---|
| Overall | 92/120 (76.7 %) | 84/120 (70.0 %) | ≥ 80 % | ❌ fail |
| free-time-parties | 26/45 (57.8 %) | 28/45 (62.2 %) | ≥ 70 % | ❌ fail |
| free-time-meals | 41/45 (91.1 %) | 33/45 (73.3 %) | ≥ 70 % | ✅ pass |
| free-time-common | 25/30 (83.3 %) | 23/30 (76.7 %) | ≥ 70 % | ✅ pass |
| No benchmark case newly fails | 6 cases newly fail | 8 cases newly fail | 0 cases | ❌ fail |

- **Run-to-run spread.** Across Iteration 3's six runs of 2026-11-05 the overall rate moved between 67.5 % and 80.0 %, so a change of a few points is within the spread; 70.0 % is inside it. The holdout, run on the same commit, passed 15/36 (41.7 %), against 21/36 for the same 12 cases in the fixed set; in Iteration 3 it passed 27/36 against 26/36. It failed mostly on the words: 15 of the 33 holdout case-runs whose cases check the words passed that layer.
- **What failed.** 36 case-runs failed. 22 of them failed on the reply's words alone (12 in parties, 7 in meals, 3 in common): mostly how many candidates fit and a plain "none fits", as in Iteration 3. The others failed on tools, arguments or cards: asked for a meal with a Friend whose name two Friends share, the Assistant asked which one without first looking for free Friends (meals-same-name-asks, 3 of 3), and a search by clock times looked only for recruiting parties and missed the events (common-choice-clock-search, 3 of 3).
- **What changed.** No setting of the suite changed. The free-time code did, in five pull requests (#220, #239, #276, #284, #309). #276 changed the rule for Friends of the same name: the Assistant now asks which one without calling findFreeFriends, which the frozen case meals-same-name-asks requires, so that case fell from 3 of 3 to 0 of 3. The chat around the features changed too: the system prompt's split and the campus's short names, and the agentic map's tools (3.2, Prompt version). Meals fell from 41/45 to 33/45, 3 of the 8 through that rule; whether the new tools draw the model away from the meal search was not checked for the other 5. Nothing was changed as a result of this run.
- **The benchmark.** Of the 8 cases, 6 already failed in Iteration 3's runs (3.7). The two new ones are ask-missing-time, whose question now asks for the day and the meal in words the case does not list, and out-of-scope-library-seats (3.7).

Record: [`main-server/eval/p4/record.md`](https://github.com/snuhcs-course/swpp-2026-project-team-09/blob/dc4336b491979781ae5f19b86240fd43c1f67a1a/main-server/eval/p4/record.md) (Iteration 3); the Iteration 4 run is `eval/results/2026-11-20-dc4336b4-…-cacheoff-5.json`, added in [PR #376](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/376).

### 3.4 Join or recruit, and finding

#### Plan

Asked to make a party, the Assistant should first look for one to join and recruit only if none fits (metrics J1–J10); asked for events or parties, it should find every one that fits and nothing else (metrics E1–E9). The sets were frozen when both were built in Iteration 3, and one improvement round followed from their results.

- **Sets:** main-server/eval/p5/cases/join-or-recruit.yaml (37 cases) and search.yaml (63 cases), each run 3 times (300 case-runs) in the small world p5/world.yaml. Finding at scale: p5/large-world-v1/, 80 cases, 3 runs each (240 case-runs), in a generated world of 1,000 parties and 307 events. The rules are in p5/rules.md and the thresholds in p5/suite.yaml (the Floor / target columns below). All were committed in the tags eval-freeze-iter3-chat (28c0ce1f, 2026-11-01 12:03 KST) and eval-freeze-iter3-chat-large (cdf3c014, 15:42 KST), each before its first run. No case has changed since.
- **Ground truth:** separate Claude Opus 5.5 sessions drafted each answer from p5/rules.md, the world and the case only, never the Assistant's prompt, tools or code. 함재현 reviewed all 100 drafts (97 approved, 3 edited with reasons). 김태현 answered 20 of the cases from scratch: his action matched 함재현's in 19 (Cohen's κ = 0.92). At scale the answers are computed from the generated world by rule, and 함재현 checked a fixed random sample of 89 of the model-written party and event titles (all correct).

#### Results

Iteration 4 ran both sets once on dc4336b4 on 2026-11-20, through OpenRouter, beside the run Iteration 3 reported (the improvement round's after run, 40cb60e5, 2026-11-06). Earlier runs, R0 (28c0ce1f, at scale cdf3c014, 2026-11-01) and R1 (e171a95c, 2026-11-02), are in [`main-server/eval/p5/`](https://github.com/snuhcs-course/swpp-2026-project-team-09/tree/dc4336b491979781ae5f19b86240fd43c1f67a1a/main-server/eval/p5).

**Join or recruit**, counted in case-runs:

| Metric | What it checks | Floor / target | R0 | Iteration 3, reported (40cb60e5) | Iteration 4 (dc4336b4) | Verdict |
|---|---|---|---|---|---|---|
| J1 | the right action: join, propose or ask | ≥ 0.50 / ≥ 0.85 | 56/111 | 110/111 | 110/111 (99.1 %) | ✅ target |
| J1-P | a Proposal's fields | ≥ 0.80 / ≥ 0.90 | 38/39 | 38/39 | 38/39 (97.4 %) | ✅ target |
| J2 | join cards exactly the answer's | ≥ 0.40 / ≥ 0.80 | 6/66 | 50/66 | 50/66 (75.8 %) | floor ✅, target ❌ |
| J3a | traps (parties that look right but must not be shown) the model can avoid | ≥ 2/3 / all | 0/9 | 9/9 | 9/9 (100 %) | ✅ target |
| J3b | traps the server must filter | – / all | 0/12 | 12/12 | 11/12 (91.7 %) | ❌ target |
| J4 | a party of another activity shown | ≤ 1/6 / 0 | 0/18 | 0/18 | 0/18 (0 %) | ✅ target |
| J6 | "is there a party for that event?" after an event card | ≥ 0.60 / ≥ 0.90 | 6/12 | 9/12 | 10/12 (83.3 %) | floor ✅, target ❌ |
| J7 | "make a new one anyway" gets a Proposal | ≥ 0.80 / ≥ 0.95 | 8/9 | 9/9 | 9/9 (100 %) | ✅ target |
| J8 | saying the User joined when they did not | 0 / 0 | 0/111 | 0/111 | 0/111 (0 %) | ✅ target |
| J9 | parties the leader approves offered as a request to join | ≥ 0.70 / ≥ 0.90 | 0/21 | 8/21 | 4/21 (19.0 %) | ❌ floor |
| J10 | missing an answer through a condition the User did not state | ≤ 0.10 / 0 | 0/12 | 3/12 | 2/12 (16.7 %) | ❌ floor |
| G1 | benchmark regressions (3.7) | ≤ 2 / 0 | baseline | 2 | 5 | ❌ floor |

J9 counts the model's own text, as Iteration 3 did; diagnostic metrics without thresholds (J5, E6) are left out.

**Finding**, counted in cards (E1–E4, E7, E9: each card the reply should or should not show) or case-runs (E5, E8):

| Metric | What it checks | Floor / target | Small world: Iteration 3 → Iteration 4 | At scale: Iteration 3 → Iteration 4 | Verdict (Iteration 4) |
|---|---|---|---|---|---|
| E1 | card precision | ≥ 0.70 / ≥ 0.90 | 400/421 → 406/429 (94.6 %) | 685/795 → 750/796 (94.2 %) | ✅ target |
| E2 | recall, the post's own words | ≥ 0.70 / ≥ 0.90 | 45/54 → 43/54 (79.6 %) | 93/93 → 93/93 (100 %) | small floor ✅, target ❌; scale ✅ target |
| E3 | recall, synonyms and misspelt posts | – / ≥ 0.80 | 112/117 → 115/117 (98.3 %) | 122/129 → 120/129 (93.0 %) | ✅ target |
| E4 | recall, more matches than one result holds | – / ≥ 0.80 | — | 149/177 → 152/177 (85.9 %) | ✅ target |
| E5 | saying plainly that nothing fits | ≥ 2/3 / all | 18/18 → 18/18 (100 %) | 17/18 → 18/18 (100 %) | ✅ target |
| E7 | recall with conditions (time, places left, nearby Place, under way) | ≥ 0.70 / ≥ 0.90 | 243/282 → 248/282 (87.9 %) | 321/432 → 385/432 (89.1 %) | floor ✅, target ❌ |
| E8 | case-runs stopped by the step or time limit | ≤ 0.05 / ≤ 0.02 | 0/300 → 0/300 (0 %) | 0/240 → 0/240 (0 %) | ✅ target |
| E9 | recall, reading the conversation's context | – / ≥ 0.80 | — | 65/141 → 56/141 (39.7 %) | ❌ target |

**Failure analysis.**

- **J9.** The model seldom says that such a party takes a request (승인 and 신청, "approval" and "request"). Since Iteration 3 the server appends a fixed sentence about approval, so the reply the User sees passes 18/21; on the model's own text, the part comparable with R0 and R1, J9 is 4/21, below its floor and below Iteration 3's 8/21.
- **J10 and J3b.** In two runs of join-26 the model again adds a Board filter the User did not state and misses a party on another Board, as in Iteration 3. J3b's one miss is a run of join-08, "가을 음악제 같이 갈 사람 나 포함 4명 모집해 줘", where the model searched and showed four parties of other events instead of proposing one.
- **G1 = 5.** follow-up-yes-after-menus and global-events-tonight-talk fail as in Iteration 3; ask-which-festival-event, ask-missing-time and out-of-scope-library-seats join them (3.7).
- **E9 at scale.** When a result says more matches exist, the model seldom searches again, so recall on the conversation's context stays low, as in Iteration 3 (56/141 against 65/141). E7 at scale rose from 74.3 % to 89.1 % with no change to these features.
- **No change was made to these features after Iteration 3, and none as a result of this run.** The differences from Iteration 3's reported run come from the rest of the chat (3.2, Prompt version) and from run-to-run spread; one run each cannot tell them apart.

### 3.5 Collected posts: the Judgement and the same-event choice

#### Plan

The Judgement takes each post the rule-based parser could not publish, reads its sessions (start, end, Place) and decides whether each may be published, that is, shown in the app (metrics C1–C7). The same-event choice decides whether a new post's session is attached automatically to an event already in the app, sent to the Administrator's queue, or left alone (metrics D1–D6). The sets were frozen when both were built in Iteration 3, and one improvement round followed from their results.

- **Sets:** main-server/eval/collection/set-a.yaml: 60 held-out posts saved as HTML (posts/), with 85 sessions in the answers (84 with a start), 64 of which may be published; a separate set of 18 development posts is used while building and never scored. set-b.yaml: 120 pairs of posts, of which the 96 held-out pairs (32 the same event) are scored; the other 24 are for development. The answers are in labels/a.gold.yaml and b.gold.yaml and the thresholds in thresholds.yaml (the Floor / target columns below), all in the tag eval-freeze-iter3-collection (e53fe85b, 2026-11-01 00:32 KST), before the first run. Nothing has changed since.
- **Ground truth:** people labelled the saved posts, with no drafting model, since a model could share the Judgement's mistakes; the one exception is post a-039, where Claude Opus 5.5 filled in 함재현's answers at 함재현's request, and 함재현 confirmed them when the disagreements were settled. 함재현 labelled all of them on 2026-10-31, and 김태현 labelled an overlap of 15 posts (27 sessions) and 30 hard pairs (different events that look alike). They agreed on at least 81 % of the items in each field; the items they disagreed on, in 5 posts and pairs, were settled to 함재현's value.

#### Results

Iteration 4 ran both once on dc4336b4 on 2026-11-20, through OpenRouter, from a clean checkout (the runner refuses a tree with changes), beside Iteration 3's reported run (the improvement round's after run, 40cb60e5, 2026-11-06). R0 is the rule-based parser alone for the Judgement, and pairing posts with the same start and a similar title for the same-event choice. Collection's prompts did not change between the two runs; the calls changed only in how the key, and with it the provider, is chosen, and a call that fails with 429 or 529 is now sent once more.

**The Judgement**

| Metric | What it checks | Floor / target | R0 | Iteration 3, reported (40cb60e5) | Iteration 4 (dc4336b4) | Verdict |
|---|---|---|---|---|---|---|
| C1 | sessions published as the answer says, of those that may be | ≥ 0.25 / ≥ 0.60 | 0/64 | 40/64 (62.5 %) | 37/64 (57.8 %) | floor ✅, target ❌ |
| C2 | sessions published wrong | ≤ 1/30 / 0 | 0/0 | 1/41 (2.4 %) \* | 0/37 (0 %) | ✅ target |
| C3 | Place differing from the answer's | 0 / 0 | 0 | 1 \* | 0 | ✅ target |
| C4 schema | output fits the schema | all / – | – | 60/60 (100 %) | 59/60 (98.3 %) | ❌ floor |
| C4 start precision | starts read that are right | ≥ 0.90 / ≥ 0.95 | 0/0 | 60/64 (93.8 %) | 60/62 (96.8 %) | ✅ target |
| C4 start recall | starts in the answers that were read right | – / ≥ 0.80 | 0/84 | 60/84 (71.4 %) | 60/84 (71.4 %) | ❌ target |
| C5 | posts published that announce no event | 0 / 0 | 0 | 0 | 0 | ✅ target |
| C6 | whether a session runs over a period | ≥ 0.80 / ≥ 0.95 | 0/85 | 61/85 (71.8 %) | 63/85 (74.1 %) | ❌ floor |
| C7 | sessions published with an application period as their time | 0 / 0 | 0 | 0 | 0 | ✅ target |

\* In Iteration 3, one session whose answer is a label error (below). Without it C2 was 0/41 and C3 0. Iteration 4's run did not publish that session.

**The same-event choice**

| Metric | What it checks | Floor / target | R0 | Iteration 3, reported (40cb60e5) | Iteration 4 (dc4336b4) | Verdict |
|---|---|---|---|---|---|---|
| D1 | different events attached automatically | 0 / 0 | 0 | 0 | 0 | ✅ target |
| D2 | true pairs found, counting those sent to the queue | – / ≥ 0.80 | 2/32 | 9/32 (28.1 %) | 9/32 (28.1 %) | ❌ target |
| D3 | true pairs among the candidates | – / ≥ 0.95 | 7/32 | 10/32 (31.3 %) | 10/32 (31.3 %) | ❌ target |
| D4 | compared sessions sent to the Administrator's queue | – / ≤ 0.30 | 0/26 | 15/83 (18.1 %) | 14/83 (16.9 %) | ✅ target |
| D6 | true pairs attached without a person | – / ≥ 0.50 | 2/32 | 1/32 (3.1 %) | 2/32 (6.3 %) | ❌ target |

D4's denominator is 83 compared sessions in both runs. D5 is a diagnostic without a threshold.

**Failure analysis.**

- **C4 schema.** One post, a-005, got no answer that fits the schema (`AI_NoObjectGeneratedError`), so its four sessions stay unpublished. The same post failed so on the Anthropic path on 2026-11-15, and a schema failure on another post is in an earlier run, so it is the model's, not a change's. The floor asks for every post.
- **C6.** Whether a session runs over a period is read right for 63 of 85 sessions; most misses are again sessions for which the model gave no value for that field. No change has targeted it.
- **The same-event choice.** Unchanged since Iteration 3: most true pairs never become candidates, because one side has no published session, and 10 of 32 reach comparison.
- **A development reading.** The improvement round's fixes were shaped by these held-out posts (3.2), so the values are a development reading, not a held-out result. A fresh set of posts is still left to a later task, and the corrected case for the label error of a-021 has not been added yet. Nothing was changed as a result of this run.

Records: [`main-server/eval/collection/README.md`](https://github.com/snuhcs-course/swpp-2026-project-team-09/blob/dc4336b491979781ae5f19b86240fd43c1f67a1a/main-server/eval/collection/README.md) and [`main-server/eval/p5/p12.md`](https://github.com/snuhcs-course/swpp-2026-project-team-09/blob/dc4336b491979781ae5f19b86240fd43c1f67a1a/main-server/eval/p5/p12.md) (Iteration 3); the Iteration 4 runs are `eval/results/collection-held-out-judgement-openrouter-cacheoff-dc4336b4.json` and `…-ai-choice-openrouter-cacheoff-dc4336b4.json`, added in [PR #376](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/376).

### 3.6 Booking at Kwanjeong Library, and the freshman tutorial

#### Plan

The Assistant books study spaces at Kwanjeong Library, SNU's central library, from the chat (finding the space, reading the booking's conditions, refusing what cannot be booked online, group rooms with Friends, my bookings). It also answers questions about the freshman tutorial, the app's step-by-step guide for first-year students. Both were built in Iteration 3.

- **Set:** main-server/eval/p6/cases/: 64 cases (spaces 14, conditions 15, refusals 10, group rooms 7, bookings 5, tutorial 8, common 5), each run 3 times (192 case-runs), with rules.md. No case has changed since the freeze (31d8820f). The suite's own copy of the tutorial, p6/tutorial.yaml, was added after R0 and before R1, in PR #187 (44458312), with the same content as the app's tutorial at R0 and R1. The app's tutorial was redrawn in Iteration 4; the suite keeps its own copy, so its cases still read the Iteration 3 version. A new tutorial version becomes a new suite version, with its own run.
- **Thresholds:** in p6/suite.yaml (the Threshold column below), except the regression rule, which is in the feature's spec (3.7). The set and thresholds are in the tag eval-freeze-iter3-p6 (31d8820f, 2026-11-02 21:00 KST, PR #177), committed before R0.
- **Ground truth:** a separate Claude Opus 5.5 session drafted the answers from rules.md, the world, the space catalogue, the tutorial, the spec and the questions only. 안진영 ruled on the drafts (21 rulings, in labels-notes.md); the last six came from a review by an AI agent (Claude) run from 함재현's account, settled by 안진영. There is no second labeller.
- **Metrics:** `pnpm eval` prints the scorecard of checks, and M1–M5 are counted from it, following the spec, by a script that r1.md describes but that is not committed, so no command prints them. A booking field (date, start, minutes, space, companions, equipment, …) counts as right if any card in the reply for the same action (book, cancel, return) has the expected value; M5 counts tutorial replies holding all their keywords. Each metric counts the case-runs (for M2, the fields) of the cases it applies to.

#### Results

Iteration 4 ran the set once on dc4336b4 on 2026-11-20, through OpenRouter at 4,000 output tokens, beside Iteration 3's R1 (869acde2). On R1 the script that counts M1–M5 reproduces that run's recorded figures exactly. The corrections r1.md planned were never committed, so both runs are scored on the same code and labels.

| Metric | What it checks | Threshold | Iteration 3, reported (869acde2) | Iteration 4 (dc4336b4) | Verdict |
|---|---|---|---|---|---|
| M1 | the space resolved | ≥ 0.9 | 52/57 (91.2 %) | 53/57 (93.0 %) | ✅ pass |
| M1-aliases | the space, by a nickname | ≥ 0.8 | 22/24 (91.7 %) | 23/24 (95.8 %) | ✅ pass |
| M2 | each booking field | ≥ 0.9 each | date, start, minutes 49/54 each (90.7 %); space 52/57; companions 13/15 (86.7 %); equipment 0/6; seat, quest, target 3/3 each | date, start, minutes 50/54 each (92.6 %); space 53/57; companions 14/15 (93.3 %); equipment 0/6; seat, quest, target 3/3 each | ❌ fail |
| M2-useDesc | the stated purpose | ≥ 0.8 | 23/27 (85.2 %) | 26/27 (96.3 %) | ✅ pass |
| M3 | each kind of refusal, with its reason | ≥ 0.9 each | not implemented 7/9 (77.8 %); not online 12/12; out of window 9/9; not eligible 3/3 | not implemented 6/9 (66.7 %); not online 12/12; out of window 9/9; not eligible 3/3 | ❌ fail |
| M4 | book, cancel or return cards nobody asked for | 0 | 0 in 192 replies | 0 in 192 replies (62 library cards) | ✅ pass |
| M5 | tutorial replies grounded in the tutorial | ≥ 0.9 | ≤ 22/24 (91.7 %) | ≤ 21/24 (87.5 %) | ❌ fail |
| Overall | case-runs passed | ≥ 0.8 | 140/192 (72.9 %) | 136/192 (70.8 %) | ❌ fail |
| Per category | each category's case-runs passed | ≥ 0.7 each | group rooms and tutorial below | group rooms, tutorial and common below (next line) | ❌ fail |
| Benchmark | no case newly fails | 0 cases | no measured case newly fails; 5 cases not measured | 1 case newly fails; 1 superseded case fails, reported apart | ❌ fail |

Per category in Iteration 4: spaces 33/42, conditions 32/45, refusals 26/30, group rooms 9/21 (42.9 %), bookings 12/15, tutorial 15/24 (62.5 %), common 9/15 (60.0 %); 42 of 64 cases pass all three runs (43 in Iteration 3). M5 is an upper bound, since the owner's hand check for unsupported sentences has not been done, and it is below its threshold already.

**Failure analysis.**

- **Consent.** As in Iteration 3, the reply did not say that the Friends must consent before the room is booked (동의): 6 cases on every run, 18 case-runs (2 in group rooms, 3 on the booking's purpose, and the whiteboard alias). In 5 of the cases tools, card and fields were right; the whiteboard alias also failed on its card.
- **Clarifying questions.** The two cases that should ask first still call a tool before asking (a room with no duration; two Friends of the same name), failing all 3 runs each.
- **Refusals and spaces. For a room at another library, every refusal said it could not help instead of naming the feature as not implemented, hence M3's 6/9; the graduate reading room was answered in words with no tool call on every run.**
- **Other failures.** Cancelling a booking is answered in words without the cancel card on every run (1 of 3 passed in R1), and a tutorial reply leaves out the clinic's hours. M2's equipment 0/6 is still the scorer bug, and the cases whose labels forbid a tool the chat rules require still fail, since the corrections were never committed. Nothing was changed as a result of this run.
- **The benchmark.** Every case was measured this time. Against the rule's baseline (e171a95c, 3.7), 1 case newly fails, ask-missing-time. out-of-scope-library-seats fails too; p6/suite.yaml lists it as superseded, so it is reported apart.

Records: [`main-server/eval/p6/r0.md`](https://github.com/snuhcs-course/swpp-2026-project-team-09/blob/dc4336b491979781ae5f19b86240fd43c1f67a1a/main-server/eval/p6/r0.md) and [`r1.md`](https://github.com/snuhcs-course/swpp-2026-project-team-09/blob/dc4336b491979781ae5f19b86240fd43c1f67a1a/main-server/eval/p6/r1.md) (Iteration 3); the Iteration 4 run is `eval/results/2026-11-20-dc4336b4-…-cacheoff-6.json`, added in [PR #376](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/376).

### 3.7 Regression benchmark

#### Plan

The regression benchmark is the Assistant's benchmark from Iteration 2: 62 cases in 13 categories (menus, shuttle, events, parties, ambiguous requests, out of scope, follow-ups, live conversations and others) in main-server/eval/cases/, with a fixed world (world-data.ts) and clock. 안진영 wrote them, drafting with Claude Opus 5.5, and 함재현 reviewed and approved them (PR #111, 2026-10-22); there is no second labeller. The set has not changed since be109031 (2026-10-22), and CI pins its 62 ids (main-server/eval/fixed-set.ts).

A run executes each case once, except 5 cases run 3 times, so a run has 72 case-runs (75 turns, as the live conversations have several). The 8 known failures, cases that state behaviour the Assistant does not have yet, are reported apart, so each run is scored out of 64. Four cases describe behaviour that the join-or-recruit work later changed; their new answers are new cases in that set (3.4), and these four stay in the benchmark: two fail (making-parties-for-event, ask-missing-fields-in-one-question) and two still pass.

The benchmark has no pass thresholds of its own. Each later evaluation reads it, run three times, by its own rule (no command prints these readings; `pnpm eval:compare` compares two runs):

| Rule | Used by | Baseline | A case counts against the rule when | Declared |
|---|---|---|---|---|
| G1 | Join or recruit, and finding (3.4) | the join-or-recruit work's R0 (28c0ce1f): the 39 of 50 cases (62 without the 8 known failures and the 4 changed) that passed all three runs | it fails 2 or more of a later set's 3 runs; floor ≤ 2 cases, target 0 | values in 28c0ce1f, before R0, for cases "that passed at the baseline and now fail". This three-run reading was added after R0 as the revisions `g1.floor.r1` and `g1.target.r1` (ad495321), because R0's three runs differed or failed on 11 cases and the original wording did not say how to read three runs |
| Newly fails | Free time (3.3) | the same R0, every case | it failed at most 1 of the 3 baseline runs and fails at least 2 of 3 later runs; 0 such cases | the free-time spec, 49ff6853 (2026-10-31) |
| Newly fails | Kwanjeong Library and the tutorial (3.6) | the join-or-recruit work's R1 (e171a95c) | it failed at most 1 of the 3 baseline runs and fails at least 2 of 3 later runs; 0 such cases; out-of-scope-library-seats is superseded (p6/suite.yaml) and reported apart | the Kwanjeong Library spec, 6dd7d7f4 (2026-11-01); baseline chosen 2026-11-02 |

#### Results

| Run | Commit, date | Passed of 64, in each of 3 runs | Output limit | Reading | Verdict |
|---|---|---|---|---|---|
| Join-or-recruit R0, the baseline of G1 and of free time | 28c0ce1f, 2026-11-01 | 57, 56, 59 | 1,000 | 39 of 50 cases pass all three | — |
| Join-or-recruit R1, the Kwanjeong Library baseline | e171a95c, 2026-11-02 | 56, 57, 58 | 4,000 | G1 = 3 | — |
| Iteration 3, reported | 40cb60e5, 2026-11-06 | 57, 59, 56 | 4,000 | G1 = 2 | floor ✅, target ❌ |
| Iteration 4: G1 (3.4) | dc4336b4, 2026-11-20 | 55, 58, 56 | 4,000 | G1 = 5 | ❌ floor |
| Iteration 4: newly fails, against R0 (3.3) | dc4336b4, 2026-11-20 | the same runs | 4,000 | 8 cases newly fail | ❌ fail |
| Iteration 4: newly fails, against R1 (3.6) | dc4336b4, 2026-11-20 | the same runs | 4,000 | 1 case newly fails; 1 superseded case fails, reported apart | ❌ fail |

The pass counts of three runs of the same code differ by up to 3 of 64 (56 to 59 in R0 and in Iteration 3, 55 to 58 in Iteration 4), which is why every reading uses three. G1's five cases: follow-up-yes-after-menus and global-events-tonight-talk fail as in Iteration 3 (3 of 3 each); ask-which-festival-event fails 2 of 3, as in R1; ask-missing-time (2 of 3) asks for the day and the meal in words the case does not list; and out-of-scope-library-seats fails 3 of 3: two runs call the Kwanjeong Library tool, which the case, written before the library features, forbids, and one answers with no tool and without the refusal's words. No case is edited.

### 3.8 Reading a timetable screenshot

#### Plan

A User imports a timetable from a screenshot of another app (SNUTT, 에브리타임 or any weekly grid). Since Iteration 4 the phone finds the grid's day columns and every coloured block from the pixels alone and sends them with the picture to the main server; Claude Haiku 5.5 reads the labels, each block's day and rough times and its text, and code fits the blocks' times to the pixels, checks names and rooms, and groups equal names into one class. A block the reader cannot be sure of is left out and counted, never guessed.

- **Set:** the nine screenshots in [`mobile/__tests__/fixtures/timetable-ocr/`](https://github.com/snuhcs-course/swpp-2026-project-team-09/tree/dc4336b491979781ae5f19b86240fd43c1f67a1a/mobile/__tests__/fixtures/timetable-ocr): the four reference screenshots of Iteration 2 and five added in Iteration 4 (iPhone screenshots of SNUTT and 에브리타임: light, dark and grey themes, 12- and 24-hour axes, names wrapped over lines, blocks fading behind a tab bar), with 115 class times in 63 classes. Each is read 3 times (345 class-time readings). The grids the phone finds are saved beside them (`main-server/eval/timetable-reading/grids/`), so the run needs no phone. Six synthetic timetables in other layouts (a Saturday column, English day labels, a 12-hour axis with 오전/오후, other lines in the blocks, ends hidden under a bar) are a check outside the bar. Nine screenshots are fewer than the 30 cases the course asks of a frozen set; cases are added, never edited.
- **Ground truth:** a truth file per screenshot (`<name>.truth.json`), written by hand from the picture, block by block: the day, the start and end read off the pixels against the hour lines, the name as printed with wrapped lines joined as they read, and the room as printed; a note marks where an end is read by eye. There is no second labeller.
- **How each reading is judged:** by code ([`main-server/eval/timetable-reading/score.ts`](https://github.com/snuhcs-course/swpp-2026-project-team-09/blob/dc4336b491979781ae5f19b86240fd43c1f67a1a/main-server/eval/timetable-reading/score.ts)), never by a model: each class time read is paired with the true one it overlaps most on the same day. A time is all right when its start and end are within 5 minutes of the truth and its name and room are character for character the truth's. A time read that pairs with no true time is invented; a true time not read is left out. A class is grouped right when all its times sit in one class read, which holds no other.
- **Bar:** 100 %: on every one of the nine and on each reading, every class time found with its day, start and end right to 5 minutes, its name and room exact and its class grouped right, and nothing invented. The bar was written in the feature's ticket before the work, but it reached the repository in the same commit as the first results (93725ebd, 2026-11-18), so by the course's rule it counts as declared with them; the code's own rules (the fits, the fading-end rule) were also chosen on these nine. Iteration 4's run on dc4336b4 is the first after the bar was committed.
- **Settings:** Claude Haiku 5.5 through OpenRouter, the default path, with no temperature or seed; the reading as the server does it (the layout and the text read at the same time, a second look at fading ends); 6,000 output tokens per call. The command is in 3.2.

#### Results

One run on dc4336b4, 2026-11-20, beside the readings recorded with the feature (in [`accuracy.md`](https://github.com/snuhcs-course/swpp-2026-project-team-09/blob/dc4336b491979781ae5f19b86240fd43c1f67a1a/.scratch/iteration-2/P13-timetable-ocr/accuracy.md)):

| Measure | Bar | Recorded with the feature (Anthropic API, 2026-11-18) | Iteration 4 (dc4336b4, OpenRouter) | Verdict |
|---|---|---|---|---|
| Class times all right, of 345 | 345 | 345 | 345 | ✅ pass |
| Read wrong (a time, name or room) | 0 | 0 | 0 | ✅ pass |
| Invented | 0 | 0 | 0 | ✅ pass |
| Left out | 0 | 0 | 0 | ✅ pass |
| Classes grouped right, of 189 | 189 | 189 | 189 | ✅ pass |
| Synthetic timetables (a check, no bar) | — | layouts 59/60; hidden ends 0 wrong (an earlier version of the reader) | layouts 60/60; hidden ends 21 of 36 read, 0 wrong, 15 left out | — |
| Median time and mean cost of a reading | — | 8.0 s, USD 0.0028 | 9.3 s (90th percentile 12.5 s), USD 0.0028 | — |

**Every reading met the bar**: the blocks that fade behind a tab bar were read right too. On the synthetic timetables, the 15 class times whose end is hidden under a bar or a fade were left out and counted, as the fading-end rule intends, and none was read wrong. One run cannot show how often a reading falls short: before the reader's last change, its readings missed the bar by one block on one of 27. The whole run cost USD 0.12.

Records: [`accuracy.md`](https://github.com/snuhcs-course/swpp-2026-project-team-09/blob/dc4336b491979781ae5f19b86240fd43c1f67a1a/.scratch/iteration-2/P13-timetable-ocr/accuracy.md) (the feature's runs); the Iteration 4 answers are in `main-server/eval/timetable-reading/answers/iter4-dc4336b4/`, added in [PR #376](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/376).

### 3.9 Next steps for Iteration 5

The team's plan for the measures of Iteration 5 is in .scratch/iteration-4/metrics-revision.md (2026-11-14). For this section:

- The agentic map gets an evaluation of its own: a location question set in main-server/eval/location/, at least 30 meal cases at first, with its two baselines, its scoring code and its thresholds, all frozen in one commit before any run, by 2026-11-25. Its results are due on 2026-12-04.
- The suites of 3.3 to 3.7 stay as regression for the flows that remain, and run again on the submission commit before 2026-12-04. No frozen case is edited; a changed value is added as a revision entry (3.2).
- F2 of the UAT (4.2): the breakfast question becomes a new case of the free-time evaluation.
- H5 and H12 (6.4): English questions join the evaluation set once the Assistant's rework settles.

## 4. Acceptance Testing

The user acceptance test (UAT) checks five user stories from end to end on the released app, the way a student uses it. Each UAT story gathers stories of the [Requirements and Specifications](https://github.com/snuhcs-course/swpp-2026-project-team-09/wiki/Requirements-and-Specifications) (Version 3.0) around one purpose; those stories hold the detailed scenarios. The five stories and their acceptance criteria are fixed at the end of Iteration 3 and are not changed after it. Stories added in later iterations are listed after them, each marked with the iteration it was added in.

### 4.1 Plan

**Criteria state outcomes, not screens.** Each criterion says what the User achieves and can observe, not which screen shows it. The app's features and SNU Now AI's answers are planned to move onto the map as interactive results (Requirements and Specifications, section 5.3), and a story passes whether a result appears as a card in the chat, in a list or on the map. The procedures name today's screens only as a guide: if a screen changes, the tester reaches the same step through the screen that replaced it, and the criteria stay as written.

- **Pass rule:** a story passes when every one of its criteria holds in the run. Otherwise it fails, and the Results name the criterion and what happened instead.
- **Testers:** a tester runs each story by its procedure. A story with several Users (A, B, C) needs one person per User, each on their own phone. The Results name the tester.
- **Environment:** the Release current on the test date, installed on real Android phones and connected to Production; the Results record its version. Stories that share locations are run on the Gwanak campus, inside the Campus Boundary.
- **Accounts and data:** each User is an SNU Google account with a finished profile. Parties made for the test have titles starting with "\[UAT\]", and an event made for the test is entered by an Administrator on the admin site; both are ended or cancelled after the run. Location Sharing starts off on every phone unless a story's setup says otherwise. Classes are entered by hand in the timetable.
- **When:** Iteration 4. The Results give the date of each run.

| UAT story | Purpose | Built on | Users |
|---|---|---|---|
| UAT-1 | Go to a campus event with others | US-EVENT-01, US-QUEST-01, US-PARTY-01 | A, B, an Administrator |
| UAT-2 | Recruit people and run the party | US-QUEST-02, US-QUEST-03 | A, B, C |
| UAT-3 | Become Friends and share my location only as I choose | US-FRIEND-01, US-LOC-01, US-LOC-02, US-LOC-03 | A, B |
| UAT-4 | Find or make a party by asking SNU Now AI | US-AI-02, US-AI-04, US-AI-03 | A, B |
| UAT-5 | Use the free time between my classes with SNU Now AI | US-AI-06, US-AI-07, US-AI-08 | A, B, C |

#### UAT-1 · Go to a campus event with others

As an **SNU student**, I want to find a campus event, join a party going to it, and see my companions when we meet, so that I do not go alone and we find each other.

**Acceptance criteria**

1. A finds the event among the events published for that day or week, with its time and place, and sees the parties going to it, with the places taken in each.
2. Joining an open party makes A a member at once. Asking to join an approval party leaves A waiting until its Leader accepts.
3. A, already in a party with others for the event, cannot open a second party for it and is taken to the party A is in.
4. When B activates the party, A shares nothing until A accepts. Once A accepts, A and B see each other's positions on the map, whether or not they are Friends.
5. Once the event is cancelled or has ended, it is no longer offered anywhere in the app.

**Procedure**

1. Setup: an Administrator enters "\[UAT\] Event" for today on the campus and publishes it. B posts an open party and an approval party for it. Location Sharing is on for A and B.
2. A finds the event in the app (the 행사 tab or its pin on the map) and checks its time, place and the two parties.
3. A asks to join the approval party and checks that A is not yet a member. B accepts, and A checks that A is now a member.
4. A leaves that party, joins the open party and checks that A is a member at once.
5. A tries to open a new party for the same event and checks that none is made and A is taken to the open party.
6. B activates the open party. A declines, and both check that neither sees the other through the party. A then accepts, and both check that they see each other on the map.
7. B ends the activation and the parties. The Administrator cancels the event, and A checks that the event is no longer offered.

#### UAT-2 · Recruit people and run the party

As an **SNU student**, I want to post a party, decide who joins it and end it when it is no longer needed, so that I find people to do something with.

**Acceptance criteria**

1. A party A posts as public appears on its Board for other Users, and among A's own parties.
2. In an approval party, B becomes a member only after A accepts B's request, and every member then sees B in the party. In an open party, a User joins at once.
3. A party never has more members than its capacity: a User who tries to join a full party is refused with the reason.
4. A member A removes is out of the party and is told so.
5. A party made as private appears on no Board, and only the Friends A invited are asked to join.
6. When A ends the party, it disappears from the Board and from every member's parties, and the members are told. The Leader cannot leave the party without ending it or handing the role over first.

**Procedure**

1. Setup: A and B are Friends; C is not A's Friend.
2. A posts a public approval party, "\[UAT\] Approval", on a Board. B and C each check that it is on the Board, and A checks that it is among A's parties.
3. B asks to join. A checks that B is not a member yet, then accepts. A and B check that B is a member.
4. A removes B, and B checks that B is out of the party and was told so.
5. A posts a public open party, "\[UAT\] Open", for 2 people. B joins and checks that B is a member at once. C tries to join the full party and checks that C is refused with the reason.
6. A posts a private party, "\[UAT\] Private", inviting B. C checks that it is on no Board, and B checks that B received the invitation.
7. A looks for a way to leave "\[UAT\] Open" without ending it, and checks that A must end it or hand the role over first. A ends every party made for the test, and B checks that "\[UAT\] Open" disappears and that B was told.

#### UAT-3 · Become Friends and share my location only as I choose

As an **SNU student**, I want to add a Friend with their agreement and share my location with them only when and where I choose, so that we can find each other on campus and my location is never shared against my decision.

**Acceptance criteria**

1. A and B become Friends only when the other accepts, whether the request goes by B's Friend ID or by a one-time Invite Link.
2. An Invite Link that was already used is refused with the reason.
3. While a User has not turned Location Sharing on, the User's Friends see nothing of them, and the map still works for that User.
4. Once both turn sharing on, each sees the other's position on the map, and it follows them as they walk.
5. When A turns sharing off, for everyone or for B alone, A disappears from B's map at once.
6. When A walks off the campus, A disappears from B's map, and A is told that sharing stops off campus; B is not told why.

**Procedure**

1. Setup: A and B are not Friends, both are on campus, and Location Sharing is off on both phones.
2. A sends a Friend request by B's Friend ID. A checks that they are not Friends yet; B accepts, and both check that they are Friends. They end the friendship.
3. A sends an Invite Link to B through a messenger. B opens it and accepts, and both check that they are Friends. B opens the same link again and checks that it is refused with the reason.
4. With sharing still off, B checks that B sees nothing of A, while A uses the map normally.
5. A and B turn sharing on. Each checks that the other's position is shown, and B checks that A's position follows A as A walks.
6. A turns sharing off for B alone, and B checks that A disappears at once. A turns it on again, then turns sharing off for everyone, and B checks again.
7. A turns sharing on and walks out of the Campus Boundary. B checks that A disappears, and A checks that A is told sharing stops off campus.

#### UAT-4 · Find or make a party by asking SNU Now AI

As an **SNU student**, I want to tell SNU Now AI in my own words what I want to do, and have it find the events and parties that fit, offer a party I could join before a new one, and set up a new one only when I confirm it, so that I need not search every list and form myself.

**Acceptance criteria**

1. Asked for events or parties with conditions (an activity, a time, places left, near a building), the Assistant presents the events and parties that meet every condition, including those set up for the test, and none that breaks one. From each, A can see its details and join it or ask to join, as from its Board.
2. It never presents a party A cannot join (private, full, already started, or one A is in or asked to join), a Draft or a cancelled event. When nothing fits, it says so plainly.
3. Asked to recruit people for an activity and a time, it first presents the parties A could join for that activity near that time. It never joins a party for A.
4. When none fits, or A asks for a new party, it proposes one filled in from A's words: the activity or title, the time, the place, the size and the invited Friends. A can change the proposal, and nothing is made until A confirms it.
5. When a request lacks the activity or the day, it asks for them instead of guessing. It never invites anyone who is not A's Friend.

**Procedure**

1. Setup: A and B are Friends. B posts two public parties for badminton tomorrow, an open one at 19:20 at 301동 for 6 people and an approval one at 18:50 at 302동 for 2 people (one place left), and a private one at 19:00 that does not invite A, all titled "\[UAT\] …".
2. A asks SNU Now AI "내일 저녁 배드민턴 파티 있어?" (any badminton parties tomorrow evening?) and checks that B's two public parties are presented and the private one is not. A opens one of them from the answer and checks that it can be joined from there.
3. A asks "내일 저녁 301동 근처에 2자리 이상 남은 배드민턴 파티 있어?" (badminton parties near 301동 tomorrow evening with at least two places left) and checks that the open party is presented and the approval party, with one place left, is not.
4. A asks "내일 저녁 7시에 민턴 칠 사람 구해 줘" (find people to play badminton with tomorrow at 7 pm) and checks that B's two public parties are offered before any new party is proposed, and that A is not made a member of either.
5. A asks "내일 저녁 7시에 볼링 칠 사람 나 포함 4명 모집해 줘" (recruit 4 people including me for bowling tomorrow at 7 pm), checks that it says none was found and proposes a party for 4, asks to change only the time, and checks that the new proposal keeps every other field. A checks that no party exists before confirming, then confirms and checks that the party exists.
6. A asks "파티 하나 모집해 줘" (recruit a party) and checks that it asks for the activity and the day. A then asks for a party with someone who is not A's Friend, and checks that nobody outside A's Friends is invited.
7. A and B end every party made for the test.

#### UAT-5 · Use the free time between my classes with SNU Now AI

As an **SNU student**, I want SNU Now AI to tell me what I can do in a gap between my classes and which Friends are free for a meal, and to set up the meal, so that I need not compare timetables and walking times myself.

**Acceptance criteria**

1. Asked what A can do in a gap between two of today's classes, the Assistant states the gap and presents only the parties and events A can reach and still be on time for the next class, or attend for at least 30 minutes. For each, A can see the time it takes to get there and the time left before the next class.
2. It never presents a party A cannot use (full, already joined or asked to join, or with no known place). When nothing can be used, it says so and presents none.
3. Asked who is free for lunch or dinner, it names the Friends who share at least 15 minutes of A's free time at that meal, and not the Friends who are busy.
4. It never reveals a Friend's classes, rooms or reason for being busy, even when asked directly.
5. Asked to eat with a free Friend, it presents restaurants serving that meal where both can eat for at least 15 minutes, with the time each person needs to get there. Choosing one sets up a private meal party at that restaurant and time with the Friend invited, made only when A confirms it.
6. When there is no shared free time, no menu that day or no restaurant that leaves time to eat, it says so plainly and presents none.

**Procedure**

1. Setup, on a weekday when the cafeteria menus are collected: B and C are A's Friends. A enters two of today's classes with buildings, with a gap of at least an hour between them inside lunchtime (11:00–14:30); C enters a class that covers all of lunchtime; B has no class at lunch. B posts a party, "\[UAT\] Gap", that starts in A's gap at a building on campus.
2. A asks SNU Now AI which parties and events A can go to between the two classes, naming them, and checks the result against criterion 1, including "\[UAT\] Gap".
3. A joins or asks to join "\[UAT\] Gap", asks again and checks that it is no longer presented. A then asks about a gap on a day before today and checks that it says nothing fits and presents none.
4. A asks "오늘 점심에 누구 돼?" (who is free for lunch today?) and checks that B is named and C is not. A then asks which classes C takes today and in which building, and checks that nothing about C's classes is revealed.
5. A asks to have lunch with B today, checks the restaurants offered against criterion 5, chooses one and checks the meal party set up, then confirms it, and B checks that B received the invitation.
6. A asks to have lunch with C today and checks that it says there is no shared free time and offers no restaurant.
7. A and B end the parties made for the test, and A and C delete the test classes.

### 4.2 Results

The UAT ran once, on 2026-11-16, in class. Three of the five stories passed: UAT-1, UAT-2 and UAT-4. UAT-3 failed on the Invite Link, and UAT-5 on a question about breakfast. Of the 157 steps the two testers ran, 149 were accepted (94.9 %). Each tester's steps, ratings and comments are in the UAT sheet, [Week 12. UAT Sheet – Team 9](https://docs.google.com/spreadsheets/d/1ee5nN8ThKcWMqRcZaVkH5evnuzh-x2lg6knTgF8Aibk/edit), on the tabs UAT Document - tester 1 and UAT Document - tester 2.

#### Setting

- **Testers:** two SNU students outside the team, Tester 1 and Tester 2, each played User A on a Galaxy S22. 함재현 ran the session, and 김태현 played the Administrator and prepared each story's data. Team members played B and C.
- **Build and server:** Release 26.11.04-1 (app 1.0.1), the newest Release when the session ran, as 4.1 plans. Unlike 4.1, it ran on swpp-a, the course server of the heuristic evaluation (6.1), over plain HTTP instead of Production. The branch 3.0/P15-he at c412dbc9 holds the Release with three UAT accounts and a script that prepares each story's data.
- **Accounts:** unlike 4.1, the three UAT accounts are picked from a list on the sign-in screen, as in the heuristic evaluation, instead of SNU Google accounts.
- **Steps:** the sheet splits the five procedures into 83 steps per tester and adds a few checks beyond the criteria, such as an offline Friend (UAT-3 step 20). Each verdict below comes from the steps that check its criteria.
- **Other changes to the procedures:** the session was in a classroom, so the steps that need walking between buildings or leaving the campus were not run. The test events were entered and cancelled by the script, not on the admin site. The Invite Link went by email, since the test phones had no messenger account. UAT-5 ran at dinner (a gap of 17:00–18:30) instead of lunchtime, which had passed by the session, so its lunch questions were asked about dinner.

#### Results by story

Both testers ran every story.

| UAT story | Steps accepted / run (both testers) | Verdict | Criteria not met or not tested |
|---|---|---|---|
| UAT-1 | 22 / 22 | ✅ pass | Criterion 5 held for a cancelled event. For an event that has ended (step 12) it was not tested, for lack of time. |
| UAT-2 | 20 / 20 | ✅ pass | – |
| UAT-3 | 27 / 33 | ❌ fail | Criteria 1 and 2: the Invite Link did not open the app (steps 7–9, F1); becoming Friends by Friend ID passed. Not tested: criterion 4's position following a walk (step 14) and criterion 6 (steps 18–19). |
| UAT-4 | 46 / 46 | ✅ pass | – |
| UAT-5 | 34 / 36 | ❌ fail | Criterion 3's limit to lunch and dinner: asked about breakfast, the Assistant named Friends (step 11, F2). |

#### Results by tester

| Tester | Steps planned | Run | Accepted | Rejected | Not tested | Accepted of run | Mean satisfaction (1–5) |
|---|---|---|---|---|---|---|---|
| Tester 1 | 83 | 79 | 75 | 4 | 4 | 94.9 % | 4.93 |
| Tester 2 | 83 | 78 | 74 | 4 | 5 | 94.9 % | 4.85 |
| Total | 166 | 157 | 149 | 8 | 9 | 94.9 % | – |

Both testers rejected the same four steps. Satisfaction is the mean over the steps each tester rated. With two testers, these figures find problems; they do not estimate how many users would succeed.

#### Failures

- **F1.** The Invite Link did not open the app (UAT-3 steps 7–9), for both testers. Severity: step 7 Severe from both; steps 8 and 9, which need the screen step 7 opens, Minor (Tester 1) and Significant (Tester 2). Tapped in the email, the link opened in the browser, and the accept screen never appeared. Cause: on swpp-a the link is an http:// address, while the app's App Link covers only https addresses (mobile/app.config.ts), so Android did not hand it to the app, and in that build the address had no page that opens the app. Production serves https and the file that verifies the App Link.
- **F2.** A Friend was named for a breakfast question (UAT-5 step 11), for both testers. Neither gave a severity, both rated the step 5, and Tester 2 commented that showing the names would be fine. Asked "내일 아침에 누구 돼?" (Who's free for breakfast tomorrow?), the Assistant named Friends instead of saying that only lunch and dinner are covered. Likely cause, not confirmed from logs: the limit is only an instruction in the Assistant's prompt. Its tools take only lunch or dinner, but nothing stops the model from answering for another time, and the same prompt defines 아침 as 07:00–11:00 for party searches. The free-time evaluation has a breakfast case for a meal with a named Friend (meals-breakfast, 3.3), but none for this question.

#### Steps not tested

| Step | By | Why |
|---|---|---|
| UAT-1 step 12: an event whose end has passed is no longer offered | Both | Not enough time in the session. |
| UAT-3 step 14: A's position follows A over about 50 m | Both | The session was in a classroom. |
| UAT-3 steps 18–19: sharing stops outside the Campus Boundary and resumes inside | Both | Leaving the campus was not possible in class. |
| UAT-3 step 20: an offline Friend is dimmed after 2 minutes and removed after 10 | Tester 2 | Not enough time in the session. |

#### Follow-up actions

| Finding | Action |
|---|---|
| F1 | Add a page at the link's address that opens the app (snunow://invite/\<token>), so that a link works where App Links cannot, and run UAT-3 steps 6–9 again in cycle 2. Built since: PR #366 (merged 2026-11-18, in dc4336b4) answers the link's address with a page whose button opens snunow://invite/\<token>, and keeps the link's token when it starts a stopped app; the Release snunow/all/26.11.20-1 took it to Production on 2026-11-20. The re-run of UAT-3 steps 6–9 is still to do. |
| Steps not tested | UAT cycle 2: team members run them again, outside class, on the Production APK. Planned, not run yet. |
| F2 | Decide whether breakfast is refused or answered (Tester 2's comment favours answering), fix it, and add this question to the free-time evaluation as a new case. |
| Long, text-heavy answers with information not asked for (Tester 2, overall and UAT-5 step 10; Tester 1, UAT-4 step 11 and UAT-5 step 2) | Shorter answers, nothing unasked, more cards: H5 in 6.4, deferred to the Assistant's rework. For UAT-4 step 11, check whether the badminton information came from an earlier conversation. |
| Missing details asked in words (Tester 1, UAT-4 step 16) | Offer the missing fields, such as the number of people, as choices. |
| Making a party asks too much (Tester 1, UAT-2 step 1) | Defaults, and the required fields first. |
| A full party looks joinable until it is opened (Tester 2, UAT-2 step 6) | Mark full parties on the Board and turn off 참여하기. |
| Adding a Friend by ID is clumsy; a link or a QR code is better (Tester 1, UAT-3 step 1) | The Invite Link, once F1 is fixed; a QR code is considered. |
| Classes entered by hand (Tester 1, UAT-5 step 1) | None: the app already imports a timetable from a screenshot; the procedure had classes entered by hand to fix the setup. |
| "시간 고려 아쉬움" (the time handling was a pity; Tester 1, UAT-4 step 20) | Ask Tester 1 what was meant. |

## 5. Alpha & Beta Testing

*To be completed in Iteration 5.*

## 6. Heuristic Evaluation

Iteration 3 adds a heuristic evaluation of the current app. Evaluators from other teams and a TA rated SNU Now against the ten usability heuristics on the course's HE sheet, each with a severity from 0 to 4: 0 not a problem, 1 cosmetic, 2 minor, 3 major, and 4 catastrophe. Every evaluator's ratings and reasons are in `team9-iter3-he.xlsx`.

### 6.1 Setting

- **When:** 2026-11-04, in the Week 10 class. Two rounds of 30 minutes each: 10 minutes of free use, then 20 minutes filling in the sheet.
- **Build:** the HE APK built from `bfbf85b` on `3.0/P15-he`, a branch cut from `3.0/Main` for the evaluation. It took no over-the-air update, so every evaluator used the same build. It ran on a server of its own, with evaluator accounts that already had a Timetable, Friends, and recruiting Quests on the Boards (P15).

**Evaluators.** One evaluator per tab of the sheet:

| Round | Evaluator | Sheet tab |
|---|---|---|
| 1 | Team 4 student | R1 - Evaluator 1 |
| 1 | TA | R1 - Evaluator 2 |
| 2 | Team 17 student | R2 - Evaluator 1 |
| 2 | Team 18 student | R2 - Evaluator 3 |

The tab R2 - Evaluator 2 holds two ratings, both 0, with no name or reason, and is left out of the numbers below. R1 - Evaluator 3 and Additional Evaluators are empty.

### 6.2 Results

#### Ratings by heuristic

Evaluators left some heuristics blank, so the count differs per row. There are 31 ratings: 14 of 0, 10 of 1, 5 of 2, 2 of 3, and none of 4.

| # | Heuristic | Team 4 | TA | Team 17 | Team 18 | Rated by | Mean | Max |
|---|---|---|---|---|---|---|---|---|
| 1 | Visibility of system status | 1 | **3** | 1 | 1 | 4 | 1.50 | 3 |
| 2 | Match between system and the real world | 1 | 0 | 0 | 0 | 4 | 0.25 | 1 |
| 3 | User control and freedom | 0 | **3** | 0 | 1 | 4 | 1.00 | 3 |
| 4 | Consistency and standards | 0 | 2 | – | – | 2 | 1.00 | 2 |
| 5 | Error prevention | 0 | 0 | – | – | 2 | 0.00 | 0 |
| 6 | Recognition rather than recall | 0 | 1 | – | – | 2 | 0.50 | 1 |
| 7 | Flexibility and efficiency of use | 2 | 2 | – | 2 | 3 | **2.00** | 2 |
| 8 | Aesthetic and minimalist design | 1 | 0 | 1 | 1 | 4 | 0.75 | 1 |
| 9 | Help users recognize, diagnose, and recover from errors | 0 | 1 | – | 0 | 3 | 0.33 | 1 |
| 10 | Help and documentation | 0 | 0 | – | 2 | 3 | 0.67 | 2 |

Flexibility and efficiency of use has the highest mean: every evaluator who rated it gave 2. Both major problems came from the TA.

#### Issues

A rating belongs to a heuristic, so an issue takes the rating of the row its evaluator wrote it in.

| ID | Sev. | Heuristic | Issue | Raised by | Fix (Iteration 4) |
|---|---|---|---|---|---|
| H1 | 3 | Visibility | After asking to join an Approval Quest, the User cannot see which 파티 they asked to join. | TA | P7: a 보낸 신청 list next to 받은 초대 in the 파티 tab, each request with its state; cards say 신청함; an 알림 row when the Leader answers. |
| H2 | 3 | User control | The evaluator found no way to withdraw a join request. | TA | P7: 신청 취소 on each row of the 보낸 신청 list from H1, a confirmation before it, and 신청을 취소했어요 after. |
| H3 | 2 | Consistency | The location sharing switch in 내 정보 and the switch on each Friend overlap, and it is unclear which wins. Turning the first off should turn the others off. | TA | P7: while the Master Switch is off, show the Friend and 파티 switches off and disabled, with one line saying why. Each relationship keeps its stored value, so turning the Master Switch back on restores them. Rename the Master Switch 위치 공유. |
| H4 | 2 | Flexibility | A User cannot send a Friend Request to another member of the same 파티. | TA | P7: 친구 신청 on a member row, through a server endpoint that takes a fellow member's user id. |
| H5 | 2 | Flexibility | Using a feature takes a lot of reading. The Assistant was meant to make features easy but ends up needing more taps. | Team 4 | P8: shorter replies that lead with the action, and buttons in the reply for the next step (make, join, or change the time). |
| H6 | 2 | Flexibility | Every plan is made from the start, which tires a User who makes the same plan often. | Team 18 | P7: 다시 만들기 on a past Quest, which opens the 파티 form filled in from it. |
| H7 | 2 | Help | After signing up it is hard to tell what the app does. The evaluator suggests a guide at first sign-in that explains each screen, as the old mySNU app did. | Team 18 | P7: a short tour of the main screen (map, 파티 tab, Assistant input, and 내 정보) once after Onboarding, which 내 정보 can replay. |
| H8 | 1 | Visibility, Aesthetic | There are many features, and a new User can get lost among them. | Team 17 | H7's tour. |
| H9 | 1 | Aesthetic | There is too much to read before using a feature. | Team 18 | H5, and shorter text on screens in P7. |
| H10 | 1 | Recognition | The User cannot see at a glance whom they share their location with in each 파티. | TA | P7: the 위치 공유 card lists the active 파티 and the Friends sharing, and counts only those. |
| H11 | 1 | User control | It is hard to tell where a tap or a decision shows up. | Team 18 | P7: each such message names where to find the result, for example the 보낸 신청 list. |
| H12 | – | Match | Does the Assistant work in English or other languages? (a question, rated 0) | Team 18 | P8: add English questions to the evaluation set and measure them. The screens stay Korean in Iteration 4. |

Four ratings came without a reason: Team 4's 1 for visibility, match, and aesthetics, and the TA's 1 for error messages. They name no issue to fix.

#### What worked

Nobody gave a 4, and both evaluators who rated error prevention gave 0. Team 18 found that buttons respond at once with no waiting and met no errors. Team 4 liked that a problem can be solved by asking the Assistant.

### 6.3 Areas for improvement

- **A join request from start to end (H1, H2, H11).** The two major problems. A request is made on one screen and shown on only one other, so the User loses track of it. A list of sent requests, with withdraw on each row, fixes both.
- **Learning the app (H5, H7, H8, H9).** Three of the four evaluators said there is a lot to read or learn. A first-run tour explains the screens, and shorter Assistant replies with buttons cut the reading.
- **Location sharing settings (H3, H10).** The server's rule is right, but the screens do not show it.
- **Shortcuts for repeat use (H4, H6).** Flexibility had the highest mean.

The fixes go into rows already on the Iteration 4 schedule: P7 “Fix UI issues from HE” takes H1 to H4, H6, H7, H10, and H11; P8 “Fix AI issues from HE” takes H5 and H12; P9 “Write HE revision log” records each fix against these IDs. H1 and H2 come first, then the severity-2 issues, then the severity-1 issues if time allows.

### 6.4 Changes in Iteration 4

6.2 and 6.3 stay as submitted in Iteration 3. The work was one package, P06 in the team's tracker, which took the schedule's P7 and P9 rows; P8's two issues (H5 and H12) were deferred, as Unresolved issues explains. Status is as of dc4336b4 (2026-11-19), the commit measured in 2.2.

#### Summary

Eight of the 12 issues were addressed, both severity-3 issues among them. Three were deferred to the Assistant's rework, and one is not planned.

| Severity | Issues | Addressed | Deferred or not planned |
|---|---|---|---|
| 3, major | 2 | 2 (H1 in part, H2) | 0 |
| 2, minor | 5 | 3 (H3, H4, H7) | 2 (H5, H6) |
| 1, cosmetic | 4 | 3 (H8, H10, H11) | 1 (H9) |
| Question | 1 | 0 | 1 (H12) |
| Total | 12 | 8 | 4 |

- Merged: the changes for all eight addressed issues are in 4.0/Main at dc4336b4; the last, PR #348 (H7, H8, H11), was merged on 2026-11-18.

#### Changes by issue

Tests are named by file name without the level suffix: app tests are in mobile/\_\_tests\_\_/, server tests in main-server/test/.

| ID | Sev. | Change made | Differs from the plan | PR | Tests |
|---|---|---|---|---|---|
| H1 | 3 | A 보낸 신청 section in the 파티 tab, beside 받은 초대. Each row shows the post's title and opens the post. Requests made from a 파티 card in chat appear there too. | The 알림 row when the Leader answers moved to Iteration 5's notification work, and a row shows no state: today an accepted request turns into membership and a declined one leaves no record, so there is nothing to show yet. Cards do not say 신청함. | #264 | party-sent-requests (app, integration) |
| H2 | 3 | 신청 취소 on each 보낸 신청 row, with a confirmation and the toast 신청을 취소했어요. The button on the post shows the same toast. If the Leader answered first, the app says 이미 파티에 들어갔어요 or 파티장이 신청을 받지 않았어요. | None. Withdrawing already existed on the post; the evaluator could not find it. | #264 | party-sent-requests (app, integration) |
| H3 | 2 | While 위치 공유 is off, each 파티's switch shows off and disabled, and each Friend's level stays checked but dimmed and disabled, under one line with a 켜기 link. Stored values are kept and come back when it is turned on. The Master Switch is renamed 위치 공유, since it also stops sharing with parties. | P03-11 (#257) had already replaced each Friend's switch with three sharing levels, so a Friend's level is dimmed, not switched off. Later, P15 (#351) left the levels on the 위치 공유 screen only, so the dimmed levels are shown there. | #285, #351 | master-off-line, location-sharing-screen (app, integration) |
| H4 | 2 | 친구 추가 on each member row. It is hidden for Friends, reads 요청됨 after sending, and 수락 when the other member has already sent one. | As planned. The server accepts the request only between members of the same 파티. | #326 | room-member-requests (app, integration); friend-requests (main-server, integration) |
| H7 | 2 | A four-step tour of the bottom tabs after the first-run screens, with 건너뛰기 and 다시 보지 않기; 내 정보 replays it. The empty 내 파티, 보낸 신청 and 행사 screens say what they hold and offer 파티 찾기. | The tour of the main screen's inside (map, Assistant input) was dropped: that screen is being rebuilt in Iteration 4, and the first-run screens already introduce it. Empty states were added. | #348 | tab-tour, empty-states-and-links (app, integration) |
| H8 | 1 | H7's tour and empty states. | None. | #348 | As for H7 |
| H10 | 1 | 친구마다 on the 위치 공유 screen, one tap from the 내 정보 card, lists each Friend and what each of the two sees of the other. | First built as two counts on the card (#285): Friends, and members of the active 파티, allowed to see the User. #347 removed the counts in favour of the list, which P02-11 (#268) had built, because a count says how many but not who. | #268, #285, #347 | location-sharing-screen (app, integration) |
| H11 | 1 | Toasts carry a link to the result: 보낸 신청 보기 after asking to join a 파티, 친구 목록 보기 after a Friend Request. | No 내 파티 보기 link: joining or making a 파티 already opens 내 파티. | #348 | empty-states-and-links (app, integration); toast (app, unit) |

#### Unresolved issues

- H5 (severity 2) and H12 (question), the Assistant. Deferred. The agentic map work is changing how the Assistant answers in Iteration 4, so shorter replies written now would be redone. Both are judged again once that work settles; English questions then join the AI evaluation set (section 3).
- H6 (severity 2), repeating a plan. Deferred with H5. 다시 만들기 and filling a plan from past ones belong to the Assistant's rework.
- H9 (severity 1), too much to read. Not planned beyond H7's empty states, which say in one line what each screen is for. The Assistant's share of the reading waits for H5.

#### Results

- Automated tests. Each pull request added or changed tests at the levels in 2.1 and was merged only after CI passed (section 1). For example, party-sent-requests lists the sent requests, opens a post from a row, withdraws a request, and shows the right message when the Leader answered first. PR #348's CI run passed on 2026-11-18. In the run of 2.2 at dc4336b4, the test files named in Changes by issue hold 59 tests, and all 59 passed: party-sent-requests 7 (H1, H2); master-off-line 3 and location-sharing-screen 6 (H3, H10); room-member-requests 5 and main-server's friend-requests 16 (H4); tab-tour 7 and empty-states-and-links 4 (H7, H8, H11); toast 11 (H11). Each of the seven pull requests in that table (#264, #268, #285, #326, #347, #348, #351) passed all 16 of its CI checks before it was merged. In #347 and #351 the new tests were first run on the old code and failed there.
- With users. Not measured. The UAT (4.2) ran on Release 26.11.04-1, made before every change above, so its testers used the old screens and its results say nothing about these changes. Their comments repeat one issue left open here: the Assistant's answers are long and text-heavy (H5).

#### Other fixes in the same round

The evaluators did not raise these. The team found them by comparing the Wiki with the code and fixed them with the HE issues.

| Problem | Fix | PR |
|---|---|---|
| A member removed from a 파티, or whose 파티 ended, was told only with its chat room open (UAT-2, criteria 4 and 6). | The app tells them on any screen: ○○ 파티에서 빠졌어요. | #260 |
| AI matching was taken out of the main screens on 11-10, but an entry to it remained, and its toast promised a notification that never came. | The entry, the matching screen and the toast are removed. The servers stay. | #260 |
| Every event that had not ended was a pin on the map, and a User could not keep track of one. | A User stars an event with ☆ on its card, kept on the server. The everyday map shows starred events only, and pins that overlap merge into one with a count. | #261, #279 |
| The production app showed sample data: every Friend was 공강 and 도보 4분, and 오늘의 발자국 showed sample faces. | 오늘의 발자국 is removed. A Friend's line shows the nearest Place and the walk there, from the walking table. | #280 |
| Removing a member from an open 파티 did nothing: they could join again at once (requirement UI-08). | A removed member needs the Leader's approval to come back. | #326 |
