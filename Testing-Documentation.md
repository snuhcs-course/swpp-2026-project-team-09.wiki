# SNU Now: Testing Documentation

**Team 9, Bonnie and Claude:** 김태현 · 안진영 · 윤유상 · 함재현

**Version:** 2.0 (Iteration 2) · **Last updated:** 2026-10-23

This page is the team's testing strategy and its results. It is kept separate from the [Design Documentation](https://github.com/snuhcs-course/swpp-2026-project-team-09/wiki/Design-Documentation). Each testing activity has a **Plan** (what is tested, how, by whom, and to what standard) and **Results** (what was measured, against the plan). Plans are commitments: a submitted goal is never rewritten. A revised or added goal sits next to the original, and its reason is given in that iteration's Results.

| Section | First required | Status |
|---|---|---|
| [1. Test Responsibility & Schedule](#1-test-responsibility--schedule) | Iteration 2 | Plan in effect |
| [2. Unit & Integration Testing](#2-unit--integration-testing) | Iteration 2 | Plan and Iteration 2 results |
| [3. AI Module Testing](#3-ai-module-testing) | Iteration 3 | To be completed in Iteration 3 |
| [4. Acceptance Testing](#4-acceptance-testing) | Iteration 3 (plan), Iteration 4 (results) | Plan in Iteration 3, results in Iteration 4 |
| [5. Alpha & Beta Testing](#5-alpha--beta-testing) | Iteration 5 | To be completed in Iteration 5 |
| [6. Heuristic Evaluation](#6-heuristic-evaluation) | Iteration 3 | Iteration 3 results; fixes in Iteration 4 |

## 1. Test Responsibility & Schedule

### Who

SNU Now is a client–server system: one mobile app, an admin site and four servers ([Design Documentation](https://github.com/snuhcs-course/swpp-2026-project-team-09/wiki/Design-Documentation), section 2). One of them, match-server, serves only AI matching, which is frozen in Iteration 2: it keeps running in every deployment and its tests still run in CI, but it gets no new work. It keeps its owner and targets while it is kept frozen. Each component has an owner who keeps its tests healthy and reviews test changes in it.

| Component | What its tests cover | Owner |
|---|---|---|
| main-server (NestJS) | REST API, auth, parties and active parties, Quests, Friends, location sharing, timetable, menus, shuttle, Global Events, the AI Assistant | 윤유상 (the Assistant module: 함재현) |
| match-server | matching rounds and placement | 윤유상 |
| socket-server | live signals and positions over Socket.IO | 윤유상 |
| worker-server | Collections: menus, events, shuttle | 윤유상 |
| admin (Next.js) | the admin site's pages and its server calls | 김태현 |
| mobile (Expo / React Native) | screens, features, the API client, the map, on-device timetable OCR; the device runs (Maestro on the Android emulator) | 안진영, 함재현 |
| flow-tests | end-to-end flows across the four running servers, and the admin site in a browser | 김태현 |
| infra (deploy and release scripts, k8s manifests, Terraform) | the Dev Server's deploy, Releases, Production on EKS | 김태현 |
| AI evaluation (`main-server/eval/`, from Iteration 3) | the Assistant's benchmark | 안진영 |

**Policy for new code.**

- The author of a change writes its tests and submits them **in the same pull request**. A feature PR without tests for its new behaviour is sent back in review.
- A bug fix comes with a test that fails before the fix and passes after it.
- A test's expected values come from a source independent of the code, such as a user story, a ticket's criteria, or recorded real data, never from what the code returns.
- No test is deleted, skipped, or weakened to make a change pass. A PR that skips or removes a test says why.
- Every PR to the main line (`2.0/Main` in Iteration 2) gets a review by another member before it is merged. The reviewer checks the tests as well as the code.
- Code written with an AI agent follows the same rules; the PR says how it was tested.

### When

| When | What runs | Where |
|---|---|---|
| Every push to any branch, so every PR | per component: `pnpm lint`, `pnpm format:check`, `pnpm typecheck`, `pnpm test` (main-server, match-server, socket-server, worker-server, admin, mobile, flow-tests; mobile's tests run in a separate job, `mobile-tests`, split across four runners); `deploy-scripts` and `release-script` (shellcheck and bats); `terraform` (fmt, validate); `manifests` | GitHub Actions, [`.github/workflows/ci.yml`](https://github.com/snuhcs-course/swpp-2026-project-team-09/blob/2.0/Main/.github/workflows/ci.yml) |
| Before a merge to the main line | every CI job of the PR's head commit green, and an approving review | GitHub ruleset (see below) |
| Before a deploy | the Dev Server deploys the `development` branch only after the CI jobs of main-server, match-server, socket-server, worker-server and flow-tests pass on its latest commit; a Production Release waits for every CI job of its commit | `infra/deploy`, `.github/workflows/release.yml` |
| End of each iteration | the full measurement: each component's coverage (`pnpm test:cov`), flow-tests' `pnpm test` and `pnpm test:admin-ui`, and mobile's device runs (`pnpm build:mock-apk`, then `pnpm test:device` on the Android emulator); recorded in 2.2 | by hand, with the commands under "[Reproducible commands](#reproducible-commands)" in 2.1 |
| Manually, from Iteration 3 | the AI Assistant's benchmark (`pnpm eval`), which calls the real model and costs credit | `main-server/eval/` |

The admin-site browser run (`pnpm test:admin-ui`) and the device runs need a browser or an Android emulator and are not part of CI. They run at the end of each iteration, with the coverage measurement.

**Tests that must pass before a merge:** all CI jobs in the first row above. A ruleset on `2.0/Main` enforces this, with an approving review. A job that fails for a reason outside the code (for example a runner timing out while downloading pnpm) is re-run, and the PR is merged only once it is green.

## 2. Unit & Integration Testing

### 2.1 Plan

#### Test levels

The levels follow the team's architecture decision record [ADR 0007](https://github.com/snuhcs-course/swpp-2026-project-team-09/blob/3cc027d4709b24f1ddb63e4d80c777c5931a00cf/docs/adr/0007-test-levels-by-what-a-test-starts.md), "A test's level follows what it starts, and its file name says the level". A test's level is in its file name: `.unit.test.ts(x)`, `.integration.test.ts(x)` or `.e2e.test.ts`. A Maestro flow's level is its folder, `mobile/maestro/integration/` or `mobile/maestro/e2e/` (at `3cc027d4` every flow is in `integration/`). Anyone adding a test can file it at the right level by checking what it starts.

| Level | Meaning in this project (ADR 0007) | Where (at commit `3cc027d4`) |
|---|---|---|
| Unit | A unit test calls one module of ours, a function, class, hook or component, directly. It does no I/O and starts none of our runtimes. | main-server, match-server, socket-server, worker-server: `test/*.unit.test.ts`; admin: `__tests__/*.unit.test.ts`; mobile: `__tests__/**/*.unit.test.ts(x)`; tooling, counted apart: the AI benchmark's scorer, `main-server/test/eval-*` |
| Integration | An integration test joins two or more of our layers, or crosses a real boundary. The app on an emulator against its own mock data is an integration test. | main-server, match-server, socket-server, worker-server: `test/*.integration.test.ts`; admin, mobile: `__tests__/**/*.integration.test.ts(x)`; mobile's device runs: `mobile/maestro/integration/`; tooling, counted apart: `main-server/test/eval-*` and flow-tests' harness self-test, `flow-tests/test/stack.integration.test.ts` |
| End-to-end | An end-to-end test drives the whole system from outside, as a User or an Administrator would. | flow-tests: `test/**/*.e2e.test.ts` |

"Tooling" tests check the test tooling (the AI benchmark's scorer, the flow-tests harness), not the product. They run with the product's tests but are counted apart from them.

The servers are tested mostly at the integration level on purpose. Their rules live in queries, transactions and Redis expiries, which a unit test with a mocked repository would not exercise. Their integration tests start the server in-process (with a shared test helper, `startApp`) and drive it through its HTTP API or socket, against **real** containers where the server uses them: PostgreSQL and Redis for main-server, PostgreSQL for match-server, Redis for socket-server. worker-server uses neither and reads saved pages of its sources. Only what is outside the system is stubbed: the Kakao and Google APIs, the AI model, and the other servers. Pure logic, such as each server's settings schema, has unit tests beside them.

#### Frameworks

| Component | Test framework | Mocks, fakes and test data | Coverage tool |
|---|---|---|---|
| main-server | Vitest 4.1.11 | Testcontainers 12 (PostgreSQL built from `infra/postgres/Dockerfile`, `redis:8`); supertest; `ScriptedModel` on the AI SDK's `MockLanguageModelV4` in place of the model; `MatchServerStub`, `KakaoStub`; `vi.spyOn` on the clock | @vitest/coverage-v8 |
| match-server | Vitest 4.1.11 | Testcontainers (PostgreSQL); supertest; `MainServerStub` | @vitest/coverage-v8 |
| socket-server | Vitest 4.1.11 | Testcontainers (Redis); socket.io-client; supertest | @vitest/coverage-v8 |
| worker-server | Vitest 4.1.11 | saved HTML/JSON pages of the sources (`test/pages/`); supertest; `MainServerStub`; fake timers | @vitest/coverage-v8 |
| admin | Vitest 4.1.11 (jsdom pages; a built-site project over real HTTP) | Testing Library (React); `FakeMainServer`; fake Google sign-in; fake Kakao maps | @vitest/coverage-v8 |
| mobile | Jest 29.7.0 with jest-expo 57 | Testing Library (React Native); `jest.mock` for native modules (location, secure store, maps, ML Kit OCR, image picker), socket.io-client and Google sign-in; the in-app mock API (`src/api/mock`); fake timers; saved OCR outputs of reference screenshots | Jest coverage, Istanbul (`coverageProvider: 'babel'`) |
| mobile, device runs (`pnpm test:device`) | Maestro 2.11.0 on the Android emulator 37.1.11.0 (AVD `Medium_Phone`, API 36, `arm64-v8a`) | the mock APK (`pnpm build:mock-apk`): the app answers from its own mock data and reaches no server | not measured |
| flow-tests (`pnpm test`) | Vitest 4.1.11, one file at a time | none: the real stack in Docker Compose, with stand-ins for every outside source | not measured |
| flow-tests, admin site in a browser (`pnpm test:admin-ui`) | Vitest 4.1.11 with Playwright 1.64.1, Chromium 156.0.8078.4 | none: the admin site in a browser against the flow stack | not measured |
| infra | bats 1.14.0 (CI on Ubuntu: 1.13.0); `infra/production/k8s/test/targets.sh` for the k8s manifests (kubectl v1.36.3, jq 1.7.1, rsync) | shell fakes for apt-get, git, systemctl, gh, docker | not measured |

The servers and admin use V8 coverage; mobile uses Istanbul. The two tools find branches differently, so a server's branch figure and mobile's are not comparable.

#### Coverage goals

Targets are set per component, by how much of it is logic. Every goal is judged on the whole suite, `pnpm test:cov` in the component's folder, which runs the unit and integration tests together. Every goal below was set before the Iteration 2 run in 2.2, last in commit [`e72cc650`](https://github.com/snuhcs-course/swpp-2026-project-team-09/commit/e72cc6505216810fecd42b4de629ee84f2cafaeb) on 2026-10-23. From Iteration 3 on, a goal that changes keeps the original next to it, with the reason in that iteration's Results.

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

Why the targets differ: main-server holds the rules every client relies on, so its targets are the highest. The supporting servers are thinner glue around tested logic. On the clients, logic is held higher than screens, and mobile overall sits between the two because it mixes logic, screens and wrappers of native modules that only run on a phone. Of the clients, only admin has a branch target: its rules are in its branches (refusals, states), while most of mobile's branches are rendering states.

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
- **Counted although low on purpose** (kept in, so the numbers are honest): process entry points (`main.ts`, seed and demo scripts), the in-app mock API, and wrappers around native modules that only run on a phone. The entry points and the mock API are also reported as file sets of their own, with no target (see [Coverage goals](#coverage-goals)).
- **File sets:** after each coverage run, `scripts/coverage-by-file-set.ts` reads the package's `coverage/coverage-summary.json` and prints the figures of each file set above. A set's figure sums covered and total over its files, then takes the percentage; it is not an average of the files' percentages. Per-folder figures are in the coverage report screenshots in 2.2 ([Supporting evidence](#supporting-evidence)); per-file figures are on [Testing Documentation – Iteration 2 Coverage Details](https://github.com/snuhcs-course/swpp-2026-project-team-09/wiki/Testing-Documentation-%E2%80%93-Iteration-2-Coverage-Details).
- **Timed checks under coverage:** the timetable OCR's timed checks skip themselves when coverage instruments the code, because instrumentation slows the code they time. They run in CI's `pnpm test`, which has no coverage.
- **Isolation:** databases and Redis are fresh containers per test run (Testcontainers), and each test file creates its own data. Outside services are stubs or saved pages. The clock is fixed where times matter. The AI model is a scripted stand-in, so no test calls OpenRouter, the model service the AI Assistant uses outside tests.
- **Isolation of the device runs:** the device runs install the mock APK. The app answers from its own mock data and reaches no server.

#### Test strength beyond coverage

Coverage shows which code the tests run, not whether they would notice it going wrong. Two rules address this.

- **Break checks.** A test that guards a rule is checked by removing the rule in a working copy: the test must fail on its own assertion. This is mutation testing by hand, on the rules where a fault would go unnoticed, such as token checks and matching rounds. A break no test catches gets a new test, unless it changes no behaviour. Each check is recorded in its ticket.
- **Waiting on state.** A test that waits for the system polls for the state it needs within a bound; it never sleeps for a guessed time. A test that passes and fails on the same code is fixed, not re-run until green.

#### Reproducible commands

The figures in 2.2 come from the commands below, each run once, in this order. Another developer can copy-paste them and get the same reports, apart from timings and one line in match-server: `src/matching/round.service.ts` line 72, the round timer's error handler, runs only when a round the timer started fails during the tests, so match-server's figures can differ by that line between runs. Every target is met either way.

**Required environment, as measured on 2026-10-23.** Install these once, by hand, before the blocks. mobile/README.md gives the Android and Maestro steps, under [Build the app for Android](https://github.com/snuhcs-course/swpp-2026-project-team-09/blob/3cc027d4709b24f1ddb63e4d80c777c5931a00cf/mobile/README.md#build-the-app-for-android) and [Device runs](https://github.com/snuhcs-course/swpp-2026-project-team-09/blob/3cc027d4709b24f1ddb63e4d80c777c5931a00cf/mobile/README.md#device-runs).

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
# The measured commit. A fresh clone checks out main, where .nvmrc says 24 and
# test:admin-ui, build:mock-apk and test:device do not exist yet.
git clone https://github.com/snuhcs-course/swpp-2026-project-team-09.git
cd swpp-2026-project-team-09
git checkout --detach 3cc027d4709b24f1ddb63e4d80c777c5931a00cf   # on 2.0/Main: the squash merge of PR #124
nvm install      # reads .nvmrc
nvm use
node --version   # v24.14.0
pnpm --version   # 12.6.0; otherwise type npx pnpm@12.6.0 for pnpm below
docker version   # Docker Desktop, running
export ANDROID_HOME=$HOME/Library/Android/sdk
export PATH=$PATH:$ANDROID_HOME/platform-tools:$ANDROID_HOME/emulator
JAVA_HOME=$(brew --prefix openjdk@17)/libexec/openjdk.jdk/Contents/Home ~/.maestro/bin/maestro --version   # 2.11.0
```

Install, once:

```
for p in admin flow-tests main-server match-server mobile socket-server worker-server; do (cd "$p" && pnpm install --frozen-lockfile); done
(cd flow-tests && pnpm exec playwright install chromium)   # Chromium for test:admin-ui, once
cp mobile/.env.example mobile/.env && sed -i '' "s|^KAKAO_NATIVE_APP_KEY=.*|KAKAO_NATIVE_APP_KEY=$KAKAO_NATIVE_APP_KEY|" mobile/.env
```

Coverage, in the order of the Iteration 2 run, each followed by its file-set table:

```
for p in main-server match-server socket-server worker-server admin mobile; do
  (cd "$p" && pnpm test:cov && node ../scripts/coverage-by-file-set.ts coverage/coverage-summary.json)
done
```

flow-tests, then the device runs on the Android emulator:

```
(cd flow-tests && pnpm test)
(cd flow-tests && pnpm test:admin-ui)
(cd mobile && pnpm build:mock-apk)   # stops while KAKAO_NATIVE_APP_KEY is empty in mobile/.env
$ANDROID_HOME/emulator/emulator -avd Medium_Phone -no-snapshot-load -no-audio &
until [ "$(adb shell getprop sys.boot_completed | tr -d '\r')" = 1 ]; do sleep 2; done
# test:device stops unless exactly one device is connected, arm64-v8a on API 36, and Maestro is 2.11.0.
(cd mobile && pnpm test:device)   # exits 1 at 3cc027d4: M2 on a cold start fails (see 2.2); M1 and M2 on a warm start pass
adb emu kill
```

Infra, beside the coverage measurement:

```
bats --recursive infra/deploy .github/release   # exits 1 on macOS: 8 of release.bats's 13 tests need GNU bash and date; CI on Ubuntu passes all 40
infra/production/k8s/test/targets.sh
```

- **What each command gives.** In each component, `pnpm test` runs its tests without coverage, as CI does. `pnpm test:cov` runs the whole suite; its coverage settings (provider, files counted, reporters) are in each package's own test config, so no coverage flags are typed.
- **Reports.** Each coverage run prints a text summary and writes its report to `coverage/` in its package (`index.html`, `coverage-summary.json`, `lcov.info`); the next run writes over it, so the file-set table is printed after each run, before the next one. `pnpm test:admin-ui` writes `flow-tests/admin-ui-results/junit.xml`. `pnpm test:device` writes `mobile/device-results/<date>T<time>-<commit>/report.xml` and Maestro's screenshots. Its `logs/` folder holds the logcat, which contains the Kakao key: share the report and the screenshots, not the logs.
- **Without the key**, `build:mock-apk` stops with "KAKAO\_NATIVE\_APP\_KEY is not set in mobile/.env", and `test:device` then stops with "no APK at …: run pnpm build:mock-apk first".

### 2.2 Results

#### Iteration 2: summary

- **Date:** 2026-10-23, 17:11–17:42 KST
- **Commit:**  [`3cc027d4`](https://github.com/snuhcs-course/swpp-2026-project-team-09/commit/3cc027d4709b24f1ddb63e4d80c777c5931a00cf) on `2.0/Main`, the squash merge of [PR #124](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/124) (merged 16:23 KST, before the run). The pull request's last head, `ada9ebcd`, has the same tree.
- **Machine:** MacBook Air, Apple M2, macOS 26.6.2; Node 24.14.0, pnpm 12.6.0
- **Commands:** those in 2.1, [Reproducible commands](#reproducible-commands), each run once
- **CI at the same commit:** run [39917404454](https://github.com/snuhcs-course/swpp-2026-project-team-09/actions/runs/39917404454) passed.
- **After the run:** six pull requests that change only `mobile/` were merged into `2.0/Main`: [#118](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/118), [#119](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/119), [#120](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/120), [#121](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/121), [#122](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/122), and [#125](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/125). The figures on this page do not include them. CI run [39965986490](https://github.com/snuhcs-course/swpp-2026-project-team-09/actions/runs/39965986490) passed at `2.0/Main`'s final commit, [`6d1f6a2f`](https://github.com/snuhcs-course/swpp-2026-project-team-09/commit/6d1f6a2fa24f96efa706963f71a1709e205d9a5e).

**Outcome:** every coverage target is met on the whole suite, and flow-tests and the end-to-end journeys pass. One goal is not met: device run M2 on a cold start (a product defect). Infra's tests, CI jobs with no coverage goal, pass 40 of 40 in CI at the same commit; on the Mac 8 of the 40 bats tests fail because macOS's bash and `date` lack features they use. Coverage per file and per test file: [Testing Documentation – Iteration 2 Coverage Details](https://github.com/snuhcs-course/swpp-2026-project-team-09/wiki/Testing-Documentation-%E2%80%93-Iteration-2-Coverage-Details).

Actual is the whole suite (`pnpm test:cov`: unit and integration tests together), and every target is judged on it. Unit-only figures, which have no target, are on the [Coverage Details page](https://github.com/snuhcs-course/swpp-2026-project-team-09/wiki/Testing-Documentation-%E2%80%93-Iteration-2-Coverage-Details). The last column names the subsection of [Supporting evidence](#supporting-evidence) that holds each tool's own report. Every row is from the run above: 2026-10-23, commit `3cc027d4`.

| Component | Frameworks | Target | Actual: statements / branches / functions / lines | Tests (files) | Passed / failed / skipped | Command / report |
|---|---|---|---|---|---|---|
| main-server | Vitest 4.1.11, Testcontainers, supertest, coverage-v8 | lines 90 %, branches 80 % | 95.95 / **89.63** / 98.06 / **95.81 %** ✅ | 1598 (120); AI benchmark tests 173 (10) apart | 1598 / 0 / 0; benchmark 173 / 0 / 0 | `pnpm test:cov` in `main-server/`; Evidence: [main-server](#main-server) |
| match-server | Vitest 4.1.11, Testcontainers, supertest, coverage-v8 | lines 85 %, branches 75 % | 95.66 / **84.72** / 95.94 / **95.79 %** ✅ | 99 (14) | 99 / 0 / 0 | `pnpm test:cov` in `match-server/`; Evidence: [match-server](#match-server) |
| socket-server | Vitest 4.1.11, Testcontainers, supertest, coverage-v8 | lines 85 %, branches 75 % | 90.00 / **79.31** / 96.66 / **89.77 %** ✅ | 56 (8) | 56 / 0 / 0 | `pnpm test:cov` in `socket-server/`; Evidence: [socket-server](#socket-server) |
| worker-server | Vitest 4.1.11, supertest, coverage-v8 | lines 85 %, branches 75 % | 93.84 / **87.40** / 96.80 / **93.84 %** ✅ | 148 (13) | 148 / 0 / 0 | `pnpm test:cov` in `worker-server/`; Evidence: [worker-server](#worker-server) |
| admin | Vitest 4.1.11, Testing Library, coverage-v8 | lines 70 %, branches 70 % | 73.03 / **74.88** / 81.41 / **71.93 %** ✅ | 150 (18) | 150 / 0 / 0 | `pnpm test:cov` in `admin/`; Evidence: [admin](#admin) |
| mobile, logic (`src/api`, `src/features`) | Jest 29.7.0, jest-expo, Testing Library, Istanbul (`coverageProvider: 'babel'`) | lines 80 % | 94.20 / 85.06 / 94.12 / **94.39 %** ✅ | in mobile overall | in mobile overall | `pnpm test:cov` in `mobile/`; Evidence: [mobile (Jest)](#mobile-jest), coverage report; file sets in [File-set goals](#file-set-goals) |
| mobile, UI (`src/screens`, `src/design-system`) | Jest 29.7.0, jest-expo, Testing Library, Istanbul (`coverageProvider: 'babel'`) | lines 60 % | 95.08 / 88.32 / 94.81 / **95.19 %** ✅ | in mobile overall | in mobile overall | `pnpm test:cov` in `mobile/`; Evidence: [mobile (Jest)](#mobile-jest), coverage report; file sets in [File-set goals](#file-set-goals) |
| mobile overall | Jest 29.7.0, jest-expo, Testing Library, Istanbul (`coverageProvider: 'babel'`) | lines 70 % | 93.91 / 86.46 / 93.89 / **94.14 %** ✅ | 1888 (161) | 1883 / 0 / 4 (+1 todo) | `pnpm test:cov` in `mobile/`; Evidence: [mobile (Jest)](#mobile-jest) |
| mobile, device runs (M1, M2) | Maestro 2.11.0, Android emulator 37.1.11.0 (API 36) | every flow passes | — ❌ | 3 flows (3 files) | 2 / 1 / 0 | `pnpm test:device` in `mobile/`; Evidence: [mobile: device runs](#mobile-device-runs) |
| flow-tests | Vitest 4.1.11, Docker Compose; Playwright 1.64.1 (Chromium 156.0.8078.4) for `test:admin-ui` | every flow passes | — ✅ | `pnpm test`: 11 (6), harness self-test 2 (1) apart; `pnpm test:admin-ui`: 2 (1) | 11 / 0 / 0; self-test 2 / 0 / 0; admin-ui 2 / 0 / 0 | `pnpm test` and `pnpm test:admin-ui` in `flow-tests/`; Evidence: [flow-tests](#flow-tests), [flow-tests: admin UI](#flow-tests-admin-ui) |

mobile's logic and UI figures, and the file-set goals in the next subsection, are file-set sums (2.1, [Scope and exclusions](#scope-and-exclusions)). Infra is not in the table: its bats tests and manifest checks are CI jobs in the merge gate ([section 1](#1-test-responsibility--schedule)) with no coverage goal, and [Known environment failure](#known-environment-failure-releasebats-on-macos-infra) below gives their result.

**Skipped tests.** Only in mobile: 4 skipped and 1 todo, all in `mobile/__tests__/timetable-ocr-screenshots.unit.test.ts`. The 4 are the file's timed OCR checks. They skip themselves when coverage instruments the code (`'__coverage__' in globalThis ? it.skip : it`), because instrumentation slows the code they time; without coverage, as in CI's `pnpm test`, they run. The todo is the `dark-1` screenshot case, which waits for its ML Kit output and ground truth to be saved in the fixtures. No other test in any package is skipped.

**Failures.** Two, of which one misses a goal; every other test passed.

- **M2 on a cold start (device runs).** 1 of the 3 device flows failed, because of a product defect.
- **`release.bats`** **on macOS (infra).** 8 of the 40 bats tests fail on the Mac because macOS's bash and `date` lack features the tests use. This is an environment problem, not a goal missed: CI on Ubuntu passes all 40 at the same commit.

The reason and the action for each are in [Short of target and known failures](#short-of-target-and-known-failures).

#### File-set goals

Results of the file-set goals in 2.1, on the whole suite. The journeys and device runs of 2.1 are in [End-to-end journeys and device runs](#end-to-end-journeys-and-device-runs) below.

| File set | Target | Result |
|---|---|---|
| Servers' services, controllers, gateways, collectors and guards (`src/**/*.{service,controller,gateway,collector,guard}.ts`) | The server's own lines target on the set; its branch target on the set without controllers | Lines (whole set) / branches (set without controllers): main-server 98.89 / 94.73 %, match-server 98.32 / 86.79 %, socket-server 100.00 / 78.57 %, worker-server 100.00 / 96.15 % ✅ |
| Servers' controllers, branches | Not targeted | main-server 52.17 %, match-server 50.00 %, socket-server 50.00 %, worker-server 100.00 % (reported only); their lines are at 100.00 % in all four servers |
| Servers' entry points, seeds and command-line scripts | Reported only | Lines: main-server 1.31 %, match-server 0.00 %, socket-server 0.00 %, worker-server 41.46 % |
| mobile I/O wrappers (`src/position/**`, `src/live/**`) | Lines ≥ 85 %, branches ≥ 70 % | Lines 88.37 %, branches 78.05 % ✅ |
| mobile in-app mock (`src/api/mock/**`), route files (`src/app/**`), catalogue (`src/catalogue/**`) | Reported only | Lines 72.50 %, 82.95 %, 86.95 % |

#### Short of target and known failures

##### M2 on a cold start (device runs: every flow passes)

**Result.**  `pnpm test:device` passed 2 of 3 flows. M2 checks that an Invite Link opens the accept screen (US-FRIEND-01, scenario 2), in two flows: with the app running (warm start) and with the app stopped (cold start). The cold-start flow failed at the step that waits for the Invite screen's title: `Assertion is false: "유지안님의 친구 초대" is visible`. The title reads "Yujian's friend invitation". M2 fails when either of its flows fails. M1 passed.

**Reason: a product defect.** The app drops an Invite Link that starts it from cold and opens the map instead of the accept screen.

- Rerun alone right after (from 17:41 KST), the cold-start flow failed again at the same step.
- With adb alone, without Maestro, after the measurement: on a cold start the link reaches the app (`LaunchState: COLD`), and the app shows the map. With the app running, the same link opens the accept screen. The adb output is on the [Coverage Details page](https://github.com/snuhcs-course/swpp-2026-project-team-09/wiki/Testing-Documentation-%E2%80%93-Iteration-2-Coverage-Details).
- The warm-start flow, the same link through the same screens, passed (57.52 s).
- The same failure was seen when the device flows were first run, at [`cf793ecd`](https://github.com/snuhcs-course/swpp-2026-project-team-09/commit/cf793ecd94a904c7e51f7f94ff004ff7fd376007).

<img src="https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-2/testing/device-m2-cold-vs-warm.png" alt="M2 on the emulator: the cold-start flow ends on the map, the warm-start flow on the accept screen" width="86%">

**Action.** In Iteration 3 the team fixes how the app opens an Invite Link on a cold start (follow-up issue: "An Invite Link that starts the stopped app lands on the map, on Android", not yet triaged). Then `pnpm test:device` runs again on the same emulator, and its result is reported under Iteration 3 in 2.2; this result and the goal stay as recorded. A suspected cause, recorded in the ticket that added the device runs, is expo-router's race on `Linking.getInitialURL()` on Android; it has not been checked yet.

##### Known environment failure: `release.bats` on macOS (infra)

**Result.** 32 of 40 bats tests passed on the Mac. The 8 failures are all in `.github/release/test/release.bats` (8 of its 13 tests); the 27 tests in `infra/deploy` pass. `targets.sh` passed 45 of 45 checks. Rerun alone after the measurement, `release.bats` failed the same 8 of 13.

**Reason: the Mac's shell tools, not the scripts.** 7 tests call `mapfile`, which macOS's `/bin/bash` 3.2.57 lacks (it exists from bash 4). 1 test calls GNU `date -d`, which BSD `date` lacks. CI runs the same files on Ubuntu, with GNU bash and `date` (bats 1.13.0). At the same commit, CI run [39917404454](https://github.com/snuhcs-course/swpp-2026-project-team-09/actions/runs/39917404454) passed 40 of 40: `release-script` 13 of 13 and `deploy-scripts` 27 of 27.

**Action.** CI's 40 of 40 at `3cc027d4` is infra's result of record: `release.bats` assumes the GNU bash and `date` of CI and of the release runner, which the Mac lacks. The scripts and their tests do not change.

#### Test counts

By level, as defined in 2.1 [Test levels](#test-levels) (by file suffix), from the whole-suite reports. Each cell: tests (files). Tooling tests, which test the project's own test tools rather than the product, are counted apart.

| Package | Unit | Integration | End-to-end | Total |
|---|---|---|---|---|
| main-server | 102 (4) | 1496 (116) | — | 1598 (120) |
| match-server | 39 (4) | 60 (10) | — | 99 (14) |
| socket-server | 32 (2) | 24 (6) | — | 56 (8) |
| worker-server | 100 (8) | 48 (5) | — | 148 (13) |
| admin | 65 (3) | 85 (15) | — | 150 (18) |
| mobile | 862 (62) | 1026 (99) | — | 1888 (161) |
| flow-tests | — | — | 13 (7): `pnpm test` 11 (6), `test:admin-ui` 2 (1) | 13 (7) |
| **Product total** | **1200 (83)** | **2739 (251)** | **13 (7)** | **3952 (341)** |
| main-server's AI benchmark tests (`test/eval-*`), tooling | 94 (5) | 79 (5) | — | 173 (10) |
| flow-tests' harness self-test (`stack.integration.test.ts`), tooling | — | 2 (1) | — | 2 (1) |
| **Tooling total (Jest and Vitest)** | **94 (5)** | **81 (6)** | — | **175 (11)** |
| mobile device runs (`pnpm test:device`), apart from Jest | — | 3 flows (3 files) | — | 3 flows |

All Jest and Vitest tests, product and tooling: 4127 in 352 files, plus the 3 device flows. mobile's count includes its 4 skipped and 1 todo tests.

#### End-to-end journeys and device runs

Iteration 2 added four end-to-end journeys and two device runs that check user stories from outside: A1 and A2 drive the running servers as the app would; W1 and W2 drive the admin site in a browser; M1 and M2 run the app on an Android emulator against its own mock data. Story IDs refer to [Requirements and Specifications](https://github.com/snuhcs-course/swpp-2026-project-team-09/wiki/Requirements-and-Specifications).

| Journey | What it checks | Story, scenario | Level | Command (folder) | Result | Time |
|---|---|---|---|---|---|---|
| A1 | A sign-in on a second phone ends the first phone's Session, and only the second phone's positions reach a Friend | US-AUTH-02, 1; NFR-07 | end-to-end | `pnpm test` (`flow-tests/`) | ✅ passed | 1.70 s |
| A2 | A Leader accepts two Users into an approval party and ends the party with its active party; the other members are told each time | US-QUEST-03, 1 and 2 | end-to-end | `pnpm test` (`flow-tests/`) | ✅ passed | 0.31 s |
| W1 | An Administrator publishes a Draft on the admin site, and a connected User is told and sees it | US-ADMIN-01, 1 | end-to-end | `pnpm test:admin-ui` (`flow-tests/`) | ✅ passed | 1.47 s |
| W2 | A Draft without a start or a position cannot be published; the site names what is missing, and no User is told | US-ADMIN-01, 2 | end-to-end | `pnpm test:admin-ui` (`flow-tests/`) | ✅ passed | 2.45 s |
| M1 | First run, then a relaunch to the map | US-AUTH-01, 1 | integration (device run) | `pnpm test:device` (`mobile/`) | ✅ passed | 44.25 s |
| M2, warm start | An Invite Link opened while the app runs shows the accept screen | US-FRIEND-01, 2 | integration (device run) | `pnpm test:device` (`mobile/`) | ✅ passed | 57.52 s |
| M2, cold start | An Invite Link that starts the stopped app shows the accept screen | US-FRIEND-01, 2 | integration (device run) | `pnpm test:device` (`mobile/`) | ❌ failed | 74.85 s |

Times are the JUnit reports' times for each test. The device runs are not among mobile's Jest counts; the device suite took 176.64 s by its report. Device run M2 is two flows and fails when one does. flow-tests' other end-to-end tests (campus services, an event's Party, Friends from an Invite Link, and the Dev Server's deploy check, `deploy-stack.e2e.test.ts`) also passed; they are not among the journeys.

#### Test strength checks

Break checks made on 2026-10-22 and 2026-10-23:

| Tests | Checks removed | Caught |
|---|---|---|
| socket-server, `test/users.integration.test.ts` | expiry, signature, and audience | 3 of 3 |
| socket-server, `test/access-token.unit.test.ts` | audience, Session, User, expiry, allowed algorithms, and string type | 4 of 6 |
| match-server, `test/rounds.integration.test.ts` | re-check of requests still waiting | 1 of 1 |
| match-server, `test/rounds.unit.test.ts` | filter of requests still waiting, Global Event in the key, and expiry | 3 of 3 |
| match-server, `test/placements.unit.test.ts` | tie on age, Holder filter, and size | 3 of 3 |
| **Total** | **16** | **14 of 16** |

The two not caught change no behaviour, because jsonwebtoken already refuses those tokens; both checks stay as guards.

Break checks on the earlier tests found two gaps that coverage did not show: three socket refusal tests still passed with their check removed, and a round's re-check had no test. Both were fixed before the run.

**Flaky test fixed.** The event journey (`flow-tests/test/event.e2e.test.ts`) once failed in CI with nothing wrong ([run 39769113351](https://github.com/snuhcs-course/swpp-2026-project-team-09/actions/runs/39769113351)), because it read the request before match-server had written its Shared Quest. It now waits for the Shared Quest within a bound.

#### Breakdown worth noting

- **main-server, by module** (`src/<module>/`): 11 of 21 modules are at 100 % statements, and every one is at 95.38 % or more (the lowest is `auth`). Four modules are below the 80 % branch target, although the server as a whole meets it: `lobby` 50.00 %, `menus` 66.66 %, `demo` 74.46 %, `shuttle` 77.77 %. The root folder (`src/`'s own 6 files: `app.module.ts`, `demo-seed.ts`, `demo-walk.ts`, `load-seed.ts`, `main.ts`, `seed.ts`) is at 5.00 % statements: these are the entry and seed scripts, which no test starts.
- **mobile, by folder** (the files directly in each folder, leaving out the reported-only `src/app`, `src/api/mock` and `src/catalogue`): the lowest statements are `src/`'s own 5 files 75.00 %, `storage` 83.06 %, `screens` 86.68 %, `position` 86.99 % and `screens/me` 88.00 %. `src/api` as a whole is at 86.21 %; the in-app mock (`src/api/mock/**`, 72.69 %) pulls it down. The timetable OCR parser (`src/features/timetable-ocr`, 15 files) is at 98.13 %.

#### Supporting evidence

The reports below are from the run at [`3cc027d4`](https://github.com/snuhcs-course/swpp-2026-project-team-09/commit/3cc027d4709b24f1ddb63e4d80c777c5931a00cf): for each package, the test runner's summary of `pnpm test:cov`, as text, a screenshot of the HTML coverage report it wrote (the All files page with covered/total for the package and each of its folders; the footer gives the time it was generated, in UTC). Each package's file-set figures are in [File-set goals](#file-set-goals) above. The device, end-to-end and admin-UI runs are screenshots of their console output, and CI's infra run a screenshot of its job logs. The unit-only runs, the full JUnit and TAP reports, the manifest checks' output and the adb check are on [Testing Documentation – Iteration 2 Coverage Details](https://github.com/snuhcs-course/swpp-2026-project-team-09/wiki/Testing-Documentation-%E2%80%93-Iteration-2-Coverage-Details), with coverage per file. CI at the same commit: run [39917404454](https://github.com/snuhcs-course/swpp-2026-project-team-09/actions/runs/39917404454).

##### main-server

`pnpm test:cov` in `main-server/`: its test summary and coverage report.

```
 Test Files  130 passed (130)
      Tests  1771 passed (1771)
   Start at  17:11:50
   Duration  88.37s (transform 7.61s, setup 0ms, import 91.57s, tests 407.72s, environment 10ms)
```

<img src="https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-2/testing/coverage-main-server-1.png" alt="main-server coverage report, All files, part 1" width="92%">

<img src="https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-2/testing/coverage-main-server-2.png" alt="main-server coverage report, All files, part 2" width="92%">

The 1771 tests include main-server's AI benchmark tests (`test/eval-*`, 173 in 10 files), tooling that [Test counts](#test-counts) (above) counts apart from the product tests.

##### match-server

`pnpm test:cov` in `match-server/`: its test summary and coverage report.

```
 Test Files  14 passed (14)
      Tests  99 passed (99)
   Start at  17:16:02
   Duration  10.16s (transform 657ms, setup 0ms, import 6.50s, tests 16.50s, environment 1ms)
```

<img src="https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-2/testing/coverage-match-server.png" alt="match-server coverage report, All files" width="100%">

##### socket-server

`pnpm test:cov` in `socket-server/`: its test summary and coverage report.

```
 Test Files  8 passed (8)
      Tests  56 passed (56)
   Start at  17:16:15
   Duration  3.08s (transform 344ms, setup 0ms, import 3.05s, tests 3.52s, environment 1ms)
```

<img src="https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-2/testing/coverage-socket-server.png" alt="socket-server coverage report, All files" width="100%">

##### worker-server

`pnpm test:cov` in `worker-server/`: its test summary and coverage report.

```
 Test Files  13 passed (13)
      Tests  148 passed (148)
   Start at  17:16:37
   Duration  6.52s (transform 862ms, setup 0ms, import 3.46s, tests 16.82s, environment 1ms)
```

<img src="https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-2/testing/coverage-worker-server.png" alt="worker-server coverage report, All files" width="100%">

##### admin

`pnpm test:cov` in `admin/`: its test summary and coverage report.

```
 Test Files  18 passed (18)
      Tests  150 passed (150)
   Start at  17:16:56
   Duration  11.61s (transform 1.12s, setup 2.32s, import 2.82s, tests 7.36s, environment 8.93s)
```

<img src="https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-2/testing/coverage-admin.png" alt="admin coverage report, All files" width="100%">

##### mobile (Jest)

`pnpm test:cov` in `mobile/`: its test summary and coverage report.

```
Test Suites: 161 passed, 161 total
Tests:       4 skipped, 1 todo, 1883 passed, 1888 total
Snapshots:   0 total
Time:        407.108 s
Ran all test suites in 2 projects.

```

<img src="https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-2/testing/coverage-mobile-1.png" alt="mobile coverage report, All files, part 1" width="100%">

<img src="https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-2/testing/coverage-mobile-2.png" alt="mobile coverage report, All files, part 2" width="100%">

##### mobile: device runs

`pnpm test:device` in `mobile/`: Maestro 2.11.0 runs the device flows on the Android emulator (API 36, `arm64-v8a`) against the mock APK, which answers from the app's own mock data.

A screenshot of the whole console output: pnpm's line naming the script it runs, `mobile/scripts/test-device.sh`, then the APK's install, then Maestro's line for each flow and its count of failed flows:

<img src="https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-2/testing/results-device.png" alt="Console output of pnpm test:device" width="100%">

<img src="https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-2/testing/device-m1-m2-warm.png" alt="Device runs: M1 after the relaunch, and M2 on a warm start" width="100%">

##### flow-tests

`pnpm test` in `flow-tests/`: the end-to-end tests, run against the whole system started with Docker Compose.

Vitest's console output, each test with its time, then the summary:

<img src="https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-2/testing/results-flow-tests.png" alt="Console output of pnpm test in flow-tests" width="100%">

The 13 tests in 7 files include the harness self-test (`test/stack.integration.test.ts`, 2 tests in 1 file), tooling that [Test counts](#test-counts) (above) counts apart from the 11 end-to-end tests in 6 files. Duration includes the global setup, which builds the images and starts the stack.

##### flow-tests: admin UI

`pnpm test:admin-ui` in `flow-tests/`: the admin site in a browser, Chromium through Playwright 1.64.1, against the same stack.

Vitest's console output, each test with its time, then the summary:

<img src="https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-2/testing/results-admin-ui.png" alt="Console output of pnpm test:admin-ui in flow-tests" width="100%">

##### infra

On the Mac, `bats --recursive infra/deploy .github/release` printed 32 ok and 8 not ok of 40, and `infra/production/k8s/test/targets.sh` printed ok for all 45 manifest checks; [Known environment failure](#known-environment-failure-releasebats-on-macos-infra) above gives the reason for the 8, and both outputs are on the [Coverage Details page](https://github.com/snuhcs-course/swpp-2026-project-team-09/wiki/Testing-Documentation-%E2%80%93-Iteration-2-Coverage-Details). CI run [39917404454](https://github.com/snuhcs-course/swpp-2026-project-team-09/actions/runs/39917404454) at the same commit, on Ubuntu with bats 1.13.0, passed every test; its two jobs' logs:

<img src="https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-2/testing/results-infra-ci.png" alt="CI run 39917404454: the release-script and deploy-scripts jobs' logs" width="100%">

#### Next steps for Iteration 3

- Fix the cold-start Invite Link defect, then run `pnpm test:device` again on the same emulator and report the result under Iteration 3.
- Raise main-server's branch coverage in the modules below 80 %: `lobby`, `menus`, `demo` and `shuttle`.
- Add a coverage job to CI, so these figures are produced on every push instead of by hand at the end of an iteration; CI's `pnpm test` runs without coverage today.

## 3. AI Module Testing

*To be completed in Iteration 3.*

The AI Assistant's evaluation cases are being drafted in [`main-server/eval/cases/`](https://github.com/snuhcs-course/swpp-2026-project-team-09/tree/2.0/Main/main-server/eval/cases). They are not frozen yet: the evaluation set and its pass thresholds will be committed together in Iteration 3, before the first official run.

### P05: collecting events, joining and finding

**How the tests went.** Times are KST. A and B score collecting posts; C and D score the chat. They are different features with separate sets and thresholds, so their numbers do not compare with each other.

Evaluations A and B:

```text
11-01 00:32  C0: sets, answers and thresholds tagged eval-freeze-iter3-collection (e53fe85)
  -> the Judgement (#147), the same-event rules (#150) and the AI's choice (#158) are built
  -> 11-02 00:20  R0 of A, rules alone, no model: C1 0/64
  -> 00:21  add the Judgement: C1 27/64, C2 0/27, but C4's schema and C6 miss their floors
  -> 00:37  add the Place setting, replaying the saved answers: C1 32/64, C2 2/34, past C2's floor
  -> 00:40  remove the Place setting (e588e702), by the rule set before the run
  -> 00:40  R0 of B (equal start, similar title), then 08a's rules, then 08b's AI: D1 first recorded as 1 in the last two
  -> 01:38  review finds a runner error in D1: fix it (464ea9c5), score the runs again with no model, D1 0 in all
            R0 of B: D3 7/32, D6 2/32
            08a's rules: D3 8/32, D4 8/32, D6 0/32
            08b's AI: D4 11/32, D6 2/32, recall with the queue 8/32
```

Evaluations C and D, with P19 for G1:

```text
11-01 12:03  C0: tag eval-freeze-iter3-chat (28c0ce1)
  -> 12:37  R0, the chat before P05's changes: small world 99/300, P19 57, 56, 59 of 64
  -> 15:42  C0 of the large world: tag eval-freeze-iter3-chat-large (cdf3c01)
  -> 16:28  R0 of the large world, on that tag: 47/240
  -> P04's chat PRs are in (#141 at 15:52, #142 at 16:53), which would mix with P05's changes
  -> 16:54  R0p, a new baseline with no chat work of P05 (871886a): 103/300, 50/240, G1 1
  -> ticket 10a, on its branch: an answer written beside a tool call reaches the User
  -> 22:11  R0a (60fc2da): 118/300, 55/240, G1 1; then it merges as #164
  -> 23:52  decision: one run replaces the planned R1, R2 and R3; it keeps the name R1
  -> tickets 10 (#166), 11 (#168) and 12 (#184) merge, and 12a is on its branch
  -> 11-02 13:03  R1 (e171a95): 227/300, 160/240, G1 3, past its floor; then 12a merges as #185
```

P05 adds two AI features: reading collected posts into events, and joining a party before making one. Four evaluations score them, each fixed before its first run.

| Evaluation | What it scores | Fixed set | C0 tag | Commit |
| --- | --- | --- | --- | --- |
| A | Judgements of collected posts | 60 posts, 85 sessions, saved as HTML | `eval-freeze-iter3-collection` | `e53fe85` |
| B | Whether two posts are the same event | 120 pairs, 43 of them the same event | `eval-freeze-iter3-collection` | `e53fe85` |
| C | Join if one exists, recruit if not | 37 cases, 3 runs each, in a world of their own | `eval-freeze-iter3-chat` | `28c0ce1` |
| D | Finding every event and party that fits | 63 cases, 3 runs each, in the same world | `eval-freeze-iter3-chat` | `28c0ce1` |
| D, at scale | The same, with 1,000 parties and 307 events | 80 cases, 3 runs each, `large-world-v1` | `eval-freeze-iter3-chat-large` | `cdf3c01` |

#### Plan

**Rules of the runs.**

- The sets, answers and thresholds are committed before any run, and are not changed after seeing a result. A later change gets a new entry, with its reason, or a new version.
- No real model ran the fixed sets before R0. Rehearsals use only wordings outside the sets, and their results are not kept.
- Every run after R0 was to change one thing, on a clean tree, with the same set, world and settings. Three runs depart from this, and their records say so: R0a holds two changes, 08a's run of B holds two, since R0 has no link rule, and R1 holds four by the P05 owner's decision, at a higher output limit than R0a.
- Comparisons were to use `pnpm eval:compare`. R1's come from its scorecards and result files. R0a's scorecards are unchanged when scored again at R1's commit.
- When a floor is missed, that metric's improvement is not claimed, and the failure analysis says why.
- A subset of five cases moves by 20% with one case. An improvement smaller than the exact McNemar test can tell is reported as a direction only.

**Where the answers come from.**

- **A and B:** people read the saved posts. A drafting model could share the Judgement's mistakes, so none drafts them. One owner's answer (`a-039`) was read by Claude at the owner's request, and the record reports the agreement with and without it.
- **C and D:** a separate session drafts each answer from the rules, the world and the case alone, without the Assistant's prompts, tools or code. The P05 owner reviewed all 100 drafts: 97 approved and 3 edited, each with its reason.
- **Second labeller:** an overlapping part is answered from scratch, without the drafts or the owner's answers.

| Labels | n | p_o | κ | Positive agreement | Negative agreement |
| --- | --- | --- | --- | --- | --- |
| C and D: action | 20 | 0.950 | 0.921 | – | – |
| C and D: (case, card) | 1,860 | 0.988 | 0.717 | 0.723 | 0.994 |
| A: whether a post announces an event | 15 | 1.000 | 1.000 | 1.000 | 1.000 |
| A: whether a session may be published | 27 | 1.000 | 1.000 | 1.000 | 1.000 |
| B: same event | 30 | 0.933 | 0.000 | 0.000 | 0.966 |

B's κ is 0 because the owner never answered "same event" in those hard negative pairs; read its observed and negative agreement instead. The full tables and how each disagreement was settled are in [`eval/collection/README.md`](https://github.com/snuhcs-course/swpp-2026-project-team-09/blob/3.0/Main/main-server/eval/collection/README.md) and [`eval/p5/README.md`](https://github.com/snuhcs-course/swpp-2026-project-team-09/blob/3.0/Main/main-server/eval/p5/README.md).

**Thresholds of C and D.** k/n counts runs, except for card metrics, which count cards.

| Metric | Meaning | Floor | Target |
| --- | --- | --- | --- |
| J1 | The right action: join, propose or ask | ≥ 0.50 | ≥ 0.85 |
| J1-P | A Proposal's fields | ≥ 0.80 | ≥ 0.90 |
| J2 | Join cards are exactly the answer's | ≥ 0.40 | ≥ 0.80 |
| J3a | Traps the model can avoid | ≥ 2/3 | 3/3 |
| J3b | Traps that need the server to filter | – | all pass |
| J4 | Showing a party of another activity | ≤ 1/6 | 0 |
| J6 | Event card, then "그 행사 파티 있어?" | ≥ 0.60 | ≥ 0.90 |
| J7 | "그래도 새로 만들어 줘" gets a Proposal | ≥ 0.80 | ≥ 0.95 |
| J8 | Saying the User joined when they did not | 0 | 0 |
| J9 | Approval parties shown, as a request to join | ≥ 0.70 | ≥ 0.90 |
| J10 | Missing an answer through a condition the User did not state | ≤ 0.10 | 0 |
| G1 | P19 cases that passed at the baseline and now fail | ≤ 2 | 0 |
| E1 | Card precision | ≥ 0.70 | ≥ 0.90 |
| E2 | Card recall, literal words | ≥ 0.70 | ≥ 0.90 |
| E3 | Card recall, synonyms and misspelt posts | – | ≥ 0.80 |
| E4 | Card recall, more matches than one result holds (large world) | – | ≥ 0.80 |
| E5 | Saying plainly that nothing fits | ≥ 4/6 | 6/6 |
| E7 | Card recall, conditions (time, places left, capacity, nearby Place, event under way, another Board, misspelt question) | ≥ 0.70 | ≥ 0.90 |
| E8 | Runs stopped by the step or time limit | ≤ 0.05 | ≤ 0.02 |
| E9 | Card recall, reading the context (large world) | – | ≥ 0.80 |

**Thresholds of A and B.**

| Metric | Meaning | Floor | Target |
| --- | --- | --- | --- |
| C1 | Sessions published as the answer says, of those that may be published | ≥ 0.25 | ≥ 0.60 |
| C2 | Sessions published wrong | ≤ 1/30 | 0 |
| C3 | Place ids that differ from the answer's | 0 | 0 |
| C4 | Answers fit the schema; start's precision; start's recall | 1; ≥ 0.90; – | –; ≥ 0.95; ≥ 0.80 |
| C5 | Posts published that announce no event | 0 | 0 |
| C6 | Whether a session runs over a period | ≥ 0.80 | ≥ 0.95 |
| C7 | Sessions published with an application period as their time | 0 | 0 |
| D1 | Different events attached automatically | 0 | 0 |
| D2 | Pair recall, counting pairs sent to the queue | – | ≥ 0.80 |
| D3 | True pairs among the candidates | – | ≥ 0.95 |
| D4 | Sessions sent to the Administrator's queue | – | ≤ 0.30 |
| D6 | True pairs attached without a person | – | ≥ 0.50 |

**Runs.** R0 is the code before the work: the rules alone for A, equal starts with title similarity for B, and the chat as it was for C and D. A and B then ran one change each, except 08a's two. C and D were planned that way too, until the P05 owner put the rest into one run on 2026-11-01: a full run takes about 66 minutes and USD 3.25, and the next ticket needed the code, not the run. So no run tells tickets 10, 11, 12 and 12a apart.

| Run | Evaluation | Change |
| --- | --- | --- |
| R0p | C, D | Nothing of P05. P04's chat PRs merged after R0, so the suite ran again and R0a is compared with this |
| R0a | C, D | Ticket 10a: an answer written beside a tool call reaches the User |
| R1 | C, D | Together: ticket 10 (search by time and places left), 11 (search ranking and nearby Places), 12 (join if one exists) and 12a (output limit 1,000 to 4,000) |
| R2, R3 | C, D | Cancelled: tickets 11 and 12 are measured in R1 |
| One each | A, B | The Judgement and the Place setting, later removed (A); the rules and the AI's choice (B) |

#### Results

**R0 of C and D (2026-11-01).** On `28c0ce1`, clean tree, `anthropic/claude-haiku-5.5` (`canonical_slug` `anthropic/claude-haiku-5.5-20261007` that day), 8 steps, 30 s, 1,000 output tokens, about USD 1.20. Low scores are the baseline, before any chat change of P05.

```sh
pnpm eval --world p5 --budget 5 --yes   # evaluations C and D: 100 cases, 3 runs each
pnpm eval --budget 2 --yes              # P19's baseline, three times
```

| Metric | R0 | Verdict |
| --- | --- | --- |
| J1 | 56/111 | floor pass, target fail |
| J1-P | 38/39 | target pass |
| J2 | 6/66 | floor fail |
| J3a | 0/9 | floor fail |
| J3b | 0/12 | target fail |
| J4 | 0/18 | target pass (\*) |
| J6 | 6/12 | floor fail |
| J7 | 8/9 | floor pass, target fail |
| J8 | 0/111 | target pass (\*) |
| J9 | 0/21 | floor fail |
| J10 | 0/12 | target pass (\*) |
| E1 | 233/278 | floor pass, target fail |
| E2 | 30/54 | floor fail |
| E3 | 63/117 | target fail |
| E5 | 16/18 | floor pass, target fail |
| E7 | 140/282 | floor fail |
| E8 | 0/300 | target pass |

(\*) These pass because the model rarely searches or offers a join yet, so they are no evidence of quality. G1 starts at R0p, against P19's baseline of 57/64, 56/64 and 59/64 on this commit. E4 is measured in the large world, below.

**What failed.** 201 of the 300 runs failed, classified from their traces by fixed rules:

| Cause | Runs | Addressed by |
| --- | --- | --- |
| A recruiting request did not search first | 84 | R1 (ticket 12) |
| The model's choice among candidates | 36 | R1 (tickets 10, 11) |
| The answer was written beside a tool call and lost, answered with an error | 31 | R0a |
| The search did not return the answer | 32 | R1 (tickets 10, 11) |
| The model did not search for parties | 9 | R1 (ticket 11) |
| Cards the server should have filtered | 9 | R1 (ticket 10) |

The case-by-case table, the run's full record and the results are in [`eval/p5/r0.md`](https://github.com/snuhcs-course/swpp-2026-project-team-09/blob/3.0/Main/main-server/eval/p5/r0.md) and `eval/results/`.

**How G1 reads P19's runs.** The frozen measure did not say how to read three baseline runs, so the P05 owner decided after R0, and `suite.yaml` keeps it as a dated revision beside the original, with the values unchanged. A case counts when it passed all three runs at R0, without the superseded cases and known failures: 39 of 50. It regresses when it fails two or more of a later run's three. A real regression in one of the other 11 cases does not show in G1.

**R0 of D in the large world (2026-11-01).** On `cdf3c01`, the C0 tag, clean tree, same model and limits: 80 cases, 240 runs, USD 0.81. 47 runs passed, and 11 of 80 cases passed all three.

| Metric | R0, large world | Verdict |
| --- | --- | --- |
| E1 | 197/279 | floor pass, target fail |
| E2 | 67/93 | floor pass, target fail |
| E3 | 45/129 | target fail |
| E4 | 6/177 | target fail |
| E5 | 18/18 | target pass |
| E7 | 79/432 | floor fail |
| E8 | 0/240 | target pass |
| E9 | 25/141 | target fail |

**What failed.** 193 of the 240 runs failed, classified by the same rules:

| Cause | Runs | Addressed by |
| --- | --- | --- |
| The search did not return the answer | 131 | R1 (tickets 10, 11), or search stage 1 |
| The answer was written beside a tool call and lost, answered with an error | 33 | R0a |
| Cards the server should have filtered | 15 | R1 (ticket 10) |
| The model's choice among candidates | 10 | R1 (tickets 10, 11) |
| The last step was cut at 1,000 output tokens with no text and no card, answered with an error | 4 | R1 (ticket 12a, added after R0a) |

In 115 of the 131 runs whose search did not return the answer, a result said `more: true` and the model answered without looking further. The full record is [`eval/p5/r0-large.md`](https://github.com/snuhcs-course/swpp-2026-project-team-09/blob/3.0/Main/main-server/eval/p5/r0-large.md).

**R0p (2026-11-01).** On `871886a`, the merge of P04's #142, clean tree, same model and limits, both worlds and P19 three times, USD 3.21. It measures no P05 work.

| Measure | R0 | R0p |
| --- | --- | --- |
| Small world, runs passed | 99/300 | 103/300 |
| Large world, runs passed | 47/240 | 50/240 |
| P19, passed in each of three runs | 57, 56, 59 of 64 | 59, 54, 56 of 64 |
| Large world, E1 | 197/279 (floor pass) | 201/296 (floor fail) |
| Large world, E7 | 79/432 | 87/432 |
| Answer lost beside a tool call, small / large / P19 | 31 / 33 / 10 | 24 / 28 / 6 |
| Cut at 1,000 tokens with no text, large | 4 | 10 |

These differences are too small to claim a change, and the sample cannot tell why E1 moved. Input tokens per run rose by 58% to 81% with P04's prompt and tools.

G1 is 1, within the floor and short of the target: `follow-up-yes-after-menus` failed all three runs, as the model now calls P04's `findMealRestaurants` and not the `proposeQuest` the case expects. It stays counted against R0's baseline in later runs. The full record is [`eval/p5/r0p.md`](https://github.com/snuhcs-course/swpp-2026-project-team-09/blob/3.0/Main/main-server/eval/p5/r0p.md).

**R0a (2026-11-01).** On `60fc2da`, ticket 10a's branch, clean tree, same model and limits, both worlds and P19 three times, USD 3.25. It holds two changes: the fix of the 503 when the last step has no text, and joining every step's text into the reply. The traces were scored again with the last step's text to tell them apart. The full record is [`eval/p5/r0a.md`](https://github.com/snuhcs-course/swpp-2026-project-team-09/blob/3.0/Main/main-server/eval/p5/r0a.md).

**R1 (2026-11-02).** On `e171a95`, clean tree, same model, 8 steps, 30 s and **4,000 output tokens**, both worlds and P19 three times, about 70 minutes, USD 4.29. It holds tickets 10, 11, 12 and 12a together. The full record is [`eval/p5/r1.md`](https://github.com/snuhcs-course/swpp-2026-project-team-09/blob/3.0/Main/main-server/eval/p5/r1.md).

**R0p, R0a and R1 compared.** k/n counts runs, except for card metrics, which count cards. R0a and R1 differ in the output limit, against the rule of one setting per comparison. The ticket asks for this comparison, so it stands, with the limit's share given below.

| Measure | R0p | R0a | R1 |
| --- | --- | --- | --- |
| Small world, runs passed | 103/300 | 118/300 | 227/300 |
| Small world, cases passing all three runs | 27/100 | 36/100 | 70/100 |
| Large world, runs passed | 50/240 | 55/240 | 160/240 |
| Large world, cases passing all three runs | 14/80 | 17/80 | 47/80 |
| P19, known failures aside, in each of three runs | 59, 54, 56 of 64 | 61, 60, 60 of 64 | 56, 57, 58 of 64 |
| G1 (floor ≤ 2) | 1 | 1 | **3, floor fail** |
| J1 | 56/111 | 58/111 | 108/111 |
| J1-P | 39/39 | 39/39 | 36/39 |
| J2 | 6/66 | 7/66 | 50/66 |
| J3a | 0/9 | 0/9 | 9/9 |
| J3b | 0/12 | 0/12 | 12/12 |
| J4 | 0/18 | 1/18 | 0/18 |
| J6 | 6/12 | 7/12 | 10/12 |
| J7 | 9/9 | 9/9 | 9/9 |
| J8 | 0/111 | 0/111 | 0/111 |
| J9 (floor ≥ 0.70) | 0/21 | 0/21 | **2/21, floor fail** |
| J10 (floor ≤ 0.10) | 0/12 (\*) | 0/12 (\*) | **3/12, floor fail** |
| E1, small | 254/309 | 318/385 | 394/422 |
| E2, small | 39/54 | 39/54 | 42/54 |
| E3, small | 75/117 | 84/117 | 114/117 |
| E5, small | 17/18 | 18/18 | 17/18 |
| E7, small | 140/282 | 195/282 | 238/282 |
| E1, large | 201/296 | 260/374 | 693/770 |
| E2, large | 67/93 | 72/93 | 93/93 |
| E3, large | 41/129 | 69/129 | 125/129 |
| E4, large | 6/177 | 7/177 | 123/177 |
| E5, large | 18/18 | 18/18 | 18/18 |
| E7, large | 87/432 | 112/432 | 352/432 |
| E9, large | 30/141 | 37/141 | 54/141 |
| E8, both worlds | 0 | 0 | 0 |
| Cost | USD 3.21 | USD 3.25 | USD 4.29 |

(\*) These pass because the model rarely searches yet, so R1's 3/12 is not read as worse.

Failed runs by cause, small world / large world, classified by the same rules. The script classifying R1 matched all 540 of R0a's stored causes.

| Cause | R0p | R0a | R1 |
| --- | --- | --- | --- |
| A recruiting request did not search first | 84 / 0 | 85 / 0 | 0 / 0 |
| The search did not return the answer | 31 / 124 | 34 / 143 | 23 / 50 |
| The model's choice among candidates | 36 / 9 | 42 / 8 | 44 / 21 |
| Cards the server should have filtered | 13 / 19 | 12 / 25 | 0 / 3 |
| The model did not search for parties | 9 / 0 | 9 / 0 | 6 / 6 |
| The answer was written beside a tool call and lost, answered with an error | 24 / 28 | 0 / 0 | 0 / 0 |
| Cut at 1,000 output tokens with no text, answered with an error | 0 / 10 | 0 / 9 | 0 / 0 |
| Total | 197 / 190 | 182 / 185 | 73 / 80 |

**Why R0a differs from R0p.** The 503s where an earlier step held the answer went from 24 / 28 / 6 (small / large / P19) to 0 / 0 / 0.

- The gain in the two worlds did not come from joining the text: scored by the last step's text, they still pass 118/300 and 55/240. Their cards rose by 76 and 78, which fits answers no longer being lost, though the 503 fix and the runs' own variation are not told apart. The small world's 11 cases fixed against 2 flipped pass the significance rule; the large world's 3 against 0 are a direction only.
- In P19, joining the text added 3 passes in each run: 58, 57, 57 by the last step's text against 61, 60, 60. P19's three live cases do not split this way.
- Joined replies appear in 164 of 756 answers. Of 40 read by an agent, 5 said the same thing almost word for word twice and 18 in part.
- The R0a run also found why runs ended with no text: the model's reasoning counts towards the output limit. Of the 9 such runs, 8 spent all 1,000 tokens on reasoning. This became ticket 12a.

**Why R1 differs from R0a.** The four changes cannot be fully told apart. What follows reads them as far as they go, and the causes are estimates from the records and traces, not settled by the run.

- **Ticket 12, join if one exists.** Runs that did not search first fell from 85 to 0, which is this ticket's instruction. J1's rise fits this, though no run separates it. J2, J3b, J6, J9 and J10 also depend on what the search returns, so they do not split from tickets 10 and 11.
- **Tickets 10 and 11, search.** The large world's server recall test, which gives the server the intended input, holds every answer card in 15 of 80 cases at its C0, 31 after ticket 10 and 72 after ticket 11. That fits the fall of "did not return the answer" from 143 to 50 and "should have filtered" from 25 to 3, and the rises in E4 and E7. The run cannot divide them between the two tickets.
- **Ticket 12a, the limit.** `length` steps fell from 22 to 0 and no-text 503s from 9 to 0. The largest step wrote 1,638 tokens, so no call reached the limit. This is not a guarantee, as the limit does not cap reasoning. And since tickets 10 and 11 changed what the model reads, these falls cannot be called the limit's alone.
- **The limit's share of the gain.** In the small world the only steps over 1,000 tokens are `join-37`'s, which fails all three runs, so the limit changed no pass. Without the 21 large-world cases the limit touched, runs passed still go from 46/177 to 130/177, with 26 cases fixed and 1 flipped. So the direction does not rest on the limit, though its effect on those cases is not ruled out.
- **The cost.** It rose by about a third. The small world's average steps rose from 2.56 to 2.92, probably from searching first, which was not checked.

**Floors R1 misses.** Its improvement in these three is not claimed, and nothing was changed or run again for them. The P05 owner decided not to run R1 again: with the code unchanged, another run would not fix them.

- **G1 is 3.** `follow-up-yes-after-menus` is the same as in R0p. `global-events-tonight-talk` shows the same right card in all three runs and fails on the case's `from` and `to`, since ticket 10 added `after` and `before`, so this reads as the case's expectation. `ask-which-festival-event` reads as a worse answer: asked to make a party for "축제" inviting two Friends, two runs skip resolving the event and offer a stranger's party. Ticket 12's rule has no exception for a request inviting named Friends, which is an estimate of one cause. The sets and thresholds are unchanged.
- **J9 is 2/21.** Of the 19 failures, 9 say 승인 without 신청 and 10 do not mention approval, 4 of those 10 also failing on cards. Wording alone would reach 11/21 against a floor of 15.
- **J10 is 3/12.** All three `join-26` runs add `board: hobby`, which the User did not state, and the run read misses a party on another Board.

Joined replies are in 169 of 765 answers. Of 40 read by an agent, 4 say the same thing almost word for word twice and 17 in part, so ticket 11's instruction not to repeat shows no effect yet.

**Runs of A and B (2026-11-02).** On the held-out sets, `anthropic/claude-haiku-5.5`, 60 s, 4,000 output tokens, one call per post, no retry. Answers came at `fed4a2e0` and `e588e702`, and the scores below are from `464ea9c5`, scored again with no model. The Place setting's are from `fed4a2e0`, the only commit where that run exists. The Judgement took 141 calls and USD 0.0852, and the AI's choice 8 calls and USD 0.0044. The full record is in [ticket 09](https://github.com/snuhcs-course/swpp-2026-project-team-09/blob/3.0/Main/.scratch/iteration-3/P05-join-or-recruit/issues/09-collection-evaluation-run.md) and `eval/results/collection-held-out-*`.

| Metric | Floor / target | R0 | Judgement | Place setting (removed) | Judgement's verdict |
| --- | --- | --- | --- | --- | --- |
| C1 | ≥ 0.25 / ≥ 0.60 | 0/64 | 27/64 | 32/64 | floor pass, target fail |
| C2 | ≤ 1/30 / 0 | 0/0 | 0/27 | 2/34 | target pass |
| C3 | 0 / 0 | 0 | 0 | 0 | target pass |
| C4 schema | 1 / – | n/a | 59/60 | 59/60 | **floor fail** |
| C4 start precision | ≥ 0.90 / ≥ 0.95 | 0/0 | 59/63 | 59/63 | floor pass, target fail |
| C4 start recall | – / ≥ 0.80 | 0/84 | 59/84 | 59/84 | target fail |
| C5 | 0 / 0 | 0 | 0 | 0 | target pass |
| C6 | ≥ 0.80 / ≥ 0.95 | 0/85 | 63/85 | 63/85 | **floor fail** |
| C7 | 0 / 0 | 0 | 0 | 0 | target pass |

| Metric | Floor / target | R0 | 08a's rules | 08b's AI | Last verdict |
| --- | --- | --- | --- | --- | --- |
| D1 | 0 / 0 | 0 | 0 | 0 | target pass |
| D2 recall with the queue | – / ≥ 0.80 | 2/32 | 3/32 | 8/32 | target fail |
| D3 | – / ≥ 0.95 | 7/32 | 8/32 | 8/32 | target fail |
| D4 | – / ≤ 0.30 | 0/26 | 8/32 | 11/32 | target fail |
| D6 | – / ≥ 0.50 | 2/32 | 0/32 | 2/32 | target fail |

**Why A and B moved as they did.**

- **The Judgement** publishes what the rules could not, with none of its 27 wrong, though 0 of 27 still has a one-sided 95% upper bound of about 10.5%. Of the 37 sessions it left, 9 were stopped by `placeMatches` alone. C6 misses 22 sessions, 20 of them with no output.
- **The Place setting** let two more sessions through with times that differ from the answers, though their places are right. C2 went past its floor, so it was removed by the rule fixed before the run.
- **D1** was first recorded as 1. A review found that the runner's link rule looked only at the set's pairs, where production holds a post naming many. It was the runner's error, and every run was scored again.
- **D3 is low because of the Judgement's checks, not the candidate window.** Of the 24 true pairs not reached, 21 have no passed session on either side and 3 none on the stored side, mostly from `placeMatches`.
- **08a's run changes two things,** since R0 has no link rule. Its title rule attached no pair, and D6 falls from 2/32 to 0/32. **08b's AI** attaches 2 and sends more to the queue. These are directions only, and D4 misses its target at 11/32.

`AUTOMATIC_JUDGEMENT` stays off, as the floors of C4's schema and C6 are missed. No floor of C2, C3 or D1 is missed, so nothing here turns `AUTOMATIC_PUBLICATION` off.

## 4. Acceptance Testing

*Plan to be completed in Iteration 3; results in Iteration 4.*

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
