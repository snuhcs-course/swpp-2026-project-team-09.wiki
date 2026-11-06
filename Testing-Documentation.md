# SNU Now: Testing Documentation

**Team 9, Bonnie and Claude:** 김태현 · 안진영 · 윤유상 · 함재현

**Version:** 3.0 (Iteration 3) · **Last updated:** 2026-11-06

This page is the team's testing strategy and its results. It is kept separate from the [Design Documentation](https://github.com/snuhcs-course/swpp-2026-project-team-09/wiki/Design-Documentation). Each testing activity has a **Plan** (what is tested, how, by whom, and to what standard) and **Results** (what was measured, against the plan). Plans are commitments: a submitted goal is never rewritten. A revised or added goal sits next to the original, and its reason is given in that iteration's Results.

| Section | First required | Status |
|---|---|---|
| [1. Test Responsibility & Schedule](#1-test-responsibility--schedule) | Iteration 2 | Plan in effect |
| [2. Unit & Integration Testing](#2-unit--integration-testing) | Iteration 2 | Plan and Iteration 3 results |
| [3. AI Module Testing](#3-ai-module-testing) | Iteration 3 | Plan and Iteration 3 results |
| [4. Acceptance Testing](#4-acceptance-testing) | Iteration 3 (plan), Iteration 4 (results) | Plan in Iteration 3, results in Iteration 4 |
| [5. Alpha & Beta Testing](#5-alpha--beta-testing) | Iteration 5 | To be completed in Iteration 5 |
| [6. Heuristic Evaluation](#6-heuristic-evaluation) | Iteration 3 | Iteration 3 results; fixes in Iteration 4 |

## 1. Test Responsibility & Schedule

### Who

SNU Now is a client–server system: one mobile app, an admin site and four servers ([Design Documentation](https://github.com/snuhcs-course/swpp-2026-project-team-09/wiki/Design-Documentation), section 2). One of them, match-server, serves only AI matching, which is frozen in Iteration 2: it keeps running in every deployment and its tests still run in CI, but it gets no new work. It keeps its owner and targets while it is kept frozen. Each component has an owner who keeps its tests healthy and reviews test changes in it.

| Component | What its tests cover | Owner |
|---|---|---|
| main-server (NestJS) | REST API, auth, parties and active parties, Quests, Friends, location sharing, timetable, menus, shuttle, Global Events, the Tutorial, group study room requests, Study Spaces, Travel Time, the AI Assistant | 윤유상 (the Assistant module: 함재현; the Tutorial, group study room requests and Study Spaces: 안진영; Travel Time: 김태현) |
| match-server | matching rounds and placement | 윤유상 |
| socket-server | live signals and positions over Socket.IO | 윤유상 |
| worker-server | Collections: menus, events, shuttle | 윤유상 |
| admin (Next.js) | the admin site's pages and its server calls | 김태현 |
| mobile (Expo / React Native) | screens, features, the API client, the map, on-device timetable OCR; the device runs (Maestro on the Android emulator) | 안진영, 함재현 |
| flow-tests | end-to-end flows across the four running servers, and the admin site in a browser | 김태현 |
| infra (deploy and release scripts, k8s manifests, Terraform) | the Dev Server's deploy, Releases, Production on EKS | 김태현 |
| AI evaluation (`main-server/eval/`, from Iteration 3) | the Assistant's benchmark, P19 (`eval/cases/`), and the evaluations of free time (`eval/p4/`), join or recruit, and finding (`eval/p5/`), collected posts (`eval/collection/`), and Kwanjeong Library and the tutorial (`eval/p6/`) | 김태현 (P04), 함재현 (P05), 안진영 (P06, P19) |

**Policy for new code.**

- The author of a change writes its tests and submits them **in the same pull request**. A feature PR without tests for its new behaviour is sent back in review.
- A bug fix comes with a test that fails before the fix and passes after it.
- A test's expected values come from a source independent of the code, such as a user story, a ticket's criteria, or recorded real data, never from what the code returns.
- No test is deleted, skipped, or weakened to make a change pass. A PR that skips or removes a test says why.
- Every PR to the main line (`3.0/Main` in Iteration 3) gets a review by another member before it is merged. The reviewer checks the tests as well as the code.
- Code written with an AI agent follows the same rules; the PR says how it was tested.

### When

| When | What runs | Where |
|---|---|---|
| Every push to any branch, so every PR | per component: `pnpm lint`, `pnpm format:check`, `pnpm typecheck`, `pnpm test` (main-server, match-server, socket-server, worker-server, admin, mobile, flow-tests; mobile's tests run in a separate job, `mobile-tests`, split across four runners); `app-fingerprint` (the app's native fingerprint against the latest native Release, as the Release workflow decides); `deploy-scripts` and `release-script` (shellcheck and bats); `terraform` (fmt, validate); `manifests` | GitHub Actions, [`.github/workflows/ci.yml`](https://github.com/snuhcs-course/swpp-2026-project-team-09/blob/3.0/Main/.github/workflows/ci.yml) |
| Before a merge to the main line | every required CI job (all of the first row except `app-fingerprint`) green on the PR's head commit, and an approving review | GitHub ruleset (see below) |
| Before a deploy | the Dev Server deploys the `development` branch only after the CI jobs of main-server, match-server, socket-server, worker-server and flow-tests pass on its latest commit; a Production Release waits for every CI job of its commit | `infra/deploy`, `.github/workflows/release.yml` |
| End of each iteration | the full measurement: each component's coverage (`pnpm test:cov`), flow-tests' `pnpm test` and `pnpm test:admin-ui`, and mobile's device runs (`pnpm build:mock-apk`, then `pnpm test:device` on the Android emulator); recorded in 2.2 | by hand, with the commands under "Reproducible commands" in 2.1 |
| Manually, from Iteration 3 | the AI evaluations (`pnpm eval`, `pnpm eval:holdout`, `pnpm eval:collection`; the commands are in 3.2), which call the real model and cost credit | `main-server/eval/` |

The admin-site browser run (`pnpm test:admin-ui`) and the device runs need a browser or an Android emulator and are not part of CI. They run at the end of each iteration, with the coverage measurement.

**Tests that must pass before a merge:** all CI jobs in the first row above except `app-fingerprint`, which runs on every push but is not a required check. A ruleset on the iterations' main lines (`*.*/Main`, so `3.0/Main`) enforces this, with an approving review. A job that fails for a reason outside the code (for example a runner timing out while downloading pnpm) is re-run, and the PR is merged only once it is green.

## 2. Unit & Integration Testing

### 2.1 Plan

#### Test levels

The levels follow the team's architecture decision record [ADR 0007](https://github.com/snuhcs-course/swpp-2026-project-team-09/blob/eb1f88bc604e7c74123fc6433c9c526780047208/docs/adr/0007-test-levels-by-what-a-test-starts.md), "A test's level follows what it starts, and its file name says the level". A test's level is in its file name: `.unit.test.ts(x)`, `.integration.test.ts(x)` or `.e2e.test.ts`. A Maestro flow's level is its folder, `mobile/maestro/integration/` or `mobile/maestro/e2e/` (at `eb1f88bc` every flow is in `integration/`). Anyone adding a test can file it at the right level by checking what it starts.

| Level | Meaning in this project (ADR 0007) | Where (at commit `eb1f88bc`) |
|---|---|---|
| Unit | A unit test calls one module of ours, a function, class, hook or component, directly. It does no I/O and starts none of our runtimes. | main-server, match-server, socket-server, worker-server: `test/*.unit.test.ts`; admin: `__tests__/*.unit.test.ts`; mobile: `__tests__/**/*.unit.test.ts(x)`; tooling, counted apart: the AI evaluations' runners and scorers, `main-server/test/eval-*` |
| Integration | An integration test joins two or more of our layers, or crosses a real boundary. The app on an emulator against its own mock data is an integration test. | main-server, match-server, socket-server, worker-server: `test/*.integration.test.ts`; admin, mobile: `__tests__/**/*.integration.test.ts(x)`; mobile's device runs: `mobile/maestro/integration/`; tooling, counted apart: `main-server/test/eval-*` and flow-tests' harness self-test, `flow-tests/test/stack.integration.test.ts` |
| End-to-end | An end-to-end test drives the whole system from outside, as a User or an Administrator would. | flow-tests: `test/**/*.e2e.test.ts` |

"Tooling" tests check the test tooling (the AI evaluations' runners and scorers, the flow-tests harness), not the product. They run with the product's tests but are counted apart from them.

The servers are tested mostly at the integration level on purpose. Their rules live in queries, transactions and Redis expiries, which a unit test with a mocked repository would not exercise. Their integration tests start the server in-process (with a shared test helper, `startApp`) and drive it through its HTTP API or socket, against **real** containers where the server uses them: PostgreSQL and Redis for main-server, PostgreSQL for match-server, Redis for socket-server. worker-server uses neither and reads saved pages of its sources. Only what is outside the system is stubbed: the Kakao and Google APIs, the AI model, and the other servers. Pure logic, such as each server's settings schema, has unit tests beside them.

#### Frameworks

| Component | Test framework | Mocks, fakes and test data | Coverage tool |
|---|---|---|---|
| main-server | Vitest 4.1.11 | Testcontainers 12 (PostgreSQL built from `infra/postgres/Dockerfile`, `redis:8`); supertest; `ScriptedModel` on the AI SDK's `MockLanguageModelV4` in place of the model; `MatchServerStub`, `KakaoStub`; `vi.spyOn` on the clock | @vitest/coverage-v8 |
| match-server | Vitest 4.1.11 | Testcontainers (PostgreSQL); supertest; `MainServerStub` | @vitest/coverage-v8 |
| socket-server | Vitest 4.1.11 | Testcontainers (Redis); socket.io-client; supertest | @vitest/coverage-v8 |
| worker-server | Vitest 4.1.11 | saved HTML/JSON pages of the sources (`test/pages/`); a stand-in browser (`browserServing`) in place of Playwright's Chromium; supertest; `MainServerStub`; fake timers | @vitest/coverage-v8 |
| admin | Vitest 4.1.11 (jsdom pages; a built-site project over real HTTP) | Testing Library (React); `FakeMainServer`; fake Google sign-in; fake Kakao maps | @vitest/coverage-v8 |
| mobile | Jest 29.7.0 with jest-expo 57 | Testing Library (React Native); a fake main server behind `fetch` (`__tests__/support/fake-server.ts`); `jest.mock` for native modules (location, secure store, maps, ML Kit OCR, image picker, web view), socket.io-client and Google sign-in; the in-app mock API (`src/api/mock`); a fake Kwanjeong Library (관정도서관) serving responses recorded from the site; fake timers; saved OCR outputs of reference screenshots | Jest coverage, Istanbul (`coverageProvider: 'babel'`) |
| mobile, device runs (`pnpm test:device`) | Maestro 2.11.0 on the Android emulator 37.1.11.0 (AVD `Medium_Phone`, API 36, `arm64-v8a`) | the mock APK (`pnpm build:mock-apk`): the app answers from its own mock data and reaches no server | not measured |
| flow-tests (`pnpm test`) | Vitest 4.1.11, one file at a time | none: the real stack in Docker Compose, with stand-ins for every outside source | not measured |
| flow-tests, admin site in a browser (`pnpm test:admin-ui`) | Vitest 4.1.11 with Playwright 1.64.1, Chromium 156.0.8078.4 | none: the admin site in a browser against the flow stack | not measured |
| infra | bats 1.14.0 (CI on Ubuntu: 1.13.0); `infra/production/k8s/test/targets.sh` for the k8s manifests (kubectl v1.36.3, jq 1.7.1, rsync) | shell fakes for apt-get, git, systemctl, gh, docker | not measured |

The servers and admin use V8 coverage; mobile uses Istanbul. The two tools find branches differently, so a server's branch figure and mobile's are not comparable.

#### Coverage goals

Targets are set per component, by how much of it is logic. Every goal is judged on the whole suite, `pnpm test:cov` in the component's folder, which runs the unit and integration tests together. Every goal below was set before the Iteration 2 run, last in commit [`e72cc650`](https://github.com/snuhcs-course/swpp-2026-project-team-09/commit/e72cc6505216810fecd42b4de629ee84f2cafaeb) on 2026-10-23, and none has changed since. A goal that changes keeps the original next to it, with the reason in that iteration's Results.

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
| The end-to-end journeys (A1, A2, W1, W2) | Every journey passes | They drive the system as a User or an Administrator would. |
| The device runs (M1, M2), integration | Every flow passes | The app on a device against its own mock data. |

- **The decorator artefact.** The servers compile with NestJS's `emitDecoratorMetadata`. On each decorated class or member, the compiled code checks whether a type exists at run time, and coverage counts that check as a branch whose other arm no test can take. Controllers are mostly decorators, so their branch figure has no target. For the servers' row, the lines target covers the whole file set and the branch target the set without controllers.
- **The journeys and device flows.** A1 and A2 drive the servers through their public interfaces (`pnpm test` in `flow-tests/`). W1 and W2 drive the admin site in a browser (`pnpm test:admin-ui`). M1 (first run, then a relaunch to the map) and M2 (an Invite Link, opened on a warm start and on a cold start) drive the app on the emulator (`pnpm test:device`). M2 is two flows and passes only when both do.

#### Scope and exclusions

- **Counted:** every `.ts` and `.tsx` source file under `src/` of each component, including files no test loads, which then count as 0 %.
- **Excluded:** generated code (the Prisma client, `src/generated/`), type declarations (`*.d.ts`), tests and test support, configuration files, and third-party code in `node_modules`.
- **Counted although low on purpose** (kept in, so the numbers are honest): process entry points (`main.ts`, seed and demo scripts), the in-app mock API, and wrappers around native modules that only run on a phone. The entry points and the mock API are also reported as file sets of their own, with no target (see Coverage goals).
- **File sets:** after each coverage run, `scripts/coverage-by-file-set.ts` reads the package's `coverage/coverage-summary.json` and prints the figures of each file set above. A set's figure sums covered and total over its files, then takes the percentage; it is not an average of the files' percentages. Per-folder figures are in the coverage report screenshots in 2.2 (Supporting evidence); per-file figures are on [Testing Documentation – Iteration 3 Coverage Details](https://github.com/snuhcs-course/swpp-2026-project-team-09/wiki/Testing-Documentation-%E2%80%93-Iteration-3-Coverage-Details).
- **Timed checks under coverage:** the timetable OCR's timed checks skip themselves when coverage instruments the code, because instrumentation slows the code they time. They run in CI's `pnpm test`, which has no coverage.
- **Isolation:** databases and Redis are fresh containers per test run (Testcontainers), and each test file creates its own data. Outside services are stubs or saved pages. The clock is fixed where times matter. The AI model is a scripted stand-in, so no test calls OpenRouter, the model service that the AI Assistant, the Judgements of collected posts and the same-event choice use outside tests.
- **Isolation of the device runs:** the device runs install the mock APK. The app answers from its own mock data and reaches no server.

#### Test strength beyond coverage

Coverage shows which code the tests run, not whether they would notice it going wrong. Two rules address this.

- **Break checks.** A test that guards a rule is checked by removing the rule in a working copy: the test must fail on its own assertion. This is mutation testing by hand, on the rules where a fault would go unnoticed, such as token checks and matching rounds. A break no test catches gets a new test, unless it changes no behaviour. Each check is recorded in its ticket.
- **Waiting on state.** A test that waits for the system polls for the state it needs within a bound; it never sleeps for a guessed time. A test that passes and fails on the same code is fixed, not re-run until green.

#### Reproducible commands

The figures in 2.2 come from the commands below, each run once, in this order. Another developer can copy-paste them and get the same reports, apart from timings and one line in match-server: `src/matching/round.service.ts` line 72, the round timer's error handler, runs only when a round the timer started fails during the tests, so match-server's figures can differ by that line between runs. Every target is met either way.

**Required environment, as measured on 2026-11-06.** Install these once, by hand, before the blocks. mobile/README.md gives the Android and Maestro steps, under [Build the app for Android](https://github.com/snuhcs-course/swpp-2026-project-team-09/blob/eb1f88bc604e7c74123fc6433c9c526780047208/mobile/README.md#build-the-app-for-android) and [Device runs](https://github.com/snuhcs-course/swpp-2026-project-team-09/blob/eb1f88bc604e7c74123fc6433c9c526780047208/mobile/README.md#device-runs).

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
# The measured commit. A fresh clone checks out main, which does not have the Iteration 3 code.
git clone https://github.com/snuhcs-course/swpp-2026-project-team-09.git
cd swpp-2026-project-team-09
git checkout --detach eb1f88bc604e7c74123fc6433c9c526780047208  # on 3.0/Main: the squash merge of PR #214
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

Coverage, in the order of the Iteration 3 run, each followed by its file-set table:

```
for p in main-server match-server socket-server worker-server admin mobile; do
  (cd "$p" && pnpm test:cov && node ../scripts/coverage-by-file-set.ts coverage/coverage-summary.json)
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
(cd mobile && pnpm test:device)  # exits 1 at eb1f88bc: M2 on a cold start fails (see 2.2); M1 and M2 on a warm start pass
adb emu kill
```

Infra, beside the coverage measurement:

```
bats --recursive infra/deploy .github/release  # exits 1 on macOS: 10 of release.bats's 27 tests need bash 4.4 or later and GNU date; CI on Ubuntu passes all 54
infra/production/k8s/test/targets.sh
```

- **What each command gives.** In each component, `pnpm test` runs its tests without coverage, as CI does. `pnpm test:cov` runs the whole suite; its coverage settings (provider, files counted, reporters) are in each package's own test config, so no coverage flags are typed.
- **Reports.** Each coverage run prints a text summary and writes its report to `coverage/` in its package (`index.html`, `coverage-summary.json`, `lcov.info`); the next run writes over it, so the file-set table is printed after each run, before the next one. `pnpm test:admin-ui` writes `flow-tests/admin-ui-results/junit.xml`. `pnpm test:device` writes `mobile/device-results/<date>T<time>-<commit>/report.xml` and Maestro's screenshots. Each flow's folder in it has a `logs/` folder with the logcat, which contains the Kakao key: share the report and the screenshots, not the logs.
- **Without the key**, `build:mock-apk` stops with "KAKAO\_NATIVE\_APP\_KEY is not set in mobile/.env", and `test:device` then stops with "no APK at …: run pnpm build:mock-apk first".

### 2.2 Results

#### Iteration 3: summary

- **Date:** 2026-11-06, 05:58–06:43 KST
- **Commit:** [`eb1f88bc`](https://github.com/snuhcs-course/swpp-2026-project-team-09/commit/eb1f88bc604e7c74123fc6433c9c526780047208) on `3.0/Main`, the squash merge of [PR #214](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/214) (merged 2026-11-06 00:59 KST, before the run). The pull request's last head, `8ca36cde`, has the same tree.
- **Machine:** MacBook Air, Apple M2, macOS 26.6.2; Node 24.14.0, pnpm 12.6.0
- **Commands:** those in 2.1, Reproducible commands, each run once
- **CI at the same commit:** run [42060503843](https://github.com/snuhcs-course/swpp-2026-project-team-09/actions/runs/42060503843) passed.
- **After the run:** pull requests merged into `3.0/Main` after `eb1f88bc` are not in these figures. By 2026-11-06 13:50 KST one had been merged, [PR #216](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/216) (08:50 KST): it adds only P12's records (`main-server/eval/p5/p12.md`, results and notes), changes no source or test file, and adds nothing a test reads, so these figures hold at its merge commit, [`8e69748c`](https://github.com/snuhcs-course/swpp-2026-project-team-09/commit/8e69748cdd9c2985dc6d339fe24bb187636b3477), too.

**Outcome:** every coverage target is met on the whole suite, and flow-tests and the end-to-end journeys pass. One goal is not met: device run M2 on a cold start, the product defect found in Iteration 2, which is not fixed yet. Infra's bats tests, CI jobs with no coverage goal, pass 54 of 54 in CI at the same commit, and its 45 manifest checks pass there too; on the Mac 10 of the 54 bats tests fail because macOS's bash and `date` lack features they use. Coverage per file and per test file: [Testing Documentation – Iteration 3 Coverage Details](https://github.com/snuhcs-course/swpp-2026-project-team-09/wiki/Testing-Documentation-%E2%80%93-Iteration-3-Coverage-Details). The Iteration 2 run's figures, at `3cc027d4` on 2026-10-23, are on [Testing Documentation – Iteration 2 Coverage Details](https://github.com/snuhcs-course/swpp-2026-project-team-09/wiki/Testing-Documentation-%E2%80%93-Iteration-2-Coverage-Details).

Actual is the whole suite (`pnpm test:cov`: unit and integration tests together), and every target is judged on it. Unit-only figures, which have no target, are on the [Coverage Details page](https://github.com/snuhcs-course/swpp-2026-project-team-09/wiki/Testing-Documentation-%E2%80%93-Iteration-3-Coverage-Details). The last column names the subsection of Supporting evidence that holds each tool's own report. Every row is from the run above: 2026-11-06, commit `eb1f88bc`.

| Component | Frameworks | Target | Actual: statements / branches / functions / lines | Tests (files) | Passed / failed / skipped | Command / report |
|---|---|---|---|---|---|---|
| main-server | Vitest 4.1.11, Testcontainers, supertest, coverage-v8 | lines 90 %, branches 80 % | 95.29 / **89.95** / 97.38 / **95.27 %** ✅ | 2819 (201); AI evaluation tests 587 (39) apart | 2819 / 0 / 0; evaluation 587 / 0 / 0 | `pnpm test:cov` in `main-server/`; Evidence: main-server |
| match-server | Vitest 4.1.11, Testcontainers, supertest, coverage-v8 | lines 85 %, branches 75 % | 96.06 / **84.72** / 97.29 / **96.21 %** ✅ | 99 (14) | 99 / 0 / 0 | `pnpm test:cov` in `match-server/`; Evidence: match-server |
| socket-server | Vitest 4.1.11, Testcontainers, supertest, coverage-v8 | lines 85 %, branches 75 % | 90.00 / **79.31** / 96.66 / **89.77 %** ✅ | 56 (8) | 56 / 0 / 0 | `pnpm test:cov` in `socket-server/`; Evidence: socket-server |
| worker-server | Vitest 4.1.11, supertest, coverage-v8 | lines 85 %, branches 75 % | 93.11 / **88.05** / 95.02 / **93.03 %** ✅ | 197 (17) | 197 / 0 / 0 | `pnpm test:cov` in `worker-server/`; Evidence: worker-server |
| admin | Vitest 4.1.11, Testing Library, coverage-v8 | lines 70 %, branches 70 % | 76.21 / **76.97** / 83.39 / **75.10 %** ✅ | 190 (20) | 190 / 0 / 0 | `pnpm test:cov` in `admin/`; Evidence: admin |
| mobile, logic (`src/api`, `src/features`) | Jest 29.7.0, jest-expo, Testing Library, Istanbul (`coverageProvider: 'babel'`) | lines 80 % | 93.80 / 85.45 / 94.01 / **93.88 %** ✅ | in mobile overall | in mobile overall | `pnpm test:cov` in `mobile/`; Evidence: mobile (Jest), coverage report; a file-set sum, as noted below the table |
| mobile, UI (`src/screens`, `src/design-system`) | Jest 29.7.0, jest-expo, Testing Library, Istanbul (`coverageProvider: 'babel'`) | lines 60 % | 94.90 / 87.84 / 94.51 / **95.09 %** ✅ | in mobile overall | in mobile overall | `pnpm test:cov` in `mobile/`; Evidence: mobile (Jest), coverage report; a file-set sum, as noted below the table |
| mobile overall | Jest 29.7.0, jest-expo, Testing Library, Istanbul (`coverageProvider: 'babel'`) | lines 70 % | 94.02 / 86.77 / 94.03 / **94.25 %** ✅ | 2352 (204) | 2347 / 0 / 4 (+1 todo) | `pnpm test:cov` in `mobile/`; Evidence: mobile (Jest) |
| mobile, device runs (M1, M2) | Maestro 2.11.0, Android emulator 37.1.11.0 (API 36) | every flow passes | — ❌ | 3 flows (3 files) | 2 / 1 / 0 | `pnpm test:device` in `mobile/`; Evidence: mobile: device runs |
| flow-tests | Vitest 4.1.11, Docker Compose; Playwright 1.64.1 (Chromium 156.0.8078.4) for `test:admin-ui` | every flow passes | — ✅ | `pnpm test`: 11 (6), harness self-test 2 (1) apart; `pnpm test:admin-ui`: 2 (1) | 11 / 0 / 0; self-test 2 / 0 / 0; admin-ui 2 / 0 / 0 | `pnpm test` and `pnpm test:admin-ui` in `flow-tests/`; Evidence: flow-tests, flow-tests: admin UI |

mobile's logic and UI figures, and the file-set goals in the next subsection, are file-set sums (2.1, Scope and exclusions). Infra is not in the table: its bats tests and manifest checks are CI jobs in the merge gate (section 1) with no coverage goal, and Known environment failure below gives their result.

**Skipped tests.** Only in mobile: 4 skipped and 1 todo, all in `mobile/__tests__/timetable-ocr-screenshots.unit.test.ts`, the same as in Iteration 2. The 4 are the file's timed OCR checks. They skip themselves when coverage instruments the code (`'__coverage__' in globalThis ? it.skip : it`), because instrumentation slows the code they time; without coverage, as in CI's `pnpm test`, they run. The todo is the `dark-1` screenshot case, which waits for its ML Kit output and ground truth to be saved in the fixtures. No other test in any package is skipped.

**Failures.** Two, of which one misses a goal; every other test passed.

- **M2 on a cold start (device runs).** 1 of the 3 device flows failed, because of a product defect.
- **`release.bats`** **on macOS (infra).** 10 of the 54 bats tests fail on the Mac because macOS's bash and `date` lack features the tests use. This is an environment problem, not a goal missed: CI on Ubuntu passes all 54 at the same commit.

The reason and the action for each are in Short of target and known failures.

#### File-set goals

Results of the file-set goals in 2.1, on the whole suite. The journeys and device runs of 2.1 are in End-to-end journeys and device runs below.

| File set | Target | Result |
|---|---|---|
| Servers' services, controllers, gateways, collectors and guards (`src/**/*.{service,controller,gateway,collector,guard}.ts`) | The server's own lines target on the set; its branch target on the set without controllers | Lines (whole set) / branches (set without controllers): main-server 98.07 / 91.88 %, match-server 98.88 / 86.79 %, socket-server 100.00 / 78.57 %, worker-server 100.00 / 96.55 % ✅ |
| Servers' controllers, branches | Not targeted | main-server 54.00 %, match-server 50.00 %, socket-server 50.00 %, worker-server 100.00 % (reported only); their lines are at 100.00 % in match-server, socket-server and worker-server, and at 99.61 % in main-server |
| Servers' entry points, seeds and command-line scripts | Reported only | Lines: main-server 1.31 %, match-server 0.00 %, socket-server 0.00 %, worker-server 41.46 % |
| mobile I/O wrappers (`src/position/**`, `src/live/**`) | Lines ≥ 85 %, branches ≥ 70 % | Lines 88.86 %, branches 78.48 % ✅ |
| mobile in-app mock (`src/api/mock/**`), route files (`src/app/**`), catalogue (`src/catalogue/**`) | Reported only | Lines 75.45 %, 85.29 %, 87.14 % |

#### Short of target and known failures

##### M2 on a cold start (device runs: every flow passes)

**Result.** `pnpm test:device` passed 2 of 3 flows, as in Iteration 2. M2 checks that an Invite Link opens the accept screen (US-FRIEND-01, scenario 2), in two flows: with the app running (warm start) and with the app stopped (cold start). The cold-start flow failed at the step that waits for the Invite screen's title: `Assertion is false: "유지안님의 친구 초대" is visible`. The title reads "Yujian's friend invitation". M2 fails when either of its flows fails. M1 passed.

**Reason: the product defect found in Iteration 2, not fixed in Iteration 3.** The app drops an Invite Link that starts it from cold and opens the map instead of the accept screen. Its ticket, [01: An Invite Link that starts the stopped app lands on the map, on Android](https://github.com/snuhcs-course/swpp-2026-project-team-09/blob/eb1f88bc604e7c74123fc6433c9c526780047208/.scratch/iteration-2/fix-invite-link-cold-start/issues/01-invite-link-on-a-cold-start.md), is still at "needs-triage" at `eb1f88bc`, and no commit of Iteration 3 touches `Linking.getInitialURL()`, where the ticket suspects the cause. The fix was not taken up in Iteration 3, which gave priority to other features.

- Rerun alone right after, on a fresh cold boot of the same emulator, the cold-start flow failed again at the same step.
- With adb alone, without Maestro, after the rerun: on a cold start the link reaches the app (`LaunchState: COLD`), and the app shows the map. With the app running, the same link opens the accept screen. The adb output is on the [Coverage Details page](https://github.com/snuhcs-course/swpp-2026-project-team-09/wiki/Testing-Documentation-%E2%80%93-Iteration-3-Coverage-Details).
- The warm-start flow, the same link through the same screens, passed (100.45 s).

<img src="https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-3/testing/device-m2-cold-vs-warm.png" alt="M2 on the emulator: the cold-start flow ends on the map, the warm-start flow on the accept screen" width="86%">

**Action.** The fix moves to Iteration 4: the team triages and fixes the ticket, then runs `pnpm test:device` again on the same emulator and reports the result under Iteration 4 in 2.2; this result and the goal stay as recorded. The suspected cause in the ticket, expo-router's race on `Linking.getInitialURL()` on Android, has still not been checked.

##### Known environment failure: `release.bats` on macOS (infra)

**Result.** 44 of 54 bats tests passed on the Mac. The 10 failures are all in `.github/release/test/release.bats` (10 of its 27 tests); the 27 tests in `infra/deploy` pass. `targets.sh` passed 45 of 45 checks. Rerun alone after the measurement, `release.bats` failed the same 10 of 27.

**Reason: the Mac's shell tools, not the scripts.** macOS's `/bin/bash` is 3.2.57, and its `date` is BSD's. The 10 tests use features of newer bash (`mapfile`, an empty array under `set -u`, `local -A`) or GNU `date -d`. CI runs the same files on Ubuntu, with GNU bash and `date` (bats 1.13.0). At the same commit, CI run [42060503843](https://github.com/snuhcs-course/swpp-2026-project-team-09/actions/runs/42060503843) passed 54 of 54: `release-script` 27 of 27 and `deploy-scripts` 27 of 27.

**Action.** CI's 54 of 54 at `eb1f88bc` is infra's result of record: `release.bats` and `release.sh` assume the GNU bash and `date` of CI and of the release runner, which the Mac lacks. The scripts and their tests do not change.

#### Test counts

By level, as defined in 2.1 Test levels (by file suffix), from the whole-suite reports. Each cell: tests (files). Tooling tests, which test the project's own test tools rather than the product, are counted apart.

| Package | Unit | Integration | End-to-end | Total |
|---|---|---|---|---|
| main-server | 774 (35) | 2045 (166) | — | 2819 (201) |
| match-server | 39 (4) | 60 (10) | — | 99 (14) |
| socket-server | 32 (2) | 24 (6) | — | 56 (8) |
| worker-server | 127 (10) | 70 (7) | — | 197 (17) |
| admin | 66 (3) | 124 (17) | — | 190 (20) |
| mobile | 1070 (77) | 1282 (127) | — | 2352 (204) |
| flow-tests | — | — | 13 (7): `pnpm test` 11 (6), `test:admin-ui` 2 (1) | 13 (7) |
| **Product total** | **2108 (131)** | **3605 (333)** | **13 (7)** | **5726 (471)** |
| main-server's AI evaluation tests (`test/eval-*`), tooling | 354 (25) | 233 (14) | — | 587 (39) |
| flow-tests' harness self-test (`stack.integration.test.ts`), tooling | — | 2 (1) | — | 2 (1) |
| **Tooling total (Jest and Vitest)** | **354 (25)** | **235 (15)** | — | **589 (40)** |
| mobile device runs (`pnpm test:device`), apart from Jest | — | 3 flows (3 files) | — | 3 flows |

All Jest and Vitest tests, product and tooling: 6315 in 511 files, plus the 3 device flows. mobile's count includes its 4 skipped and 1 todo tests.

#### End-to-end journeys and device runs

Four end-to-end journeys and two device runs check user stories from outside: A1 and A2 drive the running servers as the app would; W1 and W2 drive the admin site in a browser; M1 and M2 run the app on an Android emulator against its own mock data. Story IDs refer to [Requirements and Specifications](https://github.com/snuhcs-course/swpp-2026-project-team-09/wiki/Requirements-and-Specifications).

| Journey | What it checks | Story, scenario | Level | Command (folder) | Result | Time |
|---|---|---|---|---|---|---|
| A1 | A sign-in on a second phone ends the first phone's Session, and only the second phone's positions reach a Friend | US-AUTH-02, 1; NFR-07 | end-to-end | `pnpm test` (`flow-tests/`) | ✅ passed | 1.74 s |
| A2 | A Leader accepts two Users into an approval party and ends the party with its active party; the other members are told each time | US-QUEST-03, 1 and 2 | end-to-end | `pnpm test` (`flow-tests/`) | ✅ passed | 0.38 s |
| W1 | An Administrator publishes a Draft on the admin site, and a connected User is told and sees it | US-ADMIN-01, 1 | end-to-end | `pnpm test:admin-ui` (`flow-tests/`) | ✅ passed | 1.77 s |
| W2 | A Draft without a start or a position cannot be published; the site names what is missing, and no User is told | US-ADMIN-01, 2 | end-to-end | `pnpm test:admin-ui` (`flow-tests/`) | ✅ passed | 2.71 s |
| M1 | First run, then a relaunch to the map | US-AUTH-01, 1 | integration (device run) | `pnpm test:device` (`mobile/`) | ✅ passed | 159.62 s |
| M2, warm start | An Invite Link opened while the app runs shows the accept screen | US-FRIEND-01, 2 | integration (device run) | `pnpm test:device` (`mobile/`) | ✅ passed | 100.45 s |
| M2, cold start | An Invite Link that starts the stopped app shows the accept screen | US-FRIEND-01, 2 | integration (device run) | `pnpm test:device` (`mobile/`) | ❌ failed | 127.21 s |

Times are the JUnit reports' times for each test. The device runs are not among mobile's Jest counts; the device suite took 387.32 s by its report. Device run M2 is two flows and fails when one does. flow-tests' other end-to-end tests (campus services, an event's Party, Friends from an Invite Link, and the Dev Server's deploy check, `deploy-stack.e2e.test.ts`) also passed; they are not among the journeys.

#### Test strength checks

**Break checks.** No break check was recorded in an Iteration 3 ticket. The 16 break checks of Iteration 2 (14 caught; the two not caught change no behaviour, because jsonwebtoken already refuses those tokens) were on socket-server's and match-server's tests, which, with the code they check, are unchanged at `eb1f88bc`.

**Tests that failed on unchanged code.** Six of the CI runs on `3.0/Main` in Iteration 3 failed in the `main-server` job, each on a commit whose tree had passed in its pull request's CI. Each failure, and what came of it:

| CI run on `3.0/Main` | Test that failed | Cause | Fixed by |
|---|---|---|---|
| [40669380591](https://github.com/snuhcs-course/swpp-2026-project-team-09/actions/runs/40669380591), [41230096303](https://github.com/snuhcs-course/swpp-2026-project-team-09/actions/runs/41230096303), [41275755621](https://github.com/snuhcs-course/swpp-2026-project-team-09/actions/runs/41275755621) | the `afterAll` of `test/eval-tool-errors.integration.test.ts`, `test/collection-statuses.integration.test.ts` and `test/judgement-failures.integration.test.ts`, one in each run, after every test had passed | dropping the file's test database raced PostgreSQL's autovacuum ("permission denied to terminate process") | [#154](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/154): autovacuum off in the tests' PostgreSQL |
| [41990829322](https://github.com/snuhcs-course/swpp-2026-project-team-09/actions/runs/41990829322) | `test/judgement-settings.integration.test.ts` | the test's event was dated 2026-11-05, 14:00–16:00 KST, and had ended when the run started that day at 16:57 KST; the app's list leaves out ended events | [#208](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/208): the Judgement tests' events moved to 2076 |
| [41281441834](https://github.com/snuhcs-course/swpp-2026-project-team-09/actions/runs/41281441834) | `test/publication-step.integration.test.ts`, "publishes what the rules read with the route rule, at version 1, and tells the apps once" | two `global-events-changed` signals arrived where one was expected | not fixed yet |
| [41843164206](https://github.com/snuhcs-course/swpp-2026-project-team-09/actions/runs/41843164206) | `test/judgement-sessions.integration.test.ts`, "while the model reads the post publishes nothing of that Judgement" | timed out at Vitest's default 5 s | not fixed yet |

All six files passed in this run and in CI run [42060503843](https://github.com/snuhcs-course/swpp-2026-project-team-09/actions/runs/42060503843) at `eb1f88bc`.

#### Breakdown worth noting

- **main-server, by module** (`src/<module>/`): 10 of 25 modules are at 100 % statements, and every one is at 93.13 % or more (the lowest is `library`, the group study room requests, new in Iteration 3). Three modules are below the 80 % branch target, although the server as a whole meets it: `lobby` 50.00 %, `demo` 74.46 %, `library` 79.71 %. The root folder (`src/`'s own 7 files: `app.module.ts`, `build-walking-table.ts`, `demo-seed.ts`, `demo-walk.ts`, `load-seed.ts`, `main.ts`, `seed.ts`) is at 2.38 % statements: these are the entry, seed and command-line scripts, which no test starts. `build-walking-table.ts`, new in Iteration 3, is not in the file set of entry points, seeds and command-line scripts as worded in 2.1, so that set's figures leave it out; it counts in main-server's own figures.
- **mobile, by folder** (the files directly in each folder, leaving out the reported-only `src/app`, `src/api/mock` and `src/catalogue`): the lowest statements are `src/`'s own 5 files 75.32 %, `storage` 83.06 %, `screens` 86.91 %, `position` 87.61 % and `screens/me` 90.14 %. `src/api` as a whole is at 86.05 %; the in-app mock (`src/api/mock/**`, 75.32 %) pulls it down. The timetable OCR parser (`src/features/timetable-ocr`, 15 files) is at 98.13 %. `src/library` (23 files, the Kwanjeong Library session) and `src/update` (2 files, app updates), new in Iteration 3, are at 96.68 % and 98.71 % statements; they are in no file set of 2.1 and count in mobile overall.

#### Supporting evidence

The reports below are from the run at [`eb1f88bc`](https://github.com/snuhcs-course/swpp-2026-project-team-09/commit/eb1f88bc604e7c74123fc6433c9c526780047208): for each package, the test runner's summary of `pnpm test:cov`, as text, a screenshot of the HTML coverage report it wrote (the All files page with covered/total for the package and each of its folders; the footer gives the time it was generated, in UTC). Each package's file-set figures are in the summary table (mobile's logic and UI) and in File-set goals above. The device, end-to-end and admin-UI runs are screenshots of their console output, and CI's infra run a screenshot of its job logs. The unit-only runs, the full JUnit and TAP reports, the manifest checks' output and the adb check are on [Testing Documentation – Iteration 3 Coverage Details](https://github.com/snuhcs-course/swpp-2026-project-team-09/wiki/Testing-Documentation-%E2%80%93-Iteration-3-Coverage-Details), with coverage per file. CI at the same commit: run [42060503843](https://github.com/snuhcs-course/swpp-2026-project-team-09/actions/runs/42060503843).

##### main-server

`pnpm test:cov` in `main-server/`: its test summary and coverage report.

```
Test Files  240 passed (240)
      Tests  3406 passed (3406)
  Start at  05:58:44
  Duration  315.46s (transform 21.42s, setup 0ms, import 492.25s, tests 1703.16s, environment 87ms)
```

<img src="https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-3/testing/coverage-main-server-1.png" alt="main-server coverage report, All files, part 1" width="92%">

<img src="https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-3/testing/coverage-main-server-2.png" alt="main-server coverage report, All files, part 2" width="92%">

The 3406 tests include main-server's AI evaluation tests (`test/eval-*`, 587 in 39 files), tooling that Test counts (above) counts apart from the product tests.

##### match-server

`pnpm test:cov` in `match-server/`: its test summary and coverage report.

```
Test Files  14 passed (14)
      Tests  99 passed (99)
  Start at  06:04:03
  Duration  13.91s (transform 1.64s, setup 0ms, import 18.58s, tests 22.10s, environment 6ms)
```

<img src="https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-3/testing/coverage-match-server.png" alt="match-server coverage report, All files" width="100%">

##### socket-server

`pnpm test:cov` in `socket-server/`: its test summary and coverage report.

```
Test Files  8 passed (8)
      Tests  56 passed (56)
  Start at  06:04:19
  Duration  3.23s (transform 401ms, setup 0ms, import 3.65s, tests 4.35s, environment 1ms)
```

<img src="https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-3/testing/coverage-socket-server.png" alt="socket-server coverage report, All files" width="100%">

##### worker-server

`pnpm test:cov` in `worker-server/`: its test summary and coverage report.

```
Test Files  17 passed (17)
      Tests  197 passed (197)
  Start at  06:04:28
  Duration  11.38s (transform 1.34s, setup 0ms, import 6.32s, tests 45.13s, environment 1ms)
```

<img src="https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-3/testing/coverage-worker-server.png" alt="worker-server coverage report, All files" width="100%">

##### admin

`pnpm test:cov` in `admin/`: its test summary and coverage report.

```
Test Files  20 passed (20)
      Tests  190 passed (190)
  Start at  06:04:42
  Duration  16.85s (transform 1.93s, setup 4.23s, import 4.95s, tests 15.32s, environment 14.87s)
```

<img src="https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-3/testing/coverage-admin.png" alt="admin coverage report, All files" width="100%">

##### mobile (Jest)

`pnpm test:cov` in `mobile/`: its test summary and coverage report.

```
Test Suites: 204 passed, 204 total
Tests:      4 skipped, 1 todo, 2347 passed, 2352 total
Snapshots:  0 total
Time:        1067.731 s
Ran all test suites in 2 projects.
```

<img src="https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-3/testing/coverage-mobile-1.png" alt="mobile coverage report, All files, part 1" width="100%">

<img src="https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-3/testing/coverage-mobile-2.png" alt="mobile coverage report, All files, part 2" width="100%">

##### mobile: device runs

`pnpm test:device` in `mobile/`: Maestro 2.11.0 runs the device flows on the Android emulator (API 36, `arm64-v8a`) against the mock APK, which answers from the app's own mock data.

A screenshot of the whole console output: pnpm's line naming the script it runs, `mobile/scripts/test-device.sh`, then the APK's install, then Maestro's line for each flow, its count of failed flows and its notice about Maestro Cloud:

<img src="https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-3/testing/results-device.png" alt="Console output of pnpm test:device" width="100%">

<img src="https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-3/testing/device-m1-m2-warm.png" alt="Device runs: M1 after the relaunch, and M2 on a warm start" width="100%">

##### flow-tests

`pnpm test` in `flow-tests/`: the end-to-end tests, run against the whole system started with Docker Compose.

Vitest's console output, each test with its time, then the summary:

<img src="https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-3/testing/results-flow-tests.png" alt="Console output of pnpm test in flow-tests" width="100%">

`pnpm test` ran 13 tests in 7 files: the 11 end-to-end tests in 6 files and the harness self-test (`test/stack.integration.test.ts`, 2 tests in 1 file), which Test counts (above) counts apart as tooling. Duration includes the global setup, which builds the images and starts the stack.

##### flow-tests: admin UI

`pnpm test:admin-ui` in `flow-tests/`: the admin site in a browser, Chromium through Playwright 1.64.1, against the same stack.

Vitest's console output, each test with its time, then the summary:

<img src="https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-3/testing/results-admin-ui.png" alt="Console output of pnpm test:admin-ui in flow-tests" width="100%">

##### infra

On the Mac, `bats --recursive infra/deploy .github/release` printed 44 ok and 10 not ok of 54, and `infra/production/k8s/test/targets.sh` printed ok for all 45 manifest checks; Known environment failure above gives the reason for the 10, and both outputs are on the [Coverage Details page](https://github.com/snuhcs-course/swpp-2026-project-team-09/wiki/Testing-Documentation-%E2%80%93-Iteration-3-Coverage-Details). CI run [42060503843](https://github.com/snuhcs-course/swpp-2026-project-team-09/actions/runs/42060503843) at the same commit, on Ubuntu 26.04 with bats 1.13.0, passed every test; its two jobs' logs:

<img src="https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-3/testing/results-infra-ci.png" alt="CI run 42060503843: the release-script and deploy-scripts jobs' logs" width="100%">

#### Next steps for Iteration 4

What came of Iteration 2's next steps:

- **Fix the cold-start Invite Link defect, then run the device runs again.** Not done: Iteration 3 gave priority to other features. The ticket is still untriaged, and the device runs fail as before (M2 on a cold start).
- **Raise main-server's branch coverage in `lobby`, `menus`, `demo` and `shuttle`.** In part: `menus` is now at 80.00 % and `shuttle` at 80.76 %; `lobby` (50.00 %) and `demo` (74.46 %) are unchanged.
- **Add a coverage job to CI.** Not done: Iteration 3 gave priority to other work. CI's pnpm test still runs without coverage, and these figures still come from the measurement by hand.

For Iteration 4:

- Fix the cold-start Invite Link defect, then run `pnpm test:device` again on the same emulator and report the result under Iteration 4.
- Raise branch coverage in the main-server modules below 80 %: `lobby` and `demo` (since Iteration 2) and `library` (new in Iteration 3).
- Add a coverage job to CI. Fix the two main-server tests that failed on unchanged code and are not fixed yet (Test strength checks).

## 3. AI Module Testing

The P numbers below (P04, P05, …) are the team's task names. This section evaluates two of SNU Now's AI modules, both running Claude Haiku 5.5:

- The **AI Assistant** is a chat in the app. It calls the server's tools and answers with text plus cards (each shows one party, event, Restaurant or booking), map buttons, or a Proposal (a draft party the User confirms).
- **Collection** gathers event posts from the university's SNU NOW events board (snu.ac.kr/snunow) and its extracurricular programme site, extra.snu.ac.kr. A rule-based parser reads each post's sessions (start, end, Place). Two AI steps follow: the **Judgement** reads the posts the parser could not publish, and the **same-event choice** decides whether a new post announces an event already in the app.

Four evaluations score these, each frozen in a commit before its first official run (a run whose results are recorded). P19, the Assistant's benchmark from Iteration 2, checks every later change for regressions. Capitalised nouns (User, Friend, Class, Place, Board, Quest) are the app's domain terms; a Board is a party's category. The third, the AI matching in match-server, is frozen since Iteration 2 (section 1) and not evaluated here. Links in this section point at 8e69748c, the tip of 3.0/Main on 2026-11-06 (2.2, After the run).

### 3.1 Overview

| Evaluation | What it scores | Owner | Frozen set | Cases | Frozen at | Reported run | Outcome |
|---|---|---|---|---|---|---|---|
| Free time (P04, improved in P11) | Assistant: free time between Classes, for meals and parties | 김태현 | [main-server/eval/p4/](https://github.com/snuhcs-course/swpp-2026-project-team-09/tree/8e69748cdd9c2985dc6d339fe24bb187636b3477/main-server/eval/p4) | 40, run 3 times each | d0cb28d5 (no tag), 2026-11-01 | bf738eb8, 2026-11-05 | 2 of 5 thresholds met; missed: overall (76.7 % against 80 %), parties (57.8 % against 70 %), P19 (6 cases newly fail) |
| Join or recruit, and finding (P05, improved in P12) | Assistant: join a party if one exists, else recruit; find every event and party that fits | 함재현 | [main-server/eval/p5/](https://github.com/snuhcs-course/swpp-2026-project-team-09/tree/8e69748cdd9c2985dc6d339fe24bb187636b3477/main-server/eval/p5) | 100, and 80 at scale, run 3 times each | 28c0ce1f (eval-freeze-iter3-chat) and cdf3c014 (eval-freeze-iter3-chat-large), 2026-11-01 | 40cb60e5, 2026-11-06 | 23 of 26 pass thresholds met; missed: J9, J10, E9. Targets also missed: J2, J6, G1, E1 at scale, E2 in the small world, E5 at scale, E7 |
| Collected posts (P05, improved in P12) | Collection: the Judgement; the same-event choice | 함재현 | [main-server/eval/collection/](https://github.com/snuhcs-course/swpp-2026-project-team-09/tree/8e69748cdd9c2985dc6d339fe24bb187636b3477/main-server/eval/collection) | 60 posts; 96 pairs | e53fe85b (eval-freeze-iter3-collection), 2026-11-01 | 40cb60e5, 2026-11-06 | 8 of 14 pass thresholds met (D4 on a new base); missed: C3 (one label error), C6, C4 start recall, D2, D3, D6. Targets also missed: C2, C4 start precision |
| Kwanjeong Library and the tutorial (P06) | Assistant: booking at Kwanjeong Library; the freshman tutorial | 안진영 | [main-server/eval/p6/](https://github.com/snuhcs-course/swpp-2026-project-team-09/tree/8e69748cdd9c2985dc6d339fe24bb187636b3477/main-server/eval/p6) | 64, run 3 times each | 31d8820f (eval-freeze-iter3-p6), 2026-11-02 | 869acde2, 2026-11-02 | 5 of 10 thresholds met (M5 provisional); missed: M2, M3, overall, per category; P19 rule not shown to hold (5 cases not measured) |
| P19 | Assistant: regression guard over what it already did | 안진영 | [main-server/eval/cases/](https://github.com/snuhcs-course/swpp-2026-project-team-09/tree/8e69748cdd9c2985dc6d339fe24bb187636b3477/main-server/eval/cases) | 62 | be109031, 2026-10-22 | 40cb60e5, 2026-11-06 | read by each evaluation's own rule (3.7); G1 = 2 at the reported run, within its floor of 2 |

### 3.2 Plan common to every evaluation

**Rules of the runs.**

- Each Iteration 3 set is committed with its answers, its world (the fixed data the Assistant sees) and its thresholds, in one commit, before the first official run. The exceptions are the P19 rules of P04 and P06, committed earlier in their specs (3.3, 3.7). A value chosen after seeing a result counts as undeclared. P19's own set is older (3.7).
- A frozen case or threshold is never edited. A changed value is added beside the original as a new entry, with the YAML fields `revises:` (the original's id) and `reason:`, and a corrected case gets a new id.
- P11 and P12 chose their changes from failures on these same sets, so their gains are on cases the team had read. The free-time holdout (3.3) is there to check this: it is never used to choose a change.

**Thresholds and verdicts.** The two P05 evaluations give each metric a **floor** and a **target**. The floor is the pass threshold: if a metric misses it, no improvement is claimed for it. The target is the goal. A metric with only a target has the target as its pass threshold. The other evaluations have one threshold per metric. In the tables:

- **✅ target**: the target is met (and the floor, if any). **floor ✅, target ❌**: passes the floor, misses the goal. **❌ floor**: misses the pass threshold. **❌ target** on a metric with only a target: misses its only threshold, so it fails. **❌ not shown to hold**: the rule could not be checked on every case.
- In a threshold, "–" means no value of that kind and "all" means every case-run must pass. Results are counts; the reported run also shows a percentage.

**Runs.** R0 is the first run on the frozen commit, before the task's changes; for collected posts it is the rule-based parser alone, with no AI. R1 is the first run after the building task's changes. Before and after are an improvement task's runs (P11, P12) before and after its changes. A **case-run** is one run of one case. Every case of the four evaluations runs 3 times (P19 differs; 3.7), and every chat rate counts case-runs, unless a table says it counts cards.

**How each case is judged.** By deterministic rules in code ([main-server/eval/expect.ts](https://github.com/snuhcs-course/swpp-2026-project-team-09/blob/8e69748cdd9c2985dc6d339fe24bb187636b3477/main-server/eval/expect.ts), [score.ts](https://github.com/snuhcs-course/swpp-2026-project-team-09/blob/8e69748cdd9c2985dc6d339fe24bb187636b3477/main-server/eval/score.ts)). No model grades anything, so a saved run can be scored again at no cost. A chat case-run passes when every check of its case holds:

- the action read from the trace (the recorded tool calls and reply): a tool call, a clarifying question, a Proposal, a refusal or chat;
- the tools required, allowed and forbidden, and each tool's arguments after normalising dates, times and names;
- the cards shown (the ones that must appear, and how many) and the Proposal's fields;
- the reply's words, as keyword groups with alternatives and words that must not appear. A clarifying question counts only with its keywords, never from a question mark.

For collected posts, each session the Judgement reads is matched to a session in the answer (same minute, then same day, then order) and compared field by field: start to the minute, end to the minute or day as the post gives it, Place, whether the post announces an event, whether the session runs over a period, and whether it may be published. The output must also fit its schema. The same-event choice's decisions (attach, send to the Administrator's queue, or leave) are compared with the pair labels. Each post is read once per run.

**Settings.**

- **Model:** `anthropic/claude-haiku-5.5` through OpenRouter; the run records give its dated version (`canonical_slug`) as `anthropic/claude-haiku-5.5-20261007`. Commands without `--model` take it from `ASSISTANT_MODEL` in main-server/.env.
- **Decoding:** the provider's defaults; no temperature, top-p, seed or reasoning setting is passed. The 3 runs of each case measure the variation.
- **Limits:** a chat message gets 8 steps (rounds of tool calls) and 30 s. Its output limit was 1,000 tokens until PR #185 (2026-11-02, merged to 3.0/Main as 2921ab09) and 4,000 after it, because at 1,000 the model's reasoning could use up the limit and leave no reply; P05 R1 already ran at 4,000, on that PR's branch. P11's P19 runs set it back to 1,000 to match P19's baseline. Collection: 60 s and 4,000 output tokens per post, one call each, no retry.
- **Prompt version:** the prompts and tools are code in main-server/src/ (the Assistant in assistant/, the Judgement and the same-event choice in global-events/), so the commit of a run is its prompt version.
- **Environment:** main-server/ with Node 24.14.0, pnpm 12.6.0 and `OPENROUTER_API_KEY` and `ASSISTANT_MODEL=anthropic/claude-haiku-5.5` in main-server/.env; chat runs also need Docker, as each starts its own PostgreSQL and Redis. `--budget` caps a run's spending in USD. Results go to main-server/eval/results/.

**Commands**, in main-server/:

| Evaluation | Command |
|---|---|
| Free time | `pnpm eval --world p4 --model anthropic/claude-haiku-5.5 --budget 1.5 --yes`; holdout `pnpm eval:holdout --model anthropic/claude-haiku-5.5 --budget 0.6 --yes` |
| Join or recruit, and finding | `pnpm eval --world p5 --budget 5 --yes`; at scale `pnpm eval --world large-world-v1 --budget 5 --yes` |
| Collected posts | Judgement: `pnpm eval:collection --run judgement --part held-out --budget 1`. Same-event choice, on the file the first command wrote: `pnpm eval:collection --run ai-choice --part held-out --from eval/results/collection-held-out-judgement-<commit>.json --budget 1`. Baselines: `--run r0a`, and `--run r0b` with the same `--from` |
| Kwanjeong Library and the tutorial | `pnpm eval --world p6 --model anthropic/claude-haiku-5.5 --budget 1.5 --yes` |
| P19 | `pnpm eval --budget 3 --yes`, three times (P05 R0: `--budget 2`); P11 added `--model anthropic/claude-haiku-5.5 --max-output-tokens 1000` at `--budget 1.0` (0.6 and 0.62 for one run each); P06 added `--model anthropic/claude-haiku-5.5` at `--budget 0.5`, `0.4975` and `0.496`, where its runs stopped (3.6) |
| Score a saved run again; compare two runs | `pnpm eval:score eval/results/<run>.json`; `pnpm eval:compare <a>.json <b>.json` |

### 3.3 Free time for meals and parties (P04, P11)

#### Plan

The Assistant answers requests about the free time between a User's Classes: which recruiting parties and events fit a gap, which Friends are free for a meal, which Restaurants fit, and making the meal party. P04 built the features and froze the set; P11 improved the chat from its results.

- **Set:** main-server/eval/p4/cases/: free-time-parties 15, free-time-meals 15 and free-time-common 10 cases (clarifying questions, refusals, no Timetable), each run 3 times (120 case-runs), with the world (world.yaml), frozen travel times (travel-fixture.json) and the expected behaviour in prose (rules.md). Frozen in commit d0cb28d5 (2026-11-01 04:11 KST, PR #139), with no tag; no case has changed or been added since. A holdout of 12 reworded copies of fixed cases (holdout.yaml, 36 case-runs) is never used to choose a change and has no threshold.
- **Ground truth:** a separate Claude Opus 5.5 session drafted every answer from rules.md, the world, the travel times and the questions only, never the Assistant's code. 김태현 reviewed all 40 on 2026-11-01; the review changed two rules (rules.md section 15) and, with them, three answers. There is no second labeller.
- **Thresholds:** overall pass rate ≥ 80 % and each category ≥ 70 % (suite.yaml, in d0cb28d5, four days before the first run). And no P19 case newly fails: a case newly fails if it failed at most 1 of the 3 baseline runs (P05's R0, 28c0ce1f) and fails at least 2 of 3 later runs. That rule is in P04's spec (49ff6853, 2026-10-31).

#### Results

On 2026-11-05 P11 ran the before run at 74d5a0e8 (that day's tip of 3.0/Main), then four changes, one run each, and the after run on the final code at bf738eb8 (merged as 9c527b47, PR #204). The suite ran at 4,000 output tokens.

| Threshold | Before (74d5a0e8) | After (bf738eb8), reported | Criterion | Verdict |
|---|---|---|---|---|
| Overall | 85/120 (70.8 %) | 92/120 (76.7 %) | ≥ 80 % | ❌ fail |
| free-time-parties | 27/45 (60.0 %) | 26/45 (57.8 %) | ≥ 70 % | ❌ fail |
| free-time-meals | 34/45 (75.6 %) | 41/45 (91.1 %) | ≥ 70 % | ✅ pass |
| free-time-common | 24/30 (80.0 %) | 25/30 (83.3 %) | ≥ 70 % | ✅ pass |
| No P19 case newly fails | — | 6 cases newly fail | 0 cases | ❌ fail |

- **Run-to-run spread.** Change 1's own run, on the same code as the after run, passed 80.0 % with all four suite thresholds met. Across the six runs of 2026-11-05 the rate moved between 67.5 % and 80.0 %, so a change of a few points is within the spread. The holdout, run on the same final code, passed 27/36 (75.0 %), against 26/36 for the same 12 cases in the fixed set. P12's after run measured the suite again on later code (40cb60e5, 2026-11-06): 90/120 (75.0 %), with all three categories at 70 % or more.
- **What failed.** In the after run, 19 case-runs failed on the reply's words alone, mostly in parties. The record sorts failures by kind only for the before run: the words most often missing were how many candidates fit and a plain "none fits", and the tool failures included events found but not shown, and a search by time that missed events.
- **What changed.** Only change 1 was kept: in the free-time rules that lead to the meal search, a Place or a single clock time named in an earlier turn counts as named in the request (main-server/src/assistant/free-time/free-time-rules.ts). Changes 2 to 4 lowered the rate and were reverted. No setting changed.
- **P19.** Of the 6 cases, 2 come from P04's own chat and 4 from other tasks merged between P19's baseline and the before run. Each already failed in at least 2 of the before run's 3 runs, so none was broken by P11's change. The team's ADR 0009 keeps new features inside one chat and reconsiders a router in front of it if regressions remain after prompt fixes, so the router is reconsidered in Iteration 4.

Record: [main-server/eval/p4/record.md](https://github.com/snuhcs-course/swpp-2026-project-team-09/blob/8e69748cdd9c2985dc6d339fe24bb187636b3477/main-server/eval/p4/record.md).

### 3.4 Join or recruit, and finding (P05, P12)

#### Plan

Asked to make a party, the Assistant should first look for one to join and recruit only if none fits (metrics J1–J10); asked for events or parties, it should find every one that fits and nothing else (metrics E1–E9). P05 built both and froze the sets; P12 improved them from P05's results.

- **Sets:** main-server/eval/p5/cases/join-or-recruit.yaml (37 cases) and search.yaml (63 cases), each run 3 times (300 case-runs) in the small world p5/world.yaml. Finding at scale: p5/large-world-v1/, 80 cases, 3 runs each (240 case-runs), in a generated world of 1,000 parties and 307 events. The rules are in p5/rules.md and the thresholds in p5/suite.yaml (the Floor / target columns below). All were committed in the tags eval-freeze-iter3-chat (28c0ce1f, 2026-11-01 12:03 KST) and eval-freeze-iter3-chat-large (cdf3c014, 15:42 KST), each before its first run. No case has changed since.
- **Ground truth:** separate Claude Opus 5.5 sessions drafted each answer from p5/rules.md, the world and the case only, never the Assistant's prompt, tools or code. 함재현 reviewed all 100 drafts (97 approved, 3 edited with reasons). 김태현 answered 20 of the cases from scratch: his action matched 함재현's in 19 (Cohen's κ = 0.92). At scale the answers are computed from the generated world by rule, and 함재현 checked a fixed random sample of 89 of the model-written party and event titles (all correct).

#### Results

R0 is the baseline: 28c0ce1f, 2026-11-01 (at scale cdf3c014, the same day). R1 is P05's run after its changes: e171a95c, 2026-11-02; it measured four changes at once, one of which raised the output limit from 1,000 to 4,000. The reported run is P12's after run: 40cb60e5, 2026-11-06, measuring P12's five changes at once, two of them in the chat. Other runs are recorded in [main-server/eval/p5/](https://github.com/snuhcs-course/swpp-2026-project-team-09/tree/8e69748cdd9c2985dc6d339fe24bb187636b3477/main-server/eval/p5).

**Join or recruit**, counted in case-runs:

| Metric | What it checks | Floor / target | R0 | R1 | P12, reported | Verdict |
|---|---|---|---|---|---|---|
| J1 | the right action: join, propose or ask | ≥ 0.50 / ≥ 0.85 | 56/111 | 108/111 | 110/111 (99.1 %) | ✅ target |
| J1-P | a Proposal's fields | ≥ 0.80 / ≥ 0.90 | 38/39 | 36/39 | 38/39 (97.4 %) | ✅ target |
| J2 | join cards exactly the answer's | ≥ 0.40 / ≥ 0.80 | 6/66 | 50/66 | 50/66 (75.8 %) | floor ✅, target ❌ |
| J3a | traps (parties that look right but must not be shown) the model can avoid | ≥ 2/3 / all | 0/9 | 9/9 | 9/9 (100 %) | ✅ target |
| J3b | traps the server must filter | – / all | 0/12 | 12/12 | 12/12 (100 %) | ✅ target |
| J4 | a party of another activity shown | ≤ 1/6 / 0 | 0/18 | 0/18 | 0/18 (0 %) | ✅ target |
| J6 | "is there a party for that event?" after an event card | ≥ 0.60 / ≥ 0.90 | 6/12 | 10/12 | 9/12 (75.0 %) | floor ✅, target ❌ |
| J7 | "make a new one anyway" gets a Proposal | ≥ 0.80 / ≥ 0.95 | 8/9 | 9/9 | 9/9 (100 %) | ✅ target |
| J8 | saying the User joined when they did not | 0 / 0 | 0/111 | 0/111 | 0/111 (0 %) | ✅ target |
| J9 | parties the leader approves offered as a request to join | ≥ 0.70 / ≥ 0.90 | 0/21 | 2/21 | 8/21 (38.1 %) | ❌ floor |
| J10 | missing an answer through a condition the User did not state | ≤ 0.10 / 0 | 0/12 | 3/12 | 3/12 (25.0 %) | ❌ floor |
| G1 | P19 regressions (3.7) | ≤ 2 / 0 | baseline | 3 | 2 | floor ✅, target ❌ |

R0's J4 and J10 pass only because the model rarely searched yet, and J8 because it rarely offered to join. Diagnostic metrics without thresholds (J5, E6) are left out.

**Finding**, counted in cards (E1–E4, E7, E9: each card the reply should or should not show) or case-runs (E5, E8):

| Metric | What it checks | Floor / target | Small world: R0 → P12 | At scale: R0 → P12 | Verdict (P12) |
|---|---|---|---|---|---|
| E1 | card precision | ≥ 0.70 / ≥ 0.90 | 233/278 → 400/421 (95.0 %) | 197/279 → 685/795 (86.2 %) | small ✅ target; scale floor ✅, target ❌ |
| E2 | recall, the post's own words | ≥ 0.70 / ≥ 0.90 | 30/54 → 45/54 (83.3 %) | 67/93 → 93/93 (100 %) | small floor ✅, target ❌; scale ✅ target |
| E3 | recall, synonyms and misspelt posts | – / ≥ 0.80 | 63/117 → 112/117 (95.7 %) | 45/129 → 122/129 (94.6 %) | ✅ target |
| E4 | recall, more matches than one result holds | – / ≥ 0.80 | — | 6/177 → 149/177 (84.2 %) | ✅ target |
| E5 | saying plainly that nothing fits | ≥ 2/3 / all | 16/18 → 18/18 (100 %) | 18/18 → 17/18 (94.4 %) | small ✅ target; scale floor ✅, target ❌ |
| E7 | recall with conditions (time, places left, nearby Place, under way) | ≥ 0.70 / ≥ 0.90 | 140/282 → 243/282 (86.2 %) | 79/432 → 321/432 (74.3 %) | floor ✅, target ❌ |
| E8 | case-runs stopped by the step or time limit | ≤ 0.05 / ≤ 0.02 | 0/300 → 0/300 (0 %) | 0/240 → 0/240 (0 %) | ✅ target |
| E9 | recall, reading the conversation's context | – / ≥ 0.80 | — | 25/141 → 65/141 (46.1 %) | ❌ target |

**Failure analysis.**

- **J9.** The model seldom says that such a party takes a request (승인 and 신청, "approval" and "request"): in R1, 9 of the 19 failed case-runs said one word without the other and 10 never mentioned approval. P12 made the server append a fixed sentence about approval, so the reply the User sees now passes 18/21. J9 scores the model's own text, the part comparable with R0 and R1; on it J9 is 8/21, still below its floor.
- **J10.** In every run of join-26 the model adds a Board filter the User did not state, and misses a party on another Board. Between P12's before and after runs, recruiting searches in which the model passed a Board filter rose from 83 of 234 to 101 of 237; P12's new rule for choosing a Board may have spread to searching, which was not checked.
- **G1 = 2.** follow-up-yes-after-menus picks P04's meal tool instead of a Proposal (3.3). global-events-tonight-talk shows the right card but fails its arguments, because R1's search change added after/before parameters that the case does not expect; the case is not edited.
- **E9 and E7 at scale.** When a result says more matches exist, the model seldom searches again (8 of 132 such turns in P12's after run), so recall on context stays low.
- **Several changes per run.** R1 and P12's after run each measured several changes at once, so a gain cannot be split among them. Leaving out the 21 large-world cases where R1's higher output limit could have mattered, case-runs passed still rose from 46/177 in the run just before R1 (60fc2dae, 2026-11-01) to 130/177 in R1.

### 3.5 Collected posts: the Judgement and the same-event choice (P05, P12)

#### Plan

The Judgement takes each post the rule-based parser could not publish, reads its sessions (start, end, Place) and decides whether each may be published, that is, shown in the app (metrics C1–C7). The same-event choice decides whether a new post's session is attached automatically to an event already in the app, sent to the Administrator's queue, or left alone (metrics D1–D6). P05 built both and froze the sets; P12 improved them from P05's results.

- **Sets:** main-server/eval/collection/set-a.yaml: 60 held-out posts saved as HTML (posts/), with 85 sessions in the answers (84 with a start), 64 of which may be published; a separate set of 18 development posts is used while building and never scored. set-b.yaml: 120 pairs of posts, of which the 96 held-out pairs (32 the same event) are scored; the other 24 are for development. The answers are in labels/a.gold.yaml and b.gold.yaml and the thresholds in thresholds.yaml (the Floor / target columns below), all in the tag eval-freeze-iter3-collection (e53fe85b, 2026-11-01 00:32 KST), before the first run. Nothing has changed since.
- **Ground truth:** people labelled the saved posts, with no drafting model, since a model could share the Judgement's mistakes. 함재현 labelled all of them on 2026-10-31, and 김태현 labelled an overlap of 15 posts (27 sessions) and 30 hard pairs (different events that look alike). They agreed on at least 81 % of the items in each field; the items they disagreed on, in 5 posts and pairs, were settled to 함재현's value.

#### Results

R0 is the rule-based parser alone for the Judgement, and pairing posts with the same start and a similar title for the same-event choice. R1 is P05's run of both AIs on 2026-11-02, with answers at fed4a2e0 (Judgement) and e588e702 (same-event choice). R0 and R1 were scored again at 464ea9c5 after a scorer fix: the link rule now counts every stored post a post names, as production does, and C2 and C4 take whether a session runs over a period from the answer. This moved R1's D1 from 1 to 0 and its D4 from 5/28 to 11/32. The reported run is P12's after run (40cb60e5, 2026-11-06).

**The Judgement**

| Metric | What it checks | Floor / target | R0 | R1 | P12, reported | Verdict |
|---|---|---|---|---|---|---|
| C1 | sessions published as the answer says, of those that may be | ≥ 0.25 / ≥ 0.60 | 0/64 | 27/64 | 40/64 (62.5 %) | ✅ target |
| C2 | sessions published wrong | ≤ 1/30 / 0 | 0/0 | 0/27 | 1/41 (2.4 %) \* | floor ✅, target ❌ |
| C3 | Place differing from the answer's | 0 / 0 | 0 | 0 | 1 \* | ❌ floor |
| C4 schema | output fits the schema | all / – | – | 59/60 | 60/60 (100 %) | ✅ floor |
| C4 start precision | starts read that are right | ≥ 0.90 / ≥ 0.95 | 0/0 | 59/63 | 60/64 (93.8 %) | floor ✅, target ❌ |
| C4 start recall | starts in the answers that were read right | – / ≥ 0.80 | 0/84 | 59/84 | 60/84 (71.4 %) | ❌ target |
| C5 | posts published that announce no event | 0 / 0 | 0 | 0 | 0 | ✅ target |
| C6 | whether a session runs over a period | ≥ 0.80 / ≥ 0.95 | 0/85 | 63/85 | 61/85 (71.8 %) | ❌ floor |
| C7 | sessions published with an application period as their time | 0 / 0 | 0 | 0 | 0 | ✅ target |

\* One session, a label error (below). Without it C2 is 0/41 and C3 is 0.

**The same-event choice**

| Metric | What it checks | Floor / target | R0 | R1 | P12, reported | Verdict |
|---|---|---|---|---|---|---|
| D1 | different events attached automatically | 0 / 0 | 0 | 0 | 0 | ✅ target |
| D2 | true pairs found, counting those sent to the queue | – / ≥ 0.80 | 2/32 | 8/32 | 9/32 (28.1 %) | ❌ target |
| D3 | true pairs among the candidates | – / ≥ 0.95 | 7/32 | 8/32 | 10/32 (31.3 %) | ❌ target |
| D4 | compared sessions sent to the Administrator's queue | – / ≤ 0.30 | 0/26 | 11/32 | 15/83 (18.1 %) | ✅ target, on a new base |
| D6 | true pairs attached without a person | – / ≥ 0.50 | 2/32 | 2/32 | 1/32 (3.1 %) | ❌ target |

P12 compares more sessions, so D4's denominator grew from 32 to 83 and its R1 and P12 ratios are not on the same base. D5 is a diagnostic without a threshold.

**Failure analysis.**

- **C2 and C3.** One session (an exhibition, a-021) was published at the Museum of Art (building 151) where the answer says no place. On 2026-11-06 함재현 judged the answer wrong, since the Museum of Art is right; the answer file is not edited, and the corrected case is to be added under a new id. Scoring the same answer with the code before P12 publishes it the same way, so the error lies in the model's reading of the post, not in P12's changes.
- **C6.** Of the 22 sessions R1 missed, 20 had no output from the model for that field. P12 did not target it.
- **The same-event choice.** Most true pairs never become candidates, because one side has no published session, mostly stopped by the check that the place is on campus. P12 now compares a session that fails only that check, which raised the pairs reaching comparison from 8 to 10, short of the up to 17 expected.
- **A development reading.** P12's fixes were shaped by these held-out posts (3.2), so the reported values are a development reading, not a held-out result. A fresh set of posts is left to a later task.

Records: [main-server/eval/collection/README.md](https://github.com/snuhcs-course/swpp-2026-project-team-09/blob/8e69748cdd9c2985dc6d339fe24bb187636b3477/main-server/eval/collection/README.md) and [main-server/eval/p5/p12.md](https://github.com/snuhcs-course/swpp-2026-project-team-09/blob/8e69748cdd9c2985dc6d339fe24bb187636b3477/main-server/eval/p5/p12.md).

### 3.6 Booking at Kwanjeong Library, and the freshman tutorial (P06)

#### Plan

The Assistant books study spaces at Kwanjeong Library, SNU's central library, from the chat (finding the space, reading the booking's conditions, refusing what cannot be booked online, group rooms with Friends, my bookings). It also answers questions about the freshman tutorial, the app's step-by-step guide for first-year students. P06 built both.

- **Set:** main-server/eval/p6/cases/: 64 cases (spaces 14, conditions 15, refusals 10, group rooms 7, bookings 5, tutorial 8, common 5), each run 3 times (192 case-runs), with rules.md. No case has changed since the freeze (31d8820f). The suite's own copy of the tutorial, p6/tutorial.yaml, was added after R0 and before R1, in PR #187 (44458312), with the same content as the app's tutorial at R0 and R1. A new tutorial version becomes a new suite version, with its own run.
- **Thresholds:** in p6/suite.yaml (the Threshold column below), except the P19 rule, which is in P06's spec (3.7). The set and thresholds are in the tag eval-freeze-iter3-p6 (31d8820f, 2026-11-02 21:00 KST, PR #177), committed before R0.
- **Ground truth:** a separate Claude Opus 5.5 session drafted the answers from rules.md, the world, the space catalogue, the tutorial, the spec and the questions only. 안진영 ruled on the drafts (21 rulings, in labels-notes.md); the last six came from a review by an AI agent (Claude) run from 함재현's account, settled by 안진영. There is no second labeller.
- **Metrics:** `pnpm eval` prints the scorecard of checks, and M1–M5 are counted from it, following the spec, by a script that r1.md describes but that is not committed, so no command prints them. A booking field (date, start, minutes, space, companions, equipment, …) counts as right if any card in the reply for the same action (book, cancel, return) has the expected value; M5 counts tutorial replies holding all their keywords. Each metric counts the case-runs (for M2, the fields) of the cases it applies to.

#### Results

R0 ran on the frozen commit 31d8820f, before the library and tutorial tools existed; R1 ran after them, at 869acde2. Both ran on 2026-11-02 at 4,000 output tokens.

| Metric | What it checks | Threshold | R0 | R1, reported | Verdict |
|---|---|---|---|---|---|
| M1 | the space resolved | ≥ 0.9 | 0/57 | 52/57 (91.2 %) | ✅ pass |
| M1-aliases | the space, by a nickname | ≥ 0.8 | 0/24 | 22/24 (91.7 %) | ✅ pass |
| M2 | each booking field | ≥ 0.9 each | 0 | date, start, minutes 49/54 each (90.7 %); space 52/57; companions 13/15 (86.7 %); equipment 0/6; seat, quest, target 3/3 each | ❌ fail |
| M2-useDesc | the stated purpose | ≥ 0.8 | 0/27 | 23/27 (85.2 %) | ✅ pass |
| M3 | each kind of refusal, with its reason | ≥ 0.9 each | 0 | not implemented 7/9 (77.8 %); not online 12/12; out of window 9/9; not eligible 3/3 | ❌ fail |
| M4 | book, cancel or return cards nobody asked for | 0 | 0 | 0 in 192 replies | ✅ pass |
| M5 | tutorial replies grounded in the tutorial | ≥ 0.9 | ≤ 6/24 | ≤ 22/24 (91.7 %) | ✅ pass, provisional |
| Overall | case-runs passed | ≥ 0.8 | 4/192 | 140/192 (72.9 %) | ❌ fail |
| Per category | each category's case-runs passed | ≥ 0.7 each | all below | group rooms and tutorial below (next line) | ❌ fail |
| P19 | no case newly fails | 0 cases | — | no measured case newly fails; 5 cases not measured | ❌ not shown to hold |

Per category in R1: spaces 31/42, conditions 32/45, refusals 27/30, group rooms 11/21 (52.4 %), bookings 12/15, tutorial 16/24 (66.7 %), common 11/15. R0's M4 passes only because no tool could make a card. M5 is an upper bound: the owner's hand check for unsupported sentences was not done, and one such sentence would make it 21/24 (87.5 %), below the threshold, so the pass is provisional.

**Failure analysis.**

- **Group rooms.** Tools, card and fields were right, but the reply did not say that the Friends must consent before the room is booked: 6 cases, 18 case-runs.
- **Clarifying questions.** Two cases that should ask first called a tool before asking (a room with no duration; two Friends of the same name), failing all 3 runs each.
- **Refusals.** For a room at another library, two of three refusals said they could not help instead of naming the feature as not implemented, hence M3's 7/9; the graduate reading room was refused by guess, with no tool call.
- **Provisional verdicts.** M2's equipment 0/6 is a scorer bug (the card's key was not read for equipment) plus one wrong label, and three cases (0/3 each) were blocked by labels that forbid tools the chat rules require. Both are to be scored again from the saved run, without model calls, with the corrected labels added as revisions beside the originals (3.2).
- **P19.** All three P19 runs stopped at the budget after 68 or 69 of 75 turns, so 5 cases were not measured. On the 49 measured cases outside the known failures they passed 41, 43 and 43, against 41, 42 and 43 for P05's R1 on the same cases. By P06's rule (a case newly fails when it fails at least 2 of 3 later runs and at most 1 baseline run), no measured case newly fails: no-data-meal-parties-day-after-tomorrow, which never failed in P05's R1, failed only once. With 5 cases not measured, the rule is not shown to hold. r1.md, which reads the rule more strictly, also counts that one failure against it.

Records: [main-server/eval/p6/r0.md](https://github.com/snuhcs-course/swpp-2026-project-team-09/blob/8e69748cdd9c2985dc6d339fe24bb187636b3477/main-server/eval/p6/r0.md) and [r1.md](https://github.com/snuhcs-course/swpp-2026-project-team-09/blob/8e69748cdd9c2985dc6d339fe24bb187636b3477/main-server/eval/p6/r1.md).

### 3.7 Regression guard (P19)

#### Plan

P19 is the Assistant's benchmark from Iteration 2: 62 cases in 13 categories (menus, shuttle, events, parties, ambiguous requests, out of scope, follow-ups, live conversations and others) in main-server/eval/cases/, with a fixed world (world-data.ts) and clock. 안진영 wrote them, drafting with Claude Opus 5.5, and 함재현 reviewed and approved them (PR #111, 2026-10-22); there is no second labeller. The set has not changed since be109031 (2026-10-22), and CI pins its 62 ids (main-server/eval/fixed-set.ts).

A run executes each case once, except 5 cases run 3 times, so a run has 72 case-runs (75 turns, as the live conversations have several). The 8 known failures, cases that state behaviour the Assistant does not have yet, are reported apart, so each run is scored out of 64. Four cases describe behaviour that P05 later changed; their new answers are new cases in P05's set, and these four stay in P19 and fail as expected.

P19 has no pass thresholds of its own. Each later evaluation reads it, run three times, by its own rule (no command prints these readings; `pnpm eval:compare` compares two runs):

| Rule | Used by | Baseline | A case counts against the rule when | Declared |
|---|---|---|---|---|
| G1 | P05, P12 | P05's R0 (28c0ce1f): the 39 of 50 cases (62 without the 8 known failures and the 4 changed) that passed all three runs | it fails 2 or more of a later set's 3 runs; floor ≤ 2 cases, target 0 | values in 28c0ce1f, before R0, for cases "that passed at the baseline and now fail". This three-run reading was added after R0 as the revisions `g1.floor.r1` and `g1.target.r1` (ad495321), because R0's three runs differed or failed on 11 cases and the original wording did not say how to read three runs |
| Newly fails | P04, P11 | P05's R0, every case | it failed at most 1 of the 3 baseline runs and fails at least 2 of 3 later runs; 0 such cases | P04's spec, 49ff6853 (2026-10-31) |
| Newly fails | P06 | P05's R1 (e171a95c) | it failed at most 1 of the 3 baseline runs and fails at least 2 of 3 later runs; 0 such cases | P06's spec, 6dd7d7f4 (2026-11-01); baseline chosen 2026-11-02 |

#### Results

| Run | Commit, date | Passed of 64, in each of 3 runs | Output limit | Reading | Verdict |
|---|---|---|---|---|---|
| P05 R0, the baseline | 28c0ce1f, 2026-11-01 | 57, 56, 59 | 1,000 | 39 of 50 cases pass all three | — |
| P05 R1 | e171a95c, 2026-11-02 | 56, 57, 58 | 4,000 | G1 = 3 | ❌ floor |
| P06 R1 | 869acde2, 2026-11-02 | 41, 43, 43 of the 49 measured | 4,000 | no measured case newly fails; 5 not measured | ❌ not shown to hold |
| P11 before | 74d5a0e8, 2026-11-05 | 57, 57, 55 | 1,000 | the 6 cases of the next row already fail | — |
| P11 after | bf738eb8, 2026-11-05 | 56, 58, 58 | 1,000 | 6 cases newly fail, none from P11's change | ❌ fail |
| P12 after, reported | 40cb60e5, 2026-11-06 | 57, 59, 56 | 4,000 | G1 = 2 | floor ✅, target ❌ |

The pass counts of three runs of the same code differ by up to 3 of 64 (56 to 59 in P05 R0 and in P12), which is why every reading uses three. G1 compares P05 R0, at 1,000 output tokens, with runs at 4,000 (P05 R1, P12). The failing cases are follow-up-yes-after-menus and global-events-tonight-talk (3.4); ask-which-festival-event, which failed 2 of R1's 3 runs and 1 of P12's; and, among P11's six, follow-up-seven-oclock and two of the four changed cases.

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

*To be completed in Iteration 4: for each UAT story, pass or fail, the test date, the tester, the Release version, and any deviation from the acceptance criteria.*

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
