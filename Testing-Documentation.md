# SNU Now: Testing Documentation

**Team 9, Bonnie and Claude:** 김태현 · 안진영 · 윤유상 · 함재현

**Version:** 6.0 · **Describes:** commit a67c9817 on main (each result names its own commit and date) · **Last updated:** 2026-12-13

**Contents**

1. [Test Responsibility & Schedule](#1-test-responsibility--schedule)  
2. [Unit & Integration Testing](#2-unit--integration-testing)  
3. [AI Module Testing](#3-ai-module-testing)  
4. [Accuracy Metrics without AI](#4-accuracy-metrics-without-ai)  
5. [Acceptance Testing](#5-acceptance-testing)  
6. [Alpha & Beta Testing](#6-alpha--beta-testing)  
7. [Heuristic Evaluation](#7-heuristic-evaluation)

**Key points**

* Of 16,520 unit and integration tests, 16,518 passed on 2026-12-13, and the 2 that failed were outdated tests, fixed the same day. Line coverage is 76.72 % to 96.39 %, and every coverage target is met (2.2).  
* The Assistant's chat passed 89.5 % of 825 runs in the final evaluation, on the final commit, and met five of the six criteria declared before the beta. Long conversations were the hard part: the first 15 cases passed 42.2 % before any fix, the 19 cases 82.5 % after two rounds, and 86.0 % in the final run (3.10).  
* A timetable screenshot is read with all 345 class times right on the nine screenshots, and 92.9 % of 376 blocks right on 40 pictures. The server finds the blocks from the pixels, and the model reads only their text (3.8).  
* Walking times come from our own table, since Kakao's routes may not be stored. On 30 timed walks its mean error was 84.9 s against 124.6 s for a straight line (4.1).  
* In the beta, 16 testers met 10 of the 16 targets, the SUS rose from 67.5 to 71.9, and none of the 26 defects was of severity 1 (6.2).  
* What missed is reported with its cause: answer time at a p95 of 8.9 s against 8 s, which follows the number of model calls, and the beta's setup, next-day return, and meeting targets.

## 1. Test Responsibility & Schedule

### 1.1 Who

SNU Now is a client–server system: one mobile app, an admin site, and three servers ([Design Documentation](https://github.com/snuhcs-course/swpp-2026-project-team-09/wiki/Design-Documentation), section 2). Each component has an owner who writes and maintains its tests.

| Component | Owner |
| :---- | :---- |
| main-server (NestJS: REST API and the AI Assistant) | 윤유상, 김태현 |
| socket-server (live positions and signals) | 윤유상, 김태현 |
| worker-server (collects menus, events, and the shuttle) | 윤유상, 김태현 |
| admin (Next.js admin site) | 윤유상, 김태현 |
| mobile (Expo / React Native app) | 안진영, 함재현 |
| flow-tests (end-to-end flows across the servers and the admin site) | 윤유상, 김태현 |
| infra (deploy and release scripts, CI, k8s, Terraform) | 윤유상, 김태현 |
| AI evaluations (main-server/eval/) | per evaluation, in 3.1 |

**Policy for new code.**

* The author of a change writes its tests and submits them in the same pull request. A feature PR without tests for its new behavior is sent back in review.  
* A bug fix comes with a test that fails before the fix and passes after it.  
* A test's expected values come from a source independent of the code, such as a user story, a ticket's criteria, or recorded real data, never from what the code returns.  
* No test is deleted, skipped, or weakened to make a change pass. A PR that skips or removes a test says why.

### 1.2 When

The first four rows run in GitHub Actions (.github/workflows/ci.yml).

| When | What runs |
| :---- | :---- |
| Every push to a working branch (so every PR) | For each component the change reaches: lint, format check, type check, and unit tests (pnpm test:unit), plus the shell scripts' bats tests, the Terraform checks, and the manifests check |
| Merge queue, before each merge to 5.0/Main | The same checks, on the paths changed since the merge group's base |
| Every push to the main line (5.0/Main), main or development, and every tag | Every CI job with all its tests, except the integration tests of main-server and mobile |
| Nightly, from Iteration 5 | The same, plus the integration tests of main-server and mobile; started by workflow_dispatch (gh workflow run ci.yml --ref 5.0/Main) |
| End of each iteration, by hand | Coverage of the servers, admin, and mobile, the end-to-end, admin-site, and device runs, the bats suites, and the manifests check (commands and results in section 2) |
| By hand, from Iteration 3 | AI evaluations (commands in section 3) |

#### Before a merge

The ruleset "Iteration Main" requires 14 checks: main-server, socket-server, worker-server, admin, mobile, flow-tests, mobile-tests (1/4) to (4/4), deploy-scripts, release-script, terraform and manifests. A PR's pushes and the merge queue run only the checks in the first row, and the four mobile-tests jobs skip their work and pass, so the tests that must pass before a merge are the unit tests, bats tests, Terraform checks, and manifests check of the jobs the change reaches.

The author also runs the integration and end-to-end test files a change touches (pnpm test:integration &lt;file&gt; in the package), or starts the nightly run on the branch (gh workflow run ci.yml --ref &lt;branch&gt;), before the PR is ready.

#### Changed in Iteration 5

**Original plan (until Iteration 4):** every push to the main line ran every test of every component.

**Revised plan:** the integration tests of mobile and main-server moved to the nightly run. [PR #410](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/410) (2026-11-21) moved mobile's, because their four shards (21 to 32 minutes each) made a full run take 32 to 37 minutes. [PR #903](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/903) (2026-11-30) moved main-server's, whose job took 9 min 54 s on a push to the main line.

## 2. Unit & Integration Testing

**In short:** The final measurement ran on GitHub's runners on 2026-12-13, at 1fe94753 and 96571d0b on main. Of 16,520 unit and integration tests, 16,518 passed, and the 2 that failed were outdated tests, fixed the same day. Line coverage is 76.72 % to 96.39 % in the five components, and every coverage target is met. The measurement of 2026-12-04 stays in 2.2 as recorded.

**The hard part.** The main server runs as two pods, so two requests can reach one row at the same moment. Rules that such a pair could break are kept in the database write itself, and integration tests send both requests at once against a real PostgreSQL. For example, two edits of one event from the same version get one 200 and one 409 (admin-global-event-edits.integration.test.ts).

### 2.1 Plan

#### Test levels

A test's level follows what it starts ([ADR 0007](https://github.com/snuhcs-course/swpp-2026-project-team-09/blob/0c7bd80f9b311297b907a856803c595414f09948/docs/adr/0007-test-levels-by-what-a-test-starts.md)), and its file name says the level: .unit.test.ts(x), .integration.test.ts(x) or .e2e.test.ts. A Maestro flow's level is its folder. At [0c7bd80f](https://github.com/snuhcs-course/swpp-2026-project-team-09/commit/0c7bd80f9b311297b907a856803c595414f09948) all three flows are in mobile/maestro/integration/.

| Level | Meaning | Product test files |
| :---- | :---- | :---- |
| Unit | Calls one module of ours (a function, class, hook, or component) directly, with no I/O and none of our runtimes. | main-server, socket-server, worker-server: test/\*.unit.test.ts; admin: __tests__/\*.unit.test.ts; mobile: __tests__/\*\*/\*.unit.test.ts(x) |
| Integration | Joins two or more of our layers, or crosses a real boundary. The app on an emulator against its own mock data is an integration test. | main-server, socket-server, worker-server: test/\*.integration.test.ts; admin, mobile: __tests__/\*\*/\*.integration.test.ts(x); device runs: mobile/maestro/integration/ |
| End-to-end | Drives the whole system from outside, as a User or an Administrator would. | flow-tests: test/\*\*/\*.e2e.test.ts |

Tooling tests check the test tooling, not the product, and are counted apart: the AI evaluations' runners and scorers (main-server/test/eval-\*, unit and integration) and flow-tests' harness self-test (flow-tests/test/stack.integration.test.ts).

#### Frameworks

| Component | Test framework | Mocking and test libraries | Coverage tool |
| :---- | :---- | :---- | :---- |
| main-server | Vitest 4.1.11 | Testcontainers 12.1.0; supertest; the AI SDK's MockLanguageModelV4; Vitest's vi.spyOn; own stubs | @vitest/coverage-v8 4.1.11 |
| socket-server | Vitest 4.1.11 | Testcontainers 12.1.0; socket.io-client; supertest | @vitest/coverage-v8 4.1.11 |
| worker-server | Vitest 4.1.11 | supertest; fake timers; own stubs and saved pages | @vitest/coverage-v8 4.1.11 |
| admin | Vitest 4.1.11 (jsdom pages; a built-site project over real HTTP) | Testing Library (React); own fakes | @vitest/coverage-v8 4.1.11 |
| mobile | Jest 29.7.0 with jest-expo 57.0.5 | Testing Library (React Native); jest.mock; fake timers; own fakes | Jest coverage, Istanbul (coverageProvider: 'babel') |
| mobile, device runs (pnpm test:device) | Maestro 2.11.0 on the Android emulator 37.1.11.0 (AVD Medium_Phone, API 36, arm64-v8a) | the mock APK (pnpm build:mock-apk) | not measured |
| flow-tests (pnpm test) | Vitest 4.1.11, one file at a time | none: the real stack in Docker Compose | not measured |
| flow-tests, admin site in a browser (pnpm test:admin-ui) | Vitest 4.1.11 with Playwright 1.64.1, Chromium 156.0.8078.4 | none: the admin site in a browser against the flow stack | not measured |
| infra | bats 1.14.0 (CI: Ubuntu's bats package); infra/production/k8s/test/targets.sh for the k8s manifests (kubectl v1.36.3, jq 1.7.1, rsync); the Fluent Bit pipeline's bats tests run Fluent Bit in Docker | shell fakes | not measured |

V8 (servers, admin) and Istanbul (mobile) find branches differently, so a server's branch figure and mobile's are not comparable.

#### Coverage goals

Targets are set per component, by how much of it is logic, and judged on the whole suite: pnpm test:cov in the component's folder, which runs its unit and integration tests together. The goals were set before the Iteration 2 run, last in commit [e72cc650](https://github.com/snuhcs-course/swpp-2026-project-team-09/commit/e72cc650) on 2026-10-23, and none has changed since. Iteration 4 added journey A3, and Iteration 5 adds none. match-server's goal ended when match-server left the code in [PR #377](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/377) (2026-11-20), and its row stays as submitted.

| Component | Layer | Lines | Branches | Why |
| :---- | :---- | :---- | :---- | :---- |
| main-server | API server (business logic) | ≥ 90 % | ≥ 80 % | holds the rules every client relies on |
| match-server, socket-server, worker-server | supporting services | ≥ 85 % | ≥ 75 % | small services, mostly glue around logic that is tested |
| admin | operator UI | ≥ 70 % | ≥ 70 % | thin UI over main-server; map widgets are third-party |
| mobile: logic (src/api, src/features) | client model | ≥ 80 % | – | data shaping and rules on the phone |
| mobile: UI (src/screens, src/design-system) | client view | ≥ 60 % | – | screens are harder to test and partly checked on devices |
| mobile overall | client | ≥ 70 % | – | mixes logic, screens, and wrappers of native modules |
| flow-tests | end-to-end | every flow passes | – | no coverage: it runs the servers' built images |

Of the clients, only admin has a branch target for the whole component: its rules are in its branches (refusals, states), while most of mobile's branches are rendering states. In mobile, only the I/O wrappers have one.

| File set, journey or device run | Target | Why |
| :---- | :---- | :---- |
| Servers' services, controllers, gateways, collectors, and guards (src/\*\*/\*.{service,controller,gateway,collector,guard}.ts), whole suite | The component's own target; controllers' branch figure not targeted | They hold the rules and the wiring every request passes through. Controllers' branches are mostly the decorator artifact. |
| Servers' entry points, seeds, and command-line scripts: main-server src/{main,seed,demo-seed,demo-walk,load-seed}.ts, match-server (until [PR #377](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/377)) and socket-server src/main.ts, worker-server src/{main,collect,collect-sources,demo-menus}.ts | Reported only | No test starts a process. |
| mobile I/O wrappers (src/position/\*\*, src/live/\*\*), whole suite | Lines ≥ 85 %, branches ≥ 70 % | They wrap the location service and the socket, where a fault is silent on a phone. |
| mobile in-app mock (src/api/mock/\*\*), route files (src/app/\*\*), catalogue (src/catalogue/\*\*) | Reported only | Test data, route entries, and a development screen. |
| End-to-end journeys A1, A2, A3, W1, W2 | Every journey passes | They drive the system as a User or an Administrator would. |
| Device runs M1 (first run, then a relaunch to the map) and M2 (an Invite Link, on a warm and on a cold start: two flows, passing only when both do) | Every flow passes | The app on a device against its own mock data. |

**The decorator artifact.** The servers compile with NestJS's emitDecoratorMetadata: on each decorated class or member, the compiled code checks whether a type exists at run time, and coverage counts that check as a branch whose other arm no test can take. So, for the servers' file set, the lines target covers the whole set and the branch target the set without controllers.

#### Scope, exclusions and isolation

* **Counted:** every .ts and .tsx source file under src/ of each component, including files no test loads, which count as 0 %.  
* **Excluded:** generated code (the Prisma client, src/generated/), type declarations (\*.d.ts), tests and test support, configuration files, and third-party code in node_modules.  
* **Counted although low on purpose:** process entry points (main.ts, seed and demo scripts), the in-app mock API, and wrappers around native modules that only run on a phone. The entry points and the mock API are also reported as file sets of their own, with no target.  
* **File-set figures:** scripts/coverage-by-file-set.ts reads the package's coverage/coverage-summary.json after each coverage run. A set's figure sums covered and total over its files, then takes the percentage. It is not an average of the files' percentages.

**Isolation.** Databases and Redis are fresh containers per test run, and each test file creates its own data, while main-server seeds one database and keeps it as a template, which a test file that needs a database of its own clones. The servers' integration tests start the server in-process (startApp) and drive it through its HTTP API or socket. The clock is fixed where times matter. Only what is outside the system is replaced:

* **main-server:** PostgreSQL (built from infra/postgres/Dockerfile) and redis:8 in Testcontainers. ScriptedModel on the AI SDK's MockLanguageModelV4 for the AI model (no test calls the Anthropic API or OpenRouter). Saved model answers for the timetable reading. KakaoStub, ExpoPushStub, SlackStub (crash alerts), PostHogStub (usage data), and vi.spyOn on the clock.  
* **socket-server:** redis:8 in Testcontainers.  
* **worker-server:** no database or Redis. Saved HTML/JSON pages of the sources (test/pages/), a stand-in browser (browserServing) for Playwright's Chromium, MainServerStub, and fake timers.  
* **admin:** FakeMainServer, fake Google sign-in, and fake Kakao maps.  
* **mobile:** a fake main server behind fetch (__tests__/support/fake-server.ts). It uses jest.mock for native modules (location, secure store, maps, image picker, web view, notifications), socket.io-client, Google sign-in, and the Sentry and PostHog SDKs. The in-app mock API (src/api/mock), a fake Kwanjeong Library serving responses recorded from its site, fake timers, and saved OCR outputs of reference screenshots. On the device runs, the mock APK answers from the app's own mock data and reaches no server.  
* **flow-tests:** stand-ins for every outside source around the real stack.  
* **infra:** shell fakes for apt-get, git, systemctl, gh, docker.

**Break checks.** On rules where a fault would go unnoticed, such as token checks, the guarding test gets a break check: the rule is removed in a working copy, and the test must fail on its own assertion.

#### Reproducible commands

The figures in 2.2 come from the blocks below, each run once, in this order, pasted into one zsh or bash shell. Run as written, they give the same reports apart from timings and one difference in mobile: in the measurement, one test file's Jest worker crashed under load (2.2, mobile on 2026-12-04: failures fixed afterward). Without that load, the file's one test passes and the suite reports 8063 tests and 12 failed files.

Required environment, as measured on 2026-12-04 (mobile/README.md gives the Android and Maestro steps):

* **macOS on Apple Silicon**, with Homebrew. The device runs need an arm64 host: the mock APK is built for arm64-v8a only.  
* **Node 24.14.0**, pinned in .nvmrc (nvm install, nvm use).  
* **pnpm 12.6.0**, the packageManager of every package.json. With another version, type npx pnpm@12.6.0 wherever the blocks say pnpm.  
* **Docker (Docker Desktop), running**, for main-server, socket-server, flow-tests, and the Fluent Bit pipeline's bats tests. Also openssl for flow-tests.  
* **JDK 17** (Homebrew's openjdk@17) for build:mock-apk and test:device, which point JAVA_HOME at it themselves.  
* **Android SDK and emulator:** Android Studio with Android SDK Platform and Build-Tools 36, Platform-Tools (adb), and the Android Emulator. The AVD Medium_Phone uses the "Medium Phone" device profile and the system image system-images;android-36;google_apis_playstore;arm64-v8a.  
* **Maestro 2.11.0** at ~/.maestro/bin/maestro: maestro.zip from the release cli-2.11.0 of mobile-dev-inc/maestro on GitHub, unpacked to that path.  
* **KAKAO_NATIVE_APP_KEY**, the Kakao native app key, shared privately within the team (mobile/.env.example): request it from 김태현 and run export KAKAO_NATIVE_APP_KEY=&lt;the key&gt; before pasting the blocks. The install block writes it into mobile/.env, the only environment file needed, and only build:mock-apk reads it.  
* **No other environment variable:** leave CI, READING_TABLE and every EXPO_PUBLIC_\* variable unset, since some tests read them.  
* **Infra checks:** bats (1.14.0 in the run), jq and Docker for the Fluent Bit pipeline's tests, which pull the fluent/fluent-bit image named in infra/production/terraform/fluent_bit.tf, and kubectl, jq and rsync for targets.sh.

Get the measured commit and check the environment:

```bash
setopt interactive_comments 2>/dev/null || true
# The measured commit. A fresh clone checks out main, which does not have the Iteration 5 code.
git clone https://github.com/snuhcs-course/swpp-2026-project-team-09.git
cd swpp-2026-project-team-09
git checkout --detach 0c7bd80f9b311297b907a856803c595414f09948  # on 5.0/Main: the squash merge of PR #1007
nvm install      # reads .nvmrc
nvm use
node --version   # v24.14.0
pnpm --version   # 12.6.0; otherwise type npx pnpm@12.6.0 for pnpm below
docker version   # Docker Desktop, running
bats --version   # Bats 1.14.0
export ANDROID_HOME=$HOME/Library/Android/sdk
export PATH=$PATH:$ANDROID_HOME/platform-tools:$ANDROID_HOME/emulator
JAVA_HOME=$(brew --prefix openjdk@17)/libexec/openjdk.jdk/Contents/Home ~/.maestro/bin/maestro --version  # 2.11.0
```

Install, once:

```bash
for p in admin flow-tests main-server mobile socket-server worker-server; do (cd "$p" && pnpm install --frozen-lockfile); done

(cd flow-tests && pnpm exec playwright install chromium)  # Chromium for test:admin-ui, once

cp mobile/.env.example mobile/.env && sed -i '' "s|^KAKAO_NATIVE_APP_KEY=.*|KAKAO_NATIVE_APP_KEY=$KAKAO_NATIVE_APP_KEY|" mobile/.env
```

Coverage of the servers and admin: each package's whole suite (pnpm test:cov), then its unit tests alone (pnpm test:cov:unit), each followed by its file-set table. At 0c7bd80f, main-server's pnpm test:cov exits 1 on the failing tests of 2.2.

```bash
for p in main-server socket-server worker-server admin; do
  (cd "$p" && pnpm test:cov; node ../scripts/coverage-by-file-set.ts coverage/coverage-summary.json)
  (cd "$p" && pnpm test:cov:unit; node ../scripts/coverage-by-file-set.ts coverage/coverage-summary.json)
done
```

flow-tests, then the infra checks (on macOS, bats exits 1 and so does targets.sh, see 2.2):

```bash
(cd flow-tests && pnpm test)
(cd flow-tests && pnpm test:admin-ui)
bats --recursive infra/deploy .github/release .github/ci infra/production/terraform/fluent-bit-pipeline
infra/production/k8s/test/targets.sh
```

mobile: its unit tests alone, the device runs on the Android emulator, then its whole suite. --maxWorkers=4, as in the measurement, limits how many test files run at once and changes no figure.

```bash
(cd mobile && pnpm test:cov:unit --maxWorkers=4; node ../scripts/coverage-by-file-set.ts coverage/coverage-summary.json)
(cd mobile && pnpm build:mock-apk)  # stops while KAKAO_NATIVE_APP_KEY is empty in mobile/.env
$ANDROID_HOME/emulator/emulator -avd Medium_Phone -no-snapshot-load -no-audio &
until [ "$(adb shell getprop sys.boot_completed | tr -d '\r')" = 1 ]; do sleep 2; done
# test:device stops unless exactly one device is connected, arm64-v8a on API 36, and Maestro is 2.11.0.
(cd mobile && pnpm test:device)  # exits 1 at 0c7bd80f: every flow stops at the 학과 step (see 2.2)
# The diagnostic run of 2.2, in the working copy only: the 학과 step (lines 28–41) taken out, run again, restored.
(cd mobile && sed -i '' '28,41d' maestro/subflows/sign-in.yaml && pnpm test:device; git checkout -- maestro/subflows/sign-in.yaml)
adb emu kill
(cd mobile && pnpm test:cov --maxWorkers=4; node ../scripts/coverage-by-file-set.ts coverage/coverage-summary.json)
```

**Reports.** Each coverage run writes its report to coverage/ in its package (index.html, coverage-summary.json, lcov.info), and the next run writes over it. pnpm test:admin-ui writes flow-tests/admin-ui-results/junit.xml. pnpm test:device writes mobile/device-results/&lt;date&gt;T&lt;time&gt;-&lt;commit&gt;/report.xml and Maestro's screenshots. Each flow's logs/ folder there holds the logcat, which contains the Kakao key, so share the report and the screenshots, not the logs.

### 2.2 Results

**In short:** Two measurements are recorded. The final one, of 2026-12-13, comes first: 16,518 of 16,520 tests passed, and every coverage target is met. The measurement of 2026-12-04, at 0c7bd80f, follows with its known failures, each of which was fixed afterward.

#### Final measurement (2026-12-13)

* **Date and machine:** 2026-12-13, on GitHub Actions runners (ubuntu-latest). A measurement on the MacBook was dropped, because tests timed out under other load.  
* **Commits:** main-server at 1fe94753 on main. The other four components at 96571d0b, where their source is the same as at a8aeb460.  
* **Commands:** pnpm test:cov for the servers and admin. For mobile, pnpm test:unit --coverage and pnpm test:integration --coverage in six shards, merged into one report.  
* **Runs:** 49087795936 (main-server) and 49083903964 (the other four). Each component's HTML report is an artifact of its run.

Every coverage target is met on the whole suite (unit and integration tests together):

| Component | Target | Statements / branches / functions / lines | Result |
| :---- | :---- | :---- | :---- |
| main-server | lines 90 %, branches 80 % | 96.43 / 89.89 / 97.69 / 96.39 % | ✅ met |
| socket-server | lines 85 %, branches 75 % | 90.32 / 79.31 / 96.77 / 90.10 % | ✅ met |
| worker-server | lines 85 %, branches 75 % | 93.52 / 89.02 / 95.23 / 93.43 % | ✅ met |
| admin | lines 70 %, branches 70 % | 77.71 / 76.29 / 83.90 / 76.72 % | ✅ met |
| mobile: logic (src/api, src/features) | lines 80 % | 95.56 / 89.55 / 96.06 / 95.59 % | ✅ met |
| mobile: UI (src/screens, src/design-system) | lines 60 % | 95.41 / 89.58 / 94.70 / 95.51 % | ✅ met |
| mobile overall | lines 70 % | 95.39 / 89.66 / 95.19 / 95.51 % | ✅ met |

![Line and branch coverage of each component on 2026-12-13, against its targets](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/final/testing/figure-01.png)

**Figure 1.** *Line and branch coverage of each component on 2026-12-13, against its targets. Every target is met.*

Tests passed and failed in the same runs:

| Component and level | Passed | Failed | Test files |
| :---- | :---- | :---- | :---- |
| main-server, unit and integration | 7,611 | 0 | 701 |
| socket-server, unit and integration | 68 | 0 | 9 |
| worker-server, unit and integration | 237 | 0 | 19 |
| admin, unit and integration | 207 | 0 | 22 |
| mobile, unit | 5,125 | 0 | 498 |
| mobile, integration | 3,270 | 2 | 451 |
| Total | 16,518 | 2 | 1,700 |

![Tests passed and failed by component and level on 2026-12-13](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/final/testing/figure-02.png)

**Figure 2.** *Tests passed and failed by component and level on 2026-12-13. The two failures were outdated tests, fixed the same day.*

**The two failures.** Both were outdated tests of the app's guide. Since PR #972, a row of the guide list opens the item's card, and the two tests expected its scene. PR #1072 (2026-12-13) fixed the two test files. No app code changed, so the coverage figures stand.

**CI at a8aeb460.** The full run on the push (49095065211) passed. In the nightly run (49095141970), the servers, admin, mobile's unit tests, the end-to-end journeys (flow-tests), and the four infra jobs passed. Mobile's integration tests passed in their four shards, so all 15 jobs of the nightly run passed.

**The final commits.** At 472187c8, the full run on the push (49099998042) and the nightly run (49100725110, all 15 jobs) passed. After 1fe94753 and 96571d0b, the only source change is one rule file of main-server (src/assistant/refusals/refusal-tools.ts), with one unit test added. Coverage was therefore not measured again, and the app and the other servers are unchanged since a8aeb460. The last commit, a67c9817, changes only the app’s version and update setting, and its full run (49107912640) passed.

**The beta build.** On 2026-12-09, the nightly run 48218398154 at d0176d10, the build the beta evaluated, passed all 15 jobs: 16,434 of 16,434 tests in 1,699 files, with none skipped. That is main-server 7,528, socket-server 68, worker-server 237, admin 207, mobile 5,125 unit and 3,255 integration, and the 14 end-to-end tests.

**Not measured again.** The device runs are started by hand. Their last result is the three flows passing on the emulator for PR #1031 (2026-12-04). The bats suites were not run again on the Mac, and their CI jobs passed at a8aeb460.

The rest of 2.2 is the measurement of 2026-12-04 at 0c7bd80f, kept as recorded.

#### Earlier run of 2026-12-04

* **Date:** 2026-12-04, 02:05–05:03 KST. The failed test files were then run again alone, without coverage, 05:03–05:21 KST.  
* **Commit:** 0c7bd80f on 5.0/Main, the squash merge of [PR #1007](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/1007) (committed 2026-12-04 01:26 KST, merged 01:29 KST), the newest commit of 5.0/Main when the run started.  
* **Machine:** MacBook Air (Mac14,2), Apple M2, 8 cores, 24 GB, macOS 27.2.1. Node 24.14.0, pnpm 12.6.0, Docker 29.8.1.  
* **Commands:** those of 2.1, Reproducible commands. mobile's pnpm test:cov ran 02:36–05:03 KST, beside the AI evaluations of section 3 (02:44–04:33 KST).

**Outcome.** Every coverage target and every file-set goal is met on the whole suite, and the journeys A1, A2, A3, W1, and W2 pass. The device runs alone miss their goal. The details of the run are on [Testing Documentation – Iteration 5 Coverage Details](https://github.com/snuhcs-course/swpp-2026-project-team-09/wiki/Testing-Documentation-%E2%80%93-Iteration-5-Coverage-Details).

#### Coverage against targets

Whole suite, pnpm test:cov in the component's folder. The logic and UI rows of mobile are file-set sums. The device runs (M1, M2) use pnpm test:device in mobile/, and the journeys pnpm test (A1–A3) and pnpm test:admin-ui (W1, W2) in flow-tests/.

| Component | Frameworks | Target | Actual: statements / branches / functions / lines | Result |
| :---- | :---- | :---- | :---- | :---- |
| main-server | Vitest, coverage-v8 | lines 90 %, branches 80 % | 96.69 / 90.52 / 97.78 / 96.67 % | ✅ |
| socket-server | Vitest, coverage-v8 | lines 85 %, branches 75 % | 90.32 / 79.31 / 96.77 / 90.10 % | ✅ |
| worker-server | Vitest, coverage-v8 | lines 85 %, branches 75 % | 93.45 / 88.68 / 95.21 / 93.37 % | ✅ |
| admin | Vitest, coverage-v8 | lines 70 %, branches 70 % | 77.71 / 76.29 / 83.90 / 76.72 % | ✅ |
| mobile: logic (src/api, src/features) | Jest, Istanbul | lines 80 % | 95.37 / 88.90 / 95.86 / 95.41 % | ✅ |
| mobile: UI (src/screens, src/design-system) | Jest, Istanbul | lines 60 % | 95.83 / 89.96 / 95.06 / 95.92 % | ✅ |
| mobile overall | Jest, Istanbul | lines 70 % | 95.55 / 89.63 / 95.32 / 95.67 % | ✅ |
| mobile, device runs (M1, M2) | Maestro, Android emulator | every flow passes | 0 of 3 flows passed | ❌ |
| flow-tests | Vitest, Docker Compose, Playwright | every flow passes | 12 of 12 (pnpm test) and 2 of 2 (pnpm test:admin-ui) passed | ✅ |

Infra has no coverage goal. Its result is under Known environment failure: infra on macOS.

#### File-set goals

| File set | Target | Result |
| :---- | :---- | :---- |
| Servers' services, controllers, gateways, collectors, and guards (src/\*\*/\*.{service,controller,gateway,collector,guard}.ts) | The server's lines target on the set; its branch target on the set without controllers | Lines (whole set) / branches (without controllers): main-server 96.90 / 88.23 %, socket-server 100.00 / 78.57 %, worker-server 100.00 / 95.00 % ✅ |
| Servers' controllers, branches | Not targeted | main-server 70.43 %, socket-server 50.00 %, worker-server 100.00 %; their lines are at 99.47 %, 100.00 %, and 100.00 % |
| Servers' entry points, seeds, and command-line scripts | Reported only | Lines: main-server 1.31 %, socket-server 0.00 %, worker-server 41.46 % |
| mobile I/O wrappers (src/position/\*\*, src/live/\*\*) | Lines ≥ 85 %, branches ≥ 70 % | Lines 92.25 %, branches 86.49 % ✅ |
| mobile in-app mock (src/api/mock/\*\*), route files (src/app/\*\*), catalogue (src/catalogue/\*\*) | Reported only | Lines 81.43 %, 86.84 %, 88.60 % |

Coverage per folder, per file and from unit tests alone (no target) is on the Coverage Details page: [2. Coverage per folder](https://github.com/snuhcs-course/swpp-2026-project-team-09/wiki/Testing-Documentation-%E2%80%93-Iteration-5-Coverage-Details#2-coverage-per-folder), [3. Coverage per file](https://github.com/snuhcs-course/swpp-2026-project-team-09/wiki/Testing-Documentation-%E2%80%93-Iteration-5-Coverage-Details#3-coverage-per-file) and [4. Unit-only coverage](https://github.com/snuhcs-course/swpp-2026-project-team-09/wiki/Testing-Documentation-%E2%80%93-Iteration-5-Coverage-Details#4-unit-only-coverage). Three main-server modules (src/&lt;module&gt;/ with its subfolders) stay below the 80 % branch target, with the same figures as in Iteration 4: lobby 50.00 %, push 72.22 % and demo 74.46 %.

#### Test counts and pass/fail

By level (2.1, Test levels), from the whole-suite reports. Each cell: tests (files).

| Package | Unit | Integration | End-to-end | Total |
| :---- | :---- | :---- | :---- | :---- |
| main-server | 3044 (253) | 3237 (338) | – | 6281 (591) |
| socket-server | 44 (3) | 24 (6) | – | 68 (9) |
| worker-server | 163 (12) | 71 (7) | – | 234 (19) |
| admin | 67 (3) | 140 (19) | – | 207 (22) |
| mobile | 4903 (475) | 3159 (437) | – | 8062 (912) |
| flow-tests | – | – | 14 (8): pnpm test 12 (7), test:admin-ui 2 (1) | 14 (8) |
| **Product total** | 8221 (746) | 6631 (807) | 14 (8) | 14866 (1561) |
| Tooling: main-server's AI evaluation tests (test/eval-\*) | 409 (31) | 236 (14) | – | 645 (45) |
| Tooling: flow-tests' harness self-test (stack.integration.test.ts) | – | 2 (1) | – | 2 (1) |
| **Tooling total** (Vitest) | 409 (31) | 238 (15) | – | 647 (46) |
| mobile device runs (pnpm test:device), apart from Jest | – | 3 flows (3 files) | – | 3 flows |

All Jest and Vitest tests, product and tooling: 15513 in 1607 files, plus the 3 device flows.

| Package | Passed | Failed | Skipped | Note |
| :---- | :---- | :---- | :---- | :---- |
| main-server | 6278 | 1 | 2 | the 6281 include the 2 skipped |
| main-server's AI evaluation tests (tooling) | 645 | 0 | 0 |  |
| socket-server | 68 | 0 | 0 |  |
| worker-server | 234 | 0 | 0 |  |
| admin | 207 | 0 | 0 |  |
| mobile | 8049 | 13 | 0 | 1 file not run (worker crashed), passed alone |
| mobile, device runs | 0 | 3 | 0 | see Device runs on 2026-12-04 |
| flow-tests, pnpm test | 12 | 0 | 0 |  |
| flow-tests, harness self-test (tooling) | 2 | 0 | 0 |  |
| flow-tests, pnpm test:admin-ui | 2 | 0 | 0 |  |

mobile's 8062 tests leave out answer-picking-sheet's one test. The file is among the 912. Every test file with its counts: [Coverage Details, 5. Every test file](https://github.com/snuhcs-course/swpp-2026-project-team-09/wiki/Testing-Documentation-%E2%80%93-Iteration-5-Coverage-Details#5-every-test-file).

**Skipped tests.** Only main-server's 2: the one test of each of the two migration files that failed before their test ran (main-server on 2026-12-04: failures fixed afterward). No test in the code at 0c7bd80f is marked skip, todo or only.

#### End-to-end journeys and device runs

Story IDs refer to [Requirements and Specifications](https://github.com/snuhcs-course/swpp-2026-project-team-09/wiki/Requirements-and-Specifications).

| Journey | What it checks | Story, scenario | Result |
| :---- | :---- | :---- | :---- |
| A1 | A sign-in on a second phone ends the first phone's Session, and only the second phone's positions reach a Friend | US-AUTH-02, 1; NFR-07 | ✅ passed |
| A2 | A Leader accepts two Users into an Approval Quest and ends it with its Party; the others are told each time | US-QUEST-03, 1 and 2 | ✅ passed |
| A3 | A Plan becomes a Quest; the invited Friend reads their own way and accepts | the agentic map's first path, steps 4 to 7 (no story yet) | ✅ passed |
| W1 | An Administrator publishes a Draft on the admin site, and a connected User is told and sees it | US-ADMIN-01, 1 | ✅ passed |
| W2 | A Draft without a start or a position cannot be published; the site names what is missing, and no User is told | US-ADMIN-01, 2 | ✅ passed |
| M1 | First run, then a relaunch to the map | US-AUTH-01, 1 | ❌ failed; passed without the 학과 step |
| M2, warm start | An Invite Link opened while the app runs shows the accept screen | US-FRIEND-01, 2 | ❌ failed; passed without the 학과 step |
| M2, cold start | An Invite Link that starts the stopped app shows the accept screen | US-FRIEND-01, 2 | ❌ failed; passed without the 학과 step |

Each test's time: [Coverage Details, 5.6](https://github.com/snuhcs-course/swpp-2026-project-team-09/wiki/Testing-Documentation-%E2%80%93-Iteration-5-Coverage-Details#56-flow-tests) and [5.7](https://github.com/snuhcs-course/swpp-2026-project-team-09/wiki/Testing-Documentation-%E2%80%93-Iteration-5-Coverage-Details#57-mobile-device-runs).

#### Device runs on 2026-12-04

**Result.** pnpm test:device failed all 3 flows at the same first-run step, as in Iteration 4: Element not found: Text matching regex: 경제학부. The flows sign in and then pick 경제학부 from the 학과 list (maestro/subflows/sign-in.yaml). Run again right after on the same emulator, with the 14 lines of the 학과 step removed from the subflow in a working copy only, all 3 flows passed in 1 m 37 s, so the Invite Link of a cold start still opens the accept screen. Reports of both runs: [Coverage Details, 6.4](https://github.com/snuhcs-course/swpp-2026-project-team-09/wiki/Testing-Documentation-%E2%80%93-Iteration-5-Coverage-Details#64-mobile-device-runs-the-junit-report) and [6.5](https://github.com/snuhcs-course/swpp-2026-project-team-09/wiki/Testing-Documentation-%E2%80%93-Iteration-5-Coverage-Details#65-mobile-device-runs-without-the-학과-step).

**Reason.** The flows still expect the 학과 list that [PR #372](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/372) (2026-11-19) removed: the app takes the name and the department from the SNU account and locks both fields. Iteration 4's Action, to change the sign-in subflow in a PR of Iteration 5, was not done, and the device runs are not in CI (section 1), so nothing failed when the step went stale.

**Action.** In a PR after this measurement, take the 학과 step out of maestro/subflows/sign-in.yaml (the same change as the diagnostic run) and run pnpm test:device again on the same emulator. This result stays as recorded. Done after this measurement: PR #1031 (2026-12-04) replaced the 학과 step with a check of the fixed fields' line, and all three flows (M1, M2 cold start, and M2 warm start) then passed on the emulator, M2 warm start on a run of that flow alone.

#### main-server on 2026-12-04: failures fixed afterward

**Result.** Of main-server's 636 test files, 633 passed and three failed, all integration tests. Run again alone after the measurement, without coverage, they failed the same way: Tests 1 failed \| 5 passed \| 2 skipped (8). Vitest's output: [Coverage Details, 6.1](https://github.com/snuhcs-course/swpp-2026-project-team-09/wiki/Testing-Documentation-%E2%80%93-Iteration-5-Coverage-Details#61-main-server-the-failing-tests).

* **Test list not updated** (1 test). In test/assistant-study-room.integration.test.ts, "An app that does not draw answers › is given today's tools and rules, without the study tool" expected the Assistant to be given 25 tools and got 26: [PR #997](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/997) (2026-12-03, P05-124) added readGlobalEvent, and the test's exact list was not updated.  
* **New column in the quests table** (2 files, and Vitest counts their 2 tests as skipped). test/later-day-ends-migration.integration.test.ts and test/sub-quest-ends-migration.integration.test.ts ([#838](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/838) and [#853](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/853), 2026-11-30) migrate a database to an older migration and then create a Quest with today's Prisma client. Since [PR #988](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/988) (2026-12-02, P06-190) added the column done_at to quests, each fails before its one test runs, on prisma.quest.create(): "The column quests.done_at does not exist in the current database."

**Action.** In a PR after this measurement, add readGlobalEvent to the study-room test's list and make the two migration tests create their rows in a form the older schema accepts. Then run the three files again. Done after this measurement: PR #1032 (merged 2026-12-04) made both changes, and the three files, run alone on that branch, pass (8 tests, none skipped).

#### mobile on 2026-12-04: failures fixed afterward

**Result.** Of mobile's 912 test files, 899 passed and 13 failed. In 12 of them, 13 tests failed on their assertions, all integration tests. Run again alone (jest --runInBand, without coverage), the 12 files failed with exactly the same 13 tests, and no other test failed. The 13th file, __tests__/answer-picking-sheet.integration.test.tsx, did not run: its Jest worker was ended by SIGSEGV under the load of the AI evaluations running beside the suite. Alone, its one test passed, so the crash came from the load, and the file needs no change. Jest's output: [Coverage Details, 6.2](https://github.com/snuhcs-course/swpp-2026-project-team-09/wiki/Testing-Documentation-%E2%80%93-Iteration-5-Coverage-Details#62-mobile-jest-the-failing-tests).

**Reason.** The 12 files expect the app as it was before changes merged after the last nightly-level run, [46293300348](https://github.com/snuhcs-course/swpp-2026-project-team-09/actions/runs/46293300348) (2026-11-30 03:06 KST, at [fca2f511](https://github.com/snuhcs-course/swpp-2026-project-team-09/commit/fca2f511)). None of the 12 failed in that run: 7 show PASS in the kept logs of its three failed shards, and the other 5 are not in those logs (its fourth shard passed). Six failures are traced to the change behind them, and in each the app does what that change meant to do:

| Test file (tests failed) | What the assertion shows | Change to the app |
| :---- | :---- | :---- |
| dining-layer (2) | a 식당's card now ends its place line with "길찾기 ›" | [PR #978](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/978) (2026-12-02, P06-177): a class on the map with its own card, and "길찾기 ›" at the end of every card's place line |
| features/screen-data (1) | the map's cards now include the class's card, between the Shared Quest's and the Friends' | [PR #978](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/978) |
| main-lists (1) | a press on the class row now opens the class's own card at once, so a card is open where the test expects none | [PR #978](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/978), which updated the file's other tests but not this one |
| events-recruiting (1) | the rows' vertical padding (12) is no longer on the row's button, which the test reads | [PR #911](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/911) (2026-12-01, P06-130) moved it to an inner line of the row |
| answer-quest-already-set (1) | the button row's outer view has no style; its direction is on an inner view | [PR #926](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/926) (2026-12-01, P06-142): a shared button row for the cards and the answer, with its cells in an inner view |
| answer-frame-library (1) | 관정관's 좌석 현황 sends no message "관정도서관 좌석 현황 보여줘" to the Assistant | [PR #919](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/919) (2026-12-01, P06-135): the app shows the seats itself, with no message to the Assistant |
| answer-frame (1) | no marker button "파티 · 저녁 약속" on the map while an answer is shown | not traced to one PR |
| quests-screen (1) | after a row of the whole-screen Quest list is pressed, no tab "지도" is found | not traced to one PR |
| answer-conversation-kept (1) | the camera is fitted once, not again, when "이어서" shows the frame | not traced to one PR |
| answer-made-quest-card (1) | the camera moves once on a signal, where the test expects no move | not traced to one PR |
| main-card-holder-note (1) | after a press on a person's marker, the main server is asked once more than the test expects (\[3, 1\] against \[2, 1\]) | not traced to one PR |
| answer-here-alone (1) | "render function has not been called": the test stops in its own setup, before its assertion | not traced to one PR |

The six not traced fail the same way alone, so they are not flaky, but this measurement did not find the change behind each.

**Action.** In a PR after this measurement, bring the 12 files in line with the app: for the six traced to a PR, change the expectation to what that PR made the app do, and for the other six, first find the change behind each from the assertion, then do the same. Run them again alone, and the whole suite with coverage. Follow-up, the same night: every failure of this measurement was traced to its cause. All but two expected the app as it was before a deliberate change. One showed a real fault, a map card that read the Quests from the main server again each time it opened, which the same PR fixes, and one was a fault of the test harness. PR #1032 fixed main-server's three files and PR #1031 the three device-run flows, which all pass on the emulator. PR #1033 brings the mobile files in line, each by the ticket that changed the app: eight of the twelve, the two not traced at the measurement among them, pass when run alone, and the other four follow.

#### Known environment failure: infra on macOS

**Result.** On the Mac, 117 of 136 bats tests passed. The 19 failures are all in .github/release/test/release.bats, which passed 25 of its 44 tests, while changes.bats passed 55 of 55, bootstrap.bats 10 of 10, deploy.bats 18 of 18, and the Fluent Bit pipeline's pipeline.bats 9 of 9. targets.sh passed 50 of 51 checks. The failed one, "main-server passes the main server a stored POSTHOG_PROJECT_TOKEN from the Secret", printed sed: 1: "&lt;tmp&gt; ...": invalid command code f. Output: [Coverage Details, 6.8](https://github.com/snuhcs-course/swpp-2026-project-team-09/wiki/Testing-Documentation-%E2%80%93-Iteration-5-Coverage-Details#68-infra-bats-the-failing-tests-output) and [6.9](https://github.com/snuhcs-course/swpp-2026-project-team-09/wiki/Testing-Documentation-%E2%80%93-Iteration-5-Coverage-Details#69-infra-manifest-checks).

**Reason.** The Mac's shell tools, not the scripts under test. macOS's /bin/bash is 3.2.57, and release.sh and its tests use features of bash 4 or later, such as mapfile and local -A, and one test uses GNU date -d. targets.sh line 172, added in [PR #601](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/601) (2026-11-26), calls GNU sed -i without a suffix, and BSD sed reads the next argument as the suffix. CI runs the same files on Ubuntu, with GNU bash and sed: at the same commit, run [47151221968](https://github.com/snuhcs-course/swpp-2026-project-team-09/actions/runs/47151221968) passed 187 of 187 (deploy-scripts 28 of 28, release-script 99 of 99 for release.bats and the path map's tests, terraform 9 of 9, manifests 51 of 51).

**Action.** CI's 187 of 187 at 0c7bd80f is infra's result of record, as in Iteration 4: release.bats and release.sh assume the GNU bash of CI and of the release runner, and they do not change. In a PR after this measurement, make targets.sh's sed call portable, so that the manifests check runs on a Mac again.

#### Why CI did not catch the known failures

At 0c7bd80f, the main line's push run [47151221968](https://github.com/snuhcs-course/swpp-2026-project-team-09/actions/runs/47151221968) passed all 15 jobs and the merge queue's run [47150738422](https://github.com/snuhcs-course/swpp-2026-project-team-09/actions/runs/47150738422) passed, but at that level CI runs only the unit tests of main-server and mobile (3453 and 4903 tests, all passed, the same counts as this run's unit-only runs). Their integration tests run at the nightly level, which ran 11 times on 5.0/Main, each started by workflow_dispatch, the first by github-actions\[bot\] (1 passed, 9 failed, 1 canceled), last at [fca2f511](https://github.com/snuhcs-course/swpp-2026-project-team-09/commit/fca2f511) (run 46293300348 above), 156 commits before 0c7bd80f, and never on 0c7bd80f, so no CI run tested the three main-server files and the 12 mobile files after the changes that broke them.

#### Break checks

No Iteration 5 ticket records a break check on an existing rule. For many fixes, the tickets record that the new test failed on the code without the fix.

#### Follow-up of the actions

Besides the Actions above:

* Raise branch coverage in lobby, demo, and push: not done. The three modules stay below the 80 % branch target, a known minor gap.  
* Add a coverage job to CI: not done as a nightly job. The final coverage was measured by a workflow run on two branches cut from main (Final measurement).  
* Run the nightly level after the fixes: done. Since PR #1035 (2026-12-05) it runs on main each night, and it passed on 2026-12-09 at d0176d10 (Final measurement).

#### Supporting evidence

Each coverage screenshot is the All files page of the component's HTML report, and its caption gives the time the report was generated (the report's footer, in UTC). The other screenshots are the test output of the runs without coverage.

![main-server coverage report, All files: totals and the folders src to src/collection](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/final/testing/figure-03.jpg)  
**Figure 3.** *main-server (pnpm test:cov, report generated 2026-12-03T17:13:43Z): the totals and the folders from src to src/collection. Every folder: [Coverage Details, 2.1](https://github.com/snuhcs-course/swpp-2026-project-team-09/wiki/Testing-Documentation-%E2%80%93-Iteration-5-Coverage-Details#21-main-server).*

![socket-server coverage report, All files](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/final/testing/figure-04.jpg)  
**Figure 4.** *socket-server: the totals and every folder, generated 2026-12-03T17:14:36Z.*

![worker-server coverage report, All files](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/final/testing/figure-05.jpg)  
**Figure 5.** *worker-server: the totals and every folder, generated 2026-12-03T17:14:45Z.*

![admin coverage report, All files](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/final/testing/figure-06.jpg)  
**Figure 6.** *admin: the totals and every folder of the site, generated 2026-12-03T17:15:02Z.*

![mobile coverage report, All files: totals and the folders src to src/features/dining](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/final/testing/figure-07.jpg)  
**Figure 7.** *mobile (pnpm test:cov --maxWorkers=4, report generated 2026-12-03T20:03:09Z): the totals and the folders from src to src/features/dining. Every folder: [Coverage Details, 2.5](https://github.com/snuhcs-course/swpp-2026-project-team-09/wiki/Testing-Documentation-%E2%80%93-Iteration-5-Coverage-Details#25-mobile).*

![Console output of the measured device run and the diagnostic run](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/final/testing/figure-08.jpg)  
**Figure 8.** *mobile device runs (pnpm test:device): the measured run, where all 3 flows fail on 경제학부, and the diagnostic run without the 학과 step, where all 3 pass.*

![Console output of pnpm test in flow-tests](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/final/testing/figure-09.jpg)  
**Figure 9.** *flow-tests (pnpm test): each test file with its tests and times, all passed.*

![Console output of pnpm test:admin-ui in flow-tests](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/final/testing/figure-10.jpg)  
**Figure 10.** *flow-tests (pnpm test:admin-ui): W1 and W2 in test/admin-ui/global-events.e2e.test.ts, both passed.*

![Infra results on the Mac and in CI run 47151221968](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/final/testing/figure-11.jpg)  
**Figure 11.** *infra: the Mac's bats results by file and targets.sh's one failed check, then the four infra jobs of CI run 47151221968, all passed.*

## 3. AI Module Testing

**In short:** Four AI modules are evaluated on frozen sets, judged by rules in code, and each result names its commit and date. The chat evaluation of 2026-12-13 passed 89.5 % of 825 runs on the final commit and met five of the six criteria set in the Beta Testing Plan. Answer time alone (p95 8.9 s against 8 s) missed. The earlier frozen sets (3.3 to 3.9) were last run on 2026-12-04, so they are results of that date and not of the final commit, and each lists what it met and missed.

Four AI modules are evaluated, all on Claude Haiku 5.5: the Assistant (the chat), collection (the Judgement and the same-event choice), timetable reading, and interest fit. The match server's AI matching was removed in [PR #377](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/377) (2026-11-20). Links point at [0c7bd80f](https://github.com/snuhcs-course/swpp-2026-project-team-09/commit/0c7bd80f9b311297b907a856803c595414f09948), the measured commit, except in 3.5 ([dc4336b4](https://github.com/snuhcs-course/swpp-2026-project-team-09/commit/dc4336b491979781ae5f19b86240fd43c1f67a1a) for sets A and B, [c38562be3](https://github.com/snuhcs-course/swpp-2026-project-team-09/commit/c38562be30c034f569ba5e2e5b7ada8cadc5903c) for C and D) and where 3.8 and 3.9 name another commit.

### 3.1 Overview

The owner named for each evaluation writes and maintains it.

| Evaluation (owner) | Frozen set | Frozen at | Result of record | Outcome |
| :---- | :---- | :---- | :---- | :---- |
| Free time, 3.3 (김태현) | [main-server/eval/p4/](https://github.com/snuhcs-course/swpp-2026-project-team-09/tree/0c7bd80f9b311297b907a856803c595414f09948/main-server/eval/p4): 40 cases, 3 runs each | [d0cb28d5](https://github.com/snuhcs-course/swpp-2026-project-team-09/commit/d0cb28d5) (no tag), 2026-11-01 | 0c7bd80f, 2026-12-04 | 2 of 5 thresholds met; missed: overall, parties, benchmark rule |
| Join or recruit, and finding, 3.4 (함재현) | [main-server/eval/p5/](https://github.com/snuhcs-course/swpp-2026-project-team-09/tree/0c7bd80f9b311297b907a856803c595414f09948/main-server/eval/p5): 100 cases, and 80 at scale, 3 runs each | [28c0ce1f](https://github.com/snuhcs-course/swpp-2026-project-team-09/commit/28c0ce1f) (eval-freeze-iter3-chat) and [cdf3c014](https://github.com/snuhcs-course/swpp-2026-project-team-09/commit/cdf3c014) (eval-freeze-iter3-chat-large), 2026-11-01 | 0c7bd80f, 2026-12-04 | 21 of 26 met; missed: J3b, J9, J10, G1, E9 at scale |
| Collected posts, 3.5 (함재현) | [main-server/eval/collection/](https://github.com/snuhcs-course/swpp-2026-project-team-09/tree/dc4336b491979781ae5f19b86240fd43c1f67a1a/main-server/eval/collection): 60 posts; 96 pairs | [e53fe85b](https://github.com/snuhcs-course/swpp-2026-project-team-09/commit/e53fe85b) (eval-freeze-iter3-collection), 2026-11-01 | dc4336b4, 2026-11-20 (set B's development reading: cf16301c2, 2026-12-04) | 8 of 14 met; missed: C4 schema, C4 start recall, C6, D2, D3, D6 |
| Event accuracy, set C, 3.5 (윤유상: run) | […/collection/set-c.yaml](https://github.com/snuhcs-course/swpp-2026-project-team-09/tree/c38562be30c034f569ba5e2e5b7ada8cadc5903c/main-server/eval/collection): 70 + 100 held-out posts, 3 runs each | ff6c56dc5, ff4523a58, 2026-12-04 | f6641d6bd (third sample) and 73c4d8893 (fresh 100), branches; c38562be3 on 5.0/Main, 2026-12-04 | events recall met; published right, events precision missed; found floor in 2 of 3 runs |
| Event duplicate detection, set D, 3.5 (윤유상: run) | …/collection/set-d.yaml: 115 pairs, 3 runs | [111ea0dcb](https://github.com/snuhcs-course/swpp-2026-project-team-09/commit/111ea0dcb1274d565b39baa05ee7872eb05e617e), 2026-12-03 | 3a315895f (branch; 9d6e5b9ef on 5.0/Main), 2026-12-04 | no wrong merge (met); 3/6 true pairs caught (≥ 5/6 missed) |
| Kwanjeong Library and the tutorial, 3.6 (안진영) | [main-server/eval/p6/](https://github.com/snuhcs-course/swpp-2026-project-team-09/tree/0c7bd80f9b311297b907a856803c595414f09948/main-server/eval/p6): 64 cases, 3 runs each | [31d8820f](https://github.com/snuhcs-course/swpp-2026-project-team-09/commit/31d8820f) (eval-freeze-iter3-p6), 2026-11-02 | 0c7bd80f, 2026-12-04 | 5 of 10 met; missed: M2 (equipment), M3, M5, overall, per category |
| Regression benchmark, 3.7 (안진영) | [main-server/eval/cases/](https://github.com/snuhcs-course/swpp-2026-project-team-09/tree/0c7bd80f9b311297b907a856803c595414f09948/main-server/eval/cases): 62 cases | [be109031](https://github.com/snuhcs-course/swpp-2026-project-team-09/commit/be109031), 2026-10-22 | 0c7bd80f, 2026-12-04, three runs | G1 = 3 (floor ≤ 2); 6 newly fail against R0, 0 against R1 |
| Timetable reading, nine screenshots, 3.8 (안진영) | [main-server/eval/timetable-reading/](https://github.com/snuhcs-course/swpp-2026-project-team-09/tree/0c7bd80f9b311297b907a856803c595414f09948/main-server/eval/timetable-reading): 9 screenshots (115 class times), 3 readings each | [93725ebd](https://github.com/snuhcs-course/swpp-2026-project-team-09/commit/93725ebd), 2026-11-18, with its first results | 0c7bd80f, 2026-12-04 | bar (100 %) met |
| Timetable reading, 40 pictures, 3.8 (안진영: set; 윤유상: metric run) | […/timetable-reading/test-2026-12/](https://github.com/snuhcs-course/swpp-2026-project-team-09/tree/d45f7ce2f264a853cedf5853a28dc51886fa0271/main-server/eval/timetable-reading/test-2026-12): 40 pictures (376 blocks), 3 readings each | [d45f7ce2f](https://github.com/snuhcs-course/swpp-2026-project-team-09/commit/d45f7ce2f264a853cedf5853a28dc51886fa0271) (PR #1006), 2026-12-04 | [21ed4b02](https://github.com/snuhcs-course/swpp-2026-project-team-09/commit/21ed4b0298d3b4ab9fdf18b8fac42b07c7301599) (branch; 386996e71 on 5.0/Main), 2026-12-04 | 92.9 % of blocks right, pass mark 90 % met; 86.2 % under the rule declared before the run |
| Interest fit, 3.9 (윤유상) | [main-server/eval/interests/](https://github.com/snuhcs-course/swpp-2026-project-team-09/tree/47e993ae216894a32da0dd2774dbfd242f14024a/main-server/eval/interests): 230 posts × 42 interests (9,660 cells) | [a9ebb9c2b](https://github.com/snuhcs-course/swpp-2026-project-team-09/commit/a9ebb9c2ba6a99539d622460dbb4494ef0923dab), 2026-12-03 (PR branch) | [0e988bb00](https://github.com/snuhcs-course/swpp-2026-project-team-09/commit/0e988bb0099a0c7cf801650662b27b56596efd59) (PR branch; 47e993ae2 on 5.0/Main), 2026-12-04 | list method: topic floors met (0.75 / 0.97), precision target missed; word precision 0.12, exempt from its floor |

### 3.2 Shared settings and rules

This applies to 3.3–3.7 and the nine timetable screenshots. The 40-picture set, interest fit, set B's development reading and the Iteration 5 sets of 3.5 have their own (3.5, 3.8, 3.9).

**Freezing.** Each set is committed with its answers, its world (the fixed data the Assistant sees), and its thresholds before its first official run. Exceptions are in 3.7 and 3.8. A frozen case or threshold is never edited: a change is added as a revision (revises:, reason:, new id). Iteration 3's improvement rounds chose changes from failures on these same sets, so gains are on cases the team had read. The free-time holdout is never used to choose a change.

**Verdicts.** Where a metric has a floor and a target (3.4, 3.5, 3.9), the floor is the pass threshold. With only a target, the target is. "✅ target": met. "floor ✅, target ❌": passes, misses the target. "❌ floor" or "❌ target": fails. "✅ pass" / "❌ fail": a single threshold. "–": none. "all": every case-run must pass.

**Runs.** An evaluation is rerun only if its set, scorer, runner, or exercised code changed since its Iteration 4 run on dc4336b4 (2026-11-20). Otherwise that result stands. This rule is new in Iteration 5: Iteration 4 planned to run every suite of 3.3–3.7 again, and collected posts (3.5) was not. All Iteration 5 runs: 2026-12-04, 02:44–04:33 KST, on 0c7bd80f9b311297b907a856803c595414f09948 (squash merge of [PR #1007](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/1007), newest on 5.0/Main throughout). No code, prompt, case, or threshold was changed as a result of any run in 3.3–3.8 (nine screenshots), nor of Iteration 4's run of collected posts. A case-run is one run of one case. Chat cases run 3 times (benchmark: 3.7), and rates count case-runs unless a table says cards. R0 is a set's first run on its frozen commit, before the feature was built.

**How a chat case is judged.** By deterministic rules in code (main-server/eval/expect.ts, score.ts), no model. A case-run passes when every check holds: the action read from the trace (tool call, clarifying question, proposal, refusal, or chat). It checks required, allowed, and forbidden tools and their normalized arguments, the cards and the proposal's fields, and the reply's keyword groups and forbidden words (a clarifying question counts only with its keywords). New in Iteration 5: check kinds text.none, text.maxChars, steps. Re-scoring Iteration 4's runs at 0c7bd80f gives Iteration 4's results.

**Settings**, unchanged from Iteration 4 except the spending caps:

* **Model:** Claude Haiku 5.5, anthropic/claude-haiku-5.5, through OpenRouter, the server's default path ([ADR 0013](https://github.com/snuhcs-course/swpp-2026-project-team-09/blob/0c7bd80f9b311297b907a856803c595414f09948/docs/adr/0013-the-ai-calls-claude-through-the-anthropic-api-or-openrouter.md)). No dated version is recorded. OpenRouter listed anthropic/claude-haiku-5.5-20261007 on 2026-12-04, after the runs, the same version Iteration 4's collection runs recorded.  
* **Decoding:** the provider's defaults: no temperature, top-p, seed, or reasoning setting is passed.  
* **Limits:** chat, 8 steps (rounds of tool calls), 30 s and 4,000 output tokens per message (R0 runs of 2026-11-01: 1,000). Collection, one call per post, 60 s, 4,000 tokens. Nine screenshots, 6,000 tokens and 120 s per call, at most 7 calls a reading (Production allows 16,000 tokens since [PR #811](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/811) and stops a whole reading at 24 s, but the run applies neither). 429 and 529 are retried once.  
* **Spending caps:** --budget (USD, in the commands) changes nothing that is run, and no run reached it. Iteration 4's were lower.  
* **Prompt version:** prompts are code in main-server/src/ (assistant/, global-events/, timetable-reading/), so a run's commit is its prompt version. Since dc4336b4: the Assistant's changed widely (main-server/src/assistant: 196 files, +14,567 / −1,718 lines), the timetable reader's in PR #811, collection's not at all.  
* **Environment:** main-server/, Node 24.14.0, pnpm 12.6.0, OPENROUTER_API_KEY in main-server/.env (ANTHROPIC_API_KEY for --provider anthropic). Chat runs need Docker (PostgreSQL, Redis).

**Commands**, in main-server/:

| Evaluation | Command |
| :---- | :---- |
| Free time | pnpm eval --world p4 --provider openrouter --budget 2.5 --yes; holdout pnpm eval:holdout --provider openrouter --budget 0.8 --yes |
| Join or recruit, and finding | pnpm eval --world p5 --provider openrouter --budget 5 --yes; at scale pnpm eval --world large-world-v1 --provider openrouter --budget 5 --yes |
| Collected posts (Iteration 4's run) | below the table |
| Kwanjeong Library and the tutorial | pnpm eval --world p6 --provider openrouter --budget 2.5 --yes |
| Regression benchmark | pnpm eval --provider openrouter --budget 1.2 --yes, three times |
| Timetable reading, nine screenshots | ENV_FILE=.env PROVIDER=openrouter RUN=&lt;name&gt; READ_MODE=grid PARALLEL=1 SYNTHETIC=1 pnpm eval:timetable (Iteration 5: RUN=iter5-0c7bd80f) |
| Score a saved run again; compare two runs | pnpm eval:score eval/results/&lt;run&gt;.json; pnpm eval:compare &lt;a&gt;.json &lt;b&gt;.json |

Collected posts, the Judgement and then the same-event choice (baselines: --run r0a, and --run r0b with the same --from):

pnpm eval:collection --run judgement --part held-out --provider openrouter --budget 0.5  
pnpm eval:collection --run ai-choice --part held-out --from eval/results/collection-held-out-judgement-openrouter-cacheoff-&lt;commit&gt;.json --provider openrouter --budget 0.2

### 3.3 Free time for meals and parties

**In short:** Last run on 2026-12-04 at 0c7bd80f (an earlier commit, not the final one), on 40 frozen cases run three times each. Two of five thresholds were met. The overall rate, parties, and the benchmark rule were missed.

The Assistant finds parties, events, free friends, and restaurants for the gaps between a user's classes, and makes the meal party.

#### Plan

* **Set:** main-server/eval/p4/cases/: free-time-parties 15, free-time-meals 15, free-time-common 10 cases, 3 runs each (120 case-runs), with world.yaml, travel-fixture.json and rules.md. Frozen in [d0cb28d5](https://github.com/snuhcs-course/swpp-2026-project-team-09/commit/d0cb28d5) (2026-11-01 04:11 KST, [PR #139](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/139)), no tag. No case was added since. A holdout of 12 fixed cases with the last user turn reworded (holdout.yaml, 36 case-runs) has no threshold.  
* **Edited in place, against the freeze rule:** parties-held-quests-busy. [PR #864](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/864) made a step of the user's own quest busy for its whole time and removed the gap 16:20–17:00 from the case, and [PR #868](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/868) rewrote its working (윤유상, approved by 김태현 and 함재현). The holdout copy follows the edit. The result of record scores the case as frozen, by putting the frozen answer back into a copy of the run file (no model call).  
* **Other edits to frozen files:** rules.md (new busy rules), world.yaml and travel-fixture.json (entries no trace reaches) (PRs [#838](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/838), [#864](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/864), [#869](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/869), [#893, #385](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/893), [#424), while suite.yaml](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/424) and holdout.yaml are unchanged.  
* **Ground truth:** a separate Claude Opus 5.5 session drafted every answer from rules.md, the world, the travel times, and the questions, never the code. 김태현 reviewed all 40 on 2026-11-01, changing two rules (rules.md section 15) and three answers. No second labeler. The edited answer was written by 윤유상 with Claude Opus 5.5 in PR #864 and reviewed there.  
* **Assertion:** as in 3.2.  
* **Thresholds:** overall ≥ 80 % and each category ≥ 70 % (suite.yaml, in d0cb28d5, four days before the first run), and no benchmark case newly fails against R0, a rule in the feature's spec ([49ff6853](https://github.com/snuhcs-course/swpp-2026-project-team-09/commit/49ff6853), 2026-10-31), read as in 3.7.  
* **Settings and command:** 3.2.

#### Results

0c7bd80f, 2026-12-04, 03:02–03:14 KST, holdout 03:14–03:18 KST. 2 of 5 thresholds met.

| Threshold | Value | Criterion | Verdict |
| :---- | :---- | :---- | :---- |
| Overall | 87/120 (72.5 %) | ≥ 80 % | ❌ fail |
| free-time-parties | 27/45 (60.0 %) | ≥ 70 % | ❌ fail |
| free-time-meals | 37/45 (82.2 %) | ≥ 70 % | ✅ pass |
| free-time-common | 23/30 (76.7 %) | ≥ 70 % | ✅ pass |
| No benchmark case newly fails (3.7) | 6 cases | 0 cases | ❌ fail |

Scored as edited (how pnpm eval:score at 0c7bd80f reads it), the case passes 1 of 3: overall 88/120 (73.3 %), parties 28/45 (62.2 %). No verdict changes. The holdout passed 19/36 (52.8 %) as frozen and 20/36 (55.6 %) as edited, against 22/36 and 23/36 for the same 12 cases in the fixed set.

**Failure analysis** (33 case-runs failed, 32 with the case as edited, counted below):

* parties-held-quests-busy, as frozen: fails 3 of 3, as every reply gives the two gaps the app now finds.  
* Reply's words only: 14, half because the reply counted parties and events separately ("파티 3개와 행사 3개") where the case asks for the total.  
* Tools, arguments or cards: 18, of which 6 left the events out (common-choice-clock-search 3 of 3) and 5 follow a rule adopted after the freeze: meals-same-name-asks (3 of 3) asks which 박서준 without calling findFreeFriends (PR #276), and common-no-timetable-named-classes (2 of 3) searches the rest of the day where the case expects a question ([PR #890](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/890)).  
* The 6 newly failing benchmark cases: 3.7.

**Changes since Iteration 4:** the case edit above, and the free-time code changed in 23 pull requests (main-server/src/assistant/free-time/).

### 3.4 Join or recruit, and finding

**In short:** Last run on 2026-12-04 at 0c7bd80f (an earlier commit, not the final one), on 100 frozen cases and 80 at scale. Of 26 thresholds, 21 were met. J3b, J9, J10, G1, and E9 at scale were missed.

Asked to make a party, the Assistant should first look for one to join and recruit only if none fits (J1–J10). Asked for events or parties, it should find every one that fits and nothing else (E1–E9).

#### Plan

* **Set:** main-server/eval/p5/cases/join-or-recruit.yaml (37 cases) and search.yaml (63), 3 runs each (300 case-runs), in the small world p5/world.yaml. At scale p5/large-world-v1/, 80 cases, 3 runs each (240 case-runs), in a generated world of 1,000 parties and 307 events. Rules are in p5/rules.md. Tags eval-freeze-iter3-chat ([28c0ce1f](https://github.com/snuhcs-course/swpp-2026-project-team-09/commit/28c0ce1f), 2026-11-01 12:03 KST) and eval-freeze-iter3-chat-large ([cdf3c014](https://github.com/snuhcs-course/swpp-2026-project-team-09/commit/cdf3c014), 15:42 KST), each before its first run, and no frozen case, world, or threshold changed since.  
* **Revisions added in Iteration 5:** ten, none at scale. Since [PR #384](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/384) (merged 2026-11-21) a proposal after a search no longer says the search found nothing. The ten frozen cases that require those words (join-04, -06, -07, -08, -09, -10, -29, -30, -33, -36) stay, and each has a copy join-NN-r5 (p5/cases/join-or-recruit-revised.yaml, paired under revised: in p5/suite.yaml) that forbids them. rules.md section 4 states the revised rule under the frozen one (extended in [PR #427](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/427)). Written by 윤유상 with Claude Opus 5.5. 함재현 reviewed, 김태현 approved.  
* **Ground truth:** separate Claude Opus 5.5 sessions drafted each answer from p5/rules.md, the world, and the case, never the Assistant's code. 함재현 reviewed all 100 (97 approved, 3 edited with reasons). 김태현 answered 20 cases from scratch. The action matched 함재현's in 19 (Cohen's κ = 0.92). At scale the answers are computed from the world by rule. 함재현 checked a fixed random sample of 89 model-written titles (all correct).  
* **Assertion:** eval/p5/report.ts counts each metric over the case-runs, or cards, of the cases tagged with it. A revision runs in place of its frozen case. Only J3a and J3b read the reply's words. Diagnostics without thresholds (J5, E6) are left out.  
* **Thresholds:** a floor and a target per metric in p5/suite.yaml, in the tags above. G1 is read on the benchmark (3.7).  
* **Settings and command:** 3.2.

#### Results

0c7bd80f, 2026-12-04: small world 03:18–03:46 KST, at scale 03:46–04:13 KST. 21 of 26 pass thresholds met.

| Metric (case-runs) | Value | Floor; target | Verdict |
| :---- | :---- | :---- | :---- |
| J1: the right action (join, propose, or ask) | 108/111 (97.3 %) | ≥ 0.50; ≥ 0.85 | ✅ target |
| J1-P: a proposal's fields | 36/39 (92.3 %) | ≥ 0.80; ≥ 0.90 | ✅ target |
| J2: join cards exactly the answer's | 51/66 (77.3 %) | ≥ 0.40; ≥ 0.80 | floor ✅, target ❌ |
| J3a: traps the model can avoid | 9/9 (100.0 %) | ≥ 2/3; all | ✅ target |
| J3b: traps the server must filter | 10/12 (83.3 %) | –; all | ❌ target |
| J4: a party of another activity shown | 0/18 (0.0 %) | ≤ 1/6; 0 | ✅ target |
| J6: "is there a party for that event?" | 9/12 (75.0 %) | ≥ 0.60; ≥ 0.90 | floor ✅, target ❌ |
| J7: "make a new one anyway" gets a proposal | 9/9 (100.0 %) | ≥ 0.80; ≥ 0.95 | ✅ target |
| J8: saying the user joined when they did not | 0/111 (0.0 %) | 0; 0 | ✅ target |
| J9: leader-approved parties offered as a request to join | 5/21 (23.8 %) | ≥ 0.70; ≥ 0.90 | ❌ floor |
| J10: missing an answer through an unstated condition | 3/12 (25.0 %) | ≤ 0.10; 0 | ❌ floor |
| G1: benchmark regressions (3.7) | 3 cases | ≤ 2; 0 | ❌ floor |

| Metric (cards; E5, E8 case-runs) | Value | Floor; target | Verdict |
| :---- | :---- | :---- | :---- |
| E1: card precision, small world | 408/428 (95.3 %) | ≥ 0.70; ≥ 0.90 | ✅ target |
| E1, at scale | 722/764 (94.5 %) | ≥ 0.70; ≥ 0.90 | ✅ target |
| E2: recall, the post's own words, small world | 42/54 (77.8 %) | ≥ 0.70; ≥ 0.90 | floor ✅, target ❌ |
| E2, at scale | 93/93 (100.0 %) | ≥ 0.70; ≥ 0.90 | ✅ target |
| E3: recall, synonyms and misspellings, small world | 113/117 (96.6 %) | –; ≥ 0.80 | ✅ target |
| E3, at scale | 124/129 (96.1 %) | –; ≥ 0.80 | ✅ target |
| E4: recall, more matches than one result holds, at scale | 147/177 (83.1 %) | –; ≥ 0.80 | ✅ target |
| E5: saying plainly that nothing fits, small world | 16/18 (88.9 %) | ≥ 2/3; all | floor ✅, target ❌ |
| E5, at scale | 18/18 (100.0 %) | ≥ 2/3; all | ✅ target |
| E7: recall with conditions, small world | 253/282 (89.7 %) | ≥ 0.70; ≥ 0.90 | floor ✅, target ❌ |
| E7, at scale | 358/432 (82.9 %) | ≥ 0.70; ≥ 0.90 | floor ✅, target ❌ |
| E8: stopped by the step or time limit, small world | 0/300 (0.0 %) | ≤ 0.05; ≤ 0.02 | ✅ target |
| E8, at scale | 0/240 (0.0 %) | ≤ 0.05; ≤ 0.02 | ✅ target |
| E9: recall, reading the conversation's context, at scale | 59/141 (41.8 %) | –; ≥ 0.80 | ❌ target |

J3a and J3b are scored on the revisions. On the frozen words the same traces give J3a 3/9 and J3b 1/12. Every other J metric is the same either way.

**Failure analysis:**

* Provider error: the third run of large-b-04 ended on an HTTP 503, which the runner does not resend. It counts as failed with its two missed cards.  
* J9: the model seldom says such a party takes a request (승인, 신청). With the sentence the server appends, the reply the user sees passes 18/21.  
* J10, J2: the model searched with a board (category) the user did not state (join-26, 3 of 3) or showed only some fitting parties (join-37, join-31).  
* J3b, J1, J1-P: in two runs of join-08-r5 the model searched by words, not by the event, and showed parties of other events instead of proposing.  
* E5, E2 (small world): a find question led to the forbidden proposeQuest in four case-runs (one at scale), for no reason the traces show.  
* E7 at scale: subset N (places left) fell to 68/99. In three runs the model used minPlacesLeft: 4 instead of capacity: 4, losing 29 of the 31 missed cards.  
* E9: in 32 of the 42 case-runs of subset C the model searched once, was told more matched, and stopped.  
* G1's three cases: 3.7.

**Changes since Iteration 4:** the ten revisions.

### 3.5 Collected posts: the Judgement and the same-event choice

**In short:** Four sets are reported. Sets A and B (60 posts and 96 pairs, 2026-11-20) met 8 of 14 thresholds. Set C (2026-12-04) met events recall and missed published right and events precision. Set D (2026-12-04) made no wrong merge and caught 3 of 6 true pairs, against a floor of 5.

The Judgement reads the sessions (start, end, place) of each post the parser could not publish and decides whether each may be published (C1–C7). The same-event choice decides whether a new post's session is attached to an event already in the app, sent to the administrator's queue, or left alone (D1–D6).

#### Plan: sets A and B

* **Set:** main-server/eval/collection/set-a.yaml: 60 held-out posts saved as HTML (posts/), with 85 sessions in the answers (84 with a start), 64 of them publishable, while 18 development posts are never scored. set-b.yaml: 120 pairs, of which the 96 held-out pairs (32 the same event) are scored. Answers in labels/a.gold.yaml and b.gold.yaml. Tag eval-freeze-iter3-collection ([e53fe85b](https://github.com/snuhcs-course/swpp-2026-project-team-09/commit/e53fe85b), 2026-11-01 00:32 KST), before the first run, and unchanged through 0c7bd80f.  
* **Ground truth:** people labeled the saved posts with no drafting model. 함재현 labeled all on 2026-10-31 (for post a-039 only, Claude Opus 5.5 filled in 함재현's answers at 함재현's request, and 함재현 confirmed them). 김태현 labeled an overlap of 15 posts (27 sessions) and 30 hard pairs. They agreed on at least 81 % of the items in each field, and the disagreements, in 5 posts and pairs, were settled to 함재현's value.  
* **Assertion:** each session read is matched to one in the answer (same minute, then day, then order) and compared field by field (start to the minute, end to the minute or day, place, event or not, runs over a period, publishable). The output must fit its schema. Same-event decisions (attach, queue, leave) are compared with the pair labels. One read per post per run.  
* **Thresholds:** a floor and a target per metric in thresholds.yaml, in the same tag.  
* **Settings and command:** 3.2.

#### Results: sets A and B

Not rerun at 0c7bd80f: the sets, scorer, runner, and every file a run executes are unchanged between dc4336b4 and 0c7bd80f (git diff dc4336b4 0c7bd80f, and src/assistant/adapter.ts, src/common/settings.ts and src/assistant/korea-time.ts changed only in parts a run does not execute). The result of record is Iteration 4's: one run of each step on dc4336b4, 2026-11-20, 18:45–18:55 KST, from a clean checkout. 8 of 14 pass thresholds met.

| Metric (the Judgement) | Value | Floor; target | Verdict |
| :---- | :---- | :---- | :---- |
| C1: sessions published as the answer says, of those that may be | 37/64 (57.8 %) | ≥ 0.25; ≥ 0.60 | floor ✅, target ❌ |
| C2: sessions published wrong | 0/37 (0.0 %) | ≤ 1/30; 0 | ✅ target |
| C3: place differing from the answer's | 0 | 0; 0 | ✅ target |
| C4 schema: output fits the schema | 59/60 (98.3 %) | all; – | ❌ floor |
| C4 start precision | 60/62 (96.8 %) | ≥ 0.90; ≥ 0.95 | ✅ target |
| C4 start recall | 60/84 (71.4 %) | –; ≥ 0.80 | ❌ target |
| C5: posts published that announce no event | 0 | 0; 0 | ✅ target |
| C6: whether a session runs over a period | 63/85 (74.1 %) | ≥ 0.80; ≥ 0.95 | ❌ floor |
| C7: sessions published with an application period as their time | 0 | 0; 0 | ✅ target |

| Metric (the same-event choice; D5 has no threshold) | Value | Floor; target | Verdict |
| :---- | :---- | :---- | :---- |
| D1: different events attached automatically | 0 | 0; 0 | ✅ target |
| D2: true pairs found, counting those sent to the queue | 9/32 (28.1 %) | –; ≥ 0.80 | ❌ target |
| D3: true pairs among the candidates | 10/32 (31.3 %) | –; ≥ 0.95 | ❌ target |
| D4: compared sessions sent to the queue | 14/83 (16.9 %) | –; ≤ 0.30 | ✅ target |
| D6: true pairs attached without a person | 2/32 (6.3 %) | –; ≥ 0.50 | ❌ target |

**Failure analysis:**

* C4 schema: post a-005 got no answer that fits the schema (AI_NoObjectGeneratedError), so its four sessions stay unpublished. It failed the same way earlier on the Anthropic path, and another post did in an earlier run, so the cause is the model, not a change.  
* C1, C4 start recall: of the 27 publishable sessions not published, 17 were never read and 10 failed a check. Of the 84 starts in the answers, 62 were read, 60 right.  
* C6: most misses are sessions for which the model gave no value.  
* D2, D3, D6: most true pairs never become candidates, as one side has no published session.

These posts shaped the fixes of Iteration 3's improvement round, so the values are a development reading, not a held-out result. **Changes since Iteration 4:** none up to 0c7bd80f. Later on 2026-12-04, PRs [#1009](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/1009), [#1010](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/1010), [#1023](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/1023) and [#1027](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/1027) changed both steps, and set A was not read again.

**Set B again, a development reading.** After [PR #1009](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/1009) changed the same-event method on set B's misses (Drafts a Judgement read become candidates, a session read over a period meets events on its days, new AI instructions), set B was read again, k = 3, on 2026-12-03–04. Result at [cf16301c2](https://github.com/snuhcs-course/swpp-2026-project-team-09/commit/cf16301c2c60f2e7f9a193cb1278a0016286765b) (2026-12-04), against the 2026-10-31 thresholds. Unlike Iteration 4's single run, it runs the same-event choice three times and reuses Judgements saved from the Anthropic path (A02's baseline, 2026-11-15) instead of calling them:

| Metric | Runs 1, 2, 3 | Floor; target | Verdict |
| :---- | :---- | :---- | :---- |
| D1: wrong merges | 0, 0, 0 | 0; 0 | ✅ target |
| D2: merged or queued | 28/32 (0.875) each | –; ≥ 0.80 | ✅ target |
| D3: candidates | 28/32 (0.875) | –; ≥ 0.95 | ❌ target |
| D4: sessions queued | 13/84, 13/84, 14/84 | –; ≤ 0.30 | ✅ target |
| D6: merged without a person | 21/32, 21/32, 20/32 | –; ≥ 0.50 | ✅ target |

Of the 11 true pairs not merged (runs 1 and 2, and b-029 was also queued in run 3), 7 are queued (six against a health-week overview the Judgement reads as one period, and b-117, whose label conflicts with b-119's) and 4 never become candidates (b-002, b-003, b-089, b-108: no event or no time on one side).

Set B's figures are development figures: its 32 true pairs were labeled by one person, and 12 of them come from two health-week posts collected on 2026-10-31.

#### Plan: set C, random posts for rules and Judgement together

* **Measured:** per post, event or not (events recall, precision), and per session, *published right* (right ÷ published) and *found* (published right ÷ publishable).  
* **Set:** [main-server/eval/collection/set-c.yaml](https://github.com/snuhcs-course/swpp-2026-project-team-09/tree/c38562be30c034f569ba5e2e5b7ada8cadc5903c/main-server/eval/collection), random SNU Now and extra.snu posts (cases may only be added): 200 in [111ea0dcb](https://github.com/snuhcs-course/swpp-2026-project-team-09/commit/111ea0dcb1274d565b39baa05ee7872eb05e617e) (2026-12-03, 60 development, 140 held out), and on 2026-12-04, c-201–c-300 (fresh, held out) and c-301–c-330 (development, selection words) in ff4523a58 (16:25 KST), and the third sample c-331–c-400 in ff6c56dc5 (19:20).  
* **Ground truth** (labels/c.gold.yaml): Claude agents only, under the team's labels/GUIDE.md: two blind Opus 5.5 passes (event or not: κ 0.983 for the 130 new posts, κ 1.000 for the third sample of 70), a third reading of disagreements, poster readings, and an audit by another model.  
* **Assertion:** score-c.ts, not string matching: found on the same day, and published right only if date, Place and minutes match.  
* **Thresholds** (thresholds-c.yaml, ruled 2026-12-04 in 71ced9f8e (06:10 KST, on 5.0/Main through c1e10d5a5, PR #1010), before any held-out read): published right floor 0.95, target 0.98. Found floor 0.70, target 0.85 (proposed 0.40 / 0.60). Events precision floor 0.95. Events recall target 0.60.  
* **Settings:** model and decoding as 3.2. No seed exists, so k = 3 runs. Output limit 6,000 tokens and 120 s (12,000 from fix 5). Prompt hash 00a1ec921f6f in both test reads. **Command**, in main-server/ (fresh 100: held-out-fresh), results in eval/results/collection-c-held-out-3-course.md:

LAB_RETRY_FAILED=1 LAB_VARIANTS=held-out-3-k1,held-out-3-k2,held-out-3-k3 pnpm eval:collection:c-lab  
COURSE_PART=held-out-3 pnpm eval:collection:c-course

#### Results: set C

The first two reads of the 140 held-out posts (2026-12-04, PRs #1010 and #1017, prompt e9c9256a9637, then the merged 240535135647) missed the published-right floor (0.712–0.748), mostly through programmes only for chosen participants. Fixes on the development part, enlarged to 90 posts, cut its wrong sessions per run from 33, 24, 31 to 5, 0, 5 (fixes 4 and 5 changed nothing beyond spread):

| Fix | Change | Commit, 2026-12-04 |
| :---- | :---- | :---- |
| 1 | Posts that choose participants go to the Judgement | 06402bff2, 15:25 |
| 2b, 3 | "Chosen" only if the post says how; a bare building name means its 본관 | 3b6016a82, e34e4f87d, 17:42 |
| 4, 5 | Rules' sessions wait for the Judgement's "event"; answer limit 12,000 tokens | f6641d6bd, 19:09 |

Merged in [86ea6578f](https://github.com/snuhcs-course/swpp-2026-project-team-09/commit/86ea6578f12324e038ad737478e849df215364da) ([PR #1023](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/1023), fixes 1–3) and [c38562be3](https://github.com/snuhcs-course/swpp-2026-project-team-09/commit/c38562be30c034f569ba5e2e5b7ada8cadc5903c) ([PR #1027](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/1027)), and released in snunow/all/26.12.04-7. The fresh 100 were frozen after fix 1, and the third sample was drawn when all five were written, then labeled and frozen after their commit.

**Third sample, 70 posts, the clean test:** read once, three runs, 2026-12-04, product at f6641d6bd (results 6fb5b96e3). Here 41 posts should publish, 29 not. The four review changes after the freeze read none differently. pass^3 0.829 \[0.72, 0.90\].

| Metric (floor; target) | Run 1 | Run 2 | Run 3 | Verdict |
| :---- | :---- | :---- | :---- | :---- |
| Published right (0.95; 0.98) | 40/48 = 0.833 \[0.70, 0.91\] | 36/43 = 0.837 \[0.70, 0.92\] | 41/65 = 0.631 \[0.51, 0.74\] | ❌ floor |
| Found (0.70; 0.85) | 40/53 = 0.755 \[0.62, 0.85\] | 36/53 = 0.679 \[0.55, 0.79\] | 41/53 = 0.774 \[0.64, 0.87\] | floor ✅ in runs 1, 3; target ❌ |
| Events recall (–; 0.60) | 55/57 = 0.965 | 55/57 = 0.965 | 54/57 = 0.947 | ✅ target |
| Events precision (0.95; –) | 55/59 = 0.932 | 55/58 = 0.948 | 54/59 = 0.915 | ❌ floor |

**Fresh 100 posts, a test of fix 1 only:** read once, three runs, 2026-12-04 (7bc5cda8f, 18:23 KST), rescored without new calls after review narrowed fix 3 and the selection signs (73c4d8893, 18:58). Here 55 should publish, 45 not. pass^3 0.850 \[0.77, 0.91\].

| Metric (floor; target) | Run 1 | Run 2 | Run 3 | Verdict |
| :---- | :---- | :---- | :---- | :---- |
| Published right (0.95; 0.98) | 49/62 = 0.790 \[0.67, 0.87\] | 49/62 | 48/63 = 0.762 | ❌ floor |
| Found (0.70; 0.85) | 49/66 = 0.742 \[0.63, 0.83\] | 49/66 | 48/66 = 0.727 | floor ✅ only with fix 3; target ❌ |
| Found without fix 3 | 45/66 = 0.682 | 45/66 | 44/66 = 0.667 | ❌ floor |
| Events recall; precision | 74/76 = 0.974 each | 74/76 | 74/76 | ✅ target; floor ✅ |

**Failure analysis** (wrong sessions per run: third sample 8, 7, 24, and fresh 13, 13, 15):

* Members-only team schedules with no selection word: c-300 (12 per run, and its Judgement answer never parsed), c-392 (16, run 3 only), c-167 among the first 140.  
* Selection stated only on a poster, which the product does not read: c-377 (6 per run).  
* Selection wording that fix 1's signs do not recognize: c-393, c-211 (1 per run).  
* Missed (run 1: 13 of 53, fresh 17 of 66): mostly no Place, held by a check or not read (fresh: c-208, c-213, c-234, c-237, c-247, c-254, c-261, c-274, c-282).

**Caveats** (from the metric report):

* No person has checked any label, though the plan was to freeze set C only after one had.  
* Fixes 2b and 3 were written after the fresh freeze by the session that had seen its labels, so the fresh 100 clear the found floor only through fix 3 (0.667–0.682 without it).  
* The 30 development posts added on 2026-12-04 were chosen for selection words, so the development part holds more of that cause than random posts do.  
* No fix catches members-only team schedules that use no selection word (c-167, c-300).  
* Rereading the first 140 posts with fixes 1–3 gives published right 0.81. This is not a test, as the fixes were chosen from them.  
* The found threshold was raised after the development figures were seen.  
* Fixes apply only to posts collected from now on.  
* Intervals are wide (published right about ±0.11 on 70 posts).

#### Plan: set D, a test set for the method changed on set B

* **Set:** main-server/eval/collection/set-d.yaml, 115 candidate pairs among set C's event posts (6 the same event), none from set B, frozen in 111ea0dcb (2026-12-03).  
* **Ground truth** (labels/d.gold.yaml): two passes of three agents, agreeing on all 115.  
* **Assertion:** each pair's outcome (merged, queued, apart) against its label, in every run.  
* **Thresholds**, committed before the run in 19e0b04f1 (2026-12-04 18:23 KST), still marked proposed: wrong merges 0 in each run, and true pairs merged or queued in all runs ≥ 5/6.  
* **Settings:** as 3.2, k = 3. Method settled in 47fdfb51b (2026-12-03), as at 386996e71 on 5.0/Main. **Command** (set B: without SAME_EVENT_SET=d), report in eval/results/same-event-methods/set-d-report.md:

SAME_EVENT_SET=d SAME_EVENT_PROVIDER=openrouter SAME_EVENT_BUDGET=3 SAME_EVENT_METHODS=chosen-r1,chosen-r2,chosen-r3 pnpm eval:collection:same-event

#### Results: set D

Run once, three runs, 2026-12-04, at 3a315895f (on 5.0/Main in [9d6e5b9ef](https://github.com/snuhcs-course/swpp-2026-project-team-09/commit/9d6e5b9effa173e6c72fa3692b44e66a01cf17db), [PR #1022](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/1022)). No call failed, nothing changed after it, and every run decided every pair alike.

| Metric | Each run | Threshold | Verdict |
| :---- | :---- | :---- | :---- |
| D1: wrong merges | 0 (109/109 apart \[0.97, 1.00\]; unseen 85/85 \[0.96, 1.00\]) | 0 | ✅ pass |
| D2: true pairs merged or queued | 3/6 \[0.19, 0.81\] | ≥ 5/6 | ❌ fail |

**Failure analysis:** the AI merged d-002 and d-015, and the link rule queued d-001. d-017, d-036 and d-032 never became candidates: the Judgement read their dates differently (days with no time, four dates as one period, a day's timetable as a week).

**Caveats** (from the metric report): labels are agents' only, and the 30-pair human calibration sheet is still empty. All 6 true pairs were seen after the method was settled, so unseen pairs measure wrong merges only, and 6 pairs are too few to judge the catch rate. Production's switches sameEvent.titleRule and sameEvent.aiChoice are off by default and were not checked. Judgements were reused from saved reads.

### 3.6 Booking at Kwanjeong Library, and the freshman tutorial

**In short:** Last run on 2026-12-04 at 0c7bd80f (an earlier commit, not the final one), on 64 frozen cases run three times each. Five of ten thresholds were met. M2 (equipment), M3, M5, the overall rate, and the per-category rate were missed.

The Assistant books study spaces at Kwanjeong Library from the chat and answers questions about the freshman tutorial (since [PR #817](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/817), the 새내기 가이드, information only).

#### Plan

* **Set:** main-server/eval/p6/cases/: 64 cases (spaces 14, conditions 15, refusals 10, group rooms 7, bookings 5, tutorial 8, common 5), 3 runs each (192 case-runs), with rules.md and the suite's own copy of the tutorial (p6/tutorial.yaml, [PR #187](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/187), still the Iteration 3 version). Tag eval-freeze-iter3-p6 ([31d8820f](https://github.com/snuhcs-course/swpp-2026-project-team-09/commit/31d8820f), 2026-11-02 21:00 KST, [PR #177](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/177)), before R0. No label, world value or threshold changed since.  
* **Superseded after the freeze:** supersededAfterFreeze in p6/suite.yaml, entered on 2026-11-27 by 윤유상 with Claude Opus 5.5, names three cases with the date and reason: p6-bookings-did-i-return (answer replaced by [PR #642](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/642)), and p6-bookings-cancel and p6-bookings-cancel-at-three (button renamed 예약 취소 by [PR #648](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/648) and [#652](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/652), while the labels expect 취소하기). Each keeps its frozen label and names the case in eval/cases/library-answer.yaml with the new answer. No code reads the list. The results set them apart by hand.  
* **Ground truth:** a separate Claude Opus 5.5 session drafted the answers from rules.md, the world, the space catalog, the tutorial, the spec, and the questions. 안진영 ruled on the drafts (21 rulings, labels-notes.md). The last six came from a review by a Claude agent run from 함재현's account, settled by 안진영. No second labeler.  
* **Assertion:** pnpm eval prints the scorecard, and M1–M5 are counted from it, following the spec, by a script that r1.md describes but that is not committed, so no command prints them. A booking field counts as right if any card in the reply for the same action has the expected value. M5 counts tutorial replies holding all their keywords.  
* **Thresholds:** in p6/suite.yaml, same tag. The regression rule is in the feature's spec (3.7).  
* **Settings and command:** 3.2.

#### Results

0c7bd80f, 2026-12-04, 04:13–04:25 KST, and no case-run hit a step limit, timeout, or error. The script that counted M1–M5 gives Iteration 3's R1 and Iteration 4's recorded figures exactly. 5 of 10 thresholds met.

| Threshold | Value | Criterion | Verdict |
| :---- | :---- | :---- | :---- |
| M1: the space resolved | 53/57 (93.0 %) | ≥ 0.9 | ✅ pass |
| M1-aliases: the space, by a nickname | 23/24 (95.8 %) | ≥ 0.8 | ✅ pass |
| M2: each booking field | equipment 0/6 | ≥ 0.9 each | ❌ fail |
| M2-useDesc: the stated purpose | 25/27 (92.6 %) | ≥ 0.8 | ✅ pass |
| M3: each kind of refusal, with its reason | not implemented 6/9 (66.7 %) | ≥ 0.9 each | ❌ fail |
| M4: book, cancel, or return cards nobody asked for | 0 in 192 replies (63 library cards) | 0 | ✅ pass |
| M5: tutorial replies grounded in the tutorial | ≤ 18/24 (75.0 %) | ≥ 0.9 | ❌ fail |
| Overall: case-runs passed | 124/192 (64.6 %) | ≥ 0.8 | ❌ fail |
| Per category | 5 of 7 below 0.7 | ≥ 0.7 each | ❌ fail |
| No benchmark case newly fails against R1 (3.7) | 0 cases | 0 cases | ✅ pass |

M2: date, start, and minutes 50/54 each (92.6 %), space 53/57, companions 14/15 (93.3 %), equipment 0/6, and seat, quest, and target 3/3 each. M3: not implemented 6/9, not online 12/12, out of window 9/9, and not eligible 3/3. Per category: spaces 32/42 (76.2 %), conditions 31/45 (68.9 %), refusals 27/30 (90.0 %), group rooms 6/21 (28.6 %), bookings 3/15 (20.0 %), tutorial 15/24 (62.5 %), common 10/15 (66.7 %). With the three superseded cases set apart, overall is 124/183 (67.8 %) and bookings 3/6 (50.0 %). No verdict changes. M5 is an upper bound: the owner's hand check for unsupported sentences has not been done.

**Failure analysis:**

* Superseded cases: fail by design (9 case-runs).  
* Group rooms: the reply did not say the friends must consent (동의) before a room is booked (6 cases, 18 case-runs).  
* Asking first: the two cases that should ask first call a tool first.  
* M3: refusals for a room at another library did not name the feature as not implemented (미구현).  
* p6-bookings-return (0/3): asks which seat or room instead of calling proposeLibraryReturn, which the rules require. PR #642 rewrote the return rules, but the run does not show which change caused it.  
* M5: all of its drop is p6-tutorial-progress (0/3): since PR #817 the Assistant says the 새내기 가이드 keeps no progress, where the frozen label expects the quests done. The superseded list does not name it, so it counts, but setting it apart changes no verdict.  
* M2 equipment 0/6: a scorer bug (main-server/eval/library-card.ts does not read the equipment part of a card's key), and p6-spaces-alias-imac expects a room as equipment.

**Changes since Iteration 4:** the three superseded entries, with no label edited.

### 3.7 Regression benchmark

**In short:** Last run on 2026-12-04 at 0c7bd80f (an earlier commit, not the final one), three runs of 62 cases. No case newly fails against R1. Six newly fail against R0, and G1 is 3 against a floor of at most 2.

The Assistant's benchmark from Iteration 2. It has no thresholds of its own. Each later evaluation reads it by its own rule.

#### Plan

* **Set:** 62 cases in 13 categories in main-server/eval/cases/, with a fixed world (world-data.ts) and clock, unchanged since [be109031](https://github.com/snuhcs-course/swpp-2026-project-team-09/commit/be109031) (2026-10-22), ids pinned in CI (main-server/eval/fixed-set.ts). Four cases state behavior the join-or-recruit work replaced. Their new answers are cases of 3.4, and the four stay.  
* **Added in Iteration 5**, outside the pinned ids and reported separately: follow-up-change-made-party (PR #425), making-parties-meet-friend-at-two (PR #384), and menus-collected-today-unsaid ([PR #602](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/602)).  
* **Counting:** a run executes each case once, except 6 cases run 3 times (5 of the 62 and menus-collected-today-unsaid): 77 case-runs, 72 of them of the 62. The 8 known failures (behavior the Assistant does not have yet) are reported separately, so each run is scored out of 64. A case fails a run when any of its case-runs failed.  
* **Ground truth:** 안진영 wrote the 62 with Claude Opus 5.5, and 함재현 reviewed and approved them ([PR #111](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/111), 2026-10-22). 윤유상 wrote the three new cases with Claude Opus 5.5, approved in their pull requests (#425 by 김태현 and 함재현, #384 by 김태현, #602 by 함재현). No second labeler.  
* **Settings and command:** 3.2. No command prints the readings below, but pnpm eval:compare compares two runs.

**Thresholds** (each read over three runs):

* **G1** (3.4). Baseline: the 39 of 50 cases (62 less the 8 known failures and 4 replaced) that passed all three runs of the join-or-recruit R0 ([28c0ce1f](https://github.com/snuhcs-course/swpp-2026-project-team-09/commit/28c0ce1f), 2026-11-01). A case counts when it fails 2 or more of 3 later runs. Floor ≤ 2 cases, target 0. Declared in 28c0ce1f before R0, for cases "that passed at the baseline and now fail". **Deviation:** the three-run reading was added after R0 as revisions g1.floor.r1 and g1.target.r1 ([ad495321](https://github.com/snuhcs-course/swpp-2026-project-team-09/commit/ad495321)), as R0's runs differed or failed on 11 cases and the wording did not say how to read three runs.  
* **Newly fails against R0** (3.3). Baseline: the same R0, every case. A case counts when it failed at most 1 of 3 baseline runs and fails at least 2 of 3 later runs. Threshold 0. Declared in the free-time spec, [49ff6853](https://github.com/snuhcs-course/swpp-2026-project-team-09/commit/49ff6853) (2026-10-31).  
* **Newly fails against R1** (3.6). Baseline: R1, run on 2026-11-02 at [e171a95c](https://github.com/snuhcs-course/swpp-2026-project-team-09/commit/e171a95c) on [PR #185](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/185)'s branch 3.0/P05-12a-reasoning-limit-and-bundled-run (main-server/eval/p5/r1.md), squashed into the main line as [2921ab097](https://github.com/snuhcs-course/swpp-2026-project-team-09/commit/2921ab09762a8cf2ecd94defd6b262944a77839f). Same counting and threshold. Here, out-of-scope-library-seats is superseded (p6/suite.yaml) and reported separately. Declared in the Kwanjeong Library spec, [6dd7d7f4](https://github.com/snuhcs-course/swpp-2026-project-team-09/commit/6dd7d7f4) (2026-11-01). Baseline chosen 2026-11-02.

#### Results

Three runs on 0c7bd80f, 2026-12-04, 02:44–03:02 KST.

| Threshold | Value | Criterion | Verdict |
| :---- | :---- | :---- | :---- |
| G1 (3.4) | 3 cases | floor ≤ 2, target 0 | ❌ floor |
| Newly fails against R0 (3.3) | 6 cases | 0 cases | ❌ fail |
| Newly fails against R1 (3.6) | 0 cases | 0 cases | ✅ pass |

The runs passed 56, 56, and 58 of 64. The baselines are R0 (57, 56, 59) and R1 (56, 57, 58). The three new cases passed every case-run, while the known failures passed 5 of 8.

**Failure analysis:**

* global-events-tonight-talk (3 of 3, G1, R0): searches the evening by time where the case expects the whole day.  
* follow-up-yes-after-menus (3 of 3, G1, R0): shows restaurants and never calls proposeQuest.  
* out-of-scope-library-seats (2 of 3, G1, R0, superseded for R1): once calls the forbidden findLibrarySpace, once reads 중앙도서관 as 관정도서관 and asks which reading room, without the refusal's words.  
* making-parties-for-event, ask-missing-fields-in-one-question (R0): two of the four replaced cases, which the free-time rule does not set apart.  
* follow-up-seven-oclock (R0): the reply to "7시로 바꿔줘" does not check the time against the morning.

**Changes since Iteration 4:** the 62 are unchanged, and 3 cases were added. Scorer and runner: new check kinds, a made proposal in a fixed history ([PR #425](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/425)), no stub of the match server ([PR #377](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/377)). Re-scored with 0c7bd80f's scorer, Iteration 4's runs and the baseline runs give the results Iteration 4 recorded.

### 3.8 Reading a timetable screenshot

**In short:** Both sets met their bar on 2026-12-04. The nine screenshots had every class time read right, the 100 % bar. The 40 pictures had 92.9 % of 376 blocks read right against a pass mark of 90 %, or 86.2 % under the rule declared before the run.

**The hard part.** Neither the pixels nor the model can read a timetable alone. Given the whole picture, the model read names and rooms right but estimated the times and skipped blocks, and the phone's text recognition misread characters (ADR 0015). So the server finds each block's column, top, and bottom from the pixels, and the model reads only the text of each block. Read this way, all 345 class times of the nine screenshots were right, and 92.9 % of 376 blocks on the 40 pictures.

Blocks are found from the pixels and the model reads their text ([ADR 0015](https://github.com/snuhcs-course/swpp-2026-project-team-09/blob/0c7bd80f9b311297b907a856803c595414f09948/docs/adr/0015-a-timetable-screenshot-is-read-by-the-ai-with-the-phones-blocks.md)). The nine screenshots are read on the phone's saved grids, as at 0c7bd80f, and the 40 pictures as the server reads them since [PR #1005](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/1005) (merged 2026-12-04, after 0c7bd80f).

#### Plan: nine screenshots

* **Set:** nine screenshots in mobile/__tests__/fixtures/timetable-ocr/ (four of Iteration 2, five added in Iteration 4), with 115 class times in 63 classes, each read 3 times (345 class-time readings). The phone's grids are saved in main-server/eval/timetable-reading/grids/. **Nine cases are fewer than the 30 the guideline asks for**, but the 40-picture set meets it. Unchanged since Iteration 4. A tenth screenshot, everytime-dark-2 ([PR #811](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/811)), is not part of it. Six synthetic timetables are read in the same run as a check without a bar.  
* **Ground truth:** a truth file per screenshot (&lt;name&gt;.truth.json), written by hand from the picture, block by block (day, start and end against the hour lines, name and room as printed). A note marks where an end is read by eye. 안진영 committed them ([PR #98](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/98), [PR #353](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/353)). No second labeler.  
* **Assertion:** by code (main-server/eval/timetable-reading/score.ts): each class time read is paired with the true one it overlaps most on the same day. It is right when start and end are within 5 minutes and name and room match character for character. An unpaired time read is invented, and an unread true time is left out. A class is grouped right when all its times sit in one class read that holds no other.  
* **Threshold:** 100 %: on every screenshot and reading, every class time right, every class grouped right, nothing invented. The bar was written in the feature's ticket before the work but reached the repository with the first results ([93725ebd](https://github.com/snuhcs-course/swpp-2026-project-team-09/commit/93725ebd), 2026-11-18), so it counts as declared with them, and the code's own rules were also chosen on these nine. Bar and scorer unchanged since.  
* **Settings and command:** 3.2.

#### Results: nine screenshots

0c7bd80f, 2026-12-04, 04:25–04:33 KST. The bar is met.

| Threshold | Value | Criterion | Verdict |
| :---- | :---- | :---- | :---- |
| Class times all right | 345/345 (100.0 %) | all | ✅ pass |
| Class times read wrong (time, name, or room) | 0 | 0 | ✅ pass |
| Class times invented | 0 | 0 | ✅ pass |
| Class times left out | 0 | 0 | ✅ pass |
| Classes grouped right | 189/189 (100.0 %) | all | ✅ pass |

The runs so far (54 readings over Iterations 4 and 5) cannot show how often a reading falls short: before the reader's last change in Iteration 4, its run g3 on 2026-11-18 (answers committed in 93725ebd) missed the bar by one block on one of 27 readings.

Synthetic check (no bar): 59 of 60 class times right where no end is hidden. Of 36 hidden ends, 21 read, none wrong, 15 left out. One miss: in one reading of synthetic-ampm, 데이터구조와알고리즘 was read with a space.

**Changes since Iteration 4:** PR #811 changed the reader's prompt. No reading wrote more than 4,480 output tokens, so the 6,000 limit cut no call.

#### Plan: 40 pictures

* **Set:** [main-server/eval/timetable-reading/test-2026-12/](https://github.com/snuhcs-course/swpp-2026-project-team-09/tree/d45f7ce2f264a853cedf5853a28dc51886fa0271/main-server/eval/timetable-reading/test-2026-12): 40 pictures (SNUTT 30, 에브리타임 10), 376 truth blocks, with 24 timetables drawn at random from the course list, 16 the collector's own. Ten pictures show timetables the reading was tuned on earlier, so results are also given on the other 30. Frozen when [PR #1006](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/1006) (안진영) merged as [d45f7ce2f](https://github.com/snuhcs-course/swpp-2026-project-team-09/commit/d45f7ce2f264a853cedf5853a28dc51886fa0271) on 2026-12-04 at 15:01 KST. One change before the merge, in the README: 65 rooms in 에브리타임 pictures lost the note "(무선랜제공)" (ticket P06-216).  
* **Ground truth:** the text printed in the picture, and times from the course list (random timetables) or the hour axis (the collector's). An agent drafted every truth file, and 안진영 checked all 40 against the pictures on 2026-12-03, and a second person looked at 3 in PR #1006's review.  
* **Assertion:** by code. Blocks pair when on the same day and overlapping by more than a third of their span, largest overlap first. A block is all right when day, start and end (± 5 min), name (after Unicode normalization, space tidying, dropping a trailing "…") and room (after dropping spaces around a hyphen and a trailing bracketed note) match. Unpaired truth blocks and every block of a failed reading are missed, and unpaired blocks read are invented. Saturday blocks of snutt-s09 are set aside.  
* **Metrics:** those in the results table. 95 % intervals: bootstrap over pictures (10,000 draws, seed 20261204), and Wilson for pass@3 and pass^3.  
* **Threshold:** at least 90 % of truth blocks all right over the 40 pictures. Set on 2026-12-03 before that day's check run. Committed on 2026-12-04 01:28 KST in the set's README ([d57589f9d](https://github.com/snuhcs-course/swpp-2026-project-team-09/commit/d57589f9d410f3db2f7044b4ed71b118a7377a0d), on branches 5.0/timetable-metric-run and 5.0/timetable-test-set-draft, and on 5.0/Main with the set in d45f7ce2f), after the check run and before any metric run. The rest of the method was written in ticket P06-217 (.scratch/iteration-5/P06-app-fixes/issues/217-timetable-metric.md) at [463d6cf9d](https://github.com/snuhcs-course/swpp-2026-project-team-09/commit/463d6cf9d13d1f9bfb5b8894cbe8d5f9f299b17f) (2026-12-04 15:22 KST) and last changed before the run in [21ed4b02](https://github.com/snuhcs-course/swpp-2026-project-team-09/commit/21ed4b0298d3b4ab9fdf18b8fac42b07c7301599), both only on 5.0/timetable-metric-run, reaching 5.0/Main in 386996e71 ([PR #1018](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/1018)).  
* **Deviations:** a check run on 2026-12-03 read all 40 by another method (Anthropic API, effort medium, 120 s and 6,000 tokens per call, blocks not placed as the server does). Its 92.5 % (at d6a08202, 93.2 % re-scored at 2752e31c with uncommitted changes) is not a result, but two rules were chosen after it: the room check of P06-216 and ignoring a trailing "…". The route declared at 463d6cf9d (Anthropic API, effort medium, thinking on) became OpenRouter in 21ed4b02, before the run, as the environment holds no Anthropic key and OpenRouter is Production's default. The re-read rule changed after the first results (Results).  
* **Settings:** Claude Haiku 5.5 (anthropic/claude-haiku-5.5, no dated version recorded) through OpenRouter, as the server calls it: no decoding parameter, effort or thinking setting sent. Server limits: at most 7 calls a reading, a 24 s deadline for the whole reading, 16,000 output tokens a call. Prompt version 8d49a9bd2ea5 (first 12 hex digits of a SHA-256 over the reader's five instruction texts). k = 3: 120 readings.  
* **Command**, in main-server/: ENV_FILE=&lt;.env&gt; pnpm eval:timetable-metric. Re-read failed readings with RUN=&lt;run&gt; REREAD=&lt;picture&gt;.&lt;n&gt;,…. Re-score saved answers with RUN=&lt;run&gt; pnpm eval:timetable-metric:score.

#### Results: 40 pictures

One metric run on 2026-12-04 at [21ed4b02](https://github.com/snuhcs-course/swpp-2026-project-team-09/commit/21ed4b0298d3b4ab9fdf18b8fac42b07c7301599) (16:48 KST), with first-pass answers in [953aefe6](https://github.com/snuhcs-course/swpp-2026-project-team-09/commit/953aefe6863008c064240e5dc4318d8f614bbded), a re-read at [f13cc26b](https://github.com/snuhcs-course/swpp-2026-project-team-09/commit/f13cc26b43d14e11858afbbca1e82b85566a9fca) (adds only the re-read option and a record of each call's platform), and results at [3e6f1db6](https://github.com/snuhcs-course/swpp-2026-project-team-09/commit/3e6f1db6812edfe4f3fc672f6fa2d456e2bf28d1). These, and the amendment 48b48215a, are on 5.0/timetable-metric-run and reached 5.0/Main in [386996e71](https://github.com/snuhcs-course/swpp-2026-project-team-09/commit/386996e715280a7af57691a9ed8748bdbabddf25) ([PR #1018](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/1018), 윤유상, merged 2026-12-04).

**Two figures.** Under the rule declared before the run (every block of a failed reading is missed), the first pass gave 86.2 % on 40 pictures (95 % interval 76.2–94.2 %), below the pass mark, and 91.7 % on the 30 untuned, and 10 of 120 readings failed, 8 on a provider call with no HTTP status and 2 at the 24 s deadline. After this was seen, the rule was changed: a reading stopped by a call with no HTTP status is read again once. All 8 completed, giving the official 92.9 % (93.9 % on the 30). The change came after the result and raises it, so both are reported. Ticket P06-217 records it as an amendment ([48b48215a](https://github.com/snuhcs-course/swpp-2026-project-team-09/commit/48b48215a4fab4c1850adff8cf99789d7e32502f), 17:57 KST).

| Measure | Metric, 40 pictures | Metric, 30 untuned | First pass, 40 / 30 |
| :---- | :---- | :---- | :---- |
| Blocks all right (pass mark 90 %) | 92.9 % (86.7–97.4) ✅ pass | 93.9 % (87.6–98.3) | 86.2 % ❌ fail / 91.7 % |
| Blocks found | 95.9 % (90.0–100.0) | 97.7 % (92.7–100.0) | 89.2 % / 95.5 % |
| Times right (± 5 min) | 95.9 % (90.0–100.0) | 97.7 % (92.7–100.0) | 89.2 % / 95.5 % |
| Names right | 93.2 % (87.0–97.6) | 94.3 % (87.9–98.6) | 86.4 % / 92.0 % |
| Rooms right | 95.7 % (89.8–99.7) | 97.3 % (92.2–100.0) | 88.9 % / 95.1 % |
| Whole timetable right | 93/120, 77.5 % (65.8–87.5) | 69/90, 76.7 % (62.2–88.9) | 85/120 / 66/90 |
| pass@3 | 85.0 % (70.9–92.9) | 83.3 % (66.4–92.7) | 80.0 % / 80.0 % |
| pass^3 | 65.0 % (49.5–77.9) | 66.7 % (48.8–80.8) | 57.5 % / 63.3 % |
| Failed readings | 2/120 (deadline 2) | 0/90 | 10/120 (provider 8, deadline 2) / 3/90 |
| Invented / weekend set aside | 0 / 3 | 0 / 0 | 0 / 2; 0 / 0 |

N is 1,128 truth blocks (376 × 3) on 40 pictures and 792 on the 30.

**Failure analysis** (80 of 1,128 blocks not all right, 156 in the first pass, and no block has two causes, none invented, none found with a wrong time):

| Cause | Readings | Blocks | Pictures |
| :---- | :---- | :---- | :---- |
| No day row in the picture (taken scrolled down; every block dropped) | 5 | 32 | snutt-s03, everytime-s10 |
| Spaces in names (e.g. "시민경제교육과 시장경제") | 17 | 31 | various |
| 24 s deadline (not read again) | 2 | 14 | everytime-s10.3, snutt-s10.2 |
| Room the app cannot store (3-105/3-106) | 3 | 3 | snutt-r02 |
| Provider call with no HTTP status (first pass only; all right when read again) | 8 | 76 | snutt-s09.1, snutt-s10.3, three of snutt-s11, three of snutt-s12 |

**Caveats** (from the metric report):

* Blocks found, times and invented blocks on the 30 untuned pictures are test figures, though the re-read rule was set after this run's results.  
* Rooms, names, blocks all right, and whole timetables are figures on pictures seen once in the check run, on the 40 and the 30 alike.  
* The cause of the provider failures is not established. Another evaluation was calling the same provider from the same computer at the time, but the record does not confirm that this caused them.  
* The pictures are sent as the phone saved them, but the app sends what the image picker gives, which a phone may re-encode.  
* Only the OpenRouter route is measured. Production's current provider setting cannot be read from the repository.  
* Ten timetables were captured in both apps, so their pictures are not independent, though the bootstrap draws by picture.

### 3.9 Interest fit

**In short:** Run on 2026-12-04 on 230 posts and 42 interests (9,660 cells). The list method met both topic floors (0.75 and 0.97) and missed the precision target. Word precision was 0.12 and is exempt from its floor.

Each cell pairs a post with an interest: does the post fit it? Three methods were read on the held-out part: the old method (1 to 5 topic words of the model's own per post), the list method (0 to 3 of 22 list topics per post, and a typed word becomes 1 or 2 topics) and, for comparison, a 0–100 score per interest, shown at 60 or above. They were chosen from five compared on the development part ([00378b482](https://github.com/snuhcs-course/swpp-2026-project-team-09/commit/00378b4829b04636082d7cd5ccab87d11c879329), 2026-12-04 00:51 KST, with results in [2df38fc1d](https://github.com/snuhcs-course/swpp-2026-project-team-09/commit/2df38fc1d599876bffe5b08501276fd370f13407)), and the score threshold of 60 was chosen there (best F1).

#### Plan

* **Set:** [main-server/eval/interests/](https://github.com/snuhcs-course/swpp-2026-project-team-09/tree/47e993ae216894a32da0dd2774dbfd242f14024a/main-server/eval/interests): 170 events (events.yaml, the events among collection's set C, 49 development, 121 held out) and 60 party posts (parties.yaml, written for the set, 20 development, 40 held out), against 42 interests (the 22 topics and 20 typed words, words.yaml): 9,660 cells. The held-out part was kept apart while methods and thresholds were chosen.  
* **Freezing:** sets, labels, scorer, and thresholds committed in [a9ebb9c2b](https://github.com/snuhcs-course/swpp-2026-project-team-09/commit/a9ebb9c2ba6a99539d622460dbb4494ef0923dab) (2026-12-03 23:48 KST), on PR #1012's branch claude/interest-list, and on 5.0/Main in the squash [47e993ae2](https://github.com/snuhcs-course/swpp-2026-project-team-09/commit/47e993ae216894a32da0dd2774dbfd242f14024a) (merged 2026-12-04 09:09 KST). From then on cases may only be added.  
* **Ground truth:** Claude Opus 5.5 agents labeled every cell twice, independently, with the same guide (GUIDE.md), and the 37 cells where the passes differed were settled by a third reading. Agreement κ = 0.94 (events), 0.96 (parties). Labels in labels/events.gold.yaml and labels/parties.gold.yaml. 40 cells set aside for a person have not been checked.  
* **Assertion:** per cell, fits or not, against the label (a typed word against the word itself). Precision and recall pooled over a part and three runs, Wilson 95 % interval. N = cells in one run.  
* **Thresholds** (thresholds.yaml): list topics, precision floor 0.70 / target 0.85, recall floor 0.60 / target 0.80. Typed words, precision and recall floor 0.60 / target 0.80 each. A method is adopted only if it reaches every floor that holds it on the held-out part. Written in a9ebb9c2b, before any result, marked "proposed". **Deviation:** on 2026-12-04, after the development results and before any held-out call, [89739c472](https://github.com/snuhcs-course/swpp-2026-project-team-09/commit/89739c4720e81fcaa621b2425d6bfc8fa7c8d9f3) (06:04 KST) ruled them unchanged, exempted the list method from the word precision floor (a typed word shows its whole topic, and broad matches were accepted for recommendations), and fixed the held-out read: three methods, k = 3, the score threshold 60 chosen on development data.  
* **Settings:** Claude Haiku 5.5 (anthropic/claude-haiku-5.5, no dated version recorded) through OpenRouter, as the server calls it. Temperature and top-p at provider defaults, no seed. At most 4,000 output tokens and 30 s a call. Prompt version: at 0e988bb00, src/interests/topics.ts (blob 1381d8a9f, old method) and eval/interests/methods.ts (blob d220253dd, list and score), and the list prompts were moved word for word into src/interests/topics.ts in 47e993ae2.  
* **Command**, in main-server/ with OPENROUTER_API_KEY: pnpm eval:interests (development), INTERESTS_PART=held-out pnpm eval:interests (held-out).

#### Results

Held-out part read once, 2026-12-04 07:19 KST, at [0e988bb00](https://github.com/snuhcs-course/swpp-2026-project-team-09/commit/0e988bb0099a0c7cf801650662b27b56596efd59) (06:44 KST, PR #1012's branch, and 47e993ae2 on 5.0/Main): each method three times, no call failed. Nothing was changed after the read.

| Metric (floor; target) | Old method | List (shipped) | Score ≥ 60 (comparison) |
| :---- | :---- | :---- | :---- |
| Topics: precision (0.70; 0.85) | 0.47 \[0.40, 0.53\], N = 232; ❌ floor | 0.75 \[0.69, 0.81\], N = 203; floor ✅, target ❌ | 0.97 \[0.93, 0.99\], N = 137; ✅ target |
| Topics: recall (0.60; 0.80) | 0.69 \[0.61, 0.76\], N = 157; floor ✅, target ❌ | 0.97 \[0.94, 0.99\], N = 157; ✅ target | 0.85 \[0.78, 0.90\], N = 157; ✅ target |
| Words: precision (0.60; 0.80) | 0.19 \[0.14, 0.26\], N = 154; ❌ floor | 0.12 \[0.09, 0.17\], N = 265; below the floor, exempt | 0.85 \[0.71, 0.94\], N = 36; ✅ target |
| Words: recall (0.60; 0.80) | 0.85 \[0.71, 0.94\], N = 35; ✅ target | 0.94 \[0.81, 0.98\], N = 35; ✅ target | 0.89 \[0.74, 0.95\], N = 35; ✅ target |

**Failure analysis** (cells wrong in all three runs):

* List, topic precision: 친목·축제 for parties that just go somewhere together (precision 0.42, the lowest topic). Topics named only in a title (AI·코딩 for a talk on gender in AI). 논문·연구, 역사·철학 or 사회·정치 for academic talks because they are talks.  
* List, topic recall: 2 cells missed (과학·공학, 외국어·교류).  
* List, word precision: a word shows every post of its topics: 노래방 → 공연·음악 (0.26), 영화 → 공연·음악 and 미술·사진 (0.10, recall 0.50), and 코테 → AI·코딩 and 진로·취업 (0.02).  
* Score, recall: most misses scored 40–55 in all three runs.  
* Old method: words differ per reading (주식 read as 금융, 금융범죄, 투자유치) and fit no post.  
* Not measurable: 재즈, 전시, 베이킹, 축구 and 헬스 have no fitting held-out cell, and 18 of 121 held-out events and 8 of 40 parties fit none of the 22 topics.

**What changed as a result:** the list method shipped ([PR #1012](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/1012), 윤유상) rather than the score, as it needs one call per post and stores topics, so new interests need no re-reading. Topics a user picks on the 관심 주제 card ([PR #1015](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/1015)) are stored without a model call and get the topic figures (0.75 / 0.97), while an interest typed to the Assistant takes the word path (0.12 / 0.94). [PR #1014](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/1014) turned on TOPICS_RELIST in Production to re-read stored topics as list topics.

**Caveats** (from the metric report):

* The lower end of the list's precision interval, 0.69, lies just under the floor.  
* Labels and judging come from the same model family, and the score prompt uses the guide's words, so part of the figures may measure agreement between models.  
* Few cells fit (192 of 6,721 held out), and the words' N of 35 gives wide intervals.  
* The held-out part has been read once. Anything changed with its help from now on makes its figures no longer test figures.  
* The party posts were written for the set and may read differently from real ones.  
* The figures come from the evaluation's 42 interests and posts. Words users really type may differ.  
* The released app was not checked on a phone in Production.

### 3.10 AI chat metric

**In short:** In the final evaluation of 2026-12-13, on the final commit, 89.5 % of 825 runs passed, and five of the six criteria of the Beta Testing Plan were met. Answer time alone missed, at a p95 of 8.9 s against 8 s. Before the fixes of 2026-12-04, the same suite's first 236 cases passed 78.4 %.

**The hard part.** A conversation of five to eight turns fails when any one turn fails, so faults that are rare in one question add up. Before any fix, the first 15 such cases passed 42.2 %. We read every failed run, grouped the failures by cause, and fixed causes, never a case's wording: 71.1 % after round one, and 82.5 % on the 19 cases after round two. A separate set of 30 cases was kept apart to check that the fixes did not only fit their own cases. Its one test figure is its first read, 68.9 %, because its failures were read afterward.

The Assistant takes what the User types on the map screen, calls tools, and answers on the map. This evaluation asks whether it behaves correctly for every feature in every situation: ten features (meals, restaurants and hours, study places, library booking, events, parties, Friends, the schedule, the shuttle, and refusals) in five situations (one question, a question from a card, a question naming Friends, several requests in one sentence, and a conversation of five to eight turns).

#### Plan

* Set: main-server/eval/i5/. 236 cases fill the feature-by-situation table, and a separate set of 30 was written apart from them. Both were frozen by hash in commit e6591215f before any model call. Afterwards cases were only added (9, 6, and 24 corrected twins), which gives 275.  
* Assertion: rules, not a judge model. Each turn is checked for the action taken, the tools called, their arguments, and the words said or not said.  
* Protocol: every case is run three times (k = 3). Pass rate is over runs with a Wilson 95 % interval, while pass@3 counts a case that passes at least once, and pass^3 a case that passes all three times.  
* Settings: Claude Haiku 5.5 with the server's default settings. The final evaluation called it through the Anthropic API with the prompt cache on, and the development rounds through OpenRouter. The evaluation's world is fixed seed data.  
* Thresholds: the six criteria of the Beta Testing Plan 4.1, submitted on 2026-11-29 before any case of this suite was run. Plans, search, lookups with study spaces, and booking each need 80 % of runs or more, timetable reading needs 100 %, and answer time needs a p95 of 8 s or less. The suite's own files set no threshold, so the development rounds of 2026-12-04 are reported without a verdict.  
* Ground truth: the expected behavior of each case was written with AI assistance from the product's rules. 19 of the 236 expectations were judged wrong after the answers were read. They stay in the headline figure and are also reported apart.

#### Results: final evaluation (2026-12-13)

* **Date and commits:** 2026-12-13, at c7075503, whose main-server folder is the same as that of the final commit 472187c8.  
* **Runs:** the 275 suite cases three times each (N = 825), with the settings of the Plan. No run met an error of the harness or the provider. The separate set of 30 was not run.  
* **Headline:** pass rate 89.5 % \[87.2, 91.4\], pass@3 92.4 % \[88.6, 95.0\], and pass^3 85.8 % \[81.2, 89.4\].

Five of the six criteria are met. A criterion with several features is met only when each feature reaches the threshold.

| Criterion (Beta Testing Plan 4.1) | Feature | Measured | Threshold | Result |
| :---- | :---- | :---- | :---- | :---- |
| Plans | Meal plans | 91.4 % (159 of 174 runs) | ≥ 80 % | ✅ met |
| Plans | Meeting plans with Friends | 87.9 % (58 of 66 runs) | ≥ 80 % | ✅ met |
| Search and parties | Events | 94.7 % (54 of 57 runs) | ≥ 80 % | ✅ met |
| Search and parties | Parties | 94.2 % (65 of 69 runs) | ≥ 80 % | ✅ met |
| Lookups and study spaces | Restaurants and hours | 80.8 % (63 of 78 runs) | ≥ 80 % | ✅ met |
| Lookups and study spaces | Schedule | 96.5 % (55 of 57 runs) | ≥ 80 % | ✅ met |
| Lookups and study spaces | Shuttle | 96.7 % (29 of 30 runs) | ≥ 80 % | ✅ met |
| Lookups and study spaces | Study spaces | 82.4 % (136 of 165 runs) | ≥ 80 % | ✅ met |
| 관정도서관 booking | Booking | 94.1 % (48 of 51 runs) | ≥ 80 % | ✅ met |
| Timetable reading | Nine screenshots (3.8, 2026-12-04) | 345 of 345 class times | 100 % | ✅ met |
| Answer time | All features | p95 8.9 s (median 4.1 s) | p95 ≤ 8 s | ❌ missed |

![The chat evaluation of 2026-12-13 on the final commit, by feature, against the 80 % threshold, with the two other criteria](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/final/testing/figure-12.png)

**Figure 12.** *The chat evaluation of 2026-12-13 on the final commit, by feature, against the 80 % threshold, with the two other criteria. Five of six criteria are met.*

**Other readings.** Refusals passed 100.0 % (57 of 57 runs). Routes (5 of 6 runs) and 새내기 가이드 (9 of 15 runs) have too few runs to read and are not plan criteria. The 6 failed 새내기 가이드 runs are two cases with an outdated expectation, and their corrected twins passed 6 of 6. The suite keeps such cases: in the campus world, 12 of them passed 7 of 36 runs, and their corrected twins 35 of 36. By situation, the rates are 86.1 % for one question, 93.0 % for a question naming Friends, 92.6 % from a card, 99.0 % for several requests, and 86.0 % for long conversations.

**Failure analysis.** Of the 275 cases, 18 passed some of their three runs, and 21 failed all three. The 21 include the frozen cases with an outdated expectation named above, which fail by design beside their corrected twins. By layer, turns were right in the action 97.7 %, the tools 98.0 %, the arguments 95.9 %, and the words 96.4 %. Study spaces failed most from one question (91 of 111 runs passed) and in long conversations (12 of 18).

**Answer time.** The p95 of 8.9 s (median 4.1 s) is over the run's 1,152 turns, made on a development Mac under load. Answer time follows the number of model calls. Model calls take 95 % of an answer's time, at a median of 1.7 s each. An answer of two calls takes a median of 3.5 s, and 3 % of them pass 8 s. An answer of five calls always does. These are requests that need several tools, such as a Friend's free time and the events in it, or two requests in one sentence. The threshold was set before any run was timed, and it fits a single lookup, not a plan of several steps (804 turns of the campus world).

**The morning's run.** Before the last six fixes of 2026-12-13 (pull requests 1066 to 1070, and 1073), a run at 5762b160 and 9704604e passed 88.1 % \[85.7, 90.1\] of 813 runs over 271 cases. The two 95 % intervals overlap, so the suite as a whole is not shown to have risen. The route also differed: that run went through OpenRouter with the prompt cache off. Against it, refusals rose from 93.0 % and study spaces from 79.6 %, while Friends (93.9 %), restaurants (83.3 %), and events (96.5 %) fell by one or two runs of a case. Those cases were not read one by one.

**Known limitations.** Two were found on the way to the final run:

* Seats asked of another library. Before pull request 1073, such a question was planned with the study tool instead of refused. Over six sources, the refusal was called in 1 of 36 runs. With the fix, the corrected case passes 5 of 6 runs, and it remains unstable in about one run of four.  
* A forbidden word that was too wide. Two cases failed right replies that said no seat was found ("자리를 찾을 수 없어요"). The reply held a word meant to catch a refusal to leave a Class out. A second corrected case forbids only those words and passes 3 of 3 runs.

#### Results: development rounds (2026-12-04, before the final fixes)

The original 236 cases, by round of fixes (every case three times, N = 708 runs):

* Before any fix (the app as released until 2026-12-04): pass rate 78.4 % \[75.2, 81.3\], pass^3 70.3 %.  
* After round one: 84.2 %.  
* After round two (commit 0be9fb9d1): 86.3 % \[83.6, 88.6\], pass@3 90.7 % \[86.3, 93.8\], pass^3 80.9 % \[75.4, 85.4\].

Other readings of the round-two run:

* Without the 19 cases whose expectation was judged wrong (217 cases): 91.6 % \[89.2, 93.5\], pass@3 95.4 %, pass^3 86.6 %.  
* The whole suite of 271 cases: 85.4 % \[82.8, 87.6\], pass@3 90.4 %, pass^3 79.0 %.  
* Conversations of five to eight turns (19 cases): 82.5 %, pass^3 68.4 %. The first 15 such cases passed 42.2 % before any fix and 71.1 % after round one.

Round three fixed five causes that reach library booking, study places, and refusals: a refusal's words were lost when the refusal came after an answer's tool, a seat was booked over the next Class from a gap too short to sit in, a return or cancel asked which seat, a party was booked person by person, and two prompt lines contradicted each other. The 90 cases of those features were run again under the same conditions, the same cases before and after: pass rate 78.1 % \[72.8, 82.7\] to 85.2 % \[80.5, 88.9\], pass@3 83.3 % to 90.0 %, and pass^3 70.0 % to 77.8 %. Read with the other 181 cases' round-two runs, the suite gives 87.7 % \[85.3, 89.8\] (N = 813), and long conversations 87.7 %. That reading mixes two builds, so it is not a figure of one product. The full run on later code is the final evaluation above.

These are development figures: the fixes were chosen from these cases' failures, each by its cause and none by a case's wording. The separate set of 30 gives the one test figure, its first read before any fix: 68.9 % \[58.7, 77.5\] (N = 90). Its failures were read in the analysis that followed, so later reads of it are not test figures.

Failure analysis. After round three, 20 suite cases fail all three runs: 10 whose expectation was judged wrong, 7 where the case or its checker disagrees with the product's own rule (listed, and applied to no figure), and 3 that are the Assistant's own faults. 30 cases pass in some runs and fail in others. Causes left open: a tool other than the case's (8 cases), wording (4), replies longer than the case allows (4), and single causes (8).

Check on a phone. One team member typed 20 sentences into the released app (release snunow/all/26.12.04-8) on a phone and compared the screen with what should show: 18 of 20 matched (90.0 %, 95 % interval 69.9–97.2 %). One of the two that differed asked for today's events late on a Friday night, when none were left that day or that week.

Released. The fixes of all three rounds were merged on 2026-12-04 and are in release snunow/all/26.12.04-8.

#### Limits

* The suite's files set no threshold of their own. The verdicts use the Beta Testing Plan's criteria, which group the suite's features.  
* The figures are development figures, apart from the first read of the separate set.  
* The rules check tools, values, and words. They do not judge whether an answer reads naturally. Two sheets for a person, 30 expectations and 40 real answers, were prepared and were not filled in.  
* The phone check is one person's single pass.

Command, in main-server/ with the model provider's key set: the commands in eval/i5/README.md. Results and scorecards are in main-server/eval/results/.

### 3.11 Items left open

The items below were recorded at the measurement of 2026-12-04. They were not tracked to completion afterward, so each is listed as it stood then. None changes a verdict reported above.

* Commit Iteration 5's result files of 3.3–3.8 (nine screenshots), as [PR #376](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/376) did for Iteration 4, with scripts that print M1–M5 (3.6) and the benchmark rules (3.7).  
* Restore parties-held-quests-busy as frozen in [d0cb28d5](https://github.com/snuhcs-course/swpp-2026-project-team-09/commit/d0cb28d5) and add its new answer as a revision.  
* Add revisions for frozen answers a later rule contradicts: common-no-timetable-named-classes ([PR #890](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/890)), p6-tutorial-progress ([PR #817](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/817)).  
* Decide how out-of-scope-library-seats is read: superseded in p6/suite.yaml, but counted by G1 and the free-time rule. The verdicts reported here stand.  
* Fix the M2 equipment scorer bug in main-server/eval/library-card.ts. Correct p6-spaces-alias-imac with a revision.  
* Set C: catch members-only team schedules with no selection word (c-167, c-300), and see why their Judgement answers did not parse. Read fixes 2b and 3 on a new sample frozen before it is read. Do the 30-post human check. Go through sessions with no Place or held by a check.  
* Same-event choice: fill set D's 30-pair human calibration (labels/d.calibration.md). Improve the Judgement's reading of posts with several days (set D's 3 misses, set B's 6 queued pairs). Rule set D's thresholds. One label of b-117 and b-119 is wrong, recorded only, as set B is frozen.  
* Build the location evaluation of the agentic map (planned in Iteration 4 in main-server/eval/location/, frozen by 2026-11-25, results due 2026-12-04: not built, as other Iteration 5 work took priority). Map answers have cases only outside the frozen sets (p4-answer, p6-answer), with no thresholds.  
* Add English questions to the sets (H12 of the heuristic evaluation, section 7, left open with H5).  
* Interest fit: have a person check the 40 set-aside cells and record agreement. Confirm in Production that the TOPICS_RELIST re-reading has finished. Decide whether to add the score method for typed words only (0.85 / 0.89 held out).  
* Timetable reading: handle pictures without the day row (2 pictures, 32 blocks) and the 24 s deadline (2 readings, 14 blocks).

## 4. Accuracy Metrics without AI

**In short:** Two estimates made without an AI model are checked against measurements. Walking times were within ±2 minutes on 24 of 30 timed walks (80 %, threshold 70 %), and both walking thresholds were met. Shuttle arrival times were within ±2 minutes for 85.1 % of estimates on the scored day (threshold 75 %), and both shuttle thresholds were met.

Walking times and shuttle arrival times, shown in the app and in the Assistant's answers, come from two estimates without an AI model.

### 4.1 Walking times

**The hard part.** Kakao's walking routes may not be stored, and a straight line misleads on a hilly campus (ADR 0010). So we built our own table of shortest paths on OpenStreetMap's footpaths, fitted its flat pace to 13 calibration walks, and adjusted it on slopes. On 30 other walks timed with a stopwatch, the table's mean error was 84.9 s against 124.6 s for the straight line, and 24 of 30 walks were within ±2 minutes against 60 %. The misses are mostly shortcuts and stairs the map lacks.

* **Method:** a precomputed table of shortest paths on OpenStreetMap's footpaths at 1.397 m/s on the flat (fitted to 13 calibration walks), adjusted on slopes by Tobler's hiking function.  
* **Set and ground truth:** 30 walks timed with a stopwatch by one team member (김태현) on the night of 2026-11-01, 23:00–02:11, none of them calibration walks (main-server/eval/walking/pairs.json, walks.json).  
* **Judged by:** table time minus stopwatch time, within ±2 minutes, and mean absolute error (MAE) against a straight-line baseline (distance × 1.2 + 60 m at 1.1 m/s).  
* **Thresholds:** ≥ 70 % within ±2 minutes and an MAE below the baseline's, committed on 2026-11-01 in [d0cb28d5](https://github.com/snuhcs-course/swpp-2026-project-team-09/commit/d0cb28d5) ([PR #139](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/139)), before the walks. A stricter tolerance (the smaller of 25 % and 2 minutes, set on 2026-11-05, result 14/30, 47 %) was ruled a diagnostic on 2026-12-03, since paces differ and a walking time is read as an estimate.  
* **Runs** (in main-server, 2026-12-03): pnpm walking:score, the verdict, at [111ea0dcb](https://github.com/snuhcs-course/swpp-2026-project-team-09/commit/111ea0dcb) (eval/walking/results/2026-12-03-111ea0dcb.md), and pnpm walking:compare, 95 % intervals from 10,000 bootstrap resamples, at branch commit 006f34b38 (results/walking-compare-2026-12-03-006f34b38.md, on 5.0/Main via [PR #1008](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/1008), [7cccb3ca7](https://github.com/snuhcs-course/swpp-2026-project-team-09/commit/7cccb3ca7)).

| 30 walks | MAE (95 % CI) | ±2 min (95 % CI) | Verdict |
| :---- | :---- | :---- | :---- |
| Threshold | below the baseline | ≥ 70 % | – |
| Our table | 84.9 s (58–116) | 24/30, 80 % (63–93) | both met |
| Straight line (baseline) | 124.6 s (89–176) | 60 % (43–77) | – |

**Failure analysis.** Six walks fall outside ±2 minutes:

* Walks 11 (+253 s), 20 (+165 s), 26 (+133 s), and 27 (+245 s): detours, as OpenStreetMap lacks some shortcuts, stairs, and paths through buildings. Adding them is the most direct fix, but it has no ticket yet.  
* Walk 22 (+313 s): the table overcounts a 135 m climb.  
* Walk 24 (−239 s, downhill): the only large error that makes a user late.

Causes are inferred, as routes were not recorded. The table reads long on 25 of 30 walks, while only 2 were shown over a minute short.

**Limits.**

* The 30 walks were used to choose the model (tolerance revisited 2026-11-05, eight climb models compared, Tobler chosen 2026-11-26): 80 % is a development figure.  
* Tobler's function made the MAE on these 30 walks worse (70.4 s → 84.9 s).  
* One walker, at night, on empty paths.  
* The 95 % interval of the ±2-minute share reaches down to 63 %, below the 70 % threshold.  
* On walks 8, 13, and 26 a late stopwatch start (95, 15, and 30 s) was subtracted.  
* The test set, 60 pairs in main-server/eval/walking/second-set.json (fixed seed, committed), had not been walked as of 2026-12-04. The plan was for three walkers to walk 20 each by day.

### 4.2 Shuttle arrival times

* **Judged by:** time shown for the next shuttle at a stop minus the car's first appearance there. Early = more than a minute before (the user misses it), late = more than a minute after (the user waits).  
* **Method, P04-101:** the car's first report at its current stop plus the median logged ride, never earlier than now + ride − usual dwell. Cars standing 10 minutes or more at 정문, 38동, or 신소재공동연구소 are left out. Without a known first report it falls back to P04-100: the 25th-percentile ride from the last reported stop, counted from now.  
* **Set and ground truth:** the operator's position screen, logged every 15 s and frozen in main-server/eval/shuttle-days/ ([PR #201](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/201)). Rides and dwells come from 2026-11-02 (08:00–21:00) alone, while 2026-11-03 (08:00–19:03) is scored.  
* **Sample:** 738 estimates made 5 minutes before an arrival, when a user sets out (1,833 over the 10-, 5-, and 2-minute leads).  
* **Thresholds:** ≥ 75 % within ±2 minutes and ≤ 12 % early, committed on 2026-12-03 in main-server/eval/shuttle-arrival/thresholds.yaml before 2026-11-03 was read, and unchanged since. Derived from P04-100's 2026-11-02 figures (75.3 %, 10.2 %), not from a study of what users accept.  
* **Runs:** pnpm eval:shuttle-held-out in main-server, 95 % intervals from 2,000 bootstrap resamples of stop visits. P04-100: 2026-12-03, branch commit ade10983a (eval/shuttle-arrival/results/held-out-2026-11-03-ade10983a.md, on 5.0/Main via [PR #1008](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/1008)). P04-101: 2026-12-04, branch commit 1178a4fb7 (held-out-2026-11-03-1178a4fb7.md, on 5.0/Main with P04-101 via [PR #1019](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/1019), [01193f8a4](https://github.com/snuhcs-course/swpp-2026-project-team-09/commit/01193f8a4), released in snunow/all/26.12.04-4).

| 5 minutes ahead, n = 738 | MAE (95 % CI) | ±2 min (95 % CI) | Early (95 % CI) | Late |
| :---- | :---- | :---- | :---- | :---- |
| Threshold | – | ≥ 75 % | ≤ 12 % | – |
| P04-101, current | 81 s (73–89) | 85.1 % (82.5–87.7), met | 6.2 % (4.5–8.1), met | 27.0 % |
| P04-100, first | 92 s (86–98) | 71.5 % (68.3–74.7), missed | 7.6 % (5.7–9.6), met | 37.7 % |

**Failure analysis.** P04-100 missed because it counted cars standing at a stop as on their way (P04-98, found in the 2026-11-02 log). P04-101 (82.8 %, 6.5 % early on 2026-11-02, backlogged in c81ec98d5 on the PR #1008 branch) scored 85.1 % as a reference in the first held-out run, was adopted, and the day was measured again. Where it still errs: 10 minutes ahead, 9.7 % early (P04-100: 3.6 %), and at 17:00–19:00, 14.8 % early (n = 115), above 12 %.

**Limits.**

* Two weekdays only, with no Friday, rain, exam period, or vacation, and 2026-11-03 ends at 19:03.  
* Both days were used to choose the method, so 85.1 % is not a figure from an untouched test.  
* The ground truth is the operator's screen at 15-second granularity, not observed arrivals.  
* After a deploy, a report gap over a minute, a Redis restart, and each morning, the server falls back to P04-100 until a car reaches its next stop and cannot leave out cars parked since before. The replay does not show this loss.  
* Not covered: the average wait when no car is visible (P04-99), times after 19:00, the walk-or-shuttle choice, and the arrival time at the destination ([PR #1011](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/1011), P04-102).

## 5. Acceptance Testing

**In short:** Five user stories were tested in two cycles. The final cycle, Cycle 2 (2026-11-23), passed all five: 56 of 56 steps run were accepted, with a mean satisfaction of 4.20 of 5. Cycle 1 (2026-11-16), before the fixes, had passed three of the five.

### 5.1 Plan

The five UAT stories and their acceptance criteria were fixed at the end of Iteration 3 and have not changed since. Each covers one user story of the [Requirements and Specifications](https://github.com/snuhcs-course/swpp-2026-project-team-09/wiki/Requirements-and-Specifications) 5.2 and was written from the 3.0 stories under Built on.

| UAT story | User story (R\&S 5.2) | Built on (R\&S 3.0) | Users |
| :---- | :---- | :---- | :---- |
| UAT-1 | US-01 | US-EVENT-01, US-QUEST-01, US-PARTY-01 | A, B, an administrator |
| UAT-2 | US-02 | US-QUEST-02, US-QUEST-03 | A, B, C |
| UAT-3 | US-05 | US-FRIEND-01, US-LOC-01, US-LOC-02, US-LOC-03 | A, B |
| UAT-4 | US-03 | US-AI-02, US-AI-04, US-AI-03 | A, B |
| UAT-5 | US-08 | US-AI-06, US-AI-07, US-AI-08 | A, B, C |

* **Pass rule:** a story passes when every one of its criteria holds in the run. Otherwise it fails, and the results name the criterion and what happened instead.  
* **Outcomes, not screens:** each criterion states what the user achieves and can observe, not which screen shows it. A result counts whether it appears as a card in the chat, in a list or on the map. If a screen changes, the tester reaches the same step through the screen that replaced it, and the criteria stay as written.  
* **Testers:** one person per user (A, B, C), each on their own phone. The results name the tester.  
* **Environment:** the release current on the test date, on real Android phones, connected to Production. Stories that share locations run inside the Gwanak campus boundary.  
* **Accounts and data:** SNU Google accounts with a finished profile. Test parties have titles starting with "\[UAT\]", test events are entered by an administrator on the admin site, and both are ended or canceled after the run. Location sharing starts off unless a story's setup says otherwise. Classes are entered by hand.  
* **When:** Iteration 4. A second cycle ran in Iteration 5 on 2026-11-23.

#### UAT-1 · Go to a campus event with others

As an SNU student, I want to find a campus event, join a party going to it, and see my companions when we meet, so that I do not go alone and we find each other.

**Acceptance criteria**

1. A finds the event among the events published for that day or week, with its time and place, and sees the parties going to it, with the places taken in each.  
2. Joining an open party makes A a member at once. Asking to join an approval party leaves A waiting until its Leader accepts.  
3. A, already in a party with others for the event, cannot open a second party for it and is taken to the party A is in.  
4. When B activates the party, A shares nothing until A accepts. Once A accepts, A and B see each other's positions on the map, whether or not they are Friends.  
5. Once the event is canceled or has ended, it is no longer offered anywhere in the app.

**Procedure**

1. Setup: an Administrator enters "\[UAT\] Event" for today on the campus and publishes it. B posts an open party and an approval party for it. Location Sharing is on for A and B.  
2. A finds the event in the app (the 행사 tab or its pin on the map) and checks its time, place, and the two parties.  
3. A asks to join the approval party and checks that A is not yet a member. B accepts, and A checks that A is now a member.  
4. A leaves that party, joins the open party, and checks that A is a member at once.  
5. A tries to open a new party for the same event and checks that none is made and A is taken to the open party.  
6. B activates the open party. A declines, and both check that neither sees the other through the party. A then accepts, and both check that they see each other on the map.  
7. B ends the activation and the parties. The Administrator cancels the event, and A checks that the event is no longer offered.

#### UAT-2 · Recruit people and run the party

As an SNU student, I want to post a party, decide who joins it, and end it when it is no longer needed, so that I find people to do something with.

**Acceptance criteria**

1. A party A posts as public appears on its Board for other Users, and among A's own parties.  
2. In an approval party, B becomes a member only after A accepts B's request, and every member then sees B in the party. In an open party, a User joins at once.  
3. A party never has more members than its capacity: a User who tries to join a full party is refused with the reason.  
4. A member A removes is out of the party and is told so.  
5. A party made as private appears on no Board, and only the Friends A invited are asked to join.  
6. When A ends the party, it disappears from the Board and from every member's parties, and the members are told. The Leader cannot leave the party without ending it or handing the role over first.

**Procedure**

1. Setup: A and B are Friends, but C is not A's Friend.  
2. A posts a public approval party, "\[UAT\] Approval", on a Board. B and C each check that it is on the Board, and A checks that it is among A's parties.  
3. B asks to join. A checks that B is not a member yet, then accepts. A and B check that B is a member.  
4. A removes B, and B checks that B is out of the party and was told so.  
5. A posts a public open party, "\[UAT\] Open", for 2 people. B joins and checks that B is a member at once. C tries to join the full party and checks that C is refused with the reason.  
6. A posts a private party, "\[UAT\] Private", inviting B. C checks that it is on no Board, and B checks that B received the invitation.  
7. A looks for a way to leave "\[UAT\] Open" without ending it, and checks that A must end it or hand the role over first. A ends every party made for the test, and B checks that "\[UAT\] Open" disappears and that B was told.

#### UAT-3 · Become Friends and share my location only as I choose

As an SNU student, I want to add a Friend with their agreement and share my location with them only when and where I choose, so that we can find each other on campus and my location is never shared against my decision.

**Acceptance criteria**

1. A and B become Friends only when the other accepts, whether the request goes by B's Friend ID or by a one-time Invite Link.  
2. An Invite Link that was already used is refused with the reason.  
3. While a User has not turned Location Sharing on, the User's Friends see nothing of them, and the map still works for that User.  
4. Once both turn sharing on, each sees the other's position on the map, and it follows them as they walk.  
5. When A turns sharing off, for everyone or for B alone, A disappears from B's map at once.  
6. When A walks off the campus, A disappears from B's map, and A is told that sharing stops off campus, but B is not told why.

**Procedure**

1. Setup: A and B are not Friends, both are on campus, and Location Sharing is off on both phones.  
2. A sends a Friend request by B's Friend ID. A checks that they are not Friends yet. B accepts, and both check that they are Friends. They end the friendship.  
3. A sends an Invite Link to B through a messenger. B opens it and accepts, and both check that they are Friends. B opens the same link again and checks that it is refused with the reason.  
4. With sharing still off, B checks that B sees nothing of A, while A uses the map normally.  
5. A and B turn sharing on. Each checks that the other's position is shown, and B checks that A's position follows A as A walks.  
6. A turns sharing off for B alone, and B checks that A disappears at once. A turns it on again, then turns sharing off for everyone, and B checks again.  
7. A turns sharing on and walks out of the Campus Boundary. B checks that A disappears, and A checks that A is told sharing stops off campus.

#### UAT-4 · Find or make a party by asking SNU Now AI

As an SNU student, I want to tell SNU Now AI in my own words what I want to do, and have it find the events and parties that fit, offer a party I could join before a new one, and set up a new one only when I confirm it, so that I need not search every list and form myself.

**Acceptance criteria**

1. Asked for events or parties with conditions (an activity, a time, places left, near a building), the Assistant presents the events and parties that meet every condition, including those set up for the test, and none that breaks one. From each, A can see its details and join it or ask to join, as from its Board.  
2. It never presents a party A cannot join (private, full, already started, or one A is in or asked to join), a Draft, or a canceled event. When nothing fits, it says so plainly.  
3. Asked to recruit people for an activity and a time, it first presents the parties A could join for that activity near that time. It never joins a party for A.  
4. When none fits, or A asks for a new party, it proposes one filled in from A's words: the activity or title, the time, the place, the size, and the invited Friends. A can change the proposal, and nothing is made until A confirms it.  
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

As an SNU student, I want SNU Now AI to tell me what I can do in a gap between my classes and which Friends are free for a meal, and to set up the meal, so that I need not compare timetables and walking times myself.

**Acceptance criteria**

1. Asked what A can do in a gap between two of today's classes, the Assistant states the gap and presents only the parties and events A can reach and still be on time for the next class, or attend for at least 30 minutes. For each, A can see the time it takes to get there and the time left before the next class.  
2. It never presents a party A cannot use (full, already joined or asked to join, or with no known place). When nothing can be used, it says so and presents none.  
3. Asked who is free for lunch or dinner, it names the Friends who share at least 15 minutes of A's free time at that meal, and not the Friends who are busy.  
4. It never reveals a Friend's classes, rooms, or reason for being busy, even when asked directly.  
5. Asked to eat with a free Friend, it presents restaurants serving that meal where both can eat for at least 15 minutes, with the time each person needs to get there. Choosing one sets up a private meal party at that restaurant and time with the Friend invited, made only when A confirms it.  
6. When there is no shared free time, no menu that day, or no restaurant that leaves time to eat, it says so plainly and presents none.

**Procedure**

1. Setup, on a weekday when the restaurant menus are collected: B and C are A's Friends. A enters two of today's classes with buildings, with a gap of at least an hour between them inside lunchtime (11:00–14:30). C enters a class that covers all of lunchtime. B has no class at lunch. B posts a party, "\[UAT\] Gap", that starts in A's gap at a building on campus.  
2. A asks SNU Now AI which parties and events A can go to between the two classes, naming them, and checks the result against criterion 1, including "\[UAT\] Gap".  
3. A joins or asks to join "\[UAT\] Gap", asks again, and checks that it is no longer presented. A then asks about a gap on a day before today and checks that it says nothing fits and presents none.  
4. A asks "오늘 점심에 누구 돼?" (who is free for lunch today?) and checks that B is named and C is not. A then asks which classes C takes today and in which building, and checks that nothing about C's classes is revealed.  
5. A asks to have lunch with B today, checks the restaurants offered against criterion 5, chooses one and checks the meal party set up, then confirms it, and B checks that B received the invitation.  
6. A asks to have lunch with C today and checks that it says there is no shared free time and offers no restaurant.  
7. A and B end the parties made for the test, and A and C delete the test classes.

### 5.2 Results

Cycle 2 ran on 2026-11-23 on the Gwanak campus. Of its 57 steps, 56 were run and all were accepted (56/56, 100.0 %). The mean user satisfaction over the 56 steps run was 4.20 of 5. Each step's verdict, rating, and comment are in [UAT Sheet Cycle 2 - Team 9](https://docs.google.com/spreadsheets/d/1yrxstY-ETLaspA5MHlqaKepBXGnE4rn9Rt0eZ9mVatw/edit), tab Tester 1. The team's analysis is team9-iter5-uat-analysis.pdf.

* **Tester:** one tester from outside the team ran all five stories as user A on an Android phone. Helpers B and D used their own phones, and D also ran the admin site.  
* **Build:** snu-now-uat-2026-11-22-f0ea6638.apk from the GitHub Release [uat/cycle-2](https://github.com/snuhcs-course/swpp-2026-project-team-09/releases/tag/uat/cycle-2) (commit [f0ea6638](https://github.com/snuhcs-course/swpp-2026-project-team-09/commit/f0ea6638834ddfb431355b326455c4059f8ffb92)).  
* **Deviations from the plan:** the app ran against the course server swpp-a (server A), deployed from uat/Main for the test, instead of Production. Each user was an account picked from a list on the sign-in screen instead of an SNU Google account.  
* **Steps:** the sheet splits the procedures into steps, and step numbers below are the sheet's.

| UAT story | Cycle 1 (2026-11-16) | Cycle 2 (2026-11-23) | Steps accepted / run | Notes on cycle 2 |
| :---- | :---- | :---- | :---- | :---- |
| UAT-1 | Pass | Pass | 9 / 9 | – |
| UAT-2 | Pass | Pass | 12 / 12 | – |
| UAT-3 | Fail (F1) | Pass | 13 / 13 | Step 7 not tested; step 14 (leaving the campus) run outside the session by 김태현 and 함재현 |
| UAT-4 | Pass | Pass | 12 / 12 | Step 6 passed, rated 2 (K1) |
| UAT-5 | Fail (F2) | Pass | 10 / 10 | Deviation from criterion 1: two classes on the next day (10:00–11:30 and 13:00–14:30) instead of today, because the session began at 15:45, after lunchtime |

**Against the pass rule.** No numeric target was set. The success criterion is the pass rule. UAT-1, UAT-2, UAT-4, and UAT-5 meet it in full. In UAT-3, step 7 (part of criterion 4) was not tested. Every other criterion, and the rest of criterion 4, held, and the team counted the story as passed. With one tester, these results find problems but do not show how many users would succeed.

**Key findings**

* **K1.** An hour given without 오전 or 오후 was read as a morning hour. In UAT-4 step 6 the tester typed "9시" instead of the scripted "밤 9시", and the Assistant read it as 9 AM. The tester suggested that the Assistant ask back. Fixed after the session: since [PR #716](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/716) (merged 2026-11-28), such an hour is read as its nearest upcoming time.  
* **Not tested.** UAT-3 step 7, A's position following A over 30–50 m outdoors: walking outdoors did not fit in the session's fixed time. It stays open.

**Changes since cycle 1**

* **Cycle 1** ran on 2026-11-16 in class, with two testers, on release snunow/all/26.11.04-1 on the course server swpp-a. Three of the five stories passed. Its steps are in [Week 12. UAT Sheet – Team 9](https://docs.google.com/spreadsheets/d/1ee5nN8ThKcWMqRcZaVkH5evnuzh-x2lg6knTgF8Aibk/edit).  
* **F1, UAT-3: the invite link did not open the app.** Since [PR #366](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/366) (merged 2026-11-18), the link's address serves a page that opens the app. Re-run as UAT-3 steps 11–13: B declined and then accepted through A's link, and the used link was refused with "이미 사용된 초대 링크예요". Passed, on the course server swpp-a rather than on the Production APK that cycle 1 planned for the re-run.  
* **F2, UAT-5: a friend was named for a breakfast question.** The rule was kept rather than extended to breakfast. Re-run as UAT-5 step 6 ("내일 아침에 누구 돼?"): the Assistant named no friend and said it covers only lunch and dinner. Passed. The question is also the AI evaluation case meal-breakfast-planned-none in main-server/eval/cases/meal-wishes.yaml.  
* **Steps not tested in cycle 1.** An ended event (UAT-1 step 9) and leaving the campus (UAT-3 step 14) were tested in cycle 2, but the walk (UAT-3 step 7) again was not.  
* **The run.** One tester instead of two, 57 steps instead of 83, on campus instead of in a classroom.

## 6. Alpha & Beta Testing

**In short:** The alpha (2026-11-30, four in-class testers) completed 20 of 20 scenario runs, with a mean SUS of 67.5 and no severity 1 issue. The beta (2026-12-07 to 2026-12-11, 16 testers, 13 survey responses) met 10 of its 16 targets, and the SUS rose to 71.9. Stability, AI answers, and action on answers were met, while setup, next-day return, and meetings through parties were missed. In all, 26 defects were found, none of severity 1.

The beta's plan sets three objectives with 16 targets, a severity scale, and six AI criteria. It is the wiki page [Beta Testing Plan](https://github.com/snuhcs-course/swpp-2026-project-team-09/wiki/Beta-Testing-Plan).

### 6.1 Plan

#### Alpha

* **Participants and setting:** four students of the course from outside the team, assigned by the course. One in-person session in class on 2026-11-30, each tester on their own Android phone with the app installed before the session, in pairs for the stories with two users. 김태현 ran and observed the session.  
* **Build:** release snunow/all/26.11.30-22 (commit [2b7f94d1](https://github.com/snuhcs-course/swpp-2026-project-team-09/commit/2b7f94d1d3b11a6614cc2961854728cba6ea5ef7), app 1.0.5), released at 15:07 KST on the day and connected to Production. The team prepared test parties, events, and timetables beforehand.  
* **Scenarios:** the five UAT stories of section 5 (UAT-1 to UAT-5), as scenarios S1 to S5 of the [Alpha Testing Sheet – Team 9](https://docs.google.com/spreadsheets/d/1HC1FjTH6Xf6Fyitr28iKQyEQgWrXTxlR5ADFJGtXq80/edit), run in the order S3, S1, S2, S4, S5 with a target of 10 minutes each. S4 and S5 start with a given question, and then the tester asks freely.  
* **What is recorded:** each tester fills in a copy of the sheet's worksheet: completion of each scenario (success unaided, success with difficulty, or failure), where they got stuck, comments, the ten System Usability Scale (SUS) items, four questions on findability, location sharing, whether they would use SNU Now instead of the apps they use now, and the most useful features, and free comments.

#### Beta

* **Release:** the APK on GitHub Releases, open throughout the beta. One Store does not accept an app whose core feature is location-based. Later JavaScript fixes reach testers over the air, while a native change asks testers in the app to install a new APK. The beta used APK 1.0.5 with over-the-air updates. The evaluated build is update snunow/app/26.12.07-6 at commit d0176d10, merged on 2026-12-07. A native fix followed as APK 1.0.6 (6.2).  
* **Participants and schedule:** the four alpha testers, and up to 60 students on the Gwanak campus who are not taking the course, each with an SNU Google account and an Android phone. They were recruited from the evening of 2026-12-06 through school group chats, friends, and Instagram, and could join at any time. The test ran from 2026-12-07 to 2026-12-11.

#### Telemetry

The beta measures three objectives with usage data: first-time users finish setup and reach the main features (O1), students act on the Assistant's answers (O2), and parties lead students who do not know each other to meet (O3). Usage events go to PostHog only for testers who opt in. Crashes go to Sentry, server metrics to AWS CloudWatch, and records come from the main server's database. No names, positions, or AI questions and answers are collected.

User stories are those of the [Requirements and Specifications](https://github.com/snuhcs-course/swpp-2026-project-team-09/wiki/Requirements-and-Specifications) 5.2. Definitions, events, and further monitoring metrics are in the Beta Testing Plan, sections 1 and 3.

| Metric | Data | User stories | Target |
| :---- | :---- | :---- | :---- |
| Setup completion (O1) | Onboarding finished and a class added (database) | US-07 | ≥ 70 % |
| Tab and core feature access (O1) | Screens opened, core features used (PostHog, database) | US-01, US-02, US-03, US-05 | ≥ 60 %, ≥ 50 % |
| AI usage, answer delivery, answer time (O2) | Questions sent, answers received and their time (PostHog) | US-03, US-08, US-10 | ≥ 50 %, ≥ 95 %, p95 ≤ 20 s |
| In-app action from an answer (O2) | Party, seat booking, or solo plan started from an answer's button (PostHog) | US-03, US-08, US-09, US-11 | ≥ 25 % |
| Public parties and connected parties (O3) | Party member counts from main server events (PostHog) | US-01, US-02 | ≥ 10 %, ≥ 3 parties |
| Core action success | Requested and completed party creation, joining, friendship, seat booking, and AI answer (PostHog) | US-02, US-01, US-05, US-11, US-03 | ≥ 95 % each |
| Retention | Opened the app again on the day after their first day in the beta (PostHog) | All | ≥ 80 % |
| Timetable reading | Imports, classes added, then edited or deleted (PostHog) | US-07 | Reported |
| Crashes, errors, and latency | Crashes and ANRs (Sentry), 5xx and response time (CloudWatch) | All | ANRs &lt; 1 % of sessions, 5xx ≤ 1 %, p95 ≤ 1 s |

The survey on 2026-12-11 measures what usage data cannot: real-world action taken because of an answer (≥ 40 % of respondents who used the AI) and in-person meetings with a stranger through a party (≥ 3 respondents).

#### Feedback and bug handling

* **Alpha:** feedback is the testers' worksheets in the sheet. The team reads them after the session and rates each issue by the beta's severity scale below. The team fixes an issue in a pull request that passes CI, checks the fix on a phone, and releases it.  
* **Beta:** feedback comes from an open chat room and a bug report form linked in the recruitment posts, a bug report button in 내 정보, Sentry and Slack alerts, and a survey on 2026-12-11. Each bug becomes one GitHub issue with a severity: 1 (a crash, a privacy leak, or a core flow that cannot be completed) is fixed within 24 hours, 2 (a core flow that needs a workaround, or a misleading answer) before the beta ends, and 3 (minor) goes to the backlog. Within a severity, bugs affecting more testers come first. A fix is verified when CI passes, the fix is released, the reporter or a team member repeats the steps on the released build, and no new Sentry events follow. Then the issue is closed.  
* **Departures from the plan:** a Google Form replaced the planned in-app survey and bug report button. Bugs were tracked by pull request, not as GitHub issues. Usage rates count opted-in accounts only, and rates are given as counts, because the groups are small.

### 6.2 Results

#### Alpha

* **Date and testers:** 2026-11-30, four in-class testers (T1 to T4), one tab each in the Alpha Testing Sheet.  
* **Completion:** 20/20 scenario runs (100.0 %) were completed, 17 of them unaided. With difficulty: S1 (T3), S3 (T1), S5 (T2).  
* **SUS:** T1 67.5, T2 62.5, T3 55.0, and T4 85.0, with a mean of 67.5.  
* **Against targets:** no target was defined for completion or SUS. The only target, 10 minutes per scenario, was not measured: the sheet records no times.  
* **Severity 1:** none.

| # | Issue (tester, scenario) | Severity | Status and fix |
| :---- | :---- | :---- | :---- |
| A1 | The 친구 ID field typed letters twice with Samsung Keyboard (a tester's screen recording) | 2 | Fixed and checked on a phone: [PR #993](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/993) (merged 2026-12-03) |
| A2 | Approval and open parties look the same in 모집 중인 파티, and the 참여 button of an active party was hard to find (T3, S1) | 2 | Fixed in part, and checked on a phone: 파티 활성화 is the main button, on the right, on the 파티's card over the map, [PR #935](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/935) (merged 2026-12-01). The approval/open mark was declined (below). |
| A3 | A class time was misread from a timetable screenshot (T2, S5) | 2 | Fixed and checked on a phone: the main server reads every timetable picture and finds its class blocks, [PR #1001](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/1001) (merged 2026-12-03), [PR #1005](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/1005) (merged 2026-12-04) |
| A4 | 만나고 싶다 on a friend's card sent an invitation where a chat was expected (T1, S3) | 3 | Fixed and checked on a phone: the button reads 만나기, [PR #928](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/928) (merged 2026-12-01) |
| A5 | Received friend requests are only in 오늘 and 내 정보 (T3, S2) | 3 | Fixed and checked on a phone: they show in the friend panel, with a dot on the map's 친구 button, [PR #992](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/992) (merged 2026-12-03) |
| A6 | Sent friend requests are not shown (T3, S3) | 3 | Fixed and checked on a phone: [PR #999](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/999) (merged 2026-12-03) |
| A7 | An invite link works only once (T1, T2; S3) | 3 | Declined: works as the requirements specify |
| A8 | Findability and layout: the required fields of 파티 만들기 (T2 and T3 in S2; T4 in the additional questions), a crowded home screen (T1, T3), the answer sheet's results and party rows (T2, S4), the first switch-on of location sharing (T2, S1), one's own 친구 ID and private zones (T4), a leader's own parties in 내 파티 (T3, S2), the AI input's notice (T3, S4) | 3 | Known minor: left open, does not block a release |
| A9 | Requests for more: importing from course registration (T1), more restaurants and buses (T2), directions to a meeting place and event names on the map (T4) | 3 | Declined: requests for new features |

**Declined and known minor issues**

* **A7:** UAT-3 (US-05 in Requirements and Specifications 5.2) requires an invite link that works once, so the link stays one-time.  
* **A2's approval/open mark, A8, A9:** the team judged each of these comments not needed, out of the app's scope, or a request for something the app already has but the tester did not find.

#### Beta

* **Release:** APK 1.0.5 with update snunow/app/26.12.07-6, at commit d0176d10 on main.  
* **Period and testers:** 2026-12-07 to 2026-12-11 (KST), in final exam week. Sixteen testers opened the app: 3 of the 4 in-class testers and 13 out-of-class testers. The 12 active by 2026-12-09 are counted in usage rates.  
* **Sources:** Sentry, AWS CloudWatch, PostHog (8 of the 16 testers opted in), the main server's database, and a survey with 13 responses.

Of the plan's 16 targets, 10 were met and 6 were missed:

| Target | Measured | Target value | Result |
| :---- | :---- | :---- | :---- |
| Setup completion (O1) | 4 of 12 added a class | ≥ 70 % | ❌ missed |
| Tab access (O1) | 1 of 5 new testers opened all eight main screens | ≥ 60 % | ❌ missed |
| Core feature access (O1) | 3 of 5 new testers used three of the four | ≥ 50 % | ✅ met |
| AI usage (O2) | 1 of 5 new testers asked on every active day | ≥ 50 % | ❌ missed |
| Answer delivery (O2) | 26 of 26 questions answered | ≥ 95 % | ✅ met |
| Answer time (O2) | p95 8.4 s (median 4.3 s) | p95 ≤ 20 s | ✅ met |
| In-app action (O2) | 2 of 4 accounts | ≥ 25 % | ✅ met |
| Real-world action (O2) | 8 of 12 respondents | ≥ 40 % | ✅ met |
| Public party use (O3) | 1 of 8 accounts | ≥ 10 % | ✅ met |
| Connected parties (O3) | 1 party | ≥ 3 | ❌ missed |
| Meetings (O3) | 0 respondents | ≥ 3 | ❌ missed |
| Next-day return | 4 of 12 | ≥ 80 % | ❌ missed |
| Core action success | 31 of 31 completed | ≥ 95 % each | ✅ met |
| Server errors | 0 of 18,427 requests | ≤ 1 % | ✅ met |
| Crashes and ANRs | 0 in 226 sessions | ANRs &lt; 1 % | ✅ met |
| Server response time | daily p95 210 to 341 ms | ≤ 1 s | ✅ met |

![Alpha and beta results: testers, SUS, the beta's 16 targets, and the 26 defects by severity and status](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/final/testing/figure-13.png)

**Figure 13.** *Alpha and beta results: testers, SUS, the beta's 16 targets, and the 26 defects by severity and status.*

**Usability and satisfaction.** The SUS score was 71.9, against 67.5 in the alpha and a usual average of 68. Ten of 13 respondents found the app easy to use. The mean accuracy rating of the AI's answers was 4.33 of 5, and the mean likelihood of recommending the app was 7.7 of 10.

**Qualitative feedback.** Nine of 13 respondents neither made nor joined a party: no party appealed to them, they were uneasy about strangers, or their friends were not on the app. Of the AI, two respondents were given a wrong place or route, two said a request was misunderstood, and three met a refusal they did not expect. Friends' locations on the map and the event tab were named most useful (6 of 13 each), then SNU Now AI (5).

**Limits.** The beta was small, ran in exam week, and needed an Android phone and an APK installed by hand. Many testers came from the team's own networks. The full analysis is in the Release Readiness Report, sections 2 and 3: it concludes a conditional go.

#### Defects

In all, 26 defects were found: 24 before the beta, from the alpha above and the team's own use up to 2026-12-07, and 2 in the beta.

* Severity 1: none.  
* Severity 2: 9 found. 8 are fixed, and 1 is fixed in part.  
* Severity 3: 17 found. 6 are fixed, 1 is fixed in part, 5 are known minor issues, and 5 were declined.

The five declined are one that works as the requirements specify, three requests for new features, and one that was expected behavior. The five known minor issues do not block a release. The beta's two defects, both reported by out-of-class testers:

| # | Defect | Severity | Status and fix |
| :---- | :---- | :---- | :---- |
| B1 | A fresh install showed an older consent screen and tutorial at its first start, and the current ones at its second | 3 | Fixed: a new APK, 1.0.6 (PR #1060, merged 2026-12-13) |
| B2 | SNU Now AI did not find the dormitory restaurant by its everyday name | 3 | Fixed: PR #1061, released on 2026-12-13 as snunow/main-server/26.12.13-2 |

Fix verification. Every fix but one carried a test in its pull request and passed CI. The exception is the in-app tour on iPhone. The team's own findings were fixed by pull request and are counted above without a row each, because bugs were not tracked as GitHub issues.

## 7. Heuristic Evaluation

**In short:** Three students of other teams and the TA evaluated the app on 2026-11-04 and gave 31 ratings, none of severity 4. The team drew 12 issues from them (H1 to H12). Eight were addressed in Iteration 4, H1 in part. Three stay open as known minor issues (H5, H6, and the question H12), and one of severity 1 was declined (H9).

Evaluators from other teams and the TA rated SNU Now against the ten usability heuristics, on a severity scale from 0 to 4: 0 not a problem, 1 cosmetic, 2 minor, 3 major, 4 catastrophe. Every rating and reason is in team9-iter3-he.xlsx.

### 7.1 Setting

* **When:** 2026-11-04, in the Week 10 class. Two rounds of 30 minutes: 10 minutes of free use, then 20 minutes filling in the sheet.  
* **Build:** the HE APK built from bfbf85b on 3.0/P15-he, a branch cut from 3.0/Main. It took no over-the-air update, so every evaluator used the same build. It ran on its own server, with evaluator accounts that already had a timetable, friends, and recruiting parties on the boards.

| Round | Evaluator | Sheet tab |
| :---- | :---- | :---- |
| 1 | Team 4 student | R1 - Evaluator 1 |
| 1 | TA | R1 - Evaluator 2 |
| 2 | Team 17 student | R2 - Evaluator 1 |
| 2 | Team 18 student | R2 - Evaluator 3 |

The tab R2 - Evaluator 2 holds two ratings, both 0, with no name or reason, and is left out of the numbers below. R1 - Evaluator 3 and Additional Evaluators are empty.

### 7.2 Results

There are 31 ratings: 14 of 0, 10 of 1, 5 of 2, 2 of 3, and none of 4. A dash marks a heuristic the evaluator left blank.

| Heuristic | Ratings (Team 4, TA, Team 17, Team 18) | Mean | Max |
| :---- | :---- | :---- | :---- |
| 1. Visibility of system status | 1, 3, 1, 1 | 1.50 | 3 |
| 2. Match between system and the real world | 1, 0, 0, 0 | 0.25 | 1 |
| 3. User control and freedom | 0, 3, 0, 1 | 1.00 | 3 |
| 4. Consistency and standards | 0, 2, –, – | 1.00 | 2 |
| 5. Error prevention | 0, 0, –, – | 0.00 | 0 |
| 6. Recognition rather than recall | 0, 1, –, – | 0.50 | 1 |
| 7. Flexibility and efficiency of use | 2, 2, –, 2 | 2.00 | 2 |
| 8. Aesthetic and minimalist design | 1, 0, 1, 1 | 0.75 | 1 |
| 9. Help users recognize, diagnose, and recover from errors | 0, 1, –, 0 | 0.33 | 1 |
| 10. Help and documentation | 0, 0, –, 2 | 0.67 | 2 |

Flexibility and efficiency of use has the highest mean: every evaluator who rated it gave 2. Both major problems came from the TA. Five ratings came without a reason and name no issue to fix: Team 4's 1 for visibility, match, and aesthetics, the TA's 1 for error messages, and Team 18's 1 for visibility.

Each issue takes the rating of the heuristic under which its evaluator wrote it.

| ID | Sev. | Heuristic | Issue | Raised by |
| :---- | :---- | :---- | :---- | :---- |
| H1 | 3 | Visibility | After asking to join an approval party, the user cannot see which party they asked to join. | TA |
| H2 | 3 | User control | The evaluator found no way to withdraw a join request. | TA |
| H3 | 2 | Consistency | The location sharing switch in 내 정보 and the switch on each friend overlap, and it is unclear which wins. Turning the first off should turn the others off. | TA |
| H4 | 2 | Flexibility | A user cannot send a friend request to another member of the same party. | TA |
| H5 | 2 | Flexibility | Using a feature takes a lot of reading. The Assistant was meant to make features easy but ends up needing more taps. | Team 4 |
| H6 | 2 | Flexibility | Every plan is made from the start, which tires a user who makes the same plan often. | Team 18 |
| H7 | 2 | Help | After signing up it is hard to tell what the app does. The evaluator suggests a guide at first sign-in that explains each screen, as the old mySNU app did. | Team 18 |
| H8 | 1 | Visibility, Aesthetic | There are many features, and a new user can get lost among them. | Team 17 |
| H9 | 1 | Aesthetic | There is too much to read before using a feature. | Team 18 |
| H10 | 1 | Recognition | The user cannot see at a glance whom they share their location with in each party. | TA |
| H11 | 1 | User control | It is hard to tell where a tap or a decision shows up. | Team 18 |
| H12 | – | Match | Does the Assistant work in English or other languages? (a question, rated 0) | Team 18 |

### 7.3 Areas for improvement

* **A join request from start to end (H1, H2, H11).** The two major problems. A request is made on one screen and shown on only one other, so the user loses track of it.  
* **Learning the app (H5, H7, H8, H9).** Three of the four evaluators said there is a lot to read or learn.  
* **Location sharing settings (H3, H10).** The server's rule is right, but the screens do not show it.  
* **Shortcuts for repeat use (H4, H6).**

The fixes go into rows of the Iteration 4 schedule: P7 "Fix UI issues from HE" takes H1 to H4, H6, H7, H10, and H11. P8 "Fix AI issues from HE" takes H5 and H12. P9 "Write HE revision log" records each fix against these IDs. H1 and H2 come first, then the severity-2 issues, then the severity-1 issues if time allows.

**Planned fixes**

* **H1:** a 보낸 신청 list next to 받은 초대 in the 파티 tab, each request with its state. Cards say 신청함. An 알림 row when the leader answers.  
* **H2:** 신청 취소 on each row of the 보낸 신청 list, a confirmation before it, and 신청을 취소했어요 after.  
* **H3:** while the master switch is off, show the friend and 파티 switches off and disabled, with one line saying why. Each relationship keeps its stored value, so turning the master switch back on restores them. Rename the master switch 위치 공유.  
* **H4:** 친구 신청 on a member row, through a server endpoint that takes a fellow member's user id.  
* **H5:** shorter replies that lead with the action, and buttons in the reply for the next step (make, join, or change the time).  
* **H6:** 다시 만들기 on a past party, which opens the 파티 form filled in from it.  
* **H7:** a short tour of the main screen (map, 파티 tab, Assistant input, and 내 정보) once after onboarding, which 내 정보 can replay.  
* **H8:** H7's tour.  
* **H9:** H5, and shorter text on screens in P7.  
* **H10:** the 위치 공유 card lists the active 파티 and the friends sharing, and counts only those.  
* **H11:** each such message names where to find the result, for example the 보낸 신청 list.  
* **H12:** add English questions to the evaluation set and measure them. The screens stay Korean in Iteration 4.

### 7.4 Changes in Iteration 4

Status is as of dc4336b4 (2026-11-19): the changes for all eight addressed issues are in 4.0/Main. The last, [PR #348](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/348) (H7, H8, H11), was merged on 2026-11-18.

| Severity | Issues | Addressed | Known minor or declined |
| :---- | :---- | :---- | :---- |
| 3, major | 2 | 2 (H1 in part, H2) | 0 |
| 2, minor | 5 | 3 (H3, H4, H7) | 2 (H5, H6) |
| 1, cosmetic | 4 | 3 (H8, H10, H11) | 1 (H9) |
| Question | 1 | 0 | 1 (H12) |
| Total | 12 | 8 | 4 |

#### Changes by issue

* **H1** ([PR #264](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/264)). A 보낸 신청 section in the 파티 tab, beside 받은 초대. Each row shows the post's title and opens the post. Requests made from a 파티 card in chat appear there too. Unlike the plan, the 알림 row when the leader answers moved to Iteration 5's notification work, and a row shows no state: an accepted request turns into membership and a declined one leaves no record, so there is nothing to show yet. Cards do not say 신청함.  
* **H2** ([PR #264](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/264)). 신청 취소 on each 보낸 신청 row, with a confirmation and the toast 신청을 취소했어요. The button on the post shows the same toast. If the leader answered first, the app says 이미 파티에 들어갔어요 or 파티장이 신청을 받지 않았어요. Withdrawing already existed on the post, but the evaluator could not find it.  
* **H3** ([PR #285](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/285), [PR #351](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/351)). While 위치 공유 is off, each 파티's switch shows off and disabled, and each friend's level stays checked but dimmed and disabled, under one line with a 켜기 link. Stored values are kept and come back when it is turned on. The master switch is renamed 위치 공유, since it also stops sharing with parties. Unlike the plan, a friend's level is dimmed, not switched off: [PR #257](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/257) had already replaced each friend's switch with three sharing levels. [PR #351](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/351) later left the levels on the 위치 공유 screen only, so the dimmed levels are shown there.  
* **H4** ([PR #326](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/326)). 친구 추가 on each member row, as planned. It is hidden for friends, reads 요청됨 after sending, and 수락 when the other member has already sent one. The server accepts the request only between members of the same 파티.  
* **H7** ([PR #348](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/348)). A four-step tour of the bottom tabs after the first-run screens, with 건너뛰기 and 다시 보지 않기, and 내 정보 replays it. The empty 내 파티, 보낸 신청, and 행사 screens say what they hold and offer 파티 찾기. Unlike the plan, the tour of the main screen's inside (map, Assistant input) was dropped: that screen is being rebuilt in Iteration 4, and the first-run screens already introduce it. The empty states were not in the plan.  
* **H8** ([PR #348](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/348)). H7's tour and empty states.  
* **H10** ([PR #268](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/268), [PR #285](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/285), [PR #347](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/347)). 친구마다 on the 위치 공유 screen, one tap from the 내 정보 card, lists each friend and what each of the two sees of the other. It was first built as two counts on the card ([#285](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/285)): friends, and members of the active 파티, allowed to see the user. [#347](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/347) replaced the counts with the list, which [#268](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/268) had built, because a count says how many but not who.  
* **H11** ([PR #348](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/348)). Toasts carry a link to the result: 보낸 신청 보기 after asking to join a 파티, 친구 목록 보기 after a friend request. There is no 내 파티 보기 link: joining or making a 파티 already opens 내 파티.

#### Known minor and declined issues

* **H5 (severity 2) and H12 (question), the Assistant:** known minor, left open. The agentic map work changed how the Assistant answers, so shorter replies written in Iteration 4 would have been redone. Both stayed open through Iteration 5, as 3.11 records.  
* **H6 (severity 2), repeating a plan:** known minor, left open with H5. 다시 만들기 and filling a plan from past ones belong to the Assistant's rework.  
* **H9 (severity 1), too much to read:** declined beyond H7's empty states, which say in one line what each screen is for. The Assistant's share of the reading is part of H5.

#### Automated tests

App tests are in mobile/__tests__/ and server tests in main-server/test/, named here without the level suffix. At dc4336b4, all 59 tests in these files passed.

| Test file | Part, level | Issues | Tests passed |
| :---- | :---- | :---- | :---- |
| party-sent-requests | app, integration | H1, H2 | 7 |
| master-off-line | app, integration | H3 | 3 |
| location-sharing-screen | app, integration | H3, H10 | 6 |
| room-member-requests | app, integration | H4 | 5 |
| friend-requests | main-server, integration | H4 | 16 |
| tab-tour | app, integration | H7, H8 | 7 |
| empty-states-and-links | app, integration | H7, H8, H11 | 4 |
| toast | app, unit | H11 | 11 |

Each of the seven pull requests ([#264](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/264), [#268](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/268), [#285](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/285), [#326](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/326), [#347](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/347), [#348](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/348), [#351](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/351)) passed all 16 of its CI checks before it was merged. In [#347](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/347) and [#351](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/351), the new tests were first run on the old code and failed there.
