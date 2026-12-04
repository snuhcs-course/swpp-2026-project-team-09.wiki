# Testing Documentation – Iteration 5 Coverage Details

The details behind [Testing Documentation](https://github.com/snuhcs-course/swpp-2026-project-team-09/wiki/Testing-Documentation), 2.2 Results, Iteration 5: coverage per folder and per file, the unit-only runs, every test file, and the outputs that 2.2 points to. All figures are from one run at [`0c7bd80f`](https://github.com/snuhcs-course/swpp-2026-project-team-09/commit/0c7bd80f9b311297b907a856803c595414f09948) on `5.0/Main`, the squash merge of [PR #1007](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/1007), 2026-12-04, 02:05–05:03 KST, on a MacBook Air (Mac14,2: Apple M2, 8 cores, 24 GB, macOS 27.2.1) with Node 24.14.0, pnpm 12.6.0 and Docker 29.8.1. The failed test files were then run again alone, without coverage, 05:03–05:21 KST; those reruns are not part of the measurement (6.1 and 6.2). The commands are in [Testing Documentation](https://github.com/snuhcs-course/swpp-2026-project-team-09/wiki/Testing-Documentation), 2.1, Reproducible commands. The Iteration 4 run's details stay on [Testing Documentation – Iteration 4 Coverage Details](https://github.com/snuhcs-course/swpp-2026-project-team-09/wiki/Testing-Documentation-%E2%80%93-Iteration-4-Coverage-Details). match-server left the code in [PR #377](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/377) (2026-11-20), so this page has no match-server sections. Pull requests merged into `5.0/Main` after `0c7bd80f` are not in these figures.

**Outcome:** every coverage target is met on the whole suite, and flow-tests and the end-to-end journeys pass. One goal is not met: the device runs, whose 3 of 3 flows fail at the 학과 step that PR #372 removed, as in Iteration 4 (6.4); run without that step, all 3 pass (6.5). Tests fail in main-server (1 test, and 2 files that failed before their one test ran, 6.1) and mobile (13 tests in 12 files, and 1 file whose Jest worker crashed and which passed alone, 6.2). Infra's bats tests pass 136 of 136 in CI at the same commit and 117 of 136 on the Mac, where macOS's bash and `date` lack features they use, and its 51 manifest checks pass 51 of 51 in CI and 50 of 51 on the Mac, where BSD `sed` reads `sed -i` differently.

## Contents

1. [How to read this page](#1-how-to-read-this-page)
2. [Coverage per folder](#2-coverage-per-folder): [main-server](#21-main-server) · [socket-server](#22-socket-server) · [worker-server](#23-worker-server) · [admin](#24-admin) · [mobile](#25-mobile)
3. [Coverage per file](#3-coverage-per-file): [main-server](#31-main-server) · [socket-server](#32-socket-server) · [worker-server](#33-worker-server) · [admin](#34-admin) · [mobile](#35-mobile)
4. [Unit-only coverage](#4-unit-only-coverage)
5. [Every test file](#5-every-test-file): [main-server](#51-main-server) · [socket-server](#52-socket-server) · [worker-server](#53-worker-server) · [admin](#54-admin) · [mobile](#55-mobile) · [flow-tests](#56-flow-tests) · [mobile: device runs](#57-mobile-device-runs) · [infra: bats](#58-infra-bats)
6. [Other outputs of the run](#6-other-outputs-of-the-run): [main-server: the failing tests](#61-main-server-the-failing-tests) · [mobile (Jest): the failing tests](#62-mobile-jest-the-failing-tests) · [mobile (Jest): warnings in the log](#63-mobile-jest-warnings-in-the-log) · [mobile: device runs, the JUnit report](#64-mobile-device-runs-the-junit-report) · [mobile: device runs without the 학과 step](#65-mobile-device-runs-without-the-학과-step) · [flow-tests: JUnit totals](#66-flow-tests-junit-totals) · [flow-tests: admin UI, JUnit totals](#67-flow-tests-admin-ui-junit-totals) · [infra: bats, the failing tests' output](#68-infra-bats-the-failing-tests-output) · [infra: manifest checks](#69-infra-manifest-checks)

## 1. How to read this page

- **Whole suite** is `pnpm test:cov` in each package: its unit and integration tests together. Every target in 2.1 is judged on it, and its package totals are the Actual column of 2.2's summary table. **Unit-only** is `pnpm test:cov:unit`: only the package's unit-level tests, with the same coverage settings and no target.
- **Coverage cells** read `% (covered/total)`, floored to two decimals as the coverage tools print them. `—` means there is nothing to count (0 of 0), which the HTML reports show as 100 %. The four columns are the tools' four measures: statements, branches, functions and lines.
- **Files measured:** every `.ts` and `.tsx` file under each package's `src/`, except `src/generated/**` (main-server's Prisma Client, which `pnpm install` generates and git does not track) and `.d.ts` declarations. Files that no test loads are listed too, at 0 %.
- Sections 2 and 3 give the whole suite only. The unit-only figures are per package and per file set, in section 4.

### 1.1 How the outputs were copied

Each block below is the tool's own text output, copied verbatim from the run at [`0c7bd80f`](https://github.com/snuhcs-course/swpp-2026-project-team-09/commit/0c7bd80f9b311297b907a856803c595414f09948). Terminal colour codes are stripped and nothing else is changed; where a line is left out or a path shortened, the text says which. In the run, each Vitest coverage command was typed as `pnpm exec vitest run --coverage`, which is what `pnpm test:cov` runs (with `--project unit` for `pnpm test:cov:unit`), and each Jest one as `pnpm exec jest --coverage` (with `--selectProjects unit`); both had reporter flags that save a JSON copy of the results (`--reporter=default --reporter=json --outputFile.json=…` for Vitest, `--json --outputFile=…` for Jest), and flow-tests' `pnpm test` a JUnit copy. Those flags change no figure. mobile's two Jest runs also had `--maxWorkers=4`, as 2.1's commands do; it limits how many test files run at once and changes no figure. mobile's `pnpm test:cov` ran while the AI evaluations of section 3 ran beside it (02:44–04:33 KST), which is why its Time is long and why one of its Jest workers crashed (6.2).

Vitest (the three servers, admin and flow-tests) prints its test summary (Test Files, Tests, Start at, Duration) and then the coverage summary; Jest (mobile) prints the coverage summary first and then its test summary (Test Suites, Tests, Snapshots, Time); the one line in each that names the run's JSON report file is left out. The coverage tools floor each percentage to two decimals and drop trailing zeros, with covered/total beside it; Duration and Time are the runners' own timings. After each coverage block comes the table that `node ../scripts/coverage-by-file-set.ts coverage/coverage-summary.json` printed in the same package after that run, before the next one: each file set of the coverage goals, and the sets reported for the unit-only runs, with its file count and the same floored figures, written with two decimals, a space before %, and `– (0/0)` where a set has nothing to count.

## 2. Coverage per folder

Each package's folders, as its HTML coverage report lists them. A folder's figures sum the files directly in it, not those of its subfolders. The last row is the package total, the coverage tool's own. Whole suite, `pnpm test:cov`.

### 2.1 main-server

582 files in 72 folders.

| Folder | Files | Statements % | Branches % | Functions % | Lines % |
|---|---:|---:|---:|---:|---:|
| `src` | 7 | 2.95 (5/169) | 6.25 (3/48) | 7.69 (3/39) | 3.20 (5/156) |
| `src/administrators` | 3 | 100.00 (33/33) | 90.00 (9/10) | 100.00 (16/16) | 100.00 (31/31) |
| `src/administrators/dto` | 2 | 100.00 (2/2) | — (0/0) | 100.00 (1/1) | 100.00 (2/2) |
| `src/assistant` | 32 | 98.42 (748/760) | 95.04 (575/605) | 99.58 (239/240) | 98.39 (676/687) |
| `src/assistant/chat` | 4 | 100.00 (66/66) | 100.00 (61/61) | 100.00 (25/25) | 100.00 (65/65) |
| `src/assistant/dto` | 8 | 100.00 (73/73) | 100.00 (23/23) | 100.00 (13/13) | 100.00 (69/69) |
| `src/assistant/events` | 6 | 97.65 (291/298) | 90.82 (297/327) | 100.00 (87/87) | 97.48 (271/278) |
| `src/assistant/free-time` | 18 | 98.92 (644/651) | 93.07 (497/534) | 99.19 (245/247) | 99.13 (571/576) |
| `src/assistant/gathering` | 40 | 98.76 (1760/1782) | 92.98 (1631/1754) | 98.66 (593/601) | 98.85 (1551/1569) |
| `src/assistant/interests` | 1 | 95.77 (68/71) | 91.80 (56/61) | 100.00 (21/21) | 95.31 (61/64) |
| `src/assistant/library` | 22 | 96.83 (858/886) | 88.40 (785/888) | 99.55 (225/226) | 96.64 (806/834) |
| `src/assistant/lookup` | 50 | 96.92 (2145/2213) | 88.59 (1716/1937) | 96.98 (675/696) | 96.88 (1958/2021) |
| `src/assistant/recruiting` | 8 | 95.75 (474/495) | 87.01 (449/516) | 98.71 (154/156) | 95.55 (430/450) |
| `src/assistant/refusals` | 5 | 100.00 (133/133) | 95.28 (101/106) | 100.00 (46/46) | 100.00 (117/117) |
| `src/assistant/steps` | 6 | 95.56 (388/406) | 87.77 (402/458) | 95.71 (134/140) | 96.30 (339/352) |
| `src/assistant/tools` | 23 | 97.44 (457/469) | 91.47 (408/446) | 98.62 (143/145) | 97.71 (428/438) |
| `src/assistant/tutorial` | 3 | 97.36 (74/76) | 94.33 (50/53) | 100.00 (38/38) | 97.14 (68/70) |
| `src/auth` | 11 | 95.16 (177/186) | 92.59 (75/81) | 95.12 (39/41) | 95.13 (176/185) |
| `src/auth/dto` | 6 | 100.00 (2/2) | — (0/0) | — (0/0) | 100.00 (2/2) |
| `src/collection` | 4 | 100.00 (23/23) | 92.30 (12/13) | 100.00 (12/12) | 100.00 (23/23) |
| `src/collection/dto` | 3 | 100.00 (2/2) | — (0/0) | — (0/0) | 100.00 (2/2) |
| `src/common` | 36 | 97.56 (361/370) | 92.65 (164/177) | 99.19 (123/124) | 97.46 (346/355) |
| `src/demo` | 4 | 97.39 (112/115) | 74.46 (35/47) | 100.00 (38/38) | 97.22 (105/108) |
| `src/friends` | 10 | 99.19 (247/249) | 91.74 (100/109) | 100.00 (87/87) | 99.17 (239/241) |
| `src/friends/dto` | 2 | 100.00 (10/10) | 75.00 (3/4) | 100.00 (4/4) | 100.00 (10/10) |
| `src/global-events` | 26 | 98.14 (1161/1183) | 92.82 (828/892) | 98.99 (393/397) | 98.05 (1058/1079) |
| `src/global-events/dto` | 6 | 100.00 (34/34) | 94.87 (37/39) | 100.00 (15/15) | 100.00 (32/32) |
| `src/global-settings` | 6 | 98.48 (130/132) | 93.15 (68/73) | 100.00 (41/41) | 98.41 (124/126) |
| `src/global-settings/dto` | 1 | 100.00 (1/1) | — (0/0) | — (0/0) | 100.00 (1/1) |
| `src/health` | 2 | 100.00 (12/12) | — (0/0) | 100.00 (5/5) | 100.00 (12/12) |
| `src/interests` | 7 | 91.90 (159/173) | 82.75 (48/58) | 93.33 (56/60) | 91.82 (146/159) |
| `src/interests/dto` | 1 | 100.00 (2/2) | — (0/0) | — (0/0) | 100.00 (2/2) |
| `src/invite-links` | 6 | 100.00 (64/64) | 95.00 (19/20) | 100.00 (20/20) | 100.00 (64/64) |
| `src/invite-links/dto` | 1 | — (0/0) | — (0/0) | — (0/0) | — (0/0) |
| `src/library` | 15 | 95.69 (578/604) | 86.86 (258/297) | 97.94 (191/195) | 95.48 (529/554) |
| `src/library/dto` | 2 | 100.00 (5/5) | 100.00 (2/2) | 100.00 (1/1) | 100.00 (5/5) |
| `src/lobby` | 3 | 100.00 (11/11) | 50.00 (2/4) | 100.00 (4/4) | 100.00 (11/11) |
| `src/lobby/dto` | 1 | — (0/0) | — (0/0) | — (0/0) | — (0/0) |
| `src/location-sharing` | 9 | 99.59 (248/249) | 96.37 (133/138) | 100.00 (70/70) | 99.57 (232/233) |
| `src/location-sharing/dto` | 3 | 100.00 (5/5) | — (0/0) | — (0/0) | 100.00 (5/5) |
| `src/log-test` | 2 | 100.00 (13/13) | 100.00 (3/3) | 100.00 (1/1) | 100.00 (13/13) |
| `src/log-test/dto` | 1 | 100.00 (1/1) | — (0/0) | — (0/0) | 100.00 (1/1) |
| `src/menus` | 10 | 98.59 (140/142) | 94.00 (47/50) | 100.00 (57/57) | 98.47 (129/131) |
| `src/menus/dto` | 2 | 100.00 (18/18) | 100.00 (2/2) | 100.00 (10/10) | 100.00 (15/15) |
| `src/notifications` | 11 | 98.24 (168/171) | 91.72 (122/133) | 100.00 (58/58) | 98.23 (167/170) |
| `src/notifications/dto` | 1 | — (0/0) | — (0/0) | — (0/0) | — (0/0) |
| `src/parties` | 10 | 98.79 (327/331) | 91.93 (114/124) | 100.00 (103/103) | 98.75 (317/321) |
| `src/parties/dto` | 4 | 100.00 (23/23) | 100.00 (10/10) | 100.00 (13/13) | 100.00 (23/23) |
| `src/places` | 7 | 100.00 (193/193) | 96.29 (104/108) | 100.00 (74/74) | 100.00 (172/172) |
| `src/places/dto` | 3 | 100.00 (4/4) | — (0/0) | 100.00 (2/2) | 100.00 (4/4) |
| `src/plans` | 15 | 97.60 (530/543) | 91.86 (339/369) | 98.56 (137/139) | 97.44 (495/508) |
| `src/plans/dto` | 4 | 100.00 (6/6) | — (0/0) | 100.00 (1/1) | 100.00 (6/6) |
| `src/push` | 5 | 90.47 (76/84) | 72.22 (26/36) | 87.50 (21/24) | 91.02 (71/78) |
| `src/push/dto` | 1 | 100.00 (1/1) | — (0/0) | — (0/0) | 100.00 (1/1) |
| `src/quests` | 31 | 97.78 (928/949) | 92.50 (469/507) | 96.37 (319/331) | 97.74 (865/885) |
| `src/quests/dto` | 4 | 100.00 (80/80) | 96.34 (79/82) | 100.00 (36/36) | 100.00 (79/79) |
| `src/sentry-alerts` | 4 | 100.00 (101/101) | 95.55 (86/90) | 100.00 (20/20) | 100.00 (101/101) |
| `src/shuttle` | 5 | 96.87 (93/96) | 84.61 (22/26) | 97.61 (41/42) | 96.47 (82/85) |
| `src/shuttle/dto` | 4 | 100.00 (9/9) | — (0/0) | 100.00 (3/3) | 100.00 (8/8) |
| `src/study-spaces` | 5 | 98.58 (209/212) | 93.75 (135/144) | 100.00 (63/63) | 98.44 (190/193) |
| `src/study-spaces/dto` | 1 | — (0/0) | — (0/0) | — (0/0) | — (0/0) |
| `src/timetable` | 3 | 97.95 (48/49) | 83.33 (15/18) | 100.00 (22/22) | 97.77 (44/45) |
| `src/timetable-reading` | 11 | 97.00 (550/567) | 86.21 (469/544) | 98.72 (155/157) | 96.88 (497/513) |
| `src/timetable/dto` | 2 | 100.00 (26/26) | 92.30 (12/13) | 100.00 (16/16) | 100.00 (22/22) |
| `src/travel` | 5 | 98.05 (202/206) | 82.60 (76/92) | 97.50 (39/40) | 97.92 (189/193) |
| `src/tutorial` | 6 | 99.38 (161/162) | 96.47 (82/85) | 100.00 (62/62) | 99.33 (149/150) |
| `src/tutorial/dto` | 1 | 100.00 (1/1) | — (0/0) | — (0/0) | 100.00 (1/1) |
| `src/usage` | 3 | 97.56 (40/41) | 83.33 (15/18) | 100.00 (13/13) | 97.56 (40/41) |
| `src/users` | 6 | 98.71 (77/78) | 93.33 (42/45) | 100.00 (31/31) | 98.68 (75/76) |
| `src/users/dto` | 6 | 100.00 (18/18) | 100.00 (6/6) | 100.00 (9/9) | 100.00 (17/17) |
| `src/walking-route` | 3 | 100.00 (28/28) | 87.50 (7/8) | 100.00 (7/7) | 100.00 (27/27) |
| `src/walking-route/dto` | 3 | 100.00 (13/13) | 100.00 (3/3) | 100.00 (5/5) | 100.00 (11/11) |
| **total** | 582 | 96.69 (15647/16181) | 90.52 (11132/12297) | 97.78 (5075/5190) | 96.67 (14383/14878) |

### 2.2 socket-server

21 files in 9 folders.

| Folder | Files | Statements % | Branches % | Functions % | Lines % |
|---|---:|---:|---:|---:|---:|
| `src` | 2 | 20.00 (2/10) | — (0/0) | 0.00 (0/1) | 20.00 (2/10) |
| `src/common` | 4 | 92.85 (13/14) | 100.00 (2/2) | 100.00 (4/4) | 92.85 (13/14) |
| `src/health` | 2 | 100.00 (10/10) | — (0/0) | 100.00 (4/4) | 100.00 (9/9) |
| `src/shuttle` | 3 | 100.00 (10/10) | 50.00 (2/4) | 100.00 (3/3) | 100.00 (10/10) |
| `src/shuttle/dto` | 1 | — (0/0) | — (0/0) | — (0/0) | — (0/0) |
| `src/signals` | 3 | 100.00 (17/17) | 80.00 (8/10) | 100.00 (4/4) | 100.00 (16/16) |
| `src/signals/dto` | 1 | — (0/0) | — (0/0) | — (0/0) | — (0/0) |
| `src/users` | 4 | 100.00 (32/32) | 84.61 (11/13) | 100.00 (15/15) | 100.00 (32/32) |
| `src/users/dto` | 1 | — (0/0) | — (0/0) | — (0/0) | — (0/0) |
| **total** | 21 | 90.32 (84/93) | 79.31 (23/29) | 96.77 (30/31) | 90.10 (82/91) |

### 2.3 worker-server

45 files in 9 folders.

| Folder | Files | Statements % | Branches % | Functions % | Lines % |
|---|---:|---:|---:|---:|---:|
| `src` | 5 | 46.66 (21/45) | 38.88 (7/18) | 62.50 (5/8) | 44.18 (19/43) |
| `src/common` | 11 | 83.47 (96/115) | 54.16 (13/24) | 78.57 (22/28) | 83.92 (94/112) |
| `src/event` | 10 | 98.90 (362/366) | 93.28 (236/253) | 100.00 (82/82) | 98.87 (351/355) |
| `src/event/dto` | 3 | 100.00 (4/4) | — (0/0) | — (0/0) | 100.00 (4/4) |
| `src/health` | 2 | 100.00 (11/11) | 100.00 (2/2) | 100.00 (4/4) | 100.00 (11/11) |
| `src/menu` | 7 | 100.00 (122/122) | 92.85 (65/70) | 100.00 (49/49) | 100.00 (114/114) |
| `src/menu/dto` | 1 | 100.00 (2/2) | — (0/0) | — (0/0) | 100.00 (2/2) |
| `src/shuttle` | 4 | 100.00 (53/53) | 100.00 (22/22) | 100.00 (17/17) | 100.00 (53/53) |
| `src/shuttle/dto` | 2 | — (0/0) | — (0/0) | — (0/0) | — (0/0) |
| **total** | 45 | 93.45 (671/718) | 88.68 (345/389) | 95.21 (179/188) | 93.37 (648/694) |

### 2.4 admin

54 files in 18 folders.

| Folder | Files | Statements % | Branches % | Functions % | Lines % |
|---|---:|---:|---:|---:|---:|
| `src` | 5 | 59.45 (66/111) | 75.67 (28/37) | 51.92 (27/52) | 59.09 (65/110) |
| `src/app` | 1 | 0.00 (0/2) | — (0/0) | 0.00 (0/1) | 0.00 (0/2) |
| `src/app/(signed-in)` | 5 | 91.89 (34/37) | 88.63 (39/44) | 89.47 (17/19) | 91.89 (34/37) |
| `src/app/(signed-in)/administrators` | 4 | 90.69 (39/43) | 78.12 (25/32) | 100.00 (12/12) | 90.00 (36/40) |
| `src/app/(signed-in)/collection` | 1 | 100.00 (22/22) | 87.50 (28/32) | 100.00 (11/11) | 100.00 (22/22) |
| `src/app/(signed-in)/events` | 4 | 71.91 (64/89) | 82.50 (66/80) | 87.09 (27/31) | 71.59 (63/88) |
| `src/app/(signed-in)/events/[id]` | 5 | 93.75 (135/144) | 82.87 (121/146) | 100.00 (54/54) | 93.18 (123/132) |
| `src/app/(signed-in)/events/new` | 3 | 86.48 (32/37) | 65.38 (17/26) | 100.00 (10/10) | 85.71 (30/35) |
| `src/app/(signed-in)/log-test` | 3 | 100.00 (19/19) | 80.00 (12/15) | 100.00 (6/6) | 100.00 (18/18) |
| `src/app/(signed-in)/places` | 3 | 32.32 (32/99) | 35.13 (13/37) | 57.57 (19/33) | 29.78 (28/94) |
| `src/app/(signed-in)/queue` | 3 | 95.34 (41/43) | 73.52 (25/34) | 100.00 (18/18) | 94.87 (37/39) |
| `src/app/(signed-in)/settings` | 4 | 94.54 (52/55) | 66.66 (30/45) | 95.83 (23/24) | 96.00 (48/50) |
| `src/app/(signed-in)/users` | 3 | 100.00 (14/14) | 83.33 (5/6) | 100.00 (9/9) | 100.00 (12/12) |
| `src/app/(signed-in)/users/[id]` | 3 | 90.16 (55/61) | 70.96 (22/31) | 96.15 (25/26) | 89.09 (49/55) |
| `src/app/health` | 1 | 100.00 (7/7) | 100.00 (4/4) | 100.00 (3/3) | 100.00 (5/5) |
| `src/app/health/live` | 1 | 0.00 (0/1) | — (0/0) | 0.00 (0/1) | 0.00 (0/1) |
| `src/app/health/ready` | 1 | 0.00 (0/6) | 0.00 (0/2) | 0.00 (0/2) | 0.00 (0/6) |
| `src/app/sign-in` | 4 | 81.63 (40/49) | 77.77 (35/45) | 90.90 (10/11) | 81.63 (40/49) |
| **total** | 54 | 77.71 (652/839) | 76.29 (470/616) | 83.90 (271/323) | 76.72 (610/795) |

### 2.5 mobile

1086 files in 75 folders.

| Folder | Files | Statements % | Branches % | Functions % | Lines % |
|---|---:|---:|---:|---:|---:|
| `src` | 5 | 77.89 (74/95) | 82.35 (42/51) | 85.36 (35/41) | 81.11 (73/90) |
| `src/api` | 50 | 99.17 (362/365) | 93.96 (109/116) | 98.69 (227/230) | 99.11 (337/340) |
| `src/api/mock` | 23 | 77.14 (790/1024) | 64.72 (378/584) | 76.39 (369/483) | 76.89 (679/883) |
| `src/api/mock/data` | 63 | 90.07 (481/534) | 69.56 (240/345) | 99.31 (146/147) | 89.42 (448/501) |
| `src/api/quest-parts` | 8 | 98.61 (71/72) | 85.18 (23/27) | 100.00 (47/47) | 98.36 (60/61) |
| `src/api/server` | 35 | 98.46 (706/717) | 98.17 (1075/1095) | 98.26 (397/404) | 98.56 (688/698) |
| `src/app` | 9 | 57.14 (20/35) | 66.66 (20/30) | 72.72 (8/11) | 57.14 (20/35) |
| `src/app/(signed-in)` | 8 | 100.00 (45/45) | 97.05 (33/34) | 100.00 (17/17) | 100.00 (45/45) |
| `src/app/(signed-in)/(tabs)` | 6 | 100.00 (17/17) | 100.00 (7/7) | 100.00 (13/13) | 100.00 (17/17) |
| `src/app/(signed-in)/invite` | 1 | 100.00 (2/2) | — (0/0) | 100.00 (1/1) | 100.00 (2/2) |
| `src/app/(signed-in)/me` | 3 | 100.00 (3/3) | — (0/0) | 100.00 (3/3) | 100.00 (3/3) |
| `src/app/(signed-in)/me/friends` | 3 | 100.00 (3/3) | — (0/0) | 100.00 (3/3) | 100.00 (3/3) |
| `src/app/(signed-in)/me/timetable` | 2 | 100.00 (3/3) | 100.00 (2/2) | 100.00 (2/2) | 100.00 (3/3) |
| `src/app/(signed-in)/post` | 1 | 100.00 (2/2) | — (0/0) | 100.00 (1/1) | 100.00 (2/2) |
| `src/app/(signed-in)/room` | 1 | 100.00 (2/2) | — (0/0) | 100.00 (1/1) | 100.00 (2/2) |
| `src/app/legal` | 1 | 100.00 (2/2) | 100.00 (2/2) | 100.00 (1/1) | 100.00 (2/2) |
| `src/auth` | 5 | 94.81 (128/135) | 93.06 (94/101) | 90.62 (29/32) | 94.77 (127/134) |
| `src/catalogue` | 5 | 86.41 (70/81) | 33.33 (2/6) | 80.00 (36/45) | 88.60 (70/79) |
| `src/consent` | 2 | 91.89 (34/37) | 92.85 (13/14) | 81.25 (13/16) | 94.28 (33/35) |
| `src/design-system` | 64 | 98.78 (1060/1073) | 96.40 (1288/1336) | 98.87 (353/357) | 98.84 (1031/1043) |
| `src/features/assistant` | 89 | 97.97 (3005/3067) | 91.45 (2749/3006) | 98.76 (1120/1134) | 97.91 (2681/2738) |
| `src/features/dining` | 2 | 98.55 (68/69) | 94.23 (49/52) | 100.00 (29/29) | 98.27 (57/58) |
| `src/features/events` | 4 | 98.94 (94/95) | 91.42 (96/105) | 100.00 (43/43) | 98.87 (88/89) |
| `src/features/first-run` | 2 | 97.87 (46/47) | 97.05 (33/34) | 94.11 (16/17) | 100.00 (44/44) |
| `src/features/friends` | 14 | 96.62 (143/148) | 93.18 (82/88) | 94.20 (65/69) | 97.70 (128/131) |
| `src/features/interests` | 2 | 100.00 (18/18) | 100.00 (4/4) | 100.00 (9/9) | 100.00 (15/15) |
| `src/features/map` | 23 | 99.48 (574/577) | 92.11 (514/558) | 99.59 (248/249) | 99.59 (496/498) |
| `src/features/notifications` | 3 | 98.31 (117/119) | 96.10 (74/77) | 100.00 (64/64) | 98.07 (102/104) |
| `src/features/parties` | 3 | 94.44 (17/18) | 93.33 (14/15) | 88.88 (8/9) | 93.75 (15/16) |
| `src/features/party` | 11 | 97.19 (416/428) | 87.44 (425/486) | 99.42 (174/175) | 97.15 (375/386) |
| `src/features/places` | 5 | 95.77 (68/71) | 91.37 (53/58) | 96.42 (27/28) | 97.01 (65/67) |
| `src/features/private-zones` | 3 | 96.47 (82/85) | 78.57 (22/28) | 100.00 (24/24) | 95.94 (71/74) |
| `src/features/quests` | 23 | 98.28 (516/525) | 94.29 (479/508) | 98.95 (189/191) | 98.10 (467/476) |
| `src/features/search` | 1 | 100.00 (31/31) | 94.44 (17/18) | 100.00 (10/10) | 100.00 (29/29) |
| `src/features/sharing` | 1 | 96.55 (28/29) | 100.00 (6/6) | 90.90 (10/11) | 100.00 (26/26) |
| `src/features/shuttle` | 4 | 98.63 (144/146) | 79.01 (64/81) | 100.00 (48/48) | 98.51 (133/135) |
| `src/features/study` | 2 | 100.00 (49/49) | 92.68 (38/41) | 100.00 (24/24) | 100.00 (42/42) |
| `src/features/tab-tour` | 2 | 95.00 (38/40) | 92.59 (25/27) | 90.90 (10/11) | 97.36 (37/38) |
| `src/features/timetable` | 8 | 97.72 (387/396) | 87.63 (241/275) | 99.29 (141/142) | 97.82 (360/368) |
| `src/features/timetable-ocr` | 12 | 97.95 (576/588) | 83.91 (412/491) | 99.16 (119/120) | 97.92 (518/529) |
| `src/features/tutorial` | 3 | 97.91 (94/96) | 91.93 (57/62) | 97.14 (34/35) | 97.80 (89/91) |
| `src/hooks` | 7 | 99.30 (142/143) | 90.90 (50/55) | 100.00 (57/57) | 99.28 (139/140) |
| `src/library` | 22 | 95.53 (642/672) | 90.40 (311/344) | 96.71 (206/213) | 95.89 (631/658) |
| `src/library/cards` | 12 | 99.13 (344/347) | 89.19 (256/287) | 99.37 (158/159) | 99.03 (309/312) |
| `src/live` | 5 | 93.66 (133/142) | 84.00 (84/100) | 97.95 (48/49) | 93.47 (129/138) |
| `src/map` | 18 | 97.74 (521/533) | 94.85 (406/428) | 96.55 (168/174) | 97.83 (496/507) |
| `src/navigation` | 4 | 94.23 (49/52) | 87.50 (28/32) | 100.00 (19/19) | 94.11 (48/51) |
| `src/position` | 11 | 91.41 (298/326) | 87.93 (153/174) | 87.61 (92/105) | 91.71 (288/314) |
| `src/push` | 7 | 98.31 (234/238) | 98.27 (114/116) | 97.10 (67/69) | 98.31 (233/237) |
| `src/screens` | 18 | 93.00 (372/400) | 86.17 (162/188) | 90.29 (121/134) | 93.12 (366/393) |
| `src/screens/events` | 12 | 94.27 (181/192) | 85.61 (125/146) | 90.54 (67/74) | 94.17 (178/189) |
| `src/screens/friends` | 13 | 95.85 (347/362) | 86.38 (203/235) | 94.90 (149/157) | 95.85 (324/338) |
| `src/screens/main` | 100 | 96.49 (3302/3422) | 91.79 (2586/2817) | 96.05 (1097/1142) | 96.68 (3117/3224) |
| `src/screens/main/answer` | 125 | 94.95 (3071/3234) | 88.27 (2807/3180) | 94.17 (1019/1082) | 94.91 (2930/3087) |
| `src/screens/main/first-run` | 2 | 95.91 (47/49) | 92.85 (13/14) | 92.30 (24/26) | 97.82 (45/46) |
| `src/screens/main/library` | 41 | 95.90 (1288/1343) | 88.35 (1039/1176) | 93.23 (441/473) | 96.17 (1231/1280) |
| `src/screens/main/tutorial` | 24 | 96.61 (571/591) | 88.24 (413/468) | 97.11 (202/208) | 96.78 (542/560) |
| `src/screens/me` | 26 | 92.23 (487/528) | 85.80 (284/331) | 90.99 (192/211) | 91.99 (471/512) |
| `src/screens/me/private-zones` | 5 | 93.75 (120/128) | 82.53 (52/63) | 91.11 (41/45) | 94.21 (114/121) |
| `src/screens/menus` | 1 | 100.00 (56/56) | 97.61 (41/42) | 100.00 (24/24) | 100.00 (52/52) |
| `src/screens/onboarding` | 14 | 92.55 (199/215) | 91.34 (95/104) | 89.13 (82/92) | 93.17 (191/205) |
| `src/screens/party` | 20 | 94.55 (417/441) | 82.58 (275/333) | 95.67 (177/185) | 94.57 (401/424) |
| `src/screens/party/form` | 18 | 95.35 (513/538) | 88.48 (392/443) | 94.21 (179/190) | 96.02 (483/503) |
| `src/screens/place-map` | 2 | 97.56 (40/41) | 84.61 (22/26) | 93.33 (14/15) | 97.56 (40/41) |
| `src/screens/place-sheet` | 3 | 98.27 (57/58) | 90.38 (47/52) | 100.00 (29/29) | 98.14 (53/54) |
| `src/screens/places` | 1 | 90.00 (18/20) | 77.77 (14/18) | 87.50 (7/8) | 90.00 (18/20) |
| `src/screens/quests` | 2 | 100.00 (54/54) | 94.87 (74/78) | 100.00 (25/25) | 100.00 (48/48) |
| `src/screens/room` | 21 | 97.95 (575/587) | 92.53 (471/509) | 99.57 (235/236) | 97.84 (545/557) |
| `src/screens/shell` | 6 | 95.32 (102/107) | 96.66 (58/60) | 89.47 (34/38) | 95.28 (101/106) |
| `src/screens/timetable` | 4 | 94.04 (158/168) | 85.41 (123/144) | 96.29 (78/81) | 93.63 (147/157) |
| `src/screens/today` | 3 | 98.73 (156/158) | 89.13 (123/138) | 100.00 (69/69) | 98.63 (144/146) |
| `src/session` | 3 | 96.38 (80/83) | 87.27 (48/55) | 100.00 (25/25) | 96.29 (78/81) |
| `src/storage` | 11 | 89.89 (169/188) | 84.61 (121/143) | 90.76 (59/65) | 92.61 (163/176) |
| `src/telemetry` | 11 | 96.51 (305/316) | 91.32 (200/219) | 95.74 (90/94) | 96.48 (302/313) |
| `src/update` | 2 | 98.71 (77/78) | 97.01 (65/67) | 93.75 (15/16) | 100.00 (76/76) |
| **total** | 1086 | 95.55 (25511/26699) | 89.63 (20037/22355) | 95.32 (9424/9886) | 95.67 (23916/24998) |

## 3. Coverage per file

Every measured file (section 1), by path. The file sets of 2.1's coverage goals sum these files; the sets' figures are in 2.2, File-set goals. Whole suite, `pnpm test:cov`.

### 3.1 main-server

582 files.

| File | Statements % | Branches % | Functions % | Lines % |
|---|---:|---:|---:|---:|
| `src/administrators/administrators.controller.ts` | 100.00 (6/6) | — (0/0) | 100.00 (5/5) | 100.00 (5/5) |
| `src/administrators/administrators.module.ts` | 100.00 (2/2) | — (0/0) | — (0/0) | 100.00 (2/2) |
| `src/administrators/administrators.service.ts` | 100.00 (25/25) | 90.00 (9/10) | 100.00 (11/11) | 100.00 (24/24) |
| `src/administrators/dto/administrator.dto.ts` | 100.00 (1/1) | — (0/0) | 100.00 (1/1) | 100.00 (1/1) |
| `src/administrators/dto/register-administrator.dto.ts` | 100.00 (1/1) | — (0/0) | — (0/0) | 100.00 (1/1) |
| `src/app.module.ts` | 100.00 (4/4) | 100.00 (2/2) | 100.00 (2/2) | 100.00 (4/4) |
| `src/assistant/adapter.ts` | 96.20 (76/79) | 94.44 (51/54) | 100.00 (25/25) | 96.05 (73/76) |
| `src/assistant/approval-line.ts` | 100.00 (14/14) | 81.81 (9/11) | 100.00 (4/4) | 100.00 (11/11) |
| `src/assistant/assistant.controller.ts` | 100.00 (30/30) | 100.00 (28/28) | 100.00 (4/4) | 100.00 (30/30) |
| `src/assistant/assistant.module.ts` | 100.00 (4/4) | — (0/0) | 100.00 (2/2) | 100.00 (4/4) |
| `src/assistant/assistant.service.ts` | 98.66 (74/75) | 95.45 (21/22) | 100.00 (25/25) | 98.55 (68/69) |
| `src/assistant/bare-hours.ts` | 100.00 (15/15) | 100.00 (6/6) | 100.00 (7/7) | 100.00 (12/12) |
| `src/assistant/campus-terms.ts` | 100.00 (5/5) | 100.00 (2/2) | 100.00 (3/3) | 100.00 (5/5) |
| `src/assistant/card-context-rules.ts` | 100.00 (1/1) | — (0/0) | — (0/0) | 100.00 (1/1) |
| `src/assistant/carried-conditions.ts` | 100.00 (7/7) | 100.00 (20/20) | 100.00 (1/1) | 100.00 (7/7) |
| `src/assistant/chat/chat-assistant.ts` | 100.00 (38/38) | 100.00 (35/35) | 100.00 (11/11) | 100.00 (38/38) |
| `src/assistant/chat/chat-searches.ts` | 100.00 (8/8) | 100.00 (4/4) | 100.00 (2/2) | 100.00 (7/7) |
| `src/assistant/chat/chat-steps.ts` | 100.00 (12/12) | 100.00 (4/4) | 100.00 (9/9) | 100.00 (12/12) |
| `src/assistant/chat/chat-studies.ts` | 100.00 (8/8) | 100.00 (18/18) | 100.00 (3/3) | 100.00 (8/8) |
| `src/assistant/context-lines.ts` | 97.72 (43/44) | 97.77 (44/45) | 91.66 (11/12) | 100.00 (40/40) |
| `src/assistant/dto/answer.dto.ts` | 100.00 (16/16) | — (0/0) | — (0/0) | 100.00 (16/16) |
| `src/assistant/dto/assistant-messages.dto.ts` | 100.00 (15/15) | 100.00 (6/6) | 100.00 (6/6) | 100.00 (13/13) |
| `src/assistant/dto/lookup.dto.ts` | — (0/0) | — (0/0) | — (0/0) | — (0/0) |
| `src/assistant/dto/open-card.dto.ts` | 100.00 (2/2) | — (0/0) | — (0/0) | 100.00 (2/2) |
| `src/assistant/dto/plan-input.dto.ts` | 100.00 (26/26) | 100.00 (11/11) | 100.00 (4/4) | 100.00 (26/26) |
| `src/assistant/dto/reply-step.dto.ts` | 100.00 (13/13) | 100.00 (6/6) | 100.00 (3/3) | 100.00 (11/11) |
| `src/assistant/dto/study-plan.dto.ts` | — (0/0) | — (0/0) | — (0/0) | — (0/0) |
| `src/assistant/dto/tap.dto.ts` | 100.00 (1/1) | — (0/0) | — (0/0) | 100.00 (1/1) |
| `src/assistant/events/event-answer.ts` | 100.00 (59/59) | 97.05 (66/68) | 100.00 (13/13) | 100.00 (56/56) |
| `src/assistant/events/event-fit.ts` | 97.75 (87/89) | 91.74 (100/109) | 100.00 (28/28) | 97.59 (81/83) |
| `src/assistant/events/event-scene.ts` | 100.00 (59/59) | 91.93 (57/62) | 100.00 (21/21) | 100.00 (54/54) |
| `src/assistant/events/event-times.ts` | 95.00 (19/20) | 88.57 (31/35) | 100.00 (7/7) | 94.73 (18/19) |
| `src/assistant/events/event-tools.ts` | 93.75 (30/32) | 89.28 (25/28) | 100.00 (6/6) | 93.54 (29/31) |
| `src/assistant/events/events-plan.service.ts` | 94.87 (37/39) | 72.00 (18/25) | 100.00 (12/12) | 94.28 (33/35) |
| `src/assistant/facility-booking.ts` | 100.00 (11/11) | 100.00 (6/6) | 100.00 (5/5) | 100.00 (10/10) |
| `src/assistant/feature.ts` | 100.00 (7/7) | — (0/0) | 100.00 (3/3) | 100.00 (6/6) |
| `src/assistant/found-ids.ts` | 100.00 (26/26) | 87.50 (7/8) | 100.00 (13/13) | 100.00 (22/22) |
| `src/assistant/free-time/band-range.ts` | 100.00 (23/23) | 88.23 (15/17) | 100.00 (10/10) | 100.00 (21/21) |
| `src/assistant/free-time/candidate-fit.ts` | 100.00 (30/30) | 96.77 (30/31) | 100.00 (6/6) | 100.00 (30/30) |
| `src/assistant/free-time/candidates.ts` | 100.00 (44/44) | 91.66 (44/48) | 100.00 (10/10) | 100.00 (44/44) |
| `src/assistant/free-time/free-time-rules.ts` | 100.00 (7/7) | 100.00 (2/2) | 100.00 (1/1) | 100.00 (7/7) |
| `src/assistant/free-time/free-time-services.ts` | — (0/0) | — (0/0) | — (0/0) | — (0/0) |
| `src/assistant/free-time/free-time-tools.ts` | 100.00 (68/68) | 95.71 (67/70) | 100.00 (20/20) | 100.00 (62/62) |
| `src/assistant/free-time/free-time.ts` | 100.00 (36/36) | 96.42 (27/28) | 100.00 (16/16) | 100.00 (35/35) |
| `src/assistant/free-time/hand-overlap.ts` | 98.70 (76/77) | 95.65 (88/92) | 100.00 (27/27) | 98.55 (68/69) |
| `src/assistant/free-time/item-words.ts` | 100.00 (6/6) | 100.00 (4/4) | 100.00 (4/4) | 100.00 (5/5) |
| `src/assistant/free-time/kept-span.ts` | 100.00 (7/7) | 100.00 (14/14) | 100.00 (2/2) | 100.00 (7/7) |
| `src/assistant/free-time/left-out-classes.ts` | 100.00 (92/92) | 96.22 (51/53) | 100.00 (42/42) | 100.00 (70/70) |
| `src/assistant/free-time/left-out-tools.ts` | 91.66 (11/12) | 50.00 (1/2) | 100.00 (4/4) | 90.90 (10/11) |
| `src/assistant/free-time/meal-fit.ts` | 96.00 (72/75) | 91.52 (54/59) | 94.28 (33/35) | 98.27 (57/58) |
| `src/assistant/free-time/meal-tools.ts` | 97.93 (95/97) | 78.12 (50/64) | 100.00 (39/39) | 97.67 (84/86) |
| `src/assistant/free-time/restaurant-card.ts` | 100.00 (14/14) | — (0/0) | 100.00 (7/7) | 100.00 (12/12) |
| `src/assistant/free-time/tool-parts.ts` | 100.00 (26/26) | 100.00 (24/24) | 100.00 (7/7) | 100.00 (25/25) |
| `src/assistant/free-time/travel-boxes.ts` | 100.00 (12/12) | 100.00 (8/8) | 100.00 (8/8) | 100.00 (10/10) |
| `src/assistant/free-time/user-day.service.ts` | 100.00 (25/25) | 100.00 (18/18) | 100.00 (9/9) | 100.00 (24/24) |
| `src/assistant/gathering/answer-words.ts` | 98.55 (68/69) | 91.04 (61/67) | 100.00 (24/24) | 98.33 (59/60) |
| `src/assistant/gathering/busy-at.ts` | 100.00 (7/7) | 90.00 (9/10) | 100.00 (3/3) | 100.00 (6/6) |
| `src/assistant/gathering/choose-plan.ts` | 100.00 (30/30) | 92.68 (38/41) | 100.00 (8/8) | 100.00 (26/26) |
| `src/assistant/gathering/free-friends-card.ts` | 100.00 (46/46) | 95.00 (38/40) | 100.00 (17/17) | 100.00 (44/44) |
| `src/assistant/gathering/gathering-ends.ts` | 100.00 (9/9) | 100.00 (8/8) | 100.00 (2/2) | 100.00 (8/8) |
| `src/assistant/gathering/gathering-people.ts` | 80.00 (4/5) | 75.00 (9/12) | 100.00 (2/2) | 75.00 (3/4) |
| `src/assistant/gathering/gathering-travel.ts` | 100.00 (33/33) | 100.00 (23/23) | 100.00 (8/8) | 100.00 (31/31) |
| `src/assistant/gathering/gathering.ts` | 100.00 (97/97) | 100.00 (116/116) | 100.00 (34/34) | 100.00 (83/83) |
| `src/assistant/gathering/meal-adding.ts` | 98.73 (78/79) | 91.93 (57/62) | 100.00 (35/35) | 98.24 (56/57) |
| `src/assistant/gathering/meal-after-hours.ts` | 100.00 (19/19) | 92.30 (24/26) | 100.00 (5/5) | 100.00 (18/18) |
| `src/assistant/gathering/meal-answer.ts` | 98.63 (145/147) | 96.93 (158/163) | 96.42 (27/28) | 99.27 (137/138) |
| `src/assistant/gathering/meal-beside.ts` | 100.00 (22/22) | 92.85 (13/14) | 100.00 (8/8) | 100.00 (18/18) |
| `src/assistant/gathering/meal-menu.ts` | 98.71 (77/78) | 96.05 (73/76) | 100.00 (30/30) | 98.50 (66/67) |
| `src/assistant/gathering/meal-plan-parts.ts` | 100.00 (23/23) | 88.88 (16/18) | 100.00 (13/13) | 100.00 (19/19) |
| `src/assistant/gathering/meal-plan.service.ts` | 99.02 (102/103) | 92.18 (59/64) | 100.00 (44/44) | 98.86 (87/88) |
| `src/assistant/gathering/meal-price.ts` | 100.00 (40/40) | 91.66 (55/60) | 100.00 (15/15) | 100.00 (34/34) |
| `src/assistant/gathering/meal-scene.ts` | 100.00 (114/114) | 94.54 (104/110) | 100.00 (29/29) | 100.00 (108/108) |
| `src/assistant/gathering/meal-tool-words.ts` | 100.00 (48/48) | 92.30 (48/52) | 100.00 (28/28) | 100.00 (37/37) |
| `src/assistant/gathering/meet-answer.ts` | 100.00 (37/37) | 100.00 (18/18) | 100.00 (14/14) | 100.00 (33/33) |
| `src/assistant/gathering/meet-gathering.ts` | 100.00 (24/24) | 88.23 (15/17) | 100.00 (14/14) | 100.00 (20/20) |
| `src/assistant/gathering/meet-plan.service.ts` | 97.77 (44/45) | 83.33 (25/30) | 100.00 (16/16) | 97.61 (41/42) |
| `src/assistant/gathering/meet-tools.ts` | 94.00 (47/50) | 88.52 (54/61) | 92.85 (13/14) | 93.47 (43/46) |
| `src/assistant/gathering/merging-point.ts` | 100.00 (33/33) | 95.45 (21/22) | 100.00 (9/9) | 100.00 (29/29) |
| `src/assistant/gathering/missing-inputs.ts` | 100.00 (18/18) | 95.45 (21/22) | 100.00 (5/5) | 100.00 (16/16) |
| `src/assistant/gathering/missing-place.ts` | 100.00 (14/14) | 100.00 (12/12) | 100.00 (5/5) | 100.00 (12/12) |
| `src/assistant/gathering/missing-tools.ts` | 94.73 (18/19) | 80.00 (8/10) | 100.00 (5/5) | 94.73 (18/19) |
| `src/assistant/gathering/no-plan-band.ts` | 95.23 (40/42) | 84.61 (33/39) | 83.33 (10/12) | 97.36 (37/38) |
| `src/assistant/gathering/not-posted.ts` | 100.00 (3/3) | 100.00 (2/2) | 100.00 (1/1) | 100.00 (3/3) |
| `src/assistant/gathering/other-friends.ts` | 100.00 (22/22) | 93.33 (14/15) | 100.00 (14/14) | 100.00 (19/19) |
| `src/assistant/gathering/place-naming.ts` | 100.00 (10/10) | 75.00 (3/4) | 100.00 (7/7) | 100.00 (10/10) |
| `src/assistant/gathering/plan-conditions.ts` | 100.00 (33/33) | 89.47 (34/38) | 100.00 (9/9) | 100.00 (32/32) |
| `src/assistant/gathering/plan-order.ts` | 98.55 (68/69) | 89.85 (62/69) | 100.00 (25/25) | 98.21 (55/56) |
| `src/assistant/gathering/plan-parts.ts` | 97.14 (68/70) | 85.00 (68/80) | 100.00 (22/22) | 96.55 (56/58) |
| `src/assistant/gathering/plan-reply.ts` | 100.00 (38/38) | 97.77 (44/45) | 100.00 (10/10) | 100.00 (32/32) |
| `src/assistant/gathering/plan-rules.ts` | 100.00 (1/1) | — (0/0) | — (0/0) | 100.00 (1/1) |
| `src/assistant/gathering/plan-times.ts` | 100.00 (9/9) | 92.85 (13/14) | 100.00 (6/6) | 100.00 (6/6) |
| `src/assistant/gathering/plan-tools.ts` | 98.80 (83/84) | 95.91 (94/98) | 94.73 (18/19) | 100.00 (82/82) |
| `src/assistant/gathering/related-quests.ts` | 100.00 (6/6) | 100.00 (5/5) | 100.00 (4/4) | 100.00 (6/6) |
| `src/assistant/gathering/unmet-plans.ts` | 100.00 (70/70) | 94.64 (53/56) | 100.00 (20/20) | 100.00 (59/59) |
| `src/assistant/gathering/unmet-words.ts` | 96.55 (112/116) | 91.11 (123/135) | 91.89 (34/37) | 97.11 (101/104) |
| `src/assistant/interests/interest-tools.ts` | 95.77 (68/71) | 91.80 (56/61) | 100.00 (21/21) | 95.31 (61/64) |
| `src/assistant/korea-time.ts` | 100.00 (30/30) | 87.50 (7/8) | 100.00 (12/12) | 100.00 (27/27) |
| `src/assistant/library/app-names.ts` | 100.00 (12/12) | 91.66 (11/12) | 100.00 (4/4) | 100.00 (10/10) |
| `src/assistant/library/booking-people.ts` | 95.23 (20/21) | 96.15 (25/26) | 100.00 (5/5) | 95.00 (19/20) |
| `src/assistant/library/booking-rules.ts` | 98.27 (114/116) | 95.08 (116/122) | 100.00 (21/21) | 98.21 (110/112) |
| `src/assistant/library/catalogue-file.ts` | 98.27 (57/58) | 94.00 (94/100) | 100.00 (12/12) | 98.27 (57/58) |
| `src/assistant/library/catalogue.ts` | 97.29 (72/74) | 91.22 (52/57) | 100.00 (22/22) | 96.96 (64/66) |
| `src/assistant/library/closed-today.ts` | 100.00 (13/13) | 62.50 (5/8) | 100.00 (3/3) | 100.00 (12/12) |
| `src/assistant/library/find-library-free-slots.ts` | 90.32 (28/31) | 79.31 (23/29) | 100.00 (5/5) | 90.32 (28/31) |
| `src/assistant/library/find-library-space.ts` | 100.00 (46/46) | 90.32 (28/31) | 100.00 (16/16) | 100.00 (38/38) |
| `src/assistant/library/free-time-port.ts` | 100.00 (3/3) | — (0/0) | 100.00 (2/2) | 100.00 (3/3) |
| `src/assistant/library/library-card-tools.ts` | 98.07 (51/52) | 97.50 (39/40) | 100.00 (8/8) | 98.07 (51/52) |
| `src/assistant/library/library-card.ts` | 97.36 (37/38) | 95.38 (62/65) | 100.00 (12/12) | 97.29 (36/37) |
| `src/assistant/library/library-parts.ts` | 98.27 (57/58) | 90.62 (58/64) | 100.00 (16/16) | 98.21 (55/56) |
| `src/assistant/library/library-rules.ts` | 100.00 (17/17) | 100.00 (2/2) | 100.00 (2/2) | 100.00 (17/17) |
| `src/assistant/library/library-tools.ts` | 100.00 (3/3) | 75.00 (3/4) | 100.00 (2/2) | 100.00 (3/3) |
| `src/assistant/library/propose-library-booking.ts` | 96.15 (75/78) | 88.46 (69/78) | 100.00 (13/13) | 95.94 (71/74) |
| `src/assistant/library/propose-study-room.ts` | 89.47 (85/95) | 55.42 (46/83) | 100.00 (27/27) | 88.23 (75/85) |
| `src/assistant/library/seat-arrival.ts` | 97.82 (45/46) | 93.87 (46/49) | 90.90 (10/11) | 97.82 (45/46) |
| `src/assistant/library/seat-fill.ts` | 95.00 (19/20) | 84.21 (16/19) | 100.00 (5/5) | 95.00 (19/20) |
| `src/assistant/library/seat-stay-now.ts` | 100.00 (5/5) | 100.00 (7/7) | 100.00 (3/3) | 100.00 (4/4) |
| `src/assistant/library/study-pick.ts` | 100.00 (70/70) | 92.06 (58/63) | 100.00 (25/25) | 100.00 (61/61) |
| `src/assistant/library/study-room.ts` | 96.29 (26/27) | 86.20 (25/29) | 100.00 (10/10) | 96.15 (25/26) |
| `src/assistant/library/window-opening.ts` | 100.00 (3/3) | — (0/0) | 100.00 (2/2) | 100.00 (3/3) |
| `src/assistant/listed-answer-rules.ts` | 100.00 (3/3) | 100.00 (2/2) | 100.00 (1/1) | 100.00 (2/2) |
| `src/assistant/listed-candidates.ts` | 100.00 (13/13) | 87.50 (7/8) | 100.00 (7/7) | 100.00 (9/9) |
| `src/assistant/lookup/cancel-quest.ts` | 95.16 (59/62) | 93.18 (41/44) | 93.33 (14/15) | 96.42 (54/56) |
| `src/assistant/lookup/card.ts` | 100.00 (3/3) | 100.00 (1/1) | 100.00 (2/2) | 100.00 (2/2) |
| `src/assistant/lookup/day-lookup.ts` | 100.00 (69/69) | 92.85 (52/56) | 100.00 (30/30) | 100.00 (62/62) |
| `src/assistant/lookup/day-quests.ts` | 95.45 (21/22) | 75.00 (12/16) | 92.85 (13/14) | 93.33 (14/15) |
| `src/assistant/lookup/day-tools.ts` | 73.68 (14/19) | 76.92 (10/13) | 57.14 (4/7) | 72.22 (13/18) |
| `src/assistant/lookup/day.service.ts` | 94.73 (54/57) | 87.50 (42/48) | 100.00 (18/18) | 94.54 (52/55) |
| `src/assistant/lookup/friend-lookup.ts` | 100.00 (90/90) | 98.05 (101/103) | 100.00 (22/22) | 100.00 (87/87) |
| `src/assistant/lookup/friend-tools.ts` | 100.00 (10/10) | 100.00 (6/6) | 100.00 (2/2) | 100.00 (10/10) |
| `src/assistant/lookup/friend-unseen.ts` | 100.00 (12/12) | 85.71 (12/14) | 100.00 (5/5) | 100.00 (10/10) |
| `src/assistant/lookup/friend.service.ts` | 96.42 (27/28) | 72.22 (13/18) | 100.00 (11/11) | 96.29 (26/27) |
| `src/assistant/lookup/hours-lookup.ts` | 97.01 (65/67) | 88.88 (48/54) | 100.00 (19/19) | 96.82 (61/63) |
| `src/assistant/lookup/hours-tools.ts` | 90.00 (18/20) | 55.55 (10/18) | 100.00 (3/3) | 90.00 (18/20) |
| `src/assistant/lookup/hours-words.ts` | 100.00 (58/58) | 94.33 (50/53) | 100.00 (15/15) | 100.00 (53/53) |
| `src/assistant/lookup/lookup-services.ts` | 100.00 (11/11) | — (0/0) | 100.00 (1/1) | 100.00 (11/11) |
| `src/assistant/lookup/menu-lookup.ts` | 100.00 (37/37) | 100.00 (28/28) | 100.00 (11/11) | 100.00 (32/32) |
| `src/assistant/lookup/menu-tools.ts` | 85.36 (35/41) | 58.33 (21/36) | 100.00 (9/9) | 84.21 (32/38) |
| `src/assistant/lookup/menu.service.ts` | 91.11 (41/45) | 80.00 (16/20) | 88.88 (16/18) | 91.42 (32/35) |
| `src/assistant/lookup/place-lookup.ts` | 100.00 (84/84) | 98.97 (97/98) | 100.00 (22/22) | 100.00 (82/82) |
| `src/assistant/lookup/place.service.ts` | 100.00 (28/28) | 81.81 (18/22) | 100.00 (10/10) | 100.00 (26/26) |
| `src/assistant/lookup/quest-way-tools.ts` | 100.00 (10/10) | — (0/0) | 100.00 (4/4) | 100.00 (9/9) |
| `src/assistant/lookup/quest-way.ts` | 98.43 (63/64) | 95.65 (88/92) | 100.00 (14/14) | 98.38 (61/62) |
| `src/assistant/lookup/shuttle-lookup.ts` | 100.00 (70/70) | 88.73 (63/71) | 100.00 (13/13) | 100.00 (67/67) |
| `src/assistant/lookup/shuttle-trip.ts` | 100.00 (17/17) | 87.50 (14/16) | 100.00 (7/7) | 100.00 (15/15) |
| `src/assistant/lookup/study-book.ts` | 91.66 (11/12) | 50.00 (2/4) | 100.00 (2/2) | 91.66 (11/12) |
| `src/assistant/lookup/study-group-locked.ts` | 93.75 (15/16) | 66.66 (8/12) | 100.00 (6/6) | 93.33 (14/15) |
| `src/assistant/lookup/study-group-parts.ts` | 98.85 (86/87) | 81.31 (74/91) | 100.00 (40/40) | 98.61 (71/72) |
| `src/assistant/lookup/study-group-tools.ts` | 92.85 (26/28) | 85.00 (17/20) | 100.00 (4/4) | 92.85 (26/28) |
| `src/assistant/lookup/study-group-words.ts` | 100.00 (28/28) | 75.75 (25/33) | 100.00 (12/12) | 100.00 (23/23) |
| `src/assistant/lookup/study-group.service.ts` | 87.65 (71/81) | 71.69 (38/53) | 86.11 (31/36) | 88.57 (62/70) |
| `src/assistant/lookup/study-group.ts` | 91.66 (88/96) | 78.94 (75/95) | 96.15 (25/26) | 90.69 (78/86) |
| `src/assistant/lookup/study-lookup.ts` | 100.00 (78/78) | 94.23 (49/52) | 100.00 (29/29) | 100.00 (70/70) |
| `src/assistant/lookup/study-near.ts` | 100.00 (45/45) | 90.00 (45/50) | 100.00 (15/15) | 100.00 (39/39) |
| `src/assistant/lookup/study-others.ts` | 100.00 (5/5) | 100.00 (2/2) | 100.00 (2/2) | 100.00 (5/5) |
| `src/assistant/lookup/study-plan-parts.ts` | 100.00 (79/79) | 96.15 (100/104) | 100.00 (26/26) | 100.00 (75/75) |
| `src/assistant/lookup/study-plan-tools.ts` | 100.00 (32/32) | 95.12 (39/41) | 100.00 (6/6) | 100.00 (31/31) |
| `src/assistant/lookup/study-plan-words.ts` | 100.00 (28/28) | 85.71 (30/35) | 100.00 (10/10) | 100.00 (24/24) |
| `src/assistant/lookup/study-plan.service.ts` | 95.83 (23/24) | 93.33 (14/15) | 100.00 (5/5) | 95.45 (21/22) |
| `src/assistant/lookup/study-plan.ts` | 99.13 (115/116) | 90.90 (90/99) | 98.07 (51/52) | 98.90 (90/91) |
| `src/assistant/lookup/study-tools.ts` | 100.00 (13/13) | 83.33 (5/6) | 100.00 (3/3) | 100.00 (13/13) |
| `src/assistant/lookup/study.service.ts` | 100.00 (10/10) | 75.00 (3/4) | 100.00 (3/3) | 100.00 (9/9) |
| `src/assistant/lookup/tutorial-lookup.ts` | 97.14 (68/70) | 82.60 (38/46) | 96.00 (24/25) | 98.41 (62/63) |
| `src/assistant/lookup/tutorial-order-tools.ts` | 100.00 (10/10) | 90.00 (9/10) | 100.00 (2/2) | 100.00 (10/10) |
| `src/assistant/lookup/tutorial-order.service.ts` | 96.55 (28/29) | 75.00 (12/16) | 100.00 (11/11) | 96.29 (26/27) |
| `src/assistant/lookup/tutorial-order.ts` | 98.78 (81/82) | 96.42 (54/56) | 100.00 (18/18) | 98.70 (76/77) |
| `src/assistant/lookup/tutorial-words.ts` | 93.84 (61/65) | 90.00 (45/50) | 86.20 (25/29) | 93.22 (55/59) |
| `src/assistant/lookup/way-lookup.ts` | 99.08 (108/109) | 97.46 (77/79) | 94.44 (17/18) | 99.07 (107/108) |
| `src/assistant/lookup/way-naming.ts` | 96.29 (26/27) | 89.47 (17/19) | 100.00 (11/11) | 95.83 (23/24) |
| `src/assistant/lookup/way-tools.ts` | 96.66 (29/30) | 83.33 (30/36) | 100.00 (6/6) | 96.66 (29/30) |
| `src/assistant/lookup/way.service.ts` | 89.74 (35/39) | 74.07 (20/27) | 93.33 (14/15) | 89.18 (33/37) |
| `src/assistant/lookup/way.ts` | 100.00 (50/50) | 100.00 (55/55) | 100.00 (12/12) | 100.00 (46/46) |
| `src/assistant/mentions.ts` | 100.00 (21/21) | 100.00 (14/14) | 100.00 (6/6) | 100.00 (19/19) |
| `src/assistant/model-port.module.ts` | 100.00 (2/2) | — (0/0) | — (0/0) | 100.00 (2/2) |
| `src/assistant/model-port.ts` | 100.00 (23/23) | 100.00 (6/6) | 100.00 (7/7) | 100.00 (21/21) |
| `src/assistant/others-text.ts` | 83.33 (5/6) | 50.00 (1/2) | 100.00 (1/1) | 83.33 (5/6) |
| `src/assistant/over-today.ts` | 100.00 (6/6) | 100.00 (2/2) | 100.00 (1/1) | 100.00 (6/6) |
| `src/assistant/past-time.ts` | 100.00 (45/45) | 92.30 (24/26) | 100.00 (17/17) | 100.00 (39/39) |
| `src/assistant/plan-answers.service.ts` | 100.00 (17/17) | 100.00 (10/10) | 100.00 (2/2) | 100.00 (17/17) |
| `src/assistant/presented.ts` | 100.00 (39/39) | 93.75 (30/32) | 100.00 (12/12) | 100.00 (35/35) |
| `src/assistant/proposal.ts` | 100.00 (11/11) | 100.00 (10/10) | 100.00 (7/7) | 100.00 (9/9) |
| `src/assistant/provider-failures.ts` | 90.00 (27/30) | 85.18 (23/27) | 100.00 (8/8) | 90.00 (27/30) |
| `src/assistant/recruiting/new-quest-answer.ts` | 98.90 (90/91) | 89.36 (84/94) | 100.00 (26/26) | 98.82 (84/85) |
| `src/assistant/recruiting/new-quest-fit.ts` | 98.03 (50/51) | 92.15 (47/51) | 100.00 (17/17) | 97.82 (45/46) |
| `src/assistant/recruiting/new-quest-plan.service.ts` | 89.70 (61/68) | 70.37 (38/54) | 100.00 (19/19) | 88.33 (53/60) |
| `src/assistant/recruiting/new-quest-tools.ts` | 91.66 (55/60) | 91.76 (78/85) | 87.50 (14/16) | 92.85 (52/56) |
| `src/assistant/recruiting/quest-answer.ts` | 98.18 (54/55) | 96.66 (58/60) | 100.00 (13/13) | 98.11 (52/53) |
| `src/assistant/recruiting/quest-fit.ts` | 96.29 (52/54) | 94.91 (56/59) | 100.00 (20/20) | 95.74 (45/47) |
| `src/assistant/recruiting/quests-plan.service.ts` | 95.45 (84/88) | 72.83 (59/81) | 100.00 (36/36) | 94.80 (73/77) |
| `src/assistant/recruiting/recruiting-tools.ts` | 100.00 (28/28) | 90.62 (29/32) | 100.00 (9/9) | 100.00 (26/26) |
| `src/assistant/refusals/friend-question.ts` | 100.00 (22/22) | 100.00 (23/23) | 100.00 (8/8) | 100.00 (20/20) |
| `src/assistant/refusals/refusal-tools.ts` | 100.00 (53/53) | 85.71 (30/35) | 100.00 (13/13) | 100.00 (47/47) |
| `src/assistant/refusals/refusal.dto.ts` | 100.00 (5/5) | — (0/0) | — (0/0) | 100.00 (5/5) |
| `src/assistant/refusals/refusals.ts` | 100.00 (51/51) | 100.00 (45/45) | 100.00 (24/24) | 100.00 (43/43) |
| `src/assistant/refusals/relax.dto.ts` | 100.00 (2/2) | 100.00 (3/3) | 100.00 (1/1) | 100.00 (2/2) |
| `src/assistant/reply-body.ts` | 100.00 (16/16) | 98.18 (54/55) | 100.00 (7/7) | 100.00 (11/11) |
| `src/assistant/run-messages.ts` | 100.00 (36/36) | 96.96 (32/33) | 100.00 (13/13) | 100.00 (30/30) |
| `src/assistant/run-reply.ts` | 100.00 (24/24) | 100.00 (39/39) | 100.00 (4/4) | 100.00 (24/24) |
| `src/assistant/steps/all-steps.ts` | 98.06 (152/155) | 93.19 (137/147) | 98.03 (50/51) | 98.49 (131/133) |
| `src/assistant/steps/event-after.ts` | 92.00 (23/25) | 80.00 (24/30) | 75.00 (3/4) | 95.65 (22/23) |
| `src/assistant/steps/plan-steps.ts` | 97.39 (112/115) | 86.98 (127/146) | 97.67 (42/43) | 97.97 (97/99) |
| `src/assistant/steps/step-ahead.ts` | 87.95 (73/83) | 83.16 (84/101) | 88.88 (24/27) | 89.04 (65/73) |
| `src/assistant/steps/step-kinds.ts` | 100.00 (5/5) | 100.00 (3/3) | 100.00 (2/2) | 100.00 (4/4) |
| `src/assistant/steps/steps-on-screen.ts` | 100.00 (23/23) | 87.09 (27/31) | 100.00 (13/13) | 100.00 (20/20) |
| `src/assistant/taken-off.ts` | 100.00 (41/41) | 97.36 (37/38) | 100.00 (13/13) | 100.00 (36/36) |
| `src/assistant/tool-input-repair.ts` | 94.00 (47/50) | 83.67 (41/49) | 100.00 (8/8) | 93.61 (44/47) |
| `src/assistant/tools/fresh-ids.ts` | 76.92 (10/13) | 62.50 (5/8) | 100.00 (5/5) | 70.00 (7/10) |
| `src/assistant/tools/get-menus.ts` | 100.00 (17/17) | 91.66 (11/12) | 100.00 (10/10) | 100.00 (16/16) |
| `src/assistant/tools/get-shuttle.ts` | 100.00 (9/9) | 100.00 (4/4) | 100.00 (3/3) | 100.00 (9/9) |
| `src/assistant/tools/made-party-change.ts` | 92.30 (60/65) | 86.90 (73/84) | 92.30 (12/13) | 93.54 (58/62) |
| `src/assistant/tools/made-party.ts` | 100.00 (12/12) | 70.00 (7/10) | 100.00 (4/4) | 100.00 (11/11) |
| `src/assistant/tools/pick-offers.ts` | 90.00 (18/20) | 88.88 (16/18) | 83.33 (5/6) | 94.11 (16/17) |
| `src/assistant/tools/propose-quest-change.ts` | 85.71 (6/7) | 62.50 (5/8) | 100.00 (2/2) | 85.71 (6/7) |
| `src/assistant/tools/propose-quest-input.ts` | 100.00 (2/2) | 100.00 (2/2) | 100.00 (1/1) | 100.00 (2/2) |
| `src/assistant/tools/propose-quest.ts` | 99.10 (111/112) | 93.91 (108/115) | 100.00 (25/25) | 99.04 (104/105) |
| `src/assistant/tools/proposed-answer.ts` | 100.00 (25/25) | 100.00 (21/21) | 100.00 (9/9) | 100.00 (24/24) |
| `src/assistant/tools/read-global-event.ts` | 100.00 (8/8) | 83.33 (5/6) | 100.00 (2/2) | 100.00 (8/8) |
| `src/assistant/tools/resolve-friend.ts` | 100.00 (40/40) | 97.22 (35/36) | 100.00 (14/14) | 100.00 (35/35) |
| `src/assistant/tools/resolve-global-event.ts` | 100.00 (12/12) | 90.90 (10/11) | 100.00 (5/5) | 100.00 (12/12) |
| `src/assistant/tools/resolve-place.ts` | 100.00 (13/13) | 100.00 (6/6) | 100.00 (5/5) | 100.00 (12/12) |
| `src/assistant/tools/resolved.ts` | 100.00 (11/11) | 100.00 (8/8) | 100.00 (3/3) | 100.00 (10/10) |
| `src/assistant/tools/search-candidates.ts` | 100.00 (14/14) | 82.35 (14/17) | 100.00 (6/6) | 100.00 (13/13) |
| `src/assistant/tools/search-global-events.ts` | 100.00 (19/19) | 90.90 (10/11) | 100.00 (7/7) | 100.00 (19/19) |
| `src/assistant/tools/search-recruiting-quests.ts` | 100.00 (28/28) | 97.29 (36/37) | 100.00 (8/8) | 100.00 (28/28) |
| `src/assistant/tools/search-window.ts` | 100.00 (16/16) | 100.00 (26/26) | 100.00 (7/7) | 100.00 (16/16) |
| `src/assistant/tools/show-global-events.ts` | 100.00 (9/9) | — (0/0) | 100.00 (4/4) | 100.00 (7/7) |
| `src/assistant/tools/show-on-map.ts` | 100.00 (7/7) | 100.00 (6/6) | 100.00 (2/2) | 100.00 (7/7) |
| `src/assistant/tools/show-quests.ts` | 100.00 (9/9) | — (0/0) | 100.00 (4/4) | 100.00 (7/7) |
| `src/assistant/tools/which-friend.ts` | 100.00 (1/1) | — (0/0) | — (0/0) | 100.00 (1/1) |
| `src/assistant/tutorial/get-tutorial.ts` | 97.29 (36/37) | 90.32 (28/31) | 100.00 (13/13) | 96.96 (32/33) |
| `src/assistant/tutorial/guide-for-model.ts` | 97.36 (37/38) | 100.00 (22/22) | 100.00 (25/25) | 97.22 (35/36) |
| `src/assistant/tutorial/tutorial-rules.ts` | 100.00 (1/1) | — (0/0) | — (0/0) | 100.00 (1/1) |
| `src/assistant/wordless-reply.ts` | 100.00 (29/29) | 100.00 (42/42) | 100.00 (10/10) | 100.00 (24/24) |
| `src/auth/access-token.guard.ts` | 100.00 (31/31) | 100.00 (22/22) | 100.00 (4/4) | 100.00 (31/31) |
| `src/auth/administrator-auth.controller.ts` | 100.00 (6/6) | 50.00 (1/2) | 100.00 (4/4) | 100.00 (6/6) |
| `src/auth/administrator-auth.service.ts` | 95.23 (20/21) | 90.00 (9/10) | 100.00 (4/4) | 95.23 (20/21) |
| `src/auth/administrator.guard.ts` | 100.00 (19/19) | 100.00 (8/8) | 100.00 (3/3) | 100.00 (19/19) |
| `src/auth/auth.controller.ts` | 100.00 (6/6) | 50.00 (1/2) | 100.00 (4/4) | 100.00 (6/6) |
| `src/auth/auth.module.ts` | 100.00 (3/3) | — (0/0) | 100.00 (1/1) | 100.00 (3/3) |
| `src/auth/auth.service.ts` | 100.00 (60/60) | 100.00 (27/27) | 100.00 (10/10) | 100.00 (60/60) |
| `src/auth/dto/administrator-account.dto.ts` | — (0/0) | — (0/0) | — (0/0) | — (0/0) |
| `src/auth/dto/administrator-token.dto.ts` | — (0/0) | — (0/0) | — (0/0) | — (0/0) |
| `src/auth/dto/refresh.dto.ts` | 100.00 (1/1) | — (0/0) | — (0/0) | 100.00 (1/1) |
| `src/auth/dto/sign-in-result.dto.ts` | — (0/0) | — (0/0) | — (0/0) | — (0/0) |
| `src/auth/dto/sign-in.dto.ts` | 100.00 (1/1) | — (0/0) | — (0/0) | 100.00 (1/1) |
| `src/auth/dto/tokens.dto.ts` | — (0/0) | — (0/0) | — (0/0) | — (0/0) |
| `src/auth/google-auth-library.verifier.ts` | 22.22 (2/9) | 0.00 (0/2) | 0.00 (0/1) | 22.22 (2/9) |
| `src/auth/google-id-token.verifier.ts` | — (0/0) | — (0/0) | — (0/0) | — (0/0) |
| `src/auth/sessions.service.ts` | 95.23 (20/21) | 100.00 (2/2) | 85.71 (6/7) | 95.00 (19/20) |
| `src/auth/worker.guard.ts` | 100.00 (10/10) | 83.33 (5/6) | 100.00 (3/3) | 100.00 (10/10) |
| `src/build-walking-table.ts` | 0.00 (0/88) | 0.00 (0/23) | 0.00 (0/25) | 0.00 (0/76) |
| `src/collection/admin-collection.controller.ts` | 100.00 (3/3) | — (0/0) | 100.00 (2/2) | 100.00 (3/3) |
| `src/collection/collection.controller.ts` | 100.00 (7/7) | 100.00 (2/2) | 100.00 (3/3) | 100.00 (7/7) |
| `src/collection/collection.module.ts` | 100.00 (2/2) | — (0/0) | — (0/0) | 100.00 (2/2) |
| `src/collection/collection.service.ts` | 100.00 (11/11) | 90.90 (10/11) | 100.00 (7/7) | 100.00 (11/11) |
| `src/collection/dto/collection-failed.dto.ts` | 100.00 (1/1) | — (0/0) | — (0/0) | 100.00 (1/1) |
| `src/collection/dto/collection-scheduled.dto.ts` | 100.00 (1/1) | — (0/0) | — (0/0) | 100.00 (1/1) |
| `src/collection/dto/collection-status.dto.ts` | — (0/0) | — (0/0) | — (0/0) | — (0/0) |
| `src/common/administrator-only.decorator.ts` | 100.00 (2/2) | — (0/0) | 100.00 (1/1) | 100.00 (1/1) |
| `src/common/ai-keys.module.ts` | 100.00 (3/3) | — (0/0) | 100.00 (1/1) | 100.00 (3/3) |
| `src/common/allow-before-onboarding.decorator.ts` | 100.00 (4/4) | — (0/0) | 100.00 (2/2) | 100.00 (3/3) |
| `src/common/bodiless-routes.ts` | 100.00 (3/3) | — (0/0) | 100.00 (2/2) | 100.00 (2/2) |
| `src/common/campus-boundary.module.ts` | 100.00 (3/3) | — (0/0) | 100.00 (1/1) | 100.00 (3/3) |
| `src/common/campus-boundary.ts` | 100.00 (7/7) | 100.00 (2/2) | 100.00 (4/4) | 100.00 (6/6) |
| `src/common/current-administrator.decorator.ts` | 100.00 (2/2) | — (0/0) | 100.00 (1/1) | 100.00 (2/2) |
| `src/common/current-user.decorator.ts` | 100.00 (2/2) | — (0/0) | 100.00 (1/1) | 100.00 (2/2) |
| `src/common/degrees-query.ts` | 100.00 (3/3) | — (0/0) | — (0/0) | 100.00 (3/3) |
| `src/common/geometry.ts` | 100.00 (46/46) | 90.90 (20/22) | 100.00 (12/12) | 100.00 (42/42) |
| `src/common/http-adapter.ts` | 100.00 (1/1) | — (0/0) | 100.00 (1/1) | 100.00 (1/1) |
| `src/common/json-body-limit.ts` | 100.00 (8/8) | — (0/0) | 100.00 (2/2) | 100.00 (7/7) |
| `src/common/llm-keys.ts` | 100.00 (17/17) | 100.00 (8/8) | 100.00 (2/2) | 100.00 (17/17) |
| `src/common/log-body.ts` | 100.00 (40/40) | 100.00 (34/34) | 100.00 (8/8) | 100.00 (39/39) |
| `src/common/logger.ts` | 100.00 (10/10) | 100.00 (4/4) | 100.00 (2/2) | 100.00 (10/10) |
| `src/common/messaging.module.ts` | 100.00 (4/4) | — (0/0) | 100.00 (2/2) | 100.00 (4/4) |
| `src/common/messaging.ts` | 100.00 (1/1) | — (0/0) | 100.00 (1/1) | 100.00 (1/1) |
| `src/common/prisma.module.ts` | 100.00 (2/2) | — (0/0) | — (0/0) | 100.00 (2/2) |
| `src/common/prisma.service.ts` | 100.00 (5/5) | 50.00 (1/2) | 100.00 (3/3) | 100.00 (5/5) |
| `src/common/public.decorator.ts` | 100.00 (2/2) | — (0/0) | 100.00 (1/1) | 100.00 (1/1) |
| `src/common/redis-idempotency.store.ts` | 100.00 (19/19) | 100.00 (4/4) | 100.00 (6/6) | 100.00 (19/19) |
| `src/common/redis.module.ts` | 100.00 (5/5) | — (0/0) | 100.00 (3/3) | 100.00 (5/5) |
| `src/common/request-context.middleware.ts` | 100.00 (6/6) | — (0/0) | 100.00 (1/1) | 100.00 (6/6) |
| `src/common/request-context.ts` | 100.00 (4/4) | 50.00 (1/2) | 100.00 (1/1) | 100.00 (4/4) |
| `src/common/request-line.ts` | 96.66 (29/30) | 95.45 (21/22) | 100.00 (8/8) | 96.66 (29/30) |
| `src/common/request-logging.interceptor.ts` | 93.75 (15/16) | 84.21 (16/19) | 100.00 (5/5) | 93.75 (15/16) |
| `src/common/request-logging.module.ts` | 100.00 (2/2) | — (0/0) | — (0/0) | 100.00 (2/2) |
| `src/common/route-access.ts` | 100.00 (2/2) | 100.00 (2/2) | 100.00 (1/1) | 100.00 (2/2) |
| `src/common/search-sql.ts` | 100.00 (28/28) | 100.00 (10/10) | 100.00 (14/14) | 100.00 (27/27) |
| `src/common/seed-directory.ts` | 100.00 (2/2) | — (0/0) | 100.00 (1/1) | 100.00 (2/2) |
| `src/common/seoul-day.ts` | 100.00 (2/2) | — (0/0) | 100.00 (1/1) | 100.00 (2/2) |
| `src/common/settings.ts` | 97.56 (40/41) | 100.00 (14/14) | 100.00 (27/27) | 97.43 (38/39) |
| `src/common/signals.module.ts` | 100.00 (2/2) | — (0/0) | — (0/0) | 100.00 (2/2) |
| `src/common/signals.service.ts` | 87.50 (7/8) | 100.00 (6/6) | 66.66 (2/3) | 87.50 (7/8) |
| `src/common/unexpected-error.filter.ts` | 86.11 (31/36) | 80.76 (21/26) | 100.00 (5/5) | 86.11 (31/36) |
| `src/common/worker-only.decorator.ts` | 100.00 (2/2) | — (0/0) | 100.00 (1/1) | 100.00 (1/1) |
| `src/demo-seed.ts` | 0.00 (0/29) | 0.00 (0/6) | 0.00 (0/4) | 0.00 (0/29) |
| `src/demo-walk.ts` | 0.00 (0/31) | 0.00 (0/14) | 0.00 (0/5) | 0.00 (0/30) |
| `src/demo/demo-data.ts` | 100.00 (7/7) | — (0/0) | 100.00 (1/1) | 100.00 (7/7) |
| `src/demo/demo-quests.ts` | 100.00 (1/1) | — (0/0) | — (0/0) | 100.00 (1/1) |
| `src/demo/demo.seed.ts` | 97.29 (72/74) | 76.92 (20/26) | 100.00 (26/26) | 97.18 (69/71) |
| `src/demo/walk.ts` | 96.96 (32/33) | 71.42 (15/21) | 100.00 (11/11) | 96.55 (28/29) |
| `src/friends/admin-friends.controller.ts` | 100.00 (7/7) | — (0/0) | 100.00 (5/5) | 100.00 (7/7) |
| `src/friends/admin-friends.service.ts` | 100.00 (27/27) | 89.47 (17/19) | 100.00 (10/10) | 100.00 (25/25) |
| `src/friends/dto/friend-view.dto.ts` | — (0/0) | — (0/0) | — (0/0) | — (0/0) |
| `src/friends/dto/friends.dto.ts` | 100.00 (10/10) | 75.00 (3/4) | 100.00 (4/4) | 100.00 (10/10) |
| `src/friends/fellow-holders.ts` | 100.00 (3/3) | 100.00 (2/2) | 100.00 (1/1) | 100.00 (3/3) |
| `src/friends/friend-asks.controller.ts` | 100.00 (6/6) | 50.00 (1/2) | 100.00 (4/4) | 100.00 (6/6) |
| `src/friends/friend-asks.service.ts` | 100.00 (30/30) | 90.00 (9/10) | 100.00 (12/12) | 100.00 (27/27) |
| `src/friends/friend-view.service.ts` | 100.00 (18/18) | 83.33 (5/6) | 100.00 (4/4) | 100.00 (17/17) |
| `src/friends/friends-made-notices.ts` | 95.23 (20/21) | 83.33 (10/12) | 100.00 (4/4) | 95.23 (20/21) |
| `src/friends/friends.controller.ts` | 100.00 (13/13) | 75.00 (3/4) | 100.00 (11/11) | 100.00 (13/13) |
| `src/friends/friends.module.ts` | 100.00 (2/2) | — (0/0) | — (0/0) | 100.00 (2/2) |
| `src/friends/friends.service.ts` | 99.18 (121/122) | 98.14 (53/54) | 100.00 (36/36) | 99.16 (119/120) |
| `src/global-events/admin-global-events.controller.ts` | 100.00 (18/18) | — (0/0) | 100.00 (15/15) | 100.00 (18/18) |
| `src/global-events/application-lines.ts` | 100.00 (6/6) | 83.33 (10/12) | 100.00 (3/3) | 100.00 (6/6) |
| `src/global-events/collected-posts.service.ts` | 100.00 (31/31) | 100.00 (21/21) | 100.00 (14/14) | 100.00 (28/28) |
| `src/global-events/dto/change-global-event.dto.ts` | 100.00 (11/11) | 100.00 (7/7) | 100.00 (3/3) | 100.00 (11/11) |
| `src/global-events/dto/events-collected.dto.ts` | 100.00 (10/10) | — (0/0) | 100.00 (6/6) | 100.00 (8/8) |
| `src/global-events/dto/global-event.dto.ts` | 100.00 (11/11) | 93.75 (30/32) | 100.00 (6/6) | 100.00 (11/11) |
| `src/global-events/dto/same-event-queue.dto.ts` | 100.00 (1/1) | — (0/0) | — (0/0) | 100.00 (1/1) |
| `src/global-events/dto/stored-event-posts.dto.ts` | 100.00 (1/1) | — (0/0) | — (0/0) | 100.00 (1/1) |
| `src/global-events/dto/unsettled-post.dto.ts` | — (0/0) | — (0/0) | — (0/0) | — (0/0) |
| `src/global-events/global-events.controller.ts` | 100.00 (14/14) | 100.00 (2/2) | 100.00 (7/7) | 100.00 (14/14) |
| `src/global-events/global-events.module.ts` | 100.00 (2/2) | — (0/0) | — (0/0) | 100.00 (2/2) |
| `src/global-events/global-events.service.ts` | 98.83 (85/86) | 96.49 (55/57) | 100.00 (35/35) | 98.71 (77/78) |
| `src/global-events/judgement-answer.ts` | 100.00 (5/5) | 100.00 (2/2) | 100.00 (1/1) | 100.00 (5/5) |
| `src/global-events/judgement-checks.ts` | 99.27 (137/138) | 97.85 (137/140) | 98.36 (60/61) | 99.09 (109/110) |
| `src/global-events/judgement-model.ts` | 100.00 (3/3) | — (0/0) | 100.00 (1/1) | 100.00 (3/3) |
| `src/global-events/judgement-post.ts` | 100.00 (6/6) | — (0/0) | 100.00 (2/2) | 100.00 (6/6) |
| `src/global-events/judgement-time.ts` | 98.07 (102/104) | 96.36 (106/110) | 100.00 (22/22) | 98.00 (98/100) |
| `src/global-events/judgements.service.ts` | 97.14 (68/70) | 83.72 (36/43) | 100.00 (22/22) | 96.96 (64/66) |
| `src/global-events/named-place.ts` | 100.00 (99/99) | 100.00 (52/52) | 100.00 (35/35) | 100.00 (82/82) |
| `src/global-events/post-sources.ts` | 100.00 (2/2) | — (0/0) | — (0/0) | 100.00 (2/2) |
| `src/global-events/publication-step.service.ts` | 98.43 (126/128) | 94.87 (74/78) | 100.00 (26/26) | 98.38 (122/124) |
| `src/global-events/ranked-search.ts` | 100.00 (5/5) | 83.33 (5/6) | 100.00 (3/3) | 100.00 (5/5) |
| `src/global-events/same-event-choice.ts` | 100.00 (64/64) | 95.55 (43/45) | 100.00 (27/27) | 100.00 (56/56) |
| `src/global-events/same-event-choices.service.ts` | 95.52 (64/67) | 86.36 (38/44) | 88.23 (15/17) | 96.82 (61/63) |
| `src/global-events/same-event-queue.service.ts` | 94.02 (63/67) | 81.57 (31/38) | 100.00 (19/19) | 93.65 (59/63) |
| `src/global-events/same-event.ts` | 97.89 (93/95) | 94.59 (70/74) | 97.36 (37/38) | 97.61 (82/84) |
| `src/global-events/session-comparison.ts` | 100.00 (39/39) | 93.33 (42/45) | 100.00 (7/7) | 100.00 (37/37) |
| `src/global-events/session-settling.ts` | 93.67 (74/79) | 79.51 (66/83) | 100.00 (15/15) | 93.67 (74/79) |
| `src/global-events/session-verdict.ts` | 100.00 (17/17) | 100.00 (5/5) | 100.00 (8/8) | 100.00 (12/12) |
| `src/global-events/step-lock.ts` | 100.00 (5/5) | — (0/0) | 100.00 (2/2) | 100.00 (5/5) |
| `src/global-events/step-switches.service.ts` | 100.00 (5/5) | — (0/0) | 100.00 (2/2) | 100.00 (5/5) |
| `src/global-events/times-consistent.ts` | 100.00 (28/28) | 94.28 (33/35) | 100.00 (15/15) | 100.00 (26/26) |
| `src/global-settings/admin-settings.controller.ts` | 88.88 (8/9) | 50.00 (1/2) | 100.00 (4/4) | 88.88 (8/9) |
| `src/global-settings/dto/admin-settings.dto.ts` | 100.00 (1/1) | — (0/0) | — (0/0) | 100.00 (1/1) |
| `src/global-settings/global-settings.module.ts` | 100.00 (3/3) | — (0/0) | 100.00 (1/1) | 100.00 (3/3) |
| `src/global-settings/global-settings.service.ts` | 98.52 (67/68) | 90.62 (29/32) | 100.00 (16/16) | 98.46 (64/65) |
| `src/global-settings/registered-settings.ts` | 100.00 (20/20) | 91.66 (11/12) | 100.00 (14/14) | 100.00 (17/17) |
| `src/global-settings/registry.ts` | 100.00 (30/30) | 100.00 (27/27) | 100.00 (5/5) | 100.00 (30/30) |
| `src/global-settings/setting-refused.ts` | 100.00 (2/2) | — (0/0) | 100.00 (1/1) | 100.00 (2/2) |
| `src/health/health.controller.ts` | 100.00 (10/10) | — (0/0) | 100.00 (5/5) | 100.00 (10/10) |
| `src/health/health.module.ts` | 100.00 (2/2) | — (0/0) | — (0/0) | 100.00 (2/2) |
| `src/interests/dto/interest.dto.ts` | 100.00 (2/2) | — (0/0) | — (0/0) | 100.00 (2/2) |
| `src/interests/interests.controller.ts` | 100.00 (7/7) | 50.00 (1/2) | 100.00 (5/5) | 100.00 (7/7) |
| `src/interests/interests.module.ts` | 100.00 (2/2) | — (0/0) | — (0/0) | 100.00 (2/2) |
| `src/interests/interests.service.ts` | 92.85 (65/70) | 86.95 (20/23) | 92.30 (24/26) | 91.93 (57/62) |
| `src/interests/topics-reader.ts` | 94.11 (16/17) | 75.00 (3/4) | 100.00 (4/4) | 93.75 (15/16) |
| `src/interests/topics-step.service.ts` | 89.09 (49/55) | 81.25 (13/16) | 92.85 (13/14) | 88.88 (48/54) |
| `src/interests/topics-timer.ts` | 75.00 (6/8) | 50.00 (2/4) | 75.00 (3/4) | 85.71 (6/7) |
| `src/interests/topics.ts` | 100.00 (14/14) | 100.00 (9/9) | 100.00 (7/7) | 100.00 (11/11) |
| `src/invite-links/asset-links.controller.ts` | 100.00 (4/4) | — (0/0) | 100.00 (2/2) | 100.00 (4/4) |
| `src/invite-links/dto/invite-links.dto.ts` | — (0/0) | — (0/0) | — (0/0) | — (0/0) |
| `src/invite-links/invite-links.controller.ts` | 100.00 (6/6) | 50.00 (1/2) | 100.00 (4/4) | 100.00 (6/6) |
| `src/invite-links/invite-links.module.ts` | 100.00 (2/2) | — (0/0) | — (0/0) | 100.00 (2/2) |
| `src/invite-links/invite-links.service.ts` | 100.00 (39/39) | 100.00 (16/16) | 100.00 (11/11) | 100.00 (39/39) |
| `src/invite-links/invite-page.controller.ts` | 100.00 (5/5) | — (0/0) | 100.00 (1/1) | 100.00 (5/5) |
| `src/invite-links/invite-page.ts` | 100.00 (8/8) | 100.00 (2/2) | 100.00 (2/2) | 100.00 (8/8) |
| `src/library/dto/room-request.dto.ts` | 100.00 (4/4) | 100.00 (2/2) | 100.00 (1/1) | 100.00 (4/4) |
| `src/library/dto/seat-stay.dto.ts` | 100.00 (1/1) | — (0/0) | — (0/0) | 100.00 (1/1) |
| `src/library/room-answer-deadline.ts` | 100.00 (6/6) | 100.00 (4/4) | 100.00 (1/1) | 100.00 (6/6) |
| `src/library/room-answers.service.ts` | 98.11 (52/53) | 92.85 (26/28) | 100.00 (21/21) | 97.72 (43/44) |
| `src/library/room-bookings.service.ts` | 97.56 (80/82) | 88.23 (30/34) | 100.00 (23/23) | 97.33 (73/75) |
| `src/library/room-companions-out.ts` | 97.91 (47/48) | 92.59 (25/27) | 95.83 (23/24) | 100.00 (40/40) |
| `src/library/room-consents.service.ts` | 96.77 (30/31) | 94.44 (17/18) | 100.00 (7/7) | 96.66 (29/30) |
| `src/library/room-request-parts.ts` | 95.08 (58/61) | 80.00 (32/40) | 100.00 (28/28) | 94.33 (50/53) |
| `src/library/room-request-sync.module.ts` | 100.00 (3/3) | — (0/0) | 100.00 (1/1) | 100.00 (3/3) |
| `src/library/room-request-sync.service.ts` | 94.07 (127/135) | 85.07 (57/67) | 97.56 (40/41) | 93.60 (117/125) |
| `src/library/room-requests.controller.ts` | 94.11 (16/17) | — (0/0) | 91.66 (11/12) | 94.11 (16/17) |
| `src/library/room-requests.module.ts` | 100.00 (2/2) | — (0/0) | — (0/0) | 100.00 (2/2) |
| `src/library/room-requests.service.ts` | 94.59 (105/111) | 86.27 (44/51) | 96.15 (25/26) | 94.23 (98/104) |
| `src/library/seat-leave-by.ts` | 100.00 (10/10) | 100.00 (10/10) | 100.00 (3/3) | 100.00 (10/10) |
| `src/library/seat-stays.controller.ts` | 100.00 (4/4) | 50.00 (1/2) | 100.00 (2/2) | 100.00 (4/4) |
| `src/library/seat-stays.module.ts` | 100.00 (2/2) | — (0/0) | — (0/0) | 100.00 (2/2) |
| `src/library/seat-stays.service.ts` | 92.30 (36/39) | 75.00 (12/16) | 100.00 (6/6) | 92.30 (36/39) |
| `src/load-seed.ts` | 100.00 (1/1) | 100.00 (1/1) | 100.00 (1/1) | 100.00 (1/1) |
| `src/lobby/dto/lobby.dto.ts` | — (0/0) | — (0/0) | — (0/0) | — (0/0) |
| `src/lobby/lobby.controller.ts` | 100.00 (4/4) | 50.00 (1/2) | 100.00 (2/2) | 100.00 (4/4) |
| `src/lobby/lobby.module.ts` | 100.00 (2/2) | — (0/0) | — (0/0) | 100.00 (2/2) |
| `src/lobby/lobby.service.ts` | 100.00 (5/5) | 50.00 (1/2) | 100.00 (2/2) | 100.00 (5/5) |
| `src/location-sharing/dto/position.dto.ts` | 100.00 (1/1) | — (0/0) | — (0/0) | 100.00 (1/1) |
| `src/location-sharing/dto/private-zone.dto.ts` | 100.00 (3/3) | — (0/0) | — (0/0) | 100.00 (3/3) |
| `src/location-sharing/dto/switch.dto.ts` | 100.00 (1/1) | — (0/0) | — (0/0) | 100.00 (1/1) |
| `src/location-sharing/friend-level.ts` | 100.00 (10/10) | 100.00 (8/8) | 100.00 (2/2) | 100.00 (10/10) |
| `src/location-sharing/location-sharing.controller.ts` | 100.00 (6/6) | 50.00 (1/2) | 100.00 (4/4) | 100.00 (6/6) |
| `src/location-sharing/location-sharing.module.ts` | 100.00 (2/2) | — (0/0) | — (0/0) | 100.00 (2/2) |
| `src/location-sharing/location-sharing.service.ts` | 98.66 (74/75) | 94.11 (48/51) | 100.00 (17/17) | 98.57 (69/70) |
| `src/location-sharing/position-store.ts` | 100.00 (17/17) | 100.00 (6/6) | 100.00 (6/6) | 100.00 (16/16) |
| `src/location-sharing/private-zone-outline.ts` | 100.00 (30/30) | 100.00 (26/26) | 100.00 (8/8) | 100.00 (28/28) |
| `src/location-sharing/private-zones.controller.ts` | 100.00 (6/6) | 50.00 (1/2) | 100.00 (4/4) | 100.00 (6/6) |
| `src/location-sharing/private-zones.service.ts` | 100.00 (33/33) | 100.00 (8/8) | 100.00 (11/11) | 100.00 (28/28) |
| `src/location-sharing/visibility.service.ts` | 100.00 (70/70) | 100.00 (35/35) | 100.00 (18/18) | 100.00 (67/67) |
| `src/log-test/dto/log-test.dto.ts` | 100.00 (1/1) | — (0/0) | — (0/0) | 100.00 (1/1) |
| `src/log-test/log-test.controller.ts` | 100.00 (11/11) | 100.00 (3/3) | 100.00 (1/1) | 100.00 (11/11) |
| `src/log-test/log-test.module.ts` | 100.00 (2/2) | — (0/0) | — (0/0) | 100.00 (2/2) |
| `src/main.ts` | 0.00 (0/6) | — (0/0) | 0.00 (0/1) | 0.00 (0/6) |
| `src/menus/cuisine-reading.ts` | 100.00 (17/17) | 100.00 (9/9) | 100.00 (4/4) | 100.00 (17/17) |
| `src/menus/cuisine-words.ts` | 100.00 (2/2) | — (0/0) | — (0/0) | 100.00 (2/2) |
| `src/menus/dish-cuisines.ts` | 93.93 (31/33) | 100.00 (8/8) | 100.00 (10/10) | 93.10 (27/29) |
| `src/menus/dish-name.ts` | 100.00 (2/2) | 100.00 (2/2) | 100.00 (1/1) | 100.00 (2/2) |
| `src/menus/dto/menus-collected.dto.ts` | 100.00 (12/12) | — (0/0) | 100.00 (6/6) | 100.00 (9/9) |
| `src/menus/dto/restaurant-menus.dto.ts` | 100.00 (6/6) | 100.00 (2/2) | 100.00 (4/4) | 100.00 (6/6) |
| `src/menus/menus.controller.ts` | 100.00 (5/5) | 50.00 (1/2) | 100.00 (3/3) | 100.00 (5/5) |
| `src/menus/menus.module.ts` | 100.00 (2/2) | — (0/0) | — (0/0) | 100.00 (2/2) |
| `src/menus/menus.service.ts` | 100.00 (36/36) | 100.00 (6/6) | 100.00 (20/20) | 100.00 (33/33) |
| `src/menus/open-rule.ts` | 100.00 (8/8) | 100.00 (7/7) | 100.00 (6/6) | 100.00 (5/5) |
| `src/menus/restaurant-hours.ts` | 100.00 (27/27) | 91.66 (11/12) | 100.00 (9/9) | 100.00 (26/26) |
| `src/menus/restaurant-places.ts` | 100.00 (10/10) | 75.00 (3/4) | 100.00 (4/4) | 100.00 (10/10) |
| `src/notifications/card-address.ts` | 100.00 (7/7) | 100.00 (8/8) | 100.00 (2/2) | 100.00 (7/7) |
| `src/notifications/dto/notification.dto.ts` | — (0/0) | — (0/0) | — (0/0) | — (0/0) |
| `src/notifications/friends-made-words.ts` | 100.00 (3/3) | 100.00 (2/2) | 100.00 (1/1) | 100.00 (3/3) |
| `src/notifications/notification-sender.module.ts` | 100.00 (2/2) | — (0/0) | — (0/0) | 100.00 (2/2) |
| `src/notifications/notification-sender.ts` | 86.95 (20/23) | 16.66 (1/6) | 100.00 (4/4) | 86.95 (20/23) |
| `src/notifications/notification-store.ts` | 100.00 (18/18) | 85.71 (6/7) | 100.00 (10/10) | 100.00 (18/18) |
| `src/notifications/notification-ticker.ts` | 100.00 (9/9) | 75.00 (3/4) | 100.00 (4/4) | 100.00 (8/8) |
| `src/notifications/notification-words.ts` | 100.00 (67/67) | 97.50 (78/80) | 100.00 (17/17) | 100.00 (67/67) |
| `src/notifications/notification.ts` | 100.00 (1/1) | 100.00 (3/3) | 100.00 (1/1) | 100.00 (1/1) |
| `src/notifications/notifications.controller.ts` | 100.00 (7/7) | 50.00 (1/2) | 100.00 (5/5) | 100.00 (7/7) |
| `src/notifications/notifications.module.ts` | 100.00 (2/2) | — (0/0) | — (0/0) | 100.00 (2/2) |
| `src/notifications/notifications.service.ts` | 100.00 (32/32) | 95.23 (20/21) | 100.00 (14/14) | 100.00 (32/32) |
| `src/parties/arrivals.service.ts` | 100.00 (44/44) | 90.32 (28/31) | 100.00 (11/11) | 100.00 (41/41) |
| `src/parties/dto/invitations.dto.ts` | 100.00 (2/2) | — (0/0) | 100.00 (2/2) | 100.00 (2/2) |
| `src/parties/dto/join-requests.dto.ts` | 100.00 (4/4) | — (0/0) | 100.00 (3/3) | 100.00 (4/4) |
| `src/parties/dto/party-requests.dto.ts` | 100.00 (5/5) | — (0/0) | — (0/0) | 100.00 (5/5) |
| `src/parties/dto/party.dto.ts` | 100.00 (12/12) | 100.00 (10/10) | 100.00 (8/8) | 100.00 (12/12) |
| `src/parties/invitations.controller.ts` | 100.00 (7/7) | 50.00 (1/2) | 100.00 (5/5) | 100.00 (7/7) |
| `src/parties/invitations.service.ts` | 97.29 (36/37) | 91.66 (11/12) | 100.00 (9/9) | 97.22 (35/36) |
| `src/parties/join-requests.controller.ts` | 100.00 (9/9) | 50.00 (1/2) | 100.00 (7/7) | 100.00 (9/9) |
| `src/parties/join-requests.service.ts` | 98.24 (56/57) | 95.00 (19/20) | 100.00 (14/14) | 98.18 (54/55) |
| `src/parties/leader.service.ts` | 96.92 (63/65) | 90.00 (18/20) | 100.00 (16/16) | 96.87 (62/64) |
| `src/parties/parties.controller.ts` | 100.00 (14/14) | 50.00 (1/2) | 100.00 (11/11) | 100.00 (14/14) |
| `src/parties/parties.module.ts` | 100.00 (2/2) | — (0/0) | — (0/0) | 100.00 (2/2) |
| `src/parties/parties.service.ts` | 100.00 (84/84) | 100.00 (34/34) | 100.00 (24/24) | 100.00 (83/83) |
| `src/parties/refusals.ts` | 100.00 (12/12) | 100.00 (1/1) | 100.00 (6/6) | 100.00 (10/10) |
| `src/places/admin-places.controller.ts` | 100.00 (3/3) | — (0/0) | 100.00 (2/2) | 100.00 (3/3) |
| `src/places/dto/admin-place.dto.ts` | 100.00 (2/2) | — (0/0) | 100.00 (1/1) | 100.00 (2/2) |
| `src/places/dto/place-at.dto.ts` | 100.00 (1/1) | — (0/0) | — (0/0) | 100.00 (1/1) |
| `src/places/dto/place.dto.ts` | 100.00 (1/1) | — (0/0) | 100.00 (1/1) | 100.00 (1/1) |
| `src/places/place-lookup.ts` | 100.00 (56/56) | 96.55 (56/58) | 100.00 (19/19) | 100.00 (51/51) |
| `src/places/place-outlines.ts` | 100.00 (57/57) | 100.00 (26/26) | 100.00 (20/20) | 100.00 (48/48) |
| `src/places/places.controller.ts` | 100.00 (7/7) | 75.00 (3/4) | 100.00 (4/4) | 100.00 (7/7) |
| `src/places/places.module.ts` | 100.00 (2/2) | — (0/0) | — (0/0) | 100.00 (2/2) |
| `src/places/places.seed.ts` | 100.00 (48/48) | 100.00 (6/6) | 100.00 (20/20) | 100.00 (44/44) |
| `src/places/places.service.ts` | 100.00 (20/20) | 92.85 (13/14) | 100.00 (9/9) | 100.00 (17/17) |
| `src/plans/alone-plan.ts` | 100.00 (43/43) | 100.00 (36/36) | 100.00 (9/9) | 100.00 (40/40) |
| `src/plans/better-plan.controller.ts` | 100.00 (7/7) | 50.00 (3/6) | 100.00 (3/3) | 100.00 (7/7) |
| `src/plans/better-plan.service.ts` | 95.14 (98/103) | 78.72 (37/47) | 100.00 (27/27) | 94.56 (87/92) |
| `src/plans/dto/better-plan.dto.ts` | — (0/0) | — (0/0) | — (0/0) | — (0/0) |
| `src/plans/dto/invitation-card.dto.ts` | 100.00 (2/2) | — (0/0) | 100.00 (1/1) | 100.00 (2/2) |
| `src/plans/dto/late.dto.ts` | 100.00 (2/2) | — (0/0) | — (0/0) | 100.00 (2/2) |
| `src/plans/dto/plan-quest.dto.ts` | 100.00 (2/2) | — (0/0) | — (0/0) | 100.00 (2/2) |
| `src/plans/invitation-card.controller.ts` | 100.00 (5/5) | 83.33 (5/6) | 100.00 (2/2) | 100.00 (5/5) |
| `src/plans/invitation-card.service.ts` | 100.00 (20/20) | 75.00 (6/8) | 100.00 (5/5) | 100.00 (20/20) |
| `src/plans/invitee-time-to-leave.service.ts` | 97.14 (34/35) | 88.00 (22/25) | 100.00 (9/9) | 96.87 (31/32) |
| `src/plans/late.controller.ts` | 100.00 (4/4) | 50.00 (1/2) | 100.00 (2/2) | 100.00 (4/4) |
| `src/plans/late.service.ts` | 93.10 (27/29) | 50.00 (1/2) | 83.33 (5/6) | 92.85 (26/28) |
| `src/plans/own-way-going.ts` | 100.00 (27/27) | 100.00 (21/21) | 100.00 (4/4) | 100.00 (25/25) |
| `src/plans/own-way-reader.service.ts` | 96.29 (26/27) | 88.23 (15/17) | 100.00 (12/12) | 96.29 (26/27) |
| `src/plans/own-way.ts` | 100.00 (100/100) | 98.09 (103/105) | 100.00 (27/27) | 100.00 (90/90) |
| `src/plans/plan-kinds.ts` | 100.00 (10/10) | 100.00 (16/16) | 100.00 (2/2) | 100.00 (10/10) |
| `src/plans/plans.controller.ts` | 100.00 (4/4) | 50.00 (1/2) | 100.00 (2/2) | 100.00 (4/4) |
| `src/plans/plans.module.ts` | 100.00 (2/2) | — (0/0) | — (0/0) | 100.00 (2/2) |
| `src/plans/plans.service.ts` | 96.85 (123/127) | 94.73 (72/76) | 96.55 (28/29) | 96.72 (118/122) |
| `src/push/dto/push-token.dto.ts` | 100.00 (1/1) | — (0/0) | — (0/0) | 100.00 (1/1) |
| `src/push/expo-push.ts` | 96.66 (29/30) | 90.90 (20/22) | 100.00 (5/5) | 96.55 (28/29) |
| `src/push/messages.ts` | 100.00 (1/1) | — (0/0) | 100.00 (1/1) | 100.00 (1/1) |
| `src/push/push.controller.ts` | 100.00 (4/4) | 50.00 (1/2) | 100.00 (2/2) | 100.00 (4/4) |
| `src/push/push.module.ts` | 100.00 (2/2) | — (0/0) | — (0/0) | 100.00 (2/2) |
| `src/push/push.service.ts` | 85.10 (40/47) | 41.66 (5/12) | 81.25 (13/16) | 85.71 (36/42) |
| `src/quests/class-quests.service.ts` | 100.00 (32/32) | 82.60 (19/23) | 100.00 (15/15) | 100.00 (27/27) |
| `src/quests/classmates.ts` | 100.00 (8/8) | 90.90 (10/11) | 100.00 (4/4) | 100.00 (6/6) |
| `src/quests/clock.ts` | 100.00 (3/3) | — (0/0) | 100.00 (1/1) | 100.00 (2/2) |
| `src/quests/dto/quest-requests.dto.ts` | 100.00 (33/33) | 100.00 (29/29) | 100.00 (12/12) | 100.00 (33/33) |
| `src/quests/dto/quest-rooms.dto.ts` | — (0/0) | — (0/0) | — (0/0) | — (0/0) |
| `src/quests/dto/quest.dto.ts` | 100.00 (40/40) | 94.11 (48/51) | 100.00 (21/21) | 100.00 (39/39) |
| `src/quests/dto/waiting.dto.ts` | 100.00 (7/7) | 100.00 (2/2) | 100.00 (3/3) | 100.00 (7/7) |
| `src/quests/held-meal.ts` | 100.00 (26/26) | 66.66 (8/12) | 100.00 (11/11) | 100.00 (23/23) |
| `src/quests/held-meeting.ts` | 87.87 (29/33) | 70.96 (22/31) | 86.66 (13/15) | 85.71 (24/28) |
| `src/quests/holder-note.service.ts` | 100.00 (31/31) | 94.44 (17/18) | 100.00 (6/6) | 100.00 (29/29) |
| `src/quests/invitations.controller.ts` | 100.00 (9/9) | 50.00 (1/2) | 100.00 (7/7) | 100.00 (9/9) |
| `src/quests/invitations.service.ts` | 97.84 (91/93) | 94.73 (36/38) | 100.00 (23/23) | 97.75 (87/89) |
| `src/quests/join-requests.controller.ts` | 100.00 (10/10) | 50.00 (1/2) | 100.00 (8/8) | 100.00 (10/10) |
| `src/quests/join-requests.service.ts` | 95.87 (93/97) | 91.66 (33/36) | 96.00 (24/25) | 95.69 (89/93) |
| `src/quests/kept-quests.ts` | 97.43 (38/39) | 90.90 (40/44) | 100.00 (14/14) | 97.22 (35/36) |
| `src/quests/leader.service.ts` | 97.05 (99/102) | 98.24 (56/57) | 88.88 (24/27) | 97.00 (97/100) |
| `src/quests/listed-quest.ts` | 100.00 (10/10) | 100.00 (10/10) | 100.00 (7/7) | 100.00 (6/6) |
| `src/quests/new-leader.ts` | 75.00 (3/4) | — (0/0) | 66.66 (2/3) | 75.00 (3/4) |
| `src/quests/quest-done.service.ts` | 100.00 (11/11) | 100.00 (6/6) | 100.00 (3/3) | 100.00 (11/11) |
| `src/quests/quest-party.ts` | 98.50 (66/67) | 100.00 (28/28) | 95.00 (19/20) | 98.43 (63/64) |
| `src/quests/quest-room-requests.ts` | 100.00 (13/13) | 75.00 (6/8) | 100.00 (9/9) | 100.00 (10/10) |
| `src/quests/quest-settings.ts` | — (0/0) | — (0/0) | — (0/0) | — (0/0) |
| `src/quests/quests.controller.ts` | 100.00 (27/27) | — (0/0) | 100.00 (18/18) | 100.00 (27/27) |
| `src/quests/quests.module.ts` | 100.00 (2/2) | — (0/0) | — (0/0) | 100.00 (2/2) |
| `src/quests/quests.service.ts` | 99.06 (106/107) | 97.91 (47/48) | 100.00 (33/33) | 99.00 (100/101) |
| `src/quests/recruiting-search.ts` | 100.00 (15/15) | 100.00 (17/17) | 100.00 (6/6) | 100.00 (15/15) |
| `src/quests/recruiting.service.ts` | 98.76 (80/81) | 93.18 (41/44) | 96.15 (25/26) | 100.00 (73/73) |
| `src/quests/refusals.ts` | 100.00 (20/20) | 100.00 (1/1) | 100.00 (10/10) | 100.00 (16/16) |
| `src/quests/removals.ts` | 100.00 (1/1) | — (0/0) | 100.00 (1/1) | 100.00 (1/1) |
| `src/quests/step-end.ts` | 100.00 (18/18) | 100.00 (20/20) | 100.00 (5/5) | 100.00 (18/18) |
| `src/quests/step-told.ts` | 87.50 (14/16) | 100.00 (1/1) | 77.77 (7/9) | 84.61 (11/13) |
| `src/quests/sub-quest-columns.ts` | 100.00 (9/9) | 96.66 (29/30) | 100.00 (2/2) | 100.00 (9/9) |
| `src/quests/sub-quest-order.ts` | 100.00 (3/3) | 100.00 (1/1) | 100.00 (2/2) | 100.00 (2/2) |
| `src/quests/sub-quests.service.ts` | 100.00 (46/46) | 100.00 (10/10) | 100.00 (12/12) | 100.00 (45/45) |
| `src/quests/taken-alone.ts` | 93.75 (15/16) | 100.00 (9/9) | 88.88 (8/9) | 93.75 (15/16) |
| `src/seed.ts` | 0.00 (0/10) | 0.00 (0/2) | 0.00 (0/1) | 0.00 (0/10) |
| `src/sentry-alerts/crash-alerts.service.ts` | 100.00 (48/48) | 96.15 (25/26) | 100.00 (8/8) | 100.00 (48/48) |
| `src/sentry-alerts/crash-post.ts` | 100.00 (42/42) | 96.55 (56/58) | 100.00 (10/10) | 100.00 (42/42) |
| `src/sentry-alerts/sentry-alerts.controller.ts` | 100.00 (9/9) | 83.33 (5/6) | 100.00 (2/2) | 100.00 (9/9) |
| `src/sentry-alerts/sentry-alerts.module.ts` | 100.00 (2/2) | — (0/0) | — (0/0) | 100.00 (2/2) |
| `src/shuttle/dto/shuttle-route.dto.ts` | 100.00 (2/2) | — (0/0) | 100.00 (1/1) | 100.00 (2/2) |
| `src/shuttle/dto/shuttle-stops-collected.dto.ts` | 100.00 (2/2) | — (0/0) | — (0/0) | 100.00 (2/2) |
| `src/shuttle/dto/shuttle-vehicle.dto.ts` | 100.00 (1/1) | — (0/0) | — (0/0) | 100.00 (1/1) |
| `src/shuttle/dto/shuttle-vehicles-collected.dto.ts` | 100.00 (4/4) | — (0/0) | 100.00 (2/2) | 100.00 (3/3) |
| `src/shuttle/shuttle-timing.ts` | 100.00 (14/14) | 87.50 (7/8) | 100.00 (7/7) | 100.00 (12/12) |
| `src/shuttle/shuttle.controller.ts` | 100.00 (7/7) | 50.00 (1/2) | 100.00 (5/5) | 100.00 (7/7) |
| `src/shuttle/shuttle.module.ts` | 100.00 (2/2) | — (0/0) | — (0/0) | 100.00 (2/2) |
| `src/shuttle/shuttle.seed.ts` | 96.00 (24/25) | 50.00 (1/2) | 100.00 (11/11) | 95.23 (20/21) |
| `src/shuttle/shuttle.service.ts` | 95.83 (46/48) | 92.85 (13/14) | 94.73 (18/19) | 95.34 (41/43) |
| `src/study-spaces/dto/study-spaces.dto.ts` | — (0/0) | — (0/0) | — (0/0) | — (0/0) |
| `src/study-spaces/study-hours.ts` | 100.00 (117/117) | 96.66 (87/90) | 100.00 (40/40) | 100.00 (101/101) |
| `src/study-spaces/study-spaces-file.ts` | 98.07 (51/52) | 94.73 (36/38) | 100.00 (7/7) | 98.03 (50/51) |
| `src/study-spaces/study-spaces.controller.ts` | 100.00 (4/4) | 50.00 (1/2) | 100.00 (2/2) | 100.00 (4/4) |
| `src/study-spaces/study-spaces.module.ts` | 100.00 (3/3) | — (0/0) | 100.00 (1/1) | 100.00 (3/3) |
| `src/study-spaces/study-spaces.service.ts` | 94.44 (34/36) | 78.57 (11/14) | 100.00 (13/13) | 94.11 (32/34) |
| `src/timetable-reading/grid-mapping.ts` | 100.00 (95/95) | 87.17 (68/78) | 100.00 (31/31) | 100.00 (79/79) |
| `src/timetable-reading/grid-reading.ts` | 98.50 (66/67) | 82.14 (46/56) | 100.00 (16/16) | 98.48 (65/66) |
| `src/timetable-reading/labels.ts` | 97.67 (84/86) | 90.42 (85/94) | 100.00 (18/18) | 97.36 (74/76) |
| `src/timetable-reading/reading-checks.ts` | 100.00 (117/117) | 93.84 (122/130) | 100.00 (36/36) | 100.00 (103/103) |
| `src/timetable-reading/reading-log.ts` | 100.00 (4/4) | 100.00 (8/8) | 100.00 (1/1) | 100.00 (4/4) |
| `src/timetable-reading/reading-model.ts` | 91.66 (33/36) | 95.00 (19/20) | 93.33 (14/15) | 91.42 (32/35) |
| `src/timetable-reading/second-look.ts` | 98.52 (67/68) | 78.16 (68/87) | 100.00 (22/22) | 98.36 (60/61) |
| `src/timetable-reading/timetable-reading.controller.ts` | 100.00 (7/7) | 50.00 (1/2) | 100.00 (2/2) | 100.00 (7/7) |
| `src/timetable-reading/timetable-reading.module.ts` | 100.00 (2/2) | — (0/0) | — (0/0) | 100.00 (2/2) |
| `src/timetable-reading/timetable-reading.service.ts` | 88.09 (74/84) | 75.36 (52/69) | 93.33 (14/15) | 88.60 (70/79) |
| `src/timetable-reading/unreadable-image.exception.ts` | 100.00 (1/1) | — (0/0) | 100.00 (1/1) | 100.00 (1/1) |
| `src/timetable/dto/save-class.dto.ts` | 100.00 (12/12) | 100.00 (7/7) | 100.00 (6/6) | 100.00 (11/11) |
| `src/timetable/dto/timetable.dto.ts` | 100.00 (14/14) | 83.33 (5/6) | 100.00 (10/10) | 100.00 (11/11) |
| `src/timetable/timetable.controller.ts` | 100.00 (8/8) | 50.00 (1/2) | 100.00 (6/6) | 100.00 (8/8) |
| `src/timetable/timetable.module.ts` | 100.00 (2/2) | — (0/0) | — (0/0) | 100.00 (2/2) |
| `src/timetable/timetable.service.ts` | 97.43 (38/39) | 87.50 (14/16) | 100.00 (16/16) | 97.14 (34/35) |
| `src/travel/judgement-constants.ts` | 100.00 (12/12) | — (0/0) | — (0/0) | 100.00 (12/12) |
| `src/travel/travel.module.ts` | 66.66 (2/3) | — (0/0) | 0.00 (0/1) | 66.66 (2/3) |
| `src/travel/travel.ts` | 98.24 (56/57) | 87.50 (28/32) | 100.00 (14/14) | 98.14 (53/54) |
| `src/travel/walking-graph.ts` | 98.47 (129/131) | 80.00 (48/60) | 100.00 (25/25) | 98.34 (119/121) |
| `src/travel/walking-table.ts` | 100.00 (3/3) | — (0/0) | — (0/0) | 100.00 (3/3) |
| `src/tutorial/dto/tutorial.dto.ts` | 100.00 (1/1) | — (0/0) | — (0/0) | 100.00 (1/1) |
| `src/tutorial/tutorial-content.ts` | 98.11 (52/53) | 93.10 (27/29) | 100.00 (17/17) | 97.91 (47/48) |
| `src/tutorial/tutorial-guide.ts` | 100.00 (27/27) | 100.00 (16/16) | 100.00 (7/7) | 100.00 (25/25) |
| `src/tutorial/tutorial-state.ts` | 100.00 (16/16) | 100.00 (26/26) | 100.00 (8/8) | 100.00 (14/14) |
| `src/tutorial/tutorial.controller.ts` | 100.00 (9/9) | 50.00 (1/2) | 100.00 (7/7) | 100.00 (9/9) |
| `src/tutorial/tutorial.module.ts` | 100.00 (3/3) | — (0/0) | 100.00 (1/1) | 100.00 (3/3) |
| `src/tutorial/tutorial.service.ts` | 100.00 (54/54) | 100.00 (12/12) | 100.00 (22/22) | 100.00 (51/51) |
| `src/usage/usage-events.ts` | 100.00 (1/1) | 100.00 (2/2) | 100.00 (1/1) | 100.00 (1/1) |
| `src/usage/usage.module.ts` | 100.00 (2/2) | — (0/0) | — (0/0) | 100.00 (2/2) |
| `src/usage/usage.service.ts` | 97.36 (37/38) | 81.25 (13/16) | 100.00 (12/12) | 97.36 (37/38) |
| `src/users/account-profile.ts` | 100.00 (5/5) | 100.00 (10/10) | 100.00 (3/3) | 100.00 (5/5) |
| `src/users/consent.ts` | 100.00 (2/2) | 100.00 (3/3) | 100.00 (1/1) | 100.00 (2/2) |
| `src/users/dto/complete-onboarding.dto.ts` | 100.00 (1/1) | — (0/0) | — (0/0) | 100.00 (1/1) |
| `src/users/dto/consent.dto.ts` | 100.00 (2/2) | — (0/0) | — (0/0) | 100.00 (2/2) |
| `src/users/dto/onboarding.dto.ts` | — (0/0) | — (0/0) | — (0/0) | — (0/0) |
| `src/users/dto/profile.dto.ts` | 100.00 (3/3) | 100.00 (2/2) | 100.00 (2/2) | 100.00 (3/3) |
| `src/users/dto/update-profile.dto.ts` | 100.00 (12/12) | 100.00 (4/4) | 100.00 (7/7) | 100.00 (11/11) |
| `src/users/dto/user.dto.ts` | — (0/0) | — (0/0) | — (0/0) | — (0/0) |
| `src/users/friend-id.ts` | 100.00 (4/4) | — (0/0) | 100.00 (2/2) | 100.00 (3/3) |
| `src/users/users.controller.ts` | 100.00 (10/10) | 50.00 (1/2) | 100.00 (7/7) | 100.00 (10/10) |
| `src/users/users.module.ts` | 100.00 (2/2) | — (0/0) | — (0/0) | 100.00 (2/2) |
| `src/users/users.service.ts` | 98.18 (54/55) | 93.33 (28/30) | 100.00 (18/18) | 98.14 (53/54) |
| `src/walking-route/dto/kakao-walk-answer.dto.ts` | 100.00 (5/5) | — (0/0) | — (0/0) | 100.00 (5/5) |
| `src/walking-route/dto/walking-route-query.dto.ts` | 100.00 (1/1) | — (0/0) | — (0/0) | 100.00 (1/1) |
| `src/walking-route/dto/walking-route.dto.ts` | 100.00 (7/7) | 100.00 (3/3) | 100.00 (5/5) | 100.00 (5/5) |
| `src/walking-route/walking-route.controller.ts` | 100.00 (4/4) | 50.00 (1/2) | 100.00 (2/2) | 100.00 (4/4) |
| `src/walking-route/walking-route.module.ts` | 100.00 (2/2) | — (0/0) | — (0/0) | 100.00 (2/2) |
| `src/walking-route/walking-route.service.ts` | 100.00 (22/22) | 100.00 (6/6) | 100.00 (5/5) | 100.00 (21/21) |

### 3.2 socket-server

21 files.

| File | Statements % | Branches % | Functions % | Lines % |
|---|---:|---:|---:|---:|
| `src/app.module.ts` | 100.00 (2/2) | — (0/0) | — (0/0) | 100.00 (2/2) |
| `src/common/logger.ts` | 100.00 (3/3) | — (0/0) | 100.00 (1/1) | 100.00 (3/3) |
| `src/common/messaging.ts` | 100.00 (1/1) | — (0/0) | 100.00 (1/1) | 100.00 (1/1) |
| `src/common/rooms.ts` | 100.00 (1/1) | — (0/0) | 100.00 (1/1) | 100.00 (1/1) |
| `src/common/settings.ts` | 88.88 (8/9) | 100.00 (2/2) | 100.00 (1/1) | 88.88 (8/9) |
| `src/health/health.controller.ts` | 100.00 (8/8) | — (0/0) | 100.00 (4/4) | 100.00 (7/7) |
| `src/health/health.module.ts` | 100.00 (2/2) | — (0/0) | — (0/0) | 100.00 (2/2) |
| `src/main.ts` | 0.00 (0/8) | — (0/0) | 0.00 (0/1) | 0.00 (0/8) |
| `src/shuttle/dto/shuttle-vehicles-updated.dto.ts` | — (0/0) | — (0/0) | — (0/0) | — (0/0) |
| `src/shuttle/shuttle.controller.ts` | 100.00 (4/4) | 50.00 (1/2) | 100.00 (2/2) | 100.00 (4/4) |
| `src/shuttle/shuttle.gateway.ts` | 100.00 (4/4) | 50.00 (1/2) | 100.00 (1/1) | 100.00 (4/4) |
| `src/shuttle/shuttle.module.ts` | 100.00 (2/2) | — (0/0) | — (0/0) | 100.00 (2/2) |
| `src/signals/dto/signal.dto.ts` | — (0/0) | — (0/0) | — (0/0) | — (0/0) |
| `src/signals/signals.controller.ts` | 100.00 (4/4) | 50.00 (1/2) | 100.00 (2/2) | 100.00 (4/4) |
| `src/signals/signals.gateway.ts` | 100.00 (11/11) | 87.50 (7/8) | 100.00 (2/2) | 100.00 (10/10) |
| `src/signals/signals.module.ts` | 100.00 (2/2) | — (0/0) | — (0/0) | 100.00 (2/2) |
| `src/users/access-token.ts` | 100.00 (8/8) | 100.00 (7/7) | 100.00 (2/2) | 100.00 (8/8) |
| `src/users/dto/session-ended.dto.ts` | — (0/0) | — (0/0) | — (0/0) | — (0/0) |
| `src/users/users.controller.ts` | 100.00 (4/4) | 50.00 (1/2) | 100.00 (2/2) | 100.00 (4/4) |
| `src/users/users.gateway.ts` | 100.00 (17/17) | 75.00 (3/4) | 100.00 (10/10) | 100.00 (17/17) |
| `src/users/users.module.ts` | 100.00 (3/3) | — (0/0) | 100.00 (1/1) | 100.00 (3/3) |

### 3.3 worker-server

45 files.

| File | Statements % | Branches % | Functions % | Lines % |
|---|---:|---:|---:|---:|
| `src/app.module.ts` | 100.00 (2/2) | — (0/0) | — (0/0) | 100.00 (2/2) |
| `src/collect-sources.ts` | 100.00 (19/19) | 87.50 (7/8) | 100.00 (5/5) | 100.00 (17/17) |
| `src/collect.ts` | 0.00 (0/7) | 0.00 (0/4) | 0.00 (0/1) | 0.00 (0/7) |
| `src/common/browser-pages.module.ts` | 100.00 (2/2) | — (0/0) | — (0/0) | 100.00 (2/2) |
| `src/common/browser-pages.ts` | 93.75 (15/16) | 100.00 (2/2) | 80.00 (4/5) | 93.75 (15/16) |
| `src/common/chromium.ts` | 15.78 (3/19) | 0.00 (0/6) | 0.00 (0/4) | 15.78 (3/19) |
| `src/common/collector.ts` | 100.00 (11/11) | 50.00 (2/4) | 100.00 (2/2) | 100.00 (11/11) |
| `src/common/logger.ts` | 100.00 (3/3) | — (0/0) | 100.00 (1/1) | 100.00 (3/3) |
| `src/common/main-server.module.ts` | 100.00 (2/2) | — (0/0) | — (0/0) | 100.00 (2/2) |
| `src/common/main-server.ts` | 94.28 (33/35) | 62.50 (5/8) | 88.88 (8/9) | 97.05 (33/34) |
| `src/common/page-fetcher.module.ts` | 100.00 (2/2) | — (0/0) | — (0/0) | 100.00 (2/2) |
| `src/common/page-fetcher.ts` | 100.00 (21/21) | 100.00 (4/4) | 100.00 (6/6) | 100.00 (19/19) |
| `src/common/seoul-day.ts` | 100.00 (2/2) | — (0/0) | 100.00 (1/1) | 100.00 (2/2) |
| `src/common/settings.ts` | 100.00 (2/2) | — (0/0) | — (0/0) | 100.00 (2/2) |
| `src/demo-menus.ts` | 0.00 (0/12) | 0.00 (0/6) | 0.00 (0/1) | 0.00 (0/12) |
| `src/event/dto/collection-scheduled.dto.ts` | 100.00 (1/1) | — (0/0) | — (0/0) | 100.00 (1/1) |
| `src/event/dto/events-collected.dto.ts` | 100.00 (2/2) | — (0/0) | — (0/0) | 100.00 (2/2) |
| `src/event/dto/stored-event-posts.dto.ts` | 100.00 (1/1) | — (0/0) | — (0/0) | 100.00 (1/1) |
| `src/event/event-list-page.parser.ts` | 100.00 (16/16) | 93.75 (15/16) | 100.00 (2/2) | 100.00 (16/16) |
| `src/event/event-page.parser.ts` | 97.91 (47/48) | 93.54 (29/31) | 100.00 (12/12) | 97.91 (47/48) |
| `src/event/event-time.ts` | 98.33 (59/60) | 94.31 (83/88) | 100.00 (6/6) | 98.33 (59/60) |
| `src/event/event.collector.ts` | 100.00 (64/64) | 95.83 (23/24) | 100.00 (16/16) | 100.00 (60/60) |
| `src/event/event.module.ts` | 100.00 (2/2) | — (0/0) | — (0/0) | 100.00 (2/2) |
| `src/event/events-list.ts` | 100.00 (4/4) | — (0/0) | 100.00 (3/3) | 100.00 (4/4) |
| `src/event/extra-snu-list-page.parser.ts` | 90.90 (10/11) | 75.00 (6/8) | 100.00 (2/2) | 90.90 (10/11) |
| `src/event/extra-snu-list.ts` | 100.00 (6/6) | — (0/0) | 100.00 (3/3) | 100.00 (5/5) |
| `src/event/extra-snu-page.parser.ts` | 98.55 (68/69) | 92.30 (48/52) | 100.00 (19/19) | 98.46 (64/65) |
| `src/event/extra-snu.collector.ts` | 100.00 (86/86) | 94.11 (32/34) | 100.00 (19/19) | 100.00 (84/84) |
| `src/health/health.controller.ts` | 100.00 (9/9) | 100.00 (2/2) | 100.00 (4/4) | 100.00 (9/9) |
| `src/health/health.module.ts` | 100.00 (2/2) | — (0/0) | — (0/0) | 100.00 (2/2) |
| `src/main.ts` | 0.00 (0/5) | — (0/0) | 0.00 (0/1) | 0.00 (0/5) |
| `src/menu/dto/menus-collected.dto.ts` | 100.00 (2/2) | — (0/0) | — (0/0) | 100.00 (2/2) |
| `src/menu/menu-hours.ts` | 100.00 (22/22) | 100.00 (25/25) | 100.00 (6/6) | 100.00 (22/22) |
| `src/menu/menu-line.ts` | 100.00 (19/19) | 100.00 (20/20) | 100.00 (7/7) | 100.00 (19/19) |
| `src/menu/menu-page.parser.ts` | 100.00 (10/10) | 100.00 (4/4) | 100.00 (3/3) | 100.00 (9/9) |
| `src/menu/menu.collector.ts` | 100.00 (25/25) | 100.00 (2/2) | 100.00 (16/16) | 100.00 (20/20) |
| `src/menu/menu.module.ts` | 100.00 (2/2) | — (0/0) | — (0/0) | 100.00 (2/2) |
| `src/menu/saved-menus.ts` | 100.00 (22/22) | 50.00 (5/10) | 100.00 (9/9) | 100.00 (20/20) |
| `src/menu/veterinary-menu-page.parser.ts` | 100.00 (22/22) | 100.00 (9/9) | 100.00 (8/8) | 100.00 (22/22) |
| `src/shuttle/dto/shuttle-stops-collected.dto.ts` | — (0/0) | — (0/0) | — (0/0) | — (0/0) |
| `src/shuttle/dto/shuttle-vehicles-collected.dto.ts` | — (0/0) | — (0/0) | — (0/0) | — (0/0) |
| `src/shuttle/route-page.parser.ts` | 100.00 (19/19) | 100.00 (11/11) | 100.00 (4/4) | 100.00 (19/19) |
| `src/shuttle/shuttle.collector.ts` | 100.00 (20/20) | — (0/0) | 100.00 (8/8) | 100.00 (20/20) |
| `src/shuttle/shuttle.module.ts` | 100.00 (2/2) | — (0/0) | — (0/0) | 100.00 (2/2) |
| `src/shuttle/vehicle-positions.parser.ts` | 100.00 (12/12) | 100.00 (11/11) | 100.00 (5/5) | 100.00 (12/12) |

### 3.4 admin

54 files.

| File | Statements % | Branches % | Functions % | Lines % |
|---|---:|---:|---:|---:|
| `src/app/(signed-in)/actions.ts` | 88.88 (8/9) | 66.66 (4/6) | 100.00 (1/1) | 88.88 (8/9) |
| `src/app/(signed-in)/administrators/actions.ts` | 83.33 (20/24) | 56.25 (9/16) | 100.00 (4/4) | 81.81 (18/22) |
| `src/app/(signed-in)/administrators/administrator-list.tsx` | 100.00 (7/7) | 100.00 (9/9) | 100.00 (4/4) | 100.00 (7/7) |
| `src/app/(signed-in)/administrators/page.tsx` | 100.00 (3/3) | — (0/0) | 100.00 (2/2) | 100.00 (2/2) |
| `src/app/(signed-in)/administrators/register-form.tsx` | 100.00 (9/9) | 100.00 (7/7) | 100.00 (2/2) | 100.00 (9/9) |
| `src/app/(signed-in)/collection/page.tsx` | 100.00 (22/22) | 87.50 (28/32) | 100.00 (11/11) | 100.00 (22/22) |
| `src/app/(signed-in)/events/[id]/actions.ts` | 84.09 (37/44) | 66.66 (24/36) | 100.00 (10/10) | 82.50 (33/40) |
| `src/app/(signed-in)/events/[id]/event-form.tsx` | 100.00 (33/33) | 96.55 (28/29) | 100.00 (17/17) | 100.00 (29/29) |
| `src/app/(signed-in)/events/[id]/judgement-panel.tsx` | 96.77 (30/31) | 88.09 (37/42) | 100.00 (11/11) | 96.55 (28/29) |
| `src/app/(signed-in)/events/[id]/page.tsx` | 95.00 (19/20) | 80.64 (25/31) | 100.00 (7/7) | 94.73 (18/19) |
| `src/app/(signed-in)/events/[id]/sessions-panel.tsx` | 100.00 (16/16) | 87.50 (7/8) | 100.00 (9/9) | 100.00 (15/15) |
| `src/app/(signed-in)/events/event-fields.tsx` | 100.00 (28/28) | 94.73 (18/19) | 100.00 (16/16) | 100.00 (28/28) |
| `src/app/(signed-in)/events/fields.ts` | 100.00 (28/28) | 97.77 (44/45) | 100.00 (8/8) | 100.00 (28/28) |
| `src/app/(signed-in)/events/new/actions.ts` | 70.58 (12/17) | 52.63 (10/19) | 100.00 (3/3) | 70.58 (12/17) |
| `src/app/(signed-in)/events/new/new-event-form.tsx` | 100.00 (17/17) | 100.00 (7/7) | 100.00 (5/5) | 100.00 (16/16) |
| `src/app/(signed-in)/events/new/page.tsx` | 100.00 (3/3) | — (0/0) | 100.00 (2/2) | 100.00 (2/2) |
| `src/app/(signed-in)/events/position-map.tsx` | 0.00 (0/25) | 0.00 (0/12) | 0.00 (0/4) | 0.00 (0/25) |
| `src/app/(signed-in)/events/publication.tsx` | 100.00 (8/8) | 100.00 (4/4) | 100.00 (3/3) | 100.00 (7/7) |
| `src/app/(signed-in)/layout.tsx` | 100.00 (1/1) | — (0/0) | 100.00 (1/1) | 100.00 (1/1) |
| `src/app/(signed-in)/log-test/actions.ts` | 100.00 (11/11) | 70.00 (7/10) | 100.00 (2/2) | 100.00 (11/11) |
| `src/app/(signed-in)/log-test/log-test-buttons.tsx` | 100.00 (5/5) | 100.00 (5/5) | 100.00 (2/2) | 100.00 (5/5) |
| `src/app/(signed-in)/log-test/page.tsx` | 100.00 (3/3) | — (0/0) | 100.00 (2/2) | 100.00 (2/2) |
| `src/app/(signed-in)/page.tsx` | 100.00 (15/15) | 96.15 (25/26) | 100.00 (10/10) | 100.00 (15/15) |
| `src/app/(signed-in)/places/page.tsx` | 100.00 (3/3) | — (0/0) | 100.00 (2/2) | 100.00 (2/2) |
| `src/app/(signed-in)/places/places-map.tsx` | 0.00 (0/67) | 0.00 (0/22) | 0.00 (0/14) | 0.00 (0/66) |
| `src/app/(signed-in)/places/places-view.tsx` | 100.00 (29/29) | 86.66 (13/15) | 100.00 (17/17) | 100.00 (26/26) |
| `src/app/(signed-in)/queue/actions.ts` | 90.47 (19/21) | 55.55 (10/18) | 100.00 (5/5) | 89.47 (17/19) |
| `src/app/(signed-in)/queue/page.tsx` | 100.00 (4/4) | 100.00 (2/2) | 100.00 (3/3) | 100.00 (3/3) |
| `src/app/(signed-in)/queue/queued-session.tsx` | 100.00 (18/18) | 92.85 (13/14) | 100.00 (10/10) | 100.00 (17/17) |
| `src/app/(signed-in)/settings/actions.ts` | 92.85 (13/14) | 64.28 (9/14) | 100.00 (2/2) | 92.85 (13/14) |
| `src/app/(signed-in)/settings/page.tsx` | 100.00 (4/4) | — (0/0) | 100.00 (3/3) | 100.00 (4/4) |
| `src/app/(signed-in)/settings/setting-history.tsx` | 100.00 (2/2) | 100.00 (2/2) | 100.00 (2/2) | 100.00 (2/2) |
| `src/app/(signed-in)/settings/setting-row.tsx` | 94.28 (33/35) | 65.51 (19/29) | 94.11 (16/17) | 96.66 (29/30) |
| `src/app/(signed-in)/site-menu.tsx` | 80.00 (8/10) | 80.00 (8/10) | 66.66 (4/6) | 80.00 (8/10) |
| `src/app/(signed-in)/start-time.tsx` | 100.00 (2/2) | 100.00 (2/2) | 100.00 (1/1) | 100.00 (2/2) |
| `src/app/(signed-in)/users/[id]/actions.ts` | 93.75 (15/16) | 70.00 (7/10) | 100.00 (6/6) | 93.75 (15/16) |
| `src/app/(signed-in)/users/[id]/friendships.tsx` | 96.77 (30/31) | 100.00 (12/12) | 93.33 (14/15) | 96.15 (25/26) |
| `src/app/(signed-in)/users/[id]/page.tsx` | 71.42 (10/14) | 33.33 (3/9) | 100.00 (5/5) | 69.23 (9/13) |
| `src/app/(signed-in)/users/page.tsx` | 100.00 (3/3) | — (0/0) | 100.00 (2/2) | 100.00 (2/2) |
| `src/app/(signed-in)/users/user-list.tsx` | 100.00 (6/6) | 75.00 (3/4) | 100.00 (3/3) | 100.00 (6/6) |
| `src/app/(signed-in)/users/users-matching.ts` | 100.00 (5/5) | 100.00 (2/2) | 100.00 (4/4) | 100.00 (4/4) |
| `src/app/health/health-answer.ts` | 100.00 (7/7) | 100.00 (4/4) | 100.00 (3/3) | 100.00 (5/5) |
| `src/app/health/live/route.ts` | 0.00 (0/1) | — (0/0) | 0.00 (0/1) | 0.00 (0/1) |
| `src/app/health/ready/route.ts` | 0.00 (0/6) | 0.00 (0/2) | 0.00 (0/2) | 0.00 (0/6) |
| `src/app/layout.tsx` | 0.00 (0/2) | — (0/0) | 0.00 (0/1) | 0.00 (0/2) |
| `src/app/sign-in/actions.ts` | 88.23 (15/17) | 77.77 (14/18) | 100.00 (2/2) | 88.23 (15/17) |
| `src/app/sign-in/google-sign-in.tsx` | 72.00 (18/25) | 64.70 (11/17) | 85.71 (6/7) | 72.00 (18/25) |
| `src/app/sign-in/page.tsx` | 100.00 (2/2) | 100.00 (2/2) | 100.00 (1/1) | 100.00 (2/2) |
| `src/app/sign-in/site-path.ts` | 100.00 (5/5) | 100.00 (8/8) | 100.00 (1/1) | 100.00 (5/5) |
| `src/global-settings.ts` | — (0/0) | — (0/0) | — (0/0) | — (0/0) |
| `src/kakao-maps.ts` | 9.37 (3/32) | 33.33 (4/12) | 9.09 (1/11) | 9.37 (3/32) |
| `src/main-server.ts` | 70.00 (35/50) | 100.00 (17/17) | 51.61 (16/31) | 69.38 (34/49) |
| `src/seoul-time.ts` | 100.00 (7/7) | — (0/0) | 100.00 (4/4) | 100.00 (7/7) |
| `src/session.ts` | 95.45 (21/22) | 87.50 (7/8) | 100.00 (6/6) | 95.45 (21/22) |

### 3.5 mobile

1086 files.

| File | Statements % | Branches % | Functions % | Lines % |
|---|---:|---:|---:|---:|
| `src/api/assistant-types.ts` | 100.00 (15/15) | 100.00 (14/14) | 100.00 (5/5) | 100.00 (13/13) |
| `src/api/capabilities.ts` | 100.00 (2/2) | — (0/0) | — (0/0) | 100.00 (2/2) |
| `src/api/client.ts` | 98.14 (106/108) | 100.00 (2/2) | 98.09 (103/105) | 98.14 (106/108) |
| `src/api/constraint-types.ts` | — (0/0) | — (0/0) | — (0/0) | — (0/0) |
| `src/api/errors.ts` | 100.00 (7/7) | 100.00 (8/8) | 100.00 (2/2) | 100.00 (7/7) |
| `src/api/idempotency-key.ts` | 100.00 (6/6) | 50.00 (1/2) | 100.00 (2/2) | 100.00 (5/5) |
| `src/api/interest-types.ts` | — (0/0) | — (0/0) | — (0/0) | — (0/0) |
| `src/api/invitation-card-types.ts` | — (0/0) | — (0/0) | — (0/0) | — (0/0) |
| `src/api/kept-notifications-client.ts` | 100.00 (6/6) | 100.00 (2/2) | 100.00 (6/6) | 100.00 (6/6) |
| `src/api/late-types.ts` | — (0/0) | — (0/0) | — (0/0) | — (0/0) |
| `src/api/leave-quest-types.ts` | — (0/0) | — (0/0) | — (0/0) | — (0/0) |
| `src/api/left-out-types.ts` | — (0/0) | — (0/0) | — (0/0) | — (0/0) |
| `src/api/library-card-types.ts` | — (0/0) | — (0/0) | — (0/0) | — (0/0) |
| `src/api/lookup-types.ts` | — (0/0) | — (0/0) | — (0/0) | — (0/0) |
| `src/api/meet-plan-types.ts` | — (0/0) | — (0/0) | — (0/0) | — (0/0) |
| `src/api/mention-types.ts` | — (0/0) | — (0/0) | — (0/0) | — (0/0) |
| `src/api/menu-types.ts` | — (0/0) | — (0/0) | — (0/0) | — (0/0) |
| `src/api/mock/answer.ts` | 100.00 (11/11) | 100.00 (8/8) | 100.00 (3/3) | 100.00 (11/11) |
| `src/api/mock/assistant.ts` | 75.00 (93/124) | 69.62 (94/135) | 61.29 (19/31) | 75.89 (85/112) |
| `src/api/mock/changed-replies.ts` | 100.00 (2/2) | 100.00 (5/5) | 100.00 (1/1) | 100.00 (2/2) |
| `src/api/mock/client.ts` | 90.00 (135/150) | 60.52 (23/38) | 90.90 (100/110) | 89.43 (110/123) |
| `src/api/mock/data/better-plan.ts` | 100.00 (3/3) | — (0/0) | — (0/0) | 100.00 (3/3) |
| `src/api/mock/data/boards.ts` | 100.00 (17/17) | 70.00 (7/10) | 100.00 (7/7) | 100.00 (16/16) |
| `src/api/mock/data/cancel-quest.ts` | 66.66 (4/6) | 50.00 (4/8) | 100.00 (1/1) | 66.66 (4/6) |
| `src/api/mock/data/changed-plan-quest.ts` | 100.00 (3/3) | — (0/0) | — (0/0) | 100.00 (3/3) |
| `src/api/mock/data/crowded-meal.ts` | 100.00 (62/62) | 78.12 (25/32) | 100.00 (25/25) | 100.00 (56/56) |
| `src/api/mock/data/crowded-restaurants.ts` | 100.00 (3/3) | — (0/0) | — (0/0) | 100.00 (3/3) |
| `src/api/mock/data/day-lookup.ts` | 80.00 (4/5) | 50.00 (1/2) | 100.00 (1/1) | 80.00 (4/5) |
| `src/api/mock/data/events-answer.ts` | 75.00 (3/4) | 50.00 (1/2) | 100.00 (1/1) | 75.00 (3/4) |
| `src/api/mock/data/finding.ts` | 100.00 (2/2) | — (0/0) | — (0/0) | 100.00 (2/2) |
| `src/api/mock/data/frame.ts` | 100.00 (3/3) | — (0/0) | 100.00 (1/1) | 100.00 (3/3) |
| `src/api/mock/data/friend-lookup.ts` | 80.00 (4/5) | 50.00 (1/2) | 100.00 (1/1) | 80.00 (4/5) |
| `src/api/mock/data/friends.ts` | 100.00 (14/14) | 100.00 (10/10) | 100.00 (3/3) | 100.00 (14/14) |
| `src/api/mock/data/invitation-card.ts` | 100.00 (1/1) | — (0/0) | — (0/0) | 100.00 (1/1) |
| `src/api/mock/data/late-way.ts` | 100.00 (1/1) | — (0/0) | — (0/0) | 100.00 (1/1) |
| `src/api/mock/data/library.ts` | 100.00 (9/9) | 100.00 (1/1) | 100.00 (1/1) | 100.00 (9/9) |
| `src/api/mock/data/meal-answer-menus.ts` | 94.11 (16/17) | 50.00 (2/4) | 100.00 (7/7) | 93.75 (15/16) |
| `src/api/mock/data/meal-answer-plan-1.ts` | 100.00 (1/1) | — (0/0) | — (0/0) | 100.00 (1/1) |
| `src/api/mock/data/meal-answer-plan-2.ts` | 100.00 (1/1) | — (0/0) | — (0/0) | 100.00 (1/1) |
| `src/api/mock/data/meal-answer-plan-3.ts` | 100.00 (1/1) | — (0/0) | — (0/0) | 100.00 (1/1) |
| `src/api/mock/data/meal-answer-plan-4.ts` | 100.00 (1/1) | — (0/0) | — (0/0) | 100.00 (1/1) |
| `src/api/mock/data/meal-answer-plan-5.ts` | 100.00 (1/1) | — (0/0) | — (0/0) | 100.00 (1/1) |
| `src/api/mock/data/meal-answer.ts` | 100.00 (2/2) | — (0/0) | — (0/0) | 100.00 (2/2) |
| `src/api/mock/data/meal-answers.ts` | 85.71 (6/7) | 75.00 (3/4) | 100.00 (1/1) | 85.71 (6/7) |
| `src/api/mock/data/meal-price-answer.ts` | 73.80 (31/42) | 45.28 (24/53) | 100.00 (12/12) | 70.27 (26/37) |
| `src/api/mock/data/meet-answer.ts` | 80.00 (4/5) | 75.00 (3/4) | 100.00 (1/1) | 80.00 (4/5) |
| `src/api/mock/data/menu-answer.ts` | 100.00 (10/10) | 50.00 (1/2) | 100.00 (2/2) | 100.00 (9/9) |
| `src/api/mock/data/menu-lookup.ts` | 80.00 (4/5) | 50.00 (1/2) | 100.00 (1/1) | 80.00 (4/5) |
| `src/api/mock/data/menus.ts` | 100.00 (12/12) | 100.00 (5/5) | 100.00 (7/7) | 100.00 (12/12) |
| `src/api/mock/data/missing-inputs.ts` | 87.50 (7/8) | 75.00 (3/4) | 100.00 (2/2) | 87.50 (7/8) |
| `src/api/mock/data/new-quest-answer.ts` | 75.00 (3/4) | 50.00 (1/2) | 100.00 (1/1) | 75.00 (3/4) |
| `src/api/mock/data/no-plan-band.ts` | 75.00 (3/4) | 80.00 (4/5) | 100.00 (1/1) | 75.00 (3/4) |
| `src/api/mock/data/out-of-reach.ts` | 100.00 (22/22) | 86.36 (38/44) | 100.00 (7/7) | 100.00 (18/18) |
| `src/api/mock/data/party-change.ts` | 28.57 (2/7) | 25.00 (1/4) | 100.00 (1/1) | 28.57 (2/7) |
| `src/api/mock/data/past-quests.ts` | 100.00 (5/5) | — (0/0) | — (0/0) | 100.00 (5/5) |
| `src/api/mock/data/pick.ts` | 40.00 (4/10) | 44.44 (4/9) | 50.00 (1/2) | 40.00 (4/10) |
| `src/api/mock/data/places.ts` | 100.00 (2/2) | — (0/0) | 100.00 (1/1) | 100.00 (2/2) |
| `src/api/mock/data/plan-quest.ts` | 100.00 (3/3) | — (0/0) | — (0/0) | 100.00 (3/3) |
| `src/api/mock/data/quest-parts.ts` | 100.00 (3/3) | — (0/0) | 100.00 (1/1) | 100.00 (3/3) |
| `src/api/mock/data/quests-answer.ts` | 75.00 (3/4) | 50.00 (1/2) | 100.00 (1/1) | 75.00 (3/4) |
| `src/api/mock/data/quests.ts` | 100.00 (12/12) | — (0/0) | 100.00 (2/2) | 100.00 (12/12) |
| `src/api/mock/data/refusals.ts` | 90.00 (9/10) | 88.88 (8/9) | 100.00 (3/3) | 90.00 (9/10) |
| `src/api/mock/data/room-parts.ts` | 100.00 (1/1) | — (0/0) | — (0/0) | 100.00 (1/1) |
| `src/api/mock/data/several-answers.ts` | 95.23 (20/21) | 89.28 (25/28) | 100.00 (4/4) | 94.73 (18/19) |
| `src/api/mock/data/shuttle.ts` | 85.71 (6/7) | 50.00 (1/2) | 100.00 (1/1) | 85.71 (6/7) |
| `src/api/mock/data/skipped-classes.ts` | 90.62 (29/32) | 37.50 (6/16) | 100.00 (10/10) | 88.88 (24/27) |
| `src/api/mock/data/steps-answer.ts` | 88.23 (15/17) | 66.66 (8/12) | 100.00 (4/4) | 86.66 (13/15) |
| `src/api/mock/data/study-group-answers.ts` | 91.66 (11/12) | 91.66 (11/12) | 100.00 (3/3) | 91.66 (11/12) |
| `src/api/mock/data/study-lookup.ts` | 90.00 (9/10) | 83.33 (5/6) | 100.00 (4/4) | 88.88 (8/9) |
| `src/api/mock/data/study-plan-answer.ts` | 95.00 (19/20) | 66.66 (8/12) | 100.00 (9/9) | 94.11 (16/17) |
| `src/api/mock/data/study-spaces.ts` | 100.00 (7/7) | — (0/0) | 100.00 (2/2) | 100.00 (7/7) |
| `src/api/mock/data/taken-alone-meal.ts` | 100.00 (6/6) | 100.00 (5/5) | 100.00 (2/2) | 100.00 (5/5) |
| `src/api/mock/data/taken-alone.ts` | 100.00 (4/4) | 50.00 (1/2) | 100.00 (1/1) | 100.00 (4/4) |
| `src/api/mock/data/tap-lookups.ts` | 85.71 (6/7) | 50.00 (1/2) | 100.00 (2/2) | 85.71 (6/7) |
| `src/api/mock/data/timetable.ts` | 100.00 (1/1) | — (0/0) | — (0/0) | 100.00 (1/1) |
| `src/api/mock/data/tutorial-lookup.ts` | 80.00 (4/5) | 50.00 (1/2) | 100.00 (1/1) | 80.00 (4/5) |
| `src/api/mock/data/tutorial-quests-first.ts` | 100.00 (1/1) | — (0/0) | — (0/0) | 100.00 (1/1) |
| `src/api/mock/data/tutorial-quests-last.ts` | 100.00 (1/1) | — (0/0) | — (0/0) | 100.00 (1/1) |
| `src/api/mock/data/tutorial.ts` | 88.88 (8/9) | 62.50 (5/8) | 100.00 (2/2) | 88.88 (8/9) |
| `src/api/mock/data/unmet-plans.ts` | 85.71 (6/7) | 75.00 (3/4) | 100.00 (1/1) | 85.71 (6/7) |
| `src/api/mock/data/unnamed-company.ts` | 100.00 (4/4) | 100.00 (2/2) | 100.00 (1/1) | 100.00 (4/4) |
| `src/api/mock/data/waiting.ts` | 100.00 (5/5) | — (0/0) | 100.00 (2/2) | 100.00 (4/4) |
| `src/api/mock/data/way-lookup.ts` | 80.00 (4/5) | 50.00 (1/2) | 100.00 (1/1) | 80.00 (4/5) |
| `src/api/mock/data/way-lookups.ts` | 86.66 (13/15) | 80.00 (8/10) | 100.00 (3/3) | 86.66 (13/15) |
| `src/api/mock/friends-made.ts` | 100.00 (10/10) | 100.00 (4/4) | 100.00 (5/5) | 100.00 (8/8) |
| `src/api/mock/friendships.ts` | 89.47 (119/133) | 69.23 (45/65) | 96.61 (57/59) | 88.59 (101/114) |
| `src/api/mock/global-events.ts` | 56.25 (9/16) | 0.00 (0/4) | 57.14 (4/7) | 57.14 (8/14) |
| `src/api/mock/interests.ts` | 92.50 (37/40) | 100.00 (10/10) | 84.21 (16/19) | 100.00 (32/32) |
| `src/api/mock/invitation-card.ts` | 100.00 (1/1) | — (0/0) | 100.00 (1/1) | 100.00 (1/1) |
| `src/api/mock/library-replies.ts` | 87.50 (42/48) | 73.52 (25/34) | 100.00 (10/10) | 86.36 (38/44) |
| `src/api/mock/library-transport.ts` | 13.04 (3/23) | 0.00 (0/14) | 9.09 (1/11) | 13.63 (3/22) |
| `src/api/mock/meal-set.ts` | 100.00 (28/28) | 73.33 (22/30) | 100.00 (12/12) | 100.00 (26/26) |
| `src/api/mock/other-friends.ts` | 100.00 (50/50) | 90.00 (27/30) | 100.00 (27/27) | 100.00 (36/36) |
| `src/api/mock/party.ts` | 30.00 (18/60) | 31.57 (12/38) | 40.00 (14/35) | 30.00 (15/50) |
| `src/api/mock/plan-quest.ts` | 85.71 (42/49) | 90.90 (20/22) | 80.00 (16/20) | 90.47 (38/42) |
| `src/api/mock/private-zones.ts` | 100.00 (51/51) | 92.85 (26/28) | 100.00 (20/20) | 100.00 (43/43) |
| `src/api/mock/room-requests.ts` | 5.88 (3/51) | 0.00 (0/41) | 4.54 (1/22) | 6.00 (3/50) |
| `src/api/mock/room.ts` | 50.84 (30/59) | 50.00 (14/28) | 40.00 (16/40) | 51.02 (25/49) |
| `src/api/mock/row-four-copies.ts` | 100.00 (6/6) | 100.00 (4/4) | 100.00 (4/4) | 100.00 (5/5) |
| `src/api/mock/seat-stays.ts` | 20.00 (2/10) | 0.00 (0/2) | 0.00 (0/4) | 25.00 (2/8) |
| `src/api/mock/timetable.ts` | 92.45 (49/53) | 80.00 (20/25) | 100.00 (26/26) | 90.47 (38/42) |
| `src/api/mock/tutorial.ts` | 100.00 (28/28) | 100.00 (15/15) | 100.00 (12/12) | 100.00 (28/28) |
| `src/api/mock/walking-route.ts` | 100.00 (21/21) | 100.00 (4/4) | 100.00 (4/4) | 100.00 (21/21) |
| `src/api/party-change-types.ts` | — (0/0) | — (0/0) | — (0/0) | — (0/0) |
| `src/api/party-types.ts` | — (0/0) | — (0/0) | — (0/0) | — (0/0) |
| `src/api/pick-types.ts` | — (0/0) | — (0/0) | — (0/0) | — (0/0) |
| `src/api/plan-asks.ts` | 100.00 (8/8) | 100.00 (2/2) | 100.00 (3/3) | 100.00 (8/8) |
| `src/api/plan-part-types.ts` | — (0/0) | — (0/0) | — (0/0) | — (0/0) |
| `src/api/plan-quest-types.ts` | — (0/0) | — (0/0) | — (0/0) | — (0/0) |
| `src/api/private-zone-outline.ts` | 100.00 (44/44) | 85.00 (17/20) | 100.00 (12/12) | 100.00 (40/40) |
| `src/api/private-zone-types.ts` | — (0/0) | — (0/0) | — (0/0) | — (0/0) |
| `src/api/queries.ts` | 100.00 (94/94) | 75.00 (3/4) | 100.00 (42/42) | 100.00 (79/79) |
| `src/api/query-client.ts` | 100.00 (3/3) | 100.00 (5/5) | 100.00 (2/2) | 100.00 (3/3) |
| `src/api/quest-parts-types.ts` | — (0/0) | — (0/0) | — (0/0) | — (0/0) |
| `src/api/quest-parts/build.ts` | — (0/0) | — (0/0) | — (0/0) | — (0/0) |
| `src/api/quest-parts/faces.ts` | 100.00 (15/15) | 90.00 (9/10) | 100.00 (8/8) | 100.00 (13/13) |
| `src/api/quest-parts/notes.ts` | 100.00 (1/1) | 100.00 (2/2) | 100.00 (1/1) | 100.00 (1/1) |
| `src/api/quest-parts/official.ts` | 100.00 (7/7) | 100.00 (2/2) | 100.00 (3/3) | 100.00 (6/6) |
| `src/api/quest-parts/past-quests.ts` | 100.00 (5/5) | 80.00 (4/5) | 100.00 (3/3) | 100.00 (4/4) |
| `src/api/quest-parts/seekers.ts` | 100.00 (7/7) | 100.00 (2/2) | 100.00 (3/3) | 100.00 (6/6) |
| `src/api/quest-parts/stable-pick.ts` | 87.50 (7/8) | 50.00 (2/4) | 100.00 (2/2) | 87.50 (7/8) |
| `src/api/quest-parts/with-parts.ts` | 100.00 (29/29) | 100.00 (2/2) | 100.00 (27/27) | 100.00 (23/23) |
| `src/api/recruiting-plan-types.ts` | — (0/0) | — (0/0) | — (0/0) | — (0/0) |
| `src/api/refusal-types.ts` | 100.00 (2/2) | — (0/0) | — (0/0) | 100.00 (2/2) |
| `src/api/relax-types.ts` | — (0/0) | — (0/0) | — (0/0) | — (0/0) |
| `src/api/reply-offer-types.ts` | — (0/0) | — (0/0) | — (0/0) | — (0/0) |
| `src/api/reply-step-types.ts` | — (0/0) | — (0/0) | — (0/0) | — (0/0) |
| `src/api/request-context-types.ts` | — (0/0) | — (0/0) | — (0/0) | — (0/0) |
| `src/api/room-requests.ts` | 98.07 (51/52) | 97.72 (43/44) | 97.43 (38/39) | 98.07 (51/52) |
| `src/api/room-types.ts` | — (0/0) | — (0/0) | — (0/0) | — (0/0) |
| `src/api/scene-roles.ts` | — (0/0) | — (0/0) | — (0/0) | — (0/0) |
| `src/api/screen-data.ts` | 100.00 (9/9) | 100.00 (2/2) | 100.00 (7/7) | 100.00 (6/6) |
| `src/api/seat-stay-types.ts` | — (0/0) | — (0/0) | — (0/0) | — (0/0) |
| `src/api/sent-proposal.ts` | 100.00 (5/5) | 83.33 (5/6) | 100.00 (1/1) | 100.00 (5/5) |
| `src/api/server/answers.ts` | 100.00 (67/67) | 100.00 (110/110) | 100.00 (44/44) | 100.00 (64/64) |
| `src/api/server/assistant-client.ts` | 100.00 (59/59) | 100.00 (105/105) | 100.00 (24/24) | 100.00 (58/58) |
| `src/api/server/chip-answers.ts` | 100.00 (7/7) | 100.00 (5/5) | 100.00 (3/3) | 100.00 (7/7) |
| `src/api/server/client.ts` | 96.42 (54/56) | 83.33 (5/6) | 95.74 (45/47) | 96.36 (53/55) |
| `src/api/server/event-client.ts` | 100.00 (5/5) | 100.00 (11/11) | 100.00 (4/4) | 100.00 (5/5) |
| `src/api/server/http.ts` | 97.75 (87/89) | 95.38 (62/65) | 100.00 (19/19) | 97.75 (87/89) |
| `src/api/server/interest-client.ts` | 93.33 (14/15) | 90.00 (9/10) | 100.00 (10/10) | 92.30 (12/13) |
| `src/api/server/invitation-card-client.ts` | 100.00 (18/18) | 97.36 (37/38) | 100.00 (10/10) | 100.00 (18/18) |
| `src/api/server/kept-answers.ts` | 100.00 (7/7) | 100.00 (19/19) | 100.00 (5/5) | 100.00 (7/7) |
| `src/api/server/late-client.ts` | 100.00 (4/4) | 100.00 (2/2) | 100.00 (2/2) | 100.00 (4/4) |
| `src/api/server/library-card-answers.ts` | 100.00 (26/26) | 97.59 (81/83) | 100.00 (15/15) | 100.00 (25/25) |
| `src/api/server/lookup-answers.ts` | 100.00 (24/24) | 92.98 (53/57) | 100.00 (9/9) | 100.00 (24/24) |
| `src/api/server/menu-answers.ts` | 100.00 (8/8) | 100.00 (16/16) | 100.00 (3/3) | 100.00 (8/8) |
| `src/api/server/missing-input-answers.ts` | 100.00 (7/7) | 100.00 (10/10) | 100.00 (4/4) | 100.00 (7/7) |
| `src/api/server/party-client.ts` | 100.00 (18/18) | 93.33 (14/15) | 100.00 (16/16) | 100.00 (17/17) |
| `src/api/server/place-answers.ts` | 100.00 (5/5) | 100.00 (8/8) | 100.00 (4/4) | 100.00 (5/5) |
| `src/api/server/plan-answers.ts` | 100.00 (49/49) | 98.41 (124/126) | 100.00 (33/33) | 100.00 (47/47) |
| `src/api/server/plan-inputs.ts` | 97.22 (35/36) | 98.46 (64/65) | 95.23 (20/21) | 100.00 (33/33) |
| `src/api/server/plan-menu-answers.ts` | 100.00 (7/7) | 100.00 (12/12) | 100.00 (3/3) | 100.00 (6/6) |
| `src/api/server/plan-quest-client.ts` | 100.00 (15/15) | 100.00 (19/19) | 100.00 (10/10) | 100.00 (15/15) |
| `src/api/server/position-answers.ts` | 100.00 (5/5) | 100.00 (11/11) | 100.00 (2/2) | 100.00 (4/4) |
| `src/api/server/private-zone-client.ts` | 100.00 (7/7) | 100.00 (2/2) | 100.00 (6/6) | 100.00 (7/7) |
| `src/api/server/quest-answers.ts` | 100.00 (9/9) | 97.67 (42/43) | 100.00 (5/5) | 100.00 (9/9) |
| `src/api/server/refusal-answers.ts` | 100.00 (6/6) | 100.00 (11/11) | 100.00 (2/2) | 100.00 (6/6) |
| `src/api/server/relax-answers.ts` | 87.50 (7/8) | 90.00 (9/10) | 100.00 (3/3) | 87.50 (7/8) |
| `src/api/server/room-client.ts` | 89.65 (26/29) | 100.00 (9/9) | 88.46 (23/26) | 89.65 (26/29) |
| `src/api/server/seat-stay-client.ts` | 100.00 (4/4) | 66.66 (2/3) | 100.00 (2/2) | 100.00 (4/4) |
| `src/api/server/shuttle-answers.ts` | 100.00 (4/4) | 100.00 (8/8) | 100.00 (3/3) | 100.00 (4/4) |
| `src/api/server/step-answers.ts` | 100.00 (9/9) | 100.00 (19/19) | 100.00 (3/3) | 100.00 (9/9) |
| `src/api/server/study-answers.ts` | 100.00 (9/9) | 100.00 (16/16) | 100.00 (6/6) | 100.00 (8/8) |
| `src/api/server/study-plan-answers.ts` | 100.00 (13/13) | 100.00 (40/40) | 100.00 (6/6) | 100.00 (13/13) |
| `src/api/server/timetable-reading-client.ts` | 100.00 (24/24) | 96.87 (31/32) | 100.00 (13/13) | 100.00 (23/23) |
| `src/api/server/tutorial-client.ts` | 100.00 (22/22) | 100.00 (26/26) | 100.00 (13/13) | 100.00 (22/22) |
| `src/api/server/tutorial-guide-answers.ts` | 95.65 (22/23) | 100.00 (43/43) | 93.75 (15/16) | 95.45 (21/22) |
| `src/api/server/waiting-answers.ts` | 100.00 (23/23) | 100.00 (40/40) | 100.00 (12/12) | 100.00 (23/23) |
| `src/api/servers.ts` | 100.00 (4/4) | 100.00 (5/5) | 100.00 (4/4) | 100.00 (4/4) |
| `src/api/shuttle-types.ts` | — (0/0) | — (0/0) | — (0/0) | — (0/0) |
| `src/api/study-plan-types.ts` | — (0/0) | — (0/0) | — (0/0) | — (0/0) |
| `src/api/study-types.ts` | — (0/0) | — (0/0) | — (0/0) | — (0/0) |
| `src/api/time-band-types.ts` | — (0/0) | — (0/0) | — (0/0) | — (0/0) |
| `src/api/timetable-reading-types.ts` | — (0/0) | — (0/0) | — (0/0) | — (0/0) |
| `src/api/tutorial-types.ts` | — (0/0) | — (0/0) | — (0/0) | — (0/0) |
| `src/api/types.ts` | — (0/0) | — (0/0) | — (0/0) | — (0/0) |
| `src/api/waiting-types.ts` | — (0/0) | — (0/0) | — (0/0) | — (0/0) |
| `src/api/walking-route-types.ts` | — (0/0) | — (0/0) | — (0/0) | — (0/0) |
| `src/app-providers.tsx` | 100.00 (3/3) | — (0/0) | 100.00 (1/1) | 100.00 (3/3) |
| `src/app/(signed-in)/(tabs)/_layout.tsx` | 100.00 (4/4) | 100.00 (2/2) | 100.00 (4/4) | 100.00 (4/4) |
| `src/app/(signed-in)/(tabs)/events.tsx` | 100.00 (4/4) | — (0/0) | 100.00 (2/2) | 100.00 (4/4) |
| `src/app/(signed-in)/(tabs)/main.tsx` | 100.00 (1/1) | — (0/0) | 100.00 (1/1) | 100.00 (1/1) |
| `src/app/(signed-in)/(tabs)/me.tsx` | 100.00 (3/3) | — (0/0) | 100.00 (2/2) | 100.00 (3/3) |
| `src/app/(signed-in)/(tabs)/party.tsx` | 100.00 (4/4) | 100.00 (5/5) | 100.00 (3/3) | 100.00 (4/4) |
| `src/app/(signed-in)/(tabs)/today.tsx` | 100.00 (1/1) | — (0/0) | 100.00 (1/1) | 100.00 (1/1) |
| `src/app/(signed-in)/_layout.tsx` | 100.00 (37/37) | 96.42 (27/28) | 100.00 (10/10) | 100.00 (37/37) |
| `src/app/(signed-in)/invite/[token].tsx` | 100.00 (2/2) | — (0/0) | 100.00 (1/1) | 100.00 (2/2) |
| `src/app/(signed-in)/map-sources.tsx` | 100.00 (1/1) | — (0/0) | 100.00 (1/1) | 100.00 (1/1) |
| `src/app/(signed-in)/me/friends/add.tsx` | 100.00 (1/1) | — (0/0) | 100.00 (1/1) | 100.00 (1/1) |
| `src/app/(signed-in)/me/friends/index.tsx` | 100.00 (1/1) | — (0/0) | 100.00 (1/1) | 100.00 (1/1) |
| `src/app/(signed-in)/me/friends/requests.tsx` | 100.00 (1/1) | — (0/0) | 100.00 (1/1) | 100.00 (1/1) |
| `src/app/(signed-in)/me/interests.tsx` | 100.00 (1/1) | — (0/0) | 100.00 (1/1) | 100.00 (1/1) |
| `src/app/(signed-in)/me/location-sharing.tsx` | 100.00 (1/1) | — (0/0) | 100.00 (1/1) | 100.00 (1/1) |
| `src/app/(signed-in)/me/private-zones.tsx` | 100.00 (1/1) | — (0/0) | 100.00 (1/1) | 100.00 (1/1) |
| `src/app/(signed-in)/me/timetable/class.tsx` | 100.00 (2/2) | 100.00 (2/2) | 100.00 (1/1) | 100.00 (2/2) |
| `src/app/(signed-in)/me/timetable/index.tsx` | 100.00 (1/1) | — (0/0) | 100.00 (1/1) | 100.00 (1/1) |
| `src/app/(signed-in)/menus.tsx` | 100.00 (1/1) | — (0/0) | 100.00 (1/1) | 100.00 (1/1) |
| `src/app/(signed-in)/notifications.tsx` | 100.00 (1/1) | — (0/0) | 100.00 (1/1) | 100.00 (1/1) |
| `src/app/(signed-in)/party-form.tsx` | 100.00 (2/2) | 100.00 (6/6) | 100.00 (1/1) | 100.00 (2/2) |
| `src/app/(signed-in)/place-map.tsx` | 100.00 (1/1) | — (0/0) | 100.00 (1/1) | 100.00 (1/1) |
| `src/app/(signed-in)/post/[questId].tsx` | 100.00 (2/2) | — (0/0) | 100.00 (1/1) | 100.00 (2/2) |
| `src/app/(signed-in)/profile-edit.tsx` | 100.00 (1/1) | — (0/0) | 100.00 (1/1) | 100.00 (1/1) |
| `src/app/(signed-in)/quests.tsx` | 100.00 (1/1) | — (0/0) | 100.00 (1/1) | 100.00 (1/1) |
| `src/app/(signed-in)/room/[questId].tsx` | 100.00 (2/2) | — (0/0) | 100.00 (1/1) | 100.00 (2/2) |
| `src/app/+native-intent.ts` | 100.00 (10/10) | 100.00 (12/12) | 100.00 (2/2) | 100.00 (10/10) |
| `src/app/_layout.tsx` | 0.00 (0/10) | 0.00 (0/6) | 0.00 (0/2) | 0.00 (0/10) |
| `src/app/catalogue.tsx` | 75.00 (3/4) | 50.00 (1/2) | 100.00 (1/1) | 75.00 (3/4) |
| `src/app/consent.tsx` | 100.00 (1/1) | 100.00 (2/2) | 100.00 (1/1) | 100.00 (1/1) |
| `src/app/index.tsx` | 100.00 (2/2) | — (0/0) | 100.00 (1/1) | 100.00 (2/2) |
| `src/app/legal/[document].tsx` | 100.00 (2/2) | 100.00 (2/2) | 100.00 (1/1) | 100.00 (2/2) |
| `src/app/map-check.tsx` | 66.66 (2/3) | 50.00 (1/2) | 100.00 (1/1) | 66.66 (2/3) |
| `src/app/onboarding.tsx` | 100.00 (1/1) | 100.00 (2/2) | 100.00 (1/1) | 100.00 (1/1) |
| `src/app/push-check.tsx` | 0.00 (0/3) | 0.00 (0/2) | 0.00 (0/1) | 0.00 (0/3) |
| `src/app/sign-in.tsx` | 100.00 (1/1) | 100.00 (2/2) | 100.00 (1/1) | 100.00 (1/1) |
| `src/auth/google.ts` | 96.15 (25/26) | 94.28 (33/35) | 100.00 (7/7) | 96.15 (25/26) |
| `src/auth/google.web.ts` | 0.00 (0/3) | — (0/0) | 0.00 (0/3) | 0.00 (0/3) |
| `src/auth/id-token.ts` | 96.96 (32/33) | 94.11 (16/17) | 100.00 (7/7) | 96.87 (31/32) |
| `src/auth/sign-in.ts` | 98.24 (56/57) | 90.24 (37/41) | 100.00 (10/10) | 98.24 (56/57) |
| `src/auth/tokens.ts` | 93.75 (15/16) | 100.00 (8/8) | 100.00 (5/5) | 93.75 (15/16) |
| `src/catalogue/basics.tsx` | 76.19 (16/21) | — (0/0) | 68.75 (11/16) | 84.21 (16/19) |
| `src/catalogue/composites.tsx` | 85.18 (23/27) | 0.00 (0/4) | 84.61 (11/13) | 85.18 (23/27) |
| `src/catalogue/glass.tsx` | 100.00 (4/4) | — (0/0) | 100.00 (2/2) | 100.00 (4/4) |
| `src/catalogue/layout.tsx` | 100.00 (3/3) | 100.00 (2/2) | 100.00 (2/2) | 100.00 (3/3) |
| `src/catalogue/screens.tsx` | 92.30 (24/26) | — (0/0) | 83.33 (10/12) | 92.30 (24/26) |
| `src/clock.ts` | 100.00 (2/2) | 100.00 (2/2) | 100.00 (2/2) | 100.00 (2/2) |
| `src/consent/choices.ts` | 85.71 (12/14) | 100.00 (7/7) | 71.42 (5/7) | 91.66 (11/12) |
| `src/consent/kept-consent.ts` | 95.65 (22/23) | 85.71 (6/7) | 88.88 (8/9) | 95.65 (22/23) |
| `src/design-system/app-bar.tsx` | 100.00 (10/10) | 100.00 (31/31) | 100.00 (3/3) | 100.00 (10/10) |
| `src/design-system/asking-halo.tsx` | 100.00 (21/21) | 100.00 (4/4) | 100.00 (4/4) | 100.00 (21/21) |
| `src/design-system/autofill.ts` | 100.00 (1/1) | — (0/0) | — (0/0) | 100.00 (1/1) |
| `src/design-system/avatar.tsx` | 92.85 (13/14) | 92.30 (12/13) | 100.00 (3/3) | 92.85 (13/14) |
| `src/design-system/badge.tsx` | 100.00 (5/5) | 100.00 (11/11) | 100.00 (1/1) | 100.00 (5/5) |
| `src/design-system/bottom-nav.tsx` | 100.00 (22/22) | 100.00 (40/40) | 100.00 (11/11) | 100.00 (22/22) |
| `src/design-system/bottom-sheet.tsx` | 100.00 (55/55) | 97.29 (36/37) | 100.00 (17/17) | 100.00 (52/52) |
| `src/design-system/button-row.tsx` | 100.00 (43/43) | 97.50 (78/80) | 100.00 (18/18) | 100.00 (38/38) |
| `src/design-system/button.tsx` | 100.00 (12/12) | 97.82 (45/46) | 100.00 (3/3) | 100.00 (12/12) |
| `src/design-system/card.ts` | 100.00 (1/1) | — (0/0) | — (0/0) | 100.00 (1/1) |
| `src/design-system/chat-input.tsx` | 100.00 (22/22) | 100.00 (19/19) | 100.00 (10/10) | 100.00 (22/22) |
| `src/design-system/chip-row.tsx` | 100.00 (25/25) | 100.00 (16/16) | 100.00 (13/13) | 100.00 (21/21) |
| `src/design-system/chip.tsx` | 100.00 (12/12) | 100.00 (22/22) | 100.00 (3/3) | 100.00 (12/12) |
| `src/design-system/choice-grid.tsx` | 100.00 (42/42) | 97.05 (33/34) | 100.00 (21/21) | 100.00 (41/41) |
| `src/design-system/day-tile.tsx` | 100.00 (5/5) | 100.00 (8/8) | 100.00 (1/1) | 100.00 (5/5) |
| `src/design-system/dialog.tsx` | 100.00 (4/4) | 100.00 (15/15) | 100.00 (1/1) | 100.00 (4/4) |
| `src/design-system/event-card.tsx` | 100.00 (7/7) | 100.00 (17/17) | 100.00 (5/5) | 100.00 (7/7) |
| `src/design-system/floating-action.tsx` | 100.00 (9/9) | 100.00 (4/4) | 100.00 (3/3) | 100.00 (9/9) |
| `src/design-system/footer-floor.tsx` | 96.77 (30/31) | 89.28 (25/28) | 100.00 (12/12) | 96.77 (30/31) |
| `src/design-system/full-screen-panel.tsx` | 96.96 (32/33) | 96.29 (26/27) | 100.00 (9/9) | 96.96 (32/33) |
| `src/design-system/glass.tsx` | 100.00 (10/10) | 100.00 (9/9) | 100.00 (3/3) | 100.00 (10/10) |
| `src/design-system/icon.tsx` | 95.00 (19/20) | 84.21 (16/19) | 100.00 (7/7) | 94.73 (18/19) |
| `src/design-system/index.ts` | — (0/0) | — (0/0) | — (0/0) | — (0/0) |
| `src/design-system/info-line.tsx` | 100.00 (8/8) | 100.00 (25/25) | 100.00 (2/2) | 100.00 (8/8) |
| `src/design-system/input-box.tsx` | 100.00 (52/52) | 90.36 (75/83) | 100.00 (16/16) | 100.00 (50/50) |
| `src/design-system/input-caret.tsx` | 93.33 (28/30) | 92.85 (13/14) | 86.66 (13/15) | 96.42 (27/28) |
| `src/design-system/insets.ts` | 100.00 (2/2) | 100.00 (2/2) | 100.00 (1/1) | 100.00 (2/2) |
| `src/design-system/length.ts` | 100.00 (3/3) | 100.00 (2/2) | 100.00 (2/2) | 100.00 (3/3) |
| `src/design-system/list-row.tsx` | 100.00 (19/19) | 97.22 (35/36) | 100.00 (8/8) | 100.00 (19/19) |
| `src/design-system/map-answer-box.ts` | 100.00 (60/60) | 98.57 (69/70) | 100.00 (11/11) | 100.00 (60/60) |
| `src/design-system/map-answer-face.tsx` | 100.00 (1/1) | — (0/0) | 100.00 (1/1) | 100.00 (1/1) |
| `src/design-system/map-answer-label.tsx` | 100.00 (31/31) | 98.96 (96/97) | 100.00 (7/7) | 100.00 (31/31) |
| `src/design-system/map-answer.tsx` | 100.00 (32/32) | 98.36 (60/61) | 100.00 (7/7) | 100.00 (32/32) |
| `src/design-system/map-face-pill.tsx` | 100.00 (7/7) | 85.71 (12/14) | 100.00 (4/4) | 100.00 (6/6) |
| `src/design-system/map-group-pin.tsx` | 85.71 (24/28) | 86.48 (32/37) | 81.81 (9/11) | 85.18 (23/27) |
| `src/design-system/map-kinds.ts` | 100.00 (2/2) | — (0/0) | 100.00 (1/1) | 100.00 (2/2) |
| `src/design-system/map-mark-badges.tsx` | 100.00 (8/8) | 100.00 (16/16) | 100.00 (4/4) | 100.00 (8/8) |
| `src/design-system/map-mark.tsx` | 100.00 (29/29) | 95.52 (64/67) | 100.00 (6/6) | 100.00 (29/29) |
| `src/design-system/map-person.tsx` | 100.00 (4/4) | 100.00 (18/18) | 100.00 (1/1) | 100.00 (4/4) |
| `src/design-system/map-pin.tsx` | 100.00 (23/23) | 91.42 (32/35) | 100.00 (5/5) | 100.00 (23/23) |
| `src/design-system/map-service-pin.tsx` | 100.00 (2/2) | 100.00 (25/25) | 100.00 (2/2) | 100.00 (2/2) |
| `src/design-system/map-study-cluster.tsx` | 100.00 (5/5) | 66.66 (2/3) | 100.00 (1/1) | 100.00 (5/5) |
| `src/design-system/map-tag.tsx` | 100.00 (23/23) | 100.00 (61/61) | 100.00 (6/6) | 100.00 (23/23) |
| `src/design-system/overlay.tsx` | 100.00 (19/19) | 100.00 (4/4) | 100.00 (8/8) | 100.00 (19/19) |
| `src/design-system/quest-round.tsx` | 100.00 (7/7) | 100.00 (7/7) | 100.00 (1/1) | 100.00 (7/7) |
| `src/design-system/round-number.tsx` | 100.00 (2/2) | 100.00 (2/2) | 100.00 (2/2) | 100.00 (2/2) |
| `src/design-system/scaled-text.tsx` | 100.00 (9/9) | 100.00 (8/8) | 100.00 (3/3) | 100.00 (9/9) |
| `src/design-system/search-field.tsx` | 100.00 (5/5) | 100.00 (15/15) | 100.00 (2/2) | 100.00 (5/5) |
| `src/design-system/see-through.ts` | 100.00 (3/3) | — (0/0) | 100.00 (2/2) | 100.00 (2/2) |
| `src/design-system/segmented-tabs.tsx` | 100.00 (7/7) | 100.00 (13/13) | 100.00 (3/3) | 100.00 (7/7) |
| `src/design-system/sheet-pull.ts` | 98.18 (54/55) | 90.00 (27/30) | 100.00 (19/19) | 98.11 (52/53) |
| `src/design-system/sheet-scroll.tsx` | 100.00 (23/23) | 90.00 (9/10) | 100.00 (9/9) | 100.00 (23/23) |
| `src/design-system/side-panel.tsx` | 100.00 (7/7) | 100.00 (7/7) | 100.00 (1/1) | 100.00 (7/7) |
| `src/design-system/states.tsx` | 100.00 (4/4) | 100.00 (6/6) | 100.00 (3/3) | 100.00 (4/4) |
| `src/design-system/step-round.tsx` | 100.00 (5/5) | 0.00 (0/1) | 100.00 (1/1) | 100.00 (5/5) |
| `src/design-system/surface-behind.tsx` | 100.00 (1/1) | — (0/0) | — (0/0) | 100.00 (1/1) |
| `src/design-system/switch.tsx` | 100.00 (3/3) | 100.00 (3/3) | 100.00 (2/2) | 100.00 (3/3) |
| `src/design-system/text-entry.tsx` | 100.00 (13/13) | 100.00 (8/8) | 100.00 (3/3) | 100.00 (13/13) |
| `src/design-system/text-field.tsx` | 85.71 (6/7) | 92.30 (12/13) | 100.00 (3/3) | 85.71 (6/7) |
| `src/design-system/toast.tsx` | 98.55 (68/69) | 94.87 (37/39) | 100.00 (26/26) | 98.41 (62/63) |
| `src/design-system/tokens.ts` | 100.00 (26/26) | — (0/0) | — (0/0) | 100.00 (26/26) |
| `src/design-system/trailing.tsx` | 100.00 (2/2) | — (0/0) | 100.00 (1/1) | 100.00 (2/2) |
| `src/design-system/use-slide.ts` | 100.00 (24/24) | 100.00 (20/20) | 100.00 (7/7) | 100.00 (23/23) |
| `src/design-system/waiting-dots.tsx` | 100.00 (9/9) | 100.00 (4/4) | 100.00 (2/2) | 100.00 (9/9) |
| `src/dev-settings.ts` | 100.00 (20/20) | 100.00 (20/20) | 100.00 (10/10) | 100.00 (19/19) |
| `src/features/assistant/adding-words.ts` | 92.30 (12/13) | 81.81 (9/11) | 100.00 (5/5) | 90.90 (10/11) |
| `src/features/assistant/answer-camera.ts` | 100.00 (71/71) | 98.11 (52/53) | 100.00 (19/19) | 100.00 (64/64) |
| `src/features/assistant/answer-candidates.ts` | 98.46 (64/65) | 86.23 (94/109) | 100.00 (16/16) | 98.36 (60/61) |
| `src/features/assistant/answer-drawing.ts` | 100.00 (6/6) | — (0/0) | 100.00 (2/2) | 100.00 (6/6) |
| `src/features/assistant/answer-frame.ts` | 100.00 (34/34) | 100.00 (30/30) | 100.00 (10/10) | 100.00 (31/31) |
| `src/features/assistant/answer-groups.ts` | 100.00 (51/51) | 95.23 (100/105) | 100.00 (15/15) | 100.00 (48/48) |
| `src/features/assistant/answer-holder.ts` | 100.00 (4/4) | 100.00 (7/7) | 100.00 (2/2) | 100.00 (4/4) |
| `src/features/assistant/answer-label-fits.ts` | 100.00 (70/70) | 93.05 (67/72) | 100.00 (23/23) | 100.00 (64/64) |
| `src/features/assistant/answer-labels.ts` | 99.14 (116/117) | 98.00 (98/100) | 100.00 (41/41) | 98.97 (97/98) |
| `src/features/assistant/answer-looks.ts` | 100.00 (8/8) | 100.00 (2/2) | 100.00 (6/6) | 100.00 (5/5) |
| `src/features/assistant/answer-marks.ts` | 100.00 (102/102) | 99.28 (139/140) | 100.00 (39/39) | 100.00 (88/88) |
| `src/features/assistant/answer-state.ts` | 100.00 (24/24) | 89.13 (41/46) | 100.00 (7/7) | 100.00 (23/23) |
| `src/features/assistant/answer-things.ts` | 100.00 (13/13) | 100.00 (7/7) | 100.00 (6/6) | 100.00 (9/9) |
| `src/features/assistant/answer-tone.ts` | 100.00 (4/4) | 100.00 (2/2) | 100.00 (3/3) | 100.00 (4/4) |
| `src/features/assistant/answer-walks.ts` | 94.38 (84/89) | 94.38 (84/89) | 95.34 (41/43) | 94.44 (68/72) |
| `src/features/assistant/app-turn.ts` | 94.44 (34/36) | 72.22 (13/18) | 100.00 (12/12) | 93.54 (29/31) |
| `src/features/assistant/assistant-bubble.ts` | 100.00 (20/20) | 100.00 (35/35) | 100.00 (4/4) | 100.00 (20/20) |
| `src/features/assistant/band-move.ts` | 100.00 (47/47) | 96.77 (30/31) | 100.00 (18/18) | 100.00 (42/42) |
| `src/features/assistant/band-reach.ts` | 100.00 (13/13) | 80.00 (8/10) | 100.00 (2/2) | 100.00 (13/13) |
| `src/features/assistant/band-walk.ts` | 100.00 (14/14) | 100.00 (10/10) | 100.00 (5/5) | 100.00 (13/13) |
| `src/features/assistant/band-words.ts` | 100.00 (29/29) | 95.00 (19/20) | 100.00 (7/7) | 100.00 (28/28) |
| `src/features/assistant/booking-day.ts` | 100.00 (38/38) | 92.15 (47/51) | 100.00 (18/18) | 100.00 (33/33) |
| `src/features/assistant/booking-scene.ts` | 93.02 (40/43) | 87.50 (56/64) | 90.90 (10/11) | 92.50 (37/40) |
| `src/features/assistant/card-context.ts` | 100.00 (23/23) | 100.00 (16/16) | 100.00 (6/6) | 100.00 (22/22) |
| `src/features/assistant/cards-scene.ts` | 100.00 (32/32) | 92.45 (49/53) | 100.00 (8/8) | 100.00 (31/31) |
| `src/features/assistant/conversation-answers.ts` | 97.82 (45/46) | 98.14 (53/54) | 100.00 (19/19) | 97.22 (35/36) |
| `src/features/assistant/conversations.ts` | 98.30 (58/59) | 81.81 (9/11) | 96.00 (24/25) | 100.00 (52/52) |
| `src/features/assistant/dropped-line.ts` | 100.00 (3/3) | 100.00 (5/5) | 100.00 (1/1) | 100.00 (3/3) |
| `src/features/assistant/follow-ups.ts` | 96.72 (59/61) | 86.30 (63/73) | 100.00 (16/16) | 96.36 (53/55) |
| `src/features/assistant/hour-marks.ts` | 95.83 (23/24) | 100.00 (8/8) | 100.00 (2/2) | 95.65 (22/23) |
| `src/features/assistant/invited-friends.ts` | 100.00 (16/16) | 93.33 (14/15) | 100.00 (5/5) | 100.00 (14/14) |
| `src/features/assistant/invited-words.ts` | 100.00 (19/19) | 90.90 (20/22) | 100.00 (9/9) | 100.00 (18/18) |
| `src/features/assistant/kept-answers.ts` | 96.77 (30/31) | 93.10 (27/29) | 100.00 (16/16) | 95.65 (22/23) |
| `src/features/assistant/kept-drawing.ts` | 100.00 (19/19) | 95.45 (21/22) | 100.00 (6/6) | 100.00 (17/17) |
| `src/features/assistant/left-out-hook.ts` | 100.00 (5/5) | — (0/0) | 100.00 (3/3) | 100.00 (4/4) |
| `src/features/assistant/left-out.ts` | 100.00 (10/10) | 100.00 (10/10) | 100.00 (6/6) | 100.00 (7/7) |
| `src/features/assistant/let-go.ts` | 100.00 (27/27) | 93.33 (14/15) | 100.00 (8/8) | 100.00 (25/25) |
| `src/features/assistant/listed-plans.ts` | 44.44 (4/9) | 66.66 (10/15) | 75.00 (3/4) | 44.44 (4/9) |
| `src/features/assistant/made-quest-ids.ts` | 95.83 (23/24) | 100.00 (4/4) | 92.85 (13/14) | 95.00 (19/20) |
| `src/features/assistant/made-quests.ts` | 97.82 (45/46) | 83.33 (45/54) | 95.83 (23/24) | 97.50 (39/40) |
| `src/features/assistant/meal-kinds.ts` | 96.96 (32/33) | 91.42 (32/35) | 100.00 (14/14) | 96.42 (27/28) |
| `src/features/assistant/meal-marks.ts` | 98.98 (98/99) | 91.91 (91/99) | 100.00 (45/45) | 98.79 (82/83) |
| `src/features/assistant/meal-menus.ts` | 100.00 (52/52) | 90.74 (49/54) | 100.00 (17/17) | 100.00 (45/45) |
| `src/features/assistant/meal-offered.ts` | 100.00 (25/25) | 100.00 (14/14) | 100.00 (11/11) | 100.00 (20/20) |
| `src/features/assistant/meal-pick.ts` | 93.33 (14/15) | 85.71 (12/14) | 100.00 (3/3) | 93.33 (14/15) |
| `src/features/assistant/meal-price.ts` | 97.22 (35/36) | 85.71 (36/42) | 100.00 (19/19) | 96.87 (31/32) |
| `src/features/assistant/meet-input.ts` | 100.00 (4/4) | 83.33 (5/6) | 100.00 (2/2) | 100.00 (4/4) |
| `src/features/assistant/mentions.ts` | 98.01 (99/101) | 90.12 (73/81) | 100.00 (28/28) | 97.82 (90/92) |
| `src/features/assistant/model-words.ts` | 100.00 (3/3) | 100.00 (2/2) | 100.00 (1/1) | 100.00 (3/3) |
| `src/features/assistant/opened-menu.ts` | 100.00 (3/3) | 75.00 (3/4) | 100.00 (2/2) | 100.00 (2/2) |
| `src/features/assistant/own-turn.ts` | 100.00 (5/5) | 0.00 (0/1) | 100.00 (2/2) | 100.00 (5/5) |
| `src/features/assistant/people-picking.ts` | 97.29 (108/111) | 94.89 (93/98) | 97.67 (42/43) | 96.93 (95/98) |
| `src/features/assistant/picking-on-arrival.ts` | 100.00 (4/4) | 100.00 (5/5) | 100.00 (3/3) | 100.00 (3/3) |
| `src/features/assistant/plan-conditions.ts` | 92.30 (12/13) | 81.81 (9/11) | 100.00 (4/4) | 90.90 (10/11) |
| `src/features/assistant/plan-input.ts` | 93.47 (43/46) | 85.93 (55/64) | 100.00 (21/21) | 93.02 (40/43) |
| `src/features/assistant/proposal-made.ts` | 100.00 (3/3) | 100.00 (2/2) | 100.00 (3/3) | 100.00 (2/2) |
| `src/features/assistant/proposal-scene.ts` | 96.15 (25/26) | 87.50 (28/32) | 100.00 (8/8) | 96.00 (24/25) |
| `src/features/assistant/recalculated-words.ts` | 100.00 (44/44) | 91.93 (57/62) | 100.00 (15/15) | 100.00 (41/41) |
| `src/features/assistant/relaxed-plan.ts` | 100.00 (13/13) | 100.00 (21/21) | 100.00 (8/8) | 100.00 (10/10) |
| `src/features/assistant/request-context.ts` | 100.00 (7/7) | 100.00 (4/4) | 100.00 (2/2) | 100.00 (6/6) |
| `src/features/assistant/restore.ts` | 100.00 (3/3) | 100.00 (4/4) | 100.00 (1/1) | 100.00 (3/3) |
| `src/features/assistant/row-four-inputs.ts` | 100.00 (13/13) | 100.00 (11/11) | 100.00 (4/4) | 100.00 (12/12) |
| `src/features/assistant/scene-bubbles.ts` | 100.00 (19/19) | 100.00 (22/22) | 100.00 (10/10) | 100.00 (13/13) |
| `src/features/assistant/seat-together.ts` | 100.00 (2/2) | — (0/0) | 100.00 (2/2) | 100.00 (2/2) |
| `src/features/assistant/set-quest.ts` | 96.15 (25/26) | 92.00 (23/25) | 100.00 (10/10) | 95.83 (23/24) |
| `src/features/assistant/set-refusals.ts` | 100.00 (7/7) | 100.00 (8/8) | 100.00 (2/2) | 100.00 (7/7) |
| `src/features/assistant/shown-text.ts` | 100.00 (13/13) | 94.11 (16/17) | 100.00 (5/5) | 100.00 (11/11) |
| `src/features/assistant/shuttle-legs.ts` | 86.95 (40/46) | 75.00 (33/44) | 95.23 (20/21) | 85.36 (35/41) |
| `src/features/assistant/step-choice.ts` | 100.00 (44/44) | 84.74 (50/59) | 100.00 (17/17) | 100.00 (36/36) |
| `src/features/assistant/steps-scene.ts` | 97.53 (79/81) | 83.60 (102/122) | 100.00 (26/26) | 97.26 (71/73) |
| `src/features/assistant/study-area.ts` | 100.00 (35/35) | 96.87 (31/32) | 100.00 (10/10) | 100.00 (34/34) |
| `src/features/assistant/time-band.ts` | 99.23 (130/131) | 92.91 (118/127) | 100.00 (48/48) | 99.20 (125/126) |
| `src/features/assistant/tracked-requests.ts` | 100.00 (8/8) | 100.00 (9/9) | 100.00 (5/5) | 100.00 (6/6) |
| `src/features/assistant/turn-outcome.ts` | 100.00 (58/58) | 92.59 (50/54) | 100.00 (22/22) | 100.00 (51/51) |
| `src/features/assistant/turn.ts` | 100.00 (16/16) | 100.00 (8/8) | 100.00 (3/3) | 100.00 (15/15) |
| `src/features/assistant/typing-words.ts` | 100.00 (13/13) | 100.00 (6/6) | 100.00 (6/6) | 100.00 (10/10) |
| `src/features/assistant/use-asked-again.ts` | 100.00 (15/15) | 100.00 (20/20) | 100.00 (3/3) | 100.00 (14/14) |
| `src/features/assistant/use-chat.ts` | 95.65 (88/92) | 86.20 (25/29) | 96.55 (28/29) | 96.55 (84/87) |
| `src/features/assistant/use-made-quests.ts` | 100.00 (31/31) | 91.66 (11/12) | 100.00 (12/12) | 100.00 (29/29) |
| `src/features/assistant/use-menu-opening.ts` | 100.00 (8/8) | 75.00 (3/4) | 100.00 (5/5) | 100.00 (6/6) |
| `src/features/assistant/use-people-picking.ts` | 100.00 (27/27) | 85.71 (30/35) | 100.00 (13/13) | 100.00 (24/24) |
| `src/features/assistant/use-picking.ts` | 100.00 (30/30) | 70.00 (7/10) | 100.00 (9/9) | 100.00 (28/28) |
| `src/features/assistant/use-plan-change.ts` | 94.28 (33/35) | 87.50 (28/32) | 100.00 (9/9) | 94.11 (32/34) |
| `src/features/assistant/use-plan-invitation.ts` | 97.72 (129/132) | 91.95 (80/87) | 100.00 (44/44) | 97.54 (119/122) |
| `src/features/assistant/use-quest-leaving.ts` | 100.00 (45/45) | 92.30 (24/26) | 100.00 (18/18) | 100.00 (41/41) |
| `src/features/assistant/use-shown-answer.ts` | 98.85 (86/87) | 88.15 (67/76) | 95.55 (43/45) | 100.00 (75/75) |
| `src/features/assistant/use-shown-lookup.ts` | 84.61 (11/13) | 88.88 (16/18) | 75.00 (6/8) | 90.90 (10/11) |
| `src/features/assistant/use-spoken-choice.ts` | 100.00 (11/11) | 100.00 (8/8) | 100.00 (3/3) | 100.00 (10/10) |
| `src/features/assistant/use-tap-answer.ts` | 100.00 (18/18) | 93.75 (30/32) | 100.00 (7/7) | 100.00 (18/18) |
| `src/features/dining/adapter.ts` | 98.11 (52/53) | 95.00 (38/40) | 100.00 (24/24) | 97.67 (42/43) |
| `src/features/dining/use-dining.ts` | 100.00 (16/16) | 91.66 (11/12) | 100.00 (5/5) | 100.00 (15/15) |
| `src/features/events/adapter.ts` | 98.33 (59/60) | 94.93 (75/79) | 100.00 (27/27) | 98.24 (56/57) |
| `src/features/events/own-party.ts` | 100.00 (7/7) | 100.00 (6/6) | 100.00 (2/2) | 100.00 (7/7) |
| `src/features/events/use-events.ts` | 100.00 (10/10) | 72.22 (13/18) | 100.00 (6/6) | 100.00 (9/9) |
| `src/features/events/use-favorite.ts` | 100.00 (18/18) | 100.00 (2/2) | 100.00 (8/8) | 100.00 (16/16) |
| `src/features/first-run/rules.ts` | 100.00 (18/18) | 100.00 (21/21) | 100.00 (5/5) | 100.00 (18/18) |
| `src/features/first-run/use-first-run.ts` | 96.55 (28/29) | 92.30 (12/13) | 91.66 (11/12) | 100.00 (26/26) |
| `src/features/friends/adapter.ts` | 100.00 (25/25) | 100.00 (24/24) | 100.00 (13/13) | 100.00 (23/23) |
| `src/features/friends/friend-sheet-asked.ts` | 96.96 (32/33) | 82.35 (14/17) | 93.33 (14/15) | 100.00 (27/27) |
| `src/features/friends/matches-friend.ts` | 100.00 (2/2) | — (0/0) | 100.00 (1/1) | 100.00 (2/2) |
| `src/features/friends/profile.ts` | 100.00 (19/19) | 100.00 (18/18) | 100.00 (6/6) | 100.00 (19/19) |
| `src/features/friends/requests-shown.ts` | 100.00 (5/5) | 100.00 (2/2) | 100.00 (1/1) | 100.00 (5/5) |
| `src/features/friends/seen-of-me.ts` | 100.00 (13/13) | 100.00 (11/11) | 100.00 (6/6) | 100.00 (12/12) |
| `src/features/friends/use-friend-changes.ts` | 100.00 (11/11) | — (0/0) | 100.00 (7/7) | 100.00 (8/8) |
| `src/features/friends/use-friend-profile.ts` | 100.00 (3/3) | 100.00 (2/2) | 100.00 (2/2) | 100.00 (2/2) |
| `src/features/friends/use-friend-requests.ts` | 83.33 (5/6) | — (0/0) | 75.00 (3/4) | 80.00 (4/5) |
| `src/features/friends/use-friends.ts` | 100.00 (9/9) | 75.00 (6/8) | 100.00 (3/3) | 100.00 (8/8) |
| `src/features/friends/use-invite-link.ts` | 75.00 (6/8) | 50.00 (1/2) | 66.66 (2/3) | 75.00 (6/8) |
| `src/features/friends/use-my-friend-id.ts` | 100.00 (2/2) | — (0/0) | 100.00 (2/2) | 100.00 (1/1) |
| `src/features/friends/use-my-switches.ts` | 100.00 (3/3) | 100.00 (4/4) | 100.00 (1/1) | 100.00 (3/3) |
| `src/features/friends/use-send-invite-link.ts` | 88.88 (8/9) | — (0/0) | 80.00 (4/5) | 100.00 (8/8) |
| `src/features/interests/adapter.ts` | 100.00 (6/6) | 100.00 (2/2) | 100.00 (5/5) | 100.00 (4/4) |
| `src/features/interests/use-interests.ts` | 100.00 (12/12) | 100.00 (2/2) | 100.00 (4/4) | 100.00 (11/11) |
| `src/features/map/adapter.ts` | 100.00 (42/42) | 100.00 (29/29) | 100.00 (25/25) | 100.00 (40/40) |
| `src/features/map/building-line.ts` | 100.00 (1/1) | 50.00 (1/2) | 100.00 (1/1) | 100.00 (1/1) |
| `src/features/map/card-faces.ts` | — (0/0) | — (0/0) | — (0/0) | — (0/0) |
| `src/features/map/card-lines.ts` | 100.00 (8/8) | 100.00 (10/10) | 100.00 (4/4) | 100.00 (6/6) |
| `src/features/map/event-cards.ts` | 100.00 (7/7) | 100.00 (12/12) | 100.00 (3/3) | 100.00 (6/6) |
| `src/features/map/event-pins.ts` | 100.00 (4/4) | 100.00 (5/5) | 100.00 (2/2) | 100.00 (4/4) |
| `src/features/map/face-groups.ts` | 100.00 (28/28) | 84.21 (32/38) | 100.00 (10/10) | 100.00 (26/26) |
| `src/features/map/group-marks.ts` | 100.00 (18/18) | 100.00 (20/20) | 100.00 (8/8) | 100.00 (14/14) |
| `src/features/map/interest-marks.ts` | 99.09 (110/111) | 89.58 (86/96) | 100.00 (51/51) | 98.94 (94/95) |
| `src/features/map/invitation-cards.ts` | 100.00 (6/6) | 100.00 (12/12) | 100.00 (2/2) | 100.00 (6/6) |
| `src/features/map/made-quest-cards.ts` | 100.00 (10/10) | 100.00 (4/4) | 100.00 (6/6) | 100.00 (8/8) |
| `src/features/map/mark-groups.ts` | 98.38 (61/62) | 88.88 (40/45) | 100.00 (31/31) | 97.82 (45/46) |
| `src/features/map/overlap.ts` | 100.00 (11/11) | — (0/0) | 100.00 (5/5) | 100.00 (11/11) |
| `src/features/map/place-groups.ts` | 100.00 (50/50) | 91.48 (43/47) | 100.00 (21/21) | 100.00 (42/42) |
| `src/features/map/place-tabs.ts` | 100.00 (48/48) | 97.67 (42/43) | 100.00 (25/25) | 100.00 (32/32) |
| `src/features/map/quest-cards.ts` | 100.00 (32/32) | 92.45 (49/53) | 100.00 (9/9) | 100.00 (31/31) |
| `src/features/map/route-target.ts` | 100.00 (2/2) | 100.00 (4/4) | 100.00 (2/2) | 100.00 (2/2) |
| `src/features/map/route-words.ts` | 100.00 (1/1) | — (0/0) | — (0/0) | 100.00 (1/1) |
| `src/features/map/short-name.ts` | 100.00 (33/33) | 88.63 (39/44) | 100.00 (10/10) | 100.00 (33/33) |
| `src/features/map/use-interest-marks.ts` | 98.61 (71/72) | 90.74 (49/54) | 95.23 (20/21) | 100.00 (64/64) |
| `src/features/map/use-layer-failure.ts` | 100.00 (6/6) | 100.00 (4/4) | 100.00 (2/2) | 100.00 (6/6) |
| `src/features/map/use-map-cards.ts` | 100.00 (14/14) | 87.50 (21/24) | 100.00 (7/7) | 100.00 (13/13) |
| `src/features/map/use-walking-route.ts` | 100.00 (11/11) | 100.00 (12/12) | 100.00 (4/4) | 100.00 (11/11) |
| `src/features/notifications/adapter.ts` | 100.00 (48/48) | 97.67 (42/43) | 100.00 (35/35) | 100.00 (40/40) |
| `src/features/notifications/address.ts` | 88.88 (16/18) | 80.00 (8/10) | 100.00 (2/2) | 88.88 (16/18) |
| `src/features/notifications/use-notices.ts` | 100.00 (53/53) | 100.00 (24/24) | 100.00 (27/27) | 100.00 (46/46) |
| `src/features/parties/adapter.ts` | 100.00 (6/6) | 100.00 (12/12) | 100.00 (2/2) | 100.00 (5/5) |
| `src/features/parties/declined.ts` | 88.88 (8/9) | 0.00 (0/1) | 83.33 (5/6) | 87.50 (7/8) |
| `src/features/parties/use-active-party.ts` | 100.00 (3/3) | 100.00 (2/2) | 100.00 (1/1) | 100.00 (3/3) |
| `src/features/party/boards.ts` | 100.00 (3/3) | 50.00 (1/2) | 100.00 (2/2) | 100.00 (2/2) |
| `src/features/party/finding.ts` | 100.00 (20/20) | 86.66 (13/15) | 100.00 (10/10) | 100.00 (18/18) |
| `src/features/party/form-steps.ts` | 100.00 (14/14) | 100.00 (12/12) | 100.00 (10/10) | 100.00 (10/10) |
| `src/features/party/held-proposal.ts` | 100.00 (3/3) | — (0/0) | 100.00 (2/2) | 100.00 (3/3) |
| `src/features/party/making.ts` | 96.25 (77/80) | 94.07 (127/135) | 100.00 (26/26) | 96.15 (75/78) |
| `src/features/party/mine.ts` | 98.27 (57/58) | 96.25 (77/80) | 100.00 (23/23) | 98.14 (53/54) |
| `src/features/party/party-scene.ts` | 98.85 (86/87) | 90.90 (50/55) | 100.00 (31/31) | 98.63 (72/73) |
| `src/features/party/posts.ts` | 93.54 (29/31) | 89.58 (43/48) | 94.73 (18/19) | 95.65 (22/23) |
| `src/features/party/quest-day.ts` | 86.66 (26/30) | 72.22 (26/36) | 100.00 (12/12) | 86.20 (25/29) |
| `src/features/party/time-range.ts` | 100.00 (49/49) | 85.18 (23/27) | 100.00 (16/16) | 100.00 (49/49) |
| `src/features/party/use-party.ts` | 98.11 (52/53) | 69.73 (53/76) | 100.00 (24/24) | 97.87 (46/47) |
| `src/features/places/picked-place.ts` | 100.00 (4/4) | — (0/0) | 100.00 (2/2) | 100.00 (4/4) |
| `src/features/places/point-on-map.ts` | 100.00 (6/6) | 100.00 (9/9) | 100.00 (1/1) | 100.00 (6/6) |
| `src/features/places/typed-place.ts` | 96.15 (25/26) | 91.66 (22/24) | 90.90 (10/11) | 100.00 (23/23) |
| `src/features/places/use-place-at.ts` | 92.85 (26/28) | 86.36 (19/22) | 100.00 (10/10) | 92.85 (26/28) |
| `src/features/places/use-place-search.ts` | 100.00 (7/7) | 100.00 (3/3) | 100.00 (4/4) | 100.00 (6/6) |
| `src/features/private-zones/thinning.ts` | 97.14 (34/35) | 85.71 (12/14) | 100.00 (9/9) | 96.66 (29/30) |
| `src/features/private-zones/use-private-zones.ts` | 83.33 (10/12) | 0.00 (0/2) | 100.00 (4/4) | 81.81 (9/11) |
| `src/features/private-zones/zone-lines.ts` | 100.00 (38/38) | 83.33 (10/12) | 100.00 (11/11) | 100.00 (33/33) |
| `src/features/quests/adapter.ts` | 99.15 (118/119) | 96.02 (145/151) | 100.00 (39/39) | 99.09 (109/110) |
| `src/features/quests/booked-room.ts` | 100.00 (3/3) | 85.71 (6/7) | 100.00 (1/1) | 100.00 (3/3) |
| `src/features/quests/gone-watch.tsx` | 100.00 (37/37) | 100.00 (23/23) | 100.00 (10/10) | 100.00 (32/32) |
| `src/features/quests/kept-step.ts` | 100.00 (7/7) | 71.42 (5/7) | 100.00 (3/3) | 100.00 (5/5) |
| `src/features/quests/kind-words.ts` | 100.00 (1/1) | — (0/0) | — (0/0) | 100.00 (1/1) |
| `src/features/quests/leaving.ts` | 100.00 (7/7) | 100.00 (2/2) | 100.00 (2/2) | 100.00 (7/7) |
| `src/features/quests/month-days.ts` | 100.00 (16/16) | 75.00 (3/4) | 100.00 (8/8) | 100.00 (16/16) |
| `src/features/quests/out-of-party.ts` | 100.00 (4/4) | 100.00 (6/6) | 100.00 (1/1) | 100.00 (4/4) |
| `src/features/quests/plan-days.ts` | 100.00 (25/25) | 100.00 (22/22) | 100.00 (6/6) | 100.00 (24/24) |
| `src/features/quests/plan-steps.ts` | 100.00 (16/16) | 100.00 (16/16) | 100.00 (11/11) | 100.00 (11/11) |
| `src/features/quests/quest-groups.ts` | 100.00 (14/14) | 90.90 (10/11) | 100.00 (7/7) | 100.00 (10/10) |
| `src/features/quests/refusals.ts` | 100.00 (6/6) | 90.00 (9/10) | 100.00 (1/1) | 100.00 (6/6) |
| `src/features/quests/room-adapter.ts` | 100.00 (80/80) | 100.00 (100/100) | 100.00 (34/34) | 100.00 (68/68) |
| `src/features/quests/room-request-flag.ts` | 100.00 (12/12) | 95.00 (19/20) | 100.00 (6/6) | 100.00 (12/12) |
| `src/features/quests/room-words.ts` | 100.00 (3/3) | 100.00 (4/4) | 100.00 (1/1) | 100.00 (3/3) |
| `src/features/quests/rules.ts` | 100.00 (3/3) | — (0/0) | 100.00 (3/3) | 100.00 (2/2) |
| `src/features/quests/step-end.ts` | 100.00 (4/4) | 100.00 (4/4) | 100.00 (1/1) | 100.00 (4/4) |
| `src/features/quests/use-next-quest.ts` | 100.00 (3/3) | 100.00 (2/2) | 100.00 (3/3) | 100.00 (3/3) |
| `src/features/quests/use-quest-done.ts` | 90.32 (56/62) | 73.07 (19/26) | 91.66 (22/24) | 89.28 (50/56) |
| `src/features/quests/use-quest-rows.ts` | 100.00 (6/6) | 80.00 (8/10) | 100.00 (2/2) | 100.00 (6/6) |
| `src/features/quests/use-room.ts` | 100.00 (8/8) | 76.92 (10/13) | 100.00 (4/4) | 100.00 (7/7) |
| `src/features/quests/use-walking-times.ts` | 98.52 (67/68) | 94.11 (48/51) | 100.00 (18/18) | 98.46 (64/65) |
| `src/features/quests/walking-times.ts` | 95.23 (20/21) | 94.73 (18/19) | 100.00 (6/6) | 95.23 (20/21) |
| `src/features/search/matches-words.ts` | 100.00 (31/31) | 94.44 (17/18) | 100.00 (10/10) | 100.00 (29/29) |
| `src/features/sharing/use-master-switch.ts` | 96.55 (28/29) | 100.00 (6/6) | 90.90 (10/11) | 100.00 (26/26) |
| `src/features/shuttle/adapter.ts` | 100.00 (48/48) | 82.14 (23/28) | 100.00 (18/18) | 100.00 (45/45) |
| `src/features/shuttle/line.ts` | 96.07 (49/51) | 68.42 (26/38) | 100.00 (10/10) | 95.91 (47/49) |
| `src/features/shuttle/use-in-service.ts` | 100.00 (1/1) | — (0/0) | 100.00 (1/1) | 100.00 (1/1) |
| `src/features/shuttle/use-shuttle.ts` | 100.00 (46/46) | 100.00 (15/15) | 100.00 (19/19) | 100.00 (40/40) |
| `src/features/study/adapter.ts` | 100.00 (15/15) | 94.44 (17/18) | 100.00 (11/11) | 100.00 (11/11) |
| `src/features/study/use-study.ts` | 100.00 (34/34) | 91.30 (21/23) | 100.00 (13/13) | 100.00 (31/31) |
| `src/features/tab-tour/rules.ts` | 100.00 (5/5) | 100.00 (6/6) | 100.00 (2/2) | 100.00 (4/4) |
| `src/features/tab-tour/use-tab-tour.tsx` | 94.28 (33/35) | 90.47 (19/21) | 88.88 (8/9) | 97.05 (33/34) |
| `src/features/timetable-ocr/blocks.ts` | 96.24 (128/133) | 81.41 (92/113) | 100.00 (35/35) | 95.61 (109/114) |
| `src/features/timetable-ocr/building.ts` | 100.00 (11/11) | 83.33 (5/6) | 100.00 (2/2) | 100.00 (10/10) |
| `src/features/timetable-ocr/classes.ts` | 100.00 (5/5) | 100.00 (2/2) | 100.00 (4/4) | 100.00 (4/4) |
| `src/features/timetable-ocr/grid-geometry.ts` | 100.00 (20/20) | 100.00 (12/12) | 100.00 (3/3) | 100.00 (19/19) |
| `src/features/timetable-ocr/grid.ts` | 98.21 (55/56) | 92.85 (39/42) | 100.00 (15/15) | 97.91 (47/48) |
| `src/features/timetable-ocr/import-plan.ts` | 89.47 (17/19) | 85.71 (12/14) | 100.00 (2/2) | 89.47 (17/19) |
| `src/features/timetable-ocr/mask.ts` | 100.00 (46/46) | 87.80 (36/41) | 100.00 (6/6) | 100.00 (41/41) |
| `src/features/timetable-ocr/native-ocr.ts` | 100.00 (9/9) | 75.00 (3/4) | 100.00 (3/3) | 100.00 (9/9) |
| `src/features/timetable-ocr/parts.ts` | 100.00 (82/82) | 83.01 (44/53) | 100.00 (15/15) | 100.00 (71/71) |
| `src/features/timetable-ocr/pixels.ts` | 99.03 (103/104) | 76.59 (108/141) | 100.00 (10/10) | 98.94 (94/95) |
| `src/features/timetable-ocr/server-reading.ts` | 100.00 (10/10) | 92.30 (12/13) | 100.00 (5/5) | 100.00 (9/9) |
| `src/features/timetable-ocr/use-import-from-image.ts` | 96.77 (90/93) | 94.00 (47/50) | 95.00 (19/20) | 97.77 (88/90) |
| `src/features/timetable/adapter.ts` | 100.00 (28/28) | 87.50 (14/16) | 100.00 (11/11) | 100.00 (24/24) |
| `src/features/timetable/class-form.ts` | 98.93 (93/94) | 88.33 (106/120) | 100.00 (39/39) | 98.86 (87/88) |
| `src/features/timetable/use-timetable.ts` | 95.45 (21/22) | 80.00 (8/10) | 85.71 (6/7) | 100.00 (21/21) |
| `src/features/timetable/use-versions.ts` | 93.54 (58/62) | 80.00 (16/20) | 100.00 (19/19) | 93.44 (57/61) |
| `src/features/timetable/use-week.ts` | 100.00 (5/5) | 75.00 (6/8) | 100.00 (2/2) | 100.00 (5/5) |
| `src/features/timetable/version-checks.ts` | 100.00 (39/39) | 95.34 (41/43) | 100.00 (9/9) | 100.00 (38/38) |
| `src/features/timetable/version-parts.ts` | 100.00 (17/17) | 100.00 (10/10) | 100.00 (8/8) | 100.00 (16/16) |
| `src/features/timetable/versions.ts` | 97.67 (126/129) | 83.33 (40/48) | 100.00 (47/47) | 97.39 (112/115) |
| `src/features/tutorial/guide.ts` | 97.61 (41/42) | 90.90 (40/44) | 100.00 (12/12) | 97.50 (39/40) |
| `src/features/tutorial/rules.ts` | 100.00 (4/4) | 100.00 (4/4) | 100.00 (3/3) | 100.00 (3/3) |
| `src/features/tutorial/use-tutorial.ts` | 98.00 (49/50) | 92.85 (13/14) | 95.00 (19/20) | 97.91 (47/48) |
| `src/hooks/use-back-to-close.ts` | 100.00 (37/37) | 100.00 (17/17) | 100.00 (13/13) | 100.00 (36/36) |
| `src/hooks/use-keyboard-height.ts` | 100.00 (22/22) | 66.66 (6/9) | 100.00 (7/7) | 100.00 (22/22) |
| `src/hooks/use-loop.ts` | 100.00 (9/9) | 100.00 (2/2) | 100.00 (3/3) | 100.00 (9/9) |
| `src/hooks/use-now.ts` | 100.00 (10/10) | 100.00 (2/2) | 100.00 (5/5) | 100.00 (9/9) |
| `src/hooks/use-reduce-motion.ts` | 100.00 (13/13) | 50.00 (1/2) | 100.00 (6/6) | 100.00 (13/13) |
| `src/hooks/use-reveal-focused.ts` | 96.42 (27/28) | 90.00 (9/10) | 100.00 (13/13) | 96.42 (27/28) |
| `src/hooks/use-screen-in-front.ts` | 100.00 (24/24) | 100.00 (13/13) | 100.00 (10/10) | 100.00 (23/23) |
| `src/korea-time.ts` | 96.07 (49/51) | 95.23 (20/21) | 95.65 (22/23) | 96.07 (49/51) |
| `src/library/call-script.ts` | 100.00 (15/15) | 100.00 (15/15) | 100.00 (4/4) | 100.00 (15/15) |
| `src/library/call-timing.ts` | 50.00 (1/2) | 75.00 (3/4) | 100.00 (1/1) | 50.00 (1/2) |
| `src/library/cards/bookings.ts` | 100.00 (36/36) | 100.00 (55/55) | 100.00 (17/17) | 100.00 (34/34) |
| `src/library/cards/done.ts` | 100.00 (18/18) | 100.00 (14/14) | 100.00 (2/2) | 100.00 (18/18) |
| `src/library/cards/made.ts` | 100.00 (15/15) | 88.88 (8/9) | 100.00 (6/6) | 100.00 (15/15) |
| `src/library/cards/payloads.ts` | 100.00 (3/3) | 57.14 (4/7) | 100.00 (3/3) | 100.00 (3/3) |
| `src/library/cards/room-companions.ts` | 100.00 (32/32) | 90.62 (29/32) | 100.00 (17/17) | 100.00 (27/27) |
| `src/library/cards/room-window.ts` | 100.00 (13/13) | 68.42 (13/19) | 100.00 (4/4) | 100.00 (13/13) |
| `src/library/cards/rooms.ts` | 100.00 (37/37) | 100.00 (11/11) | 100.00 (20/20) | 100.00 (30/30) |
| `src/library/cards/seat-rooms.ts` | 100.00 (61/61) | 93.54 (58/62) | 100.00 (34/34) | 100.00 (48/48) |
| `src/library/cards/seat-zoom.ts` | 95.23 (40/42) | 75.00 (15/20) | 100.00 (15/15) | 94.87 (37/39) |
| `src/library/cards/seats.ts` | 100.00 (26/26) | 87.50 (14/16) | 100.00 (13/13) | 100.00 (21/21) |
| `src/library/cards/slot-band.ts` | 97.56 (40/41) | 88.23 (30/34) | 93.75 (15/16) | 97.56 (40/41) |
| `src/library/cards/times.ts` | 100.00 (23/23) | 62.50 (5/8) | 100.00 (12/12) | 100.00 (23/23) |
| `src/library/client.ts` | 95.16 (59/62) | 86.95 (40/46) | 100.00 (25/25) | 95.00 (57/60) |
| `src/library/end-session.ts` | 100.00 (11/11) | 100.00 (6/6) | 100.00 (3/3) | 100.00 (11/11) |
| `src/library/errors.ts` | 100.00 (6/6) | 100.00 (2/2) | 100.00 (2/2) | 100.00 (6/6) |
| `src/library/flag.ts` | 100.00 (17/17) | 100.00 (1/1) | 100.00 (9/9) | 100.00 (17/17) |
| `src/library/hidden-transport.ts` | 99.18 (121/122) | 90.00 (45/50) | 100.00 (28/28) | 99.18 (121/122) |
| `src/library/hidden-view.tsx` | 85.71 (12/14) | — (0/0) | 77.77 (7/9) | 84.61 (11/13) |
| `src/library/library-session.tsx` | 98.94 (94/95) | 84.21 (16/19) | 100.00 (36/36) | 98.92 (92/93) |
| `src/library/library.ts` | 100.00 (7/7) | 100.00 (8/8) | 100.00 (2/2) | 100.00 (6/6) |
| `src/library/login-alert.ts` | 90.90 (20/22) | 94.73 (18/19) | 100.00 (3/3) | 90.90 (20/22) |
| `src/library/login-checks.ts` | 91.52 (54/59) | 91.66 (33/36) | 84.61 (11/13) | 94.64 (53/56) |
| `src/library/login-fit.ts` | 100.00 (5/5) | — (0/0) | — (0/0) | 100.00 (5/5) |
| `src/library/login-view.tsx` | 98.66 (74/75) | 96.87 (31/32) | 96.00 (24/25) | 98.66 (74/75) |
| `src/library/press.ts` | 100.00 (2/2) | — (0/0) | 100.00 (1/1) | 100.00 (2/2) |
| `src/library/replies.ts` | — (0/0) | — (0/0) | — (0/0) | — (0/0) |
| `src/library/room-bookings.ts` | 90.21 (83/92) | 84.84 (56/66) | 96.66 (29/30) | 90.80 (79/87) |
| `src/library/seat-stays.ts` | 86.95 (20/23) | 83.33 (10/12) | 100.00 (5/5) | 86.95 (20/23) |
| `src/library/session-confirm.ts` | 94.44 (17/18) | 100.00 (13/13) | 87.50 (7/8) | 94.44 (17/18) |
| `src/library/site.ts` | 95.00 (19/20) | 92.30 (12/13) | 100.00 (8/8) | 95.00 (19/20) |
| `src/library/transport.ts` | — (0/0) | — (0/0) | — (0/0) | — (0/0) |
| `src/library/web-cookies.ts` | 100.00 (5/5) | 100.00 (2/2) | 100.00 (1/1) | 100.00 (5/5) |
| `src/live/connection.ts` | 87.69 (57/65) | 74.46 (35/47) | 94.73 (18/19) | 87.69 (57/65) |
| `src/live/invitation-answers.ts` | 100.00 (9/9) | 100.00 (5/5) | 100.00 (1/1) | 100.00 (9/9) |
| `src/live/late-reports.ts` | 100.00 (9/9) | 100.00 (8/8) | 100.00 (1/1) | 100.00 (9/9) |
| `src/live/listeners.ts` | 100.00 (10/10) | 100.00 (6/6) | 100.00 (6/6) | 100.00 (10/10) |
| `src/live/live-updates.tsx` | 97.95 (48/49) | 88.23 (30/34) | 100.00 (22/22) | 97.77 (44/45) |
| `src/map/answer-look-name.ts` | 100.00 (2/2) | 100.00 (46/46) | 100.00 (1/1) | 100.00 (2/2) |
| `src/map/campus.ts` | 100.00 (22/22) | 100.00 (8/8) | 100.00 (6/6) | 100.00 (22/22) |
| `src/map/capture-order.ts` | 100.00 (21/21) | 100.00 (22/22) | 100.00 (5/5) | 100.00 (20/20) |
| `src/map/capture.ts` | 100.00 (4/4) | 75.00 (3/4) | 100.00 (1/1) | 100.00 (4/4) |
| `src/map/index.ts` | — (0/0) | — (0/0) | — (0/0) | — (0/0) |
| `src/map/map.tsx` | 100.00 (16/16) | 93.75 (15/16) | 100.00 (3/3) | 100.00 (16/16) |
| `src/map/marker-images.tsx` | 93.16 (109/117) | 95.55 (43/45) | 88.63 (39/44) | 93.57 (102/109) |
| `src/map/marker-looks.tsx` | 97.05 (66/68) | 94.39 (101/107) | 94.11 (16/17) | 97.01 (65/67) |
| `src/map/native-map.tsx` | 100.00 (82/82) | 92.42 (61/66) | 100.00 (31/31) | 100.00 (75/75) |
| `src/map/native-module.ts` | 100.00 (2/2) | — (0/0) | 100.00 (1/1) | 100.00 (2/2) |
| `src/map/opening-level.ts` | 100.00 (7/7) | 100.00 (4/4) | 100.00 (2/2) | 100.00 (7/7) |
| `src/map/opening-map.tsx` | 100.00 (35/35) | 100.00 (21/21) | 100.00 (8/8) | 100.00 (35/35) |
| `src/map/plain-map.tsx` | 100.00 (44/44) | 100.00 (22/22) | 100.00 (21/21) | 100.00 (39/39) |
| `src/map/plain-route.tsx` | 95.45 (21/22) | 60.00 (6/10) | 100.00 (6/6) | 95.45 (21/22) |
| `src/map/plain-things.tsx` | 100.00 (36/36) | 100.00 (22/22) | 100.00 (10/10) | 100.00 (35/35) |
| `src/map/projection.ts` | 100.00 (47/47) | 92.30 (24/26) | 100.00 (15/15) | 100.00 (44/44) |
| `src/map/types.ts` | — (0/0) | — (0/0) | — (0/0) | — (0/0) |
| `src/map/view-calls.ts` | 87.50 (7/8) | 88.88 (8/9) | 100.00 (3/3) | 87.50 (7/8) |
| `src/navigation/edge-back.tsx` | 88.46 (23/26) | 75.00 (9/12) | 100.00 (9/9) | 88.00 (22/25) |
| `src/navigation/front-surface.tsx` | 100.00 (3/3) | 83.33 (5/6) | 100.00 (2/2) | 100.00 (3/3) |
| `src/navigation/swipe-rule.ts` | 100.00 (14/14) | 100.00 (8/8) | 100.00 (5/5) | 100.00 (14/14) |
| `src/navigation/tab-swipe.tsx` | 100.00 (9/9) | 100.00 (6/6) | 100.00 (3/3) | 100.00 (9/9) |
| `src/polyfills.ts` | 0.00 (0/19) | 0.00 (0/8) | 0.00 (0/5) | 0.00 (0/15) |
| `src/position/background-rules.ts` | 100.00 (17/17) | 100.00 (23/23) | 100.00 (4/4) | 100.00 (17/17) |
| `src/position/background-sharing.tsx` | 82.35 (42/51) | 83.33 (20/24) | 65.00 (13/20) | 83.33 (40/48) |
| `src/position/background-task.ts` | 0.00 (0/8) | 0.00 (0/4) | 0.00 (0/3) | 0.00 (0/8) |
| `src/position/background-upload.ts` | 100.00 (17/17) | 100.00 (10/10) | 100.00 (1/1) | 100.00 (17/17) |
| `src/position/background.ts` | 76.00 (19/25) | 72.72 (8/11) | 83.33 (5/6) | 76.00 (19/25) |
| `src/position/index.ts` | — (0/0) | — (0/0) | — (0/0) | — (0/0) |
| `src/position/phone.ts` | 95.23 (40/42) | 77.77 (14/18) | 100.00 (12/12) | 95.23 (40/42) |
| `src/position/sending.tsx` | 98.75 (79/80) | 94.44 (34/36) | 100.00 (24/24) | 98.71 (77/78) |
| `src/position/use-phone.ts` | 100.00 (58/58) | 93.33 (28/30) | 100.00 (23/23) | 100.00 (54/54) |
| `src/position/use-position.tsx` | 92.00 (23/25) | 93.75 (15/16) | 81.81 (9/11) | 95.45 (21/22) |
| `src/position/walk.ts` | 100.00 (3/3) | 50.00 (1/2) | 100.00 (1/1) | 100.00 (3/3) |
| `src/push/asked-card.ts` | 100.00 (17/17) | 100.00 (4/4) | 100.00 (7/7) | 100.00 (16/16) |
| `src/push/card-address.ts` | 100.00 (19/19) | 100.00 (16/16) | 100.00 (4/4) | 100.00 (19/19) |
| `src/push/device.ts` | 97.89 (93/95) | 97.72 (43/44) | 100.00 (26/26) | 97.89 (93/95) |
| `src/push/push-arrivals.tsx` | 100.00 (7/7) | — (0/0) | 100.00 (3/3) | 100.00 (7/7) |
| `src/push/push-ask-host.tsx` | 93.93 (31/33) | 100.00 (14/14) | 84.61 (11/13) | 93.93 (31/33) |
| `src/push/push-registration.tsx` | 100.00 (45/45) | 96.15 (25/26) | 100.00 (13/13) | 100.00 (45/45) |
| `src/push/use-notification-links.ts` | 100.00 (22/22) | 100.00 (12/12) | 100.00 (3/3) | 100.00 (22/22) |
| `src/screens/check-box.tsx` | 100.00 (3/3) | 100.00 (4/4) | 100.00 (1/1) | 100.00 (3/3) |
| `src/screens/consent-screen.tsx` | 92.30 (36/39) | 92.85 (13/14) | 88.88 (16/18) | 94.73 (36/38) |
| `src/screens/date-time-sheet.tsx` | 91.07 (51/56) | 80.76 (21/26) | 90.90 (20/22) | 90.56 (48/53) |
| `src/screens/day-sheet.tsx` | 96.87 (31/32) | 100.00 (14/14) | 90.90 (10/11) | 96.77 (30/31) |
| `src/screens/events/description-lines.ts` | 100.00 (9/9) | 100.00 (2/2) | 100.00 (1/1) | 100.00 (9/9) |
| `src/screens/events/event-detail-sheet.tsx` | 100.00 (27/27) | 93.75 (30/32) | 100.00 (12/12) | 100.00 (27/27) |
| `src/screens/events/event-item.tsx` | 77.77 (7/9) | 68.75 (11/16) | 60.00 (3/5) | 77.77 (7/9) |
| `src/screens/events/event-row.tsx` | 94.11 (16/17) | 100.00 (14/14) | 83.33 (5/6) | 94.11 (16/17) |
| `src/screens/events/event-sheets.tsx` | 100.00 (14/14) | 100.00 (4/4) | 100.00 (6/6) | 100.00 (14/14) |
| `src/screens/events/events-screen.tsx` | 94.59 (35/37) | 75.00 (18/24) | 84.61 (11/13) | 94.59 (35/37) |
| `src/screens/events/favorite-toggle.tsx` | 100.00 (12/12) | 100.00 (6/6) | 100.00 (3/3) | 100.00 (12/12) |
| `src/screens/events/own-party-mark.tsx` | 100.00 (2/2) | 50.00 (2/4) | 100.00 (1/1) | 100.00 (2/2) |
| `src/screens/events/recruiting-sheet.tsx` | 90.47 (19/21) | 90.90 (20/22) | 90.90 (10/11) | 90.47 (19/21) |
| `src/screens/events/use-focus.ts` | 83.33 (20/24) | 75.00 (9/12) | 83.33 (5/6) | 83.33 (20/24) |
| `src/screens/events/use-party-create.ts` | 100.00 (12/12) | 100.00 (6/6) | 100.00 (4/4) | 100.00 (12/12) |
| `src/screens/events/use-starred.ts` | 100.00 (8/8) | 75.00 (3/4) | 100.00 (6/6) | 100.00 (5/5) |
| `src/screens/friends/add-screen.tsx` | 97.26 (71/73) | 84.78 (39/46) | 96.96 (32/33) | 97.10 (67/69) |
| `src/screens/friends/end-friendship.tsx` | 100.00 (14/14) | 87.50 (14/16) | 100.00 (6/6) | 100.00 (14/14) |
| `src/screens/friends/friend-sheet.tsx` | 100.00 (25/25) | 100.00 (18/18) | 100.00 (8/8) | 100.00 (24/24) |
| `src/screens/friends/friends-screen.tsx` | 88.88 (24/27) | 83.33 (25/30) | 88.23 (15/17) | 88.46 (23/26) |
| `src/screens/friends/invite-screen.tsx` | 97.14 (34/35) | 88.23 (30/34) | 100.00 (15/15) | 97.05 (33/34) |
| `src/screens/friends/level-track.tsx` | 100.00 (7/7) | 100.00 (7/7) | 100.00 (3/3) | 100.00 (7/7) |
| `src/screens/friends/moment-motion.tsx` | 100.00 (40/40) | 95.00 (19/20) | 100.00 (11/11) | 100.00 (37/37) |
| `src/screens/friends/off-question.tsx` | 85.71 (6/7) | 100.00 (4/4) | 75.00 (3/4) | 85.71 (6/7) |
| `src/screens/friends/plan-levels-question.tsx` | 93.44 (57/61) | 84.61 (22/26) | 92.59 (25/27) | 92.45 (49/53) |
| `src/screens/friends/requests-screen.tsx` | 100.00 (12/12) | 64.28 (9/14) | 100.00 (8/8) | 100.00 (12/12) |
| `src/screens/friends/use-answer.ts` | 94.44 (17/18) | 50.00 (2/4) | 90.90 (10/11) | 94.11 (16/17) |
| `src/screens/friends/use-levels.ts` | 92.30 (36/39) | 87.50 (14/16) | 91.66 (11/12) | 94.11 (32/34) |
| `src/screens/friends/words.ts` | 100.00 (4/4) | — (0/0) | 100.00 (2/2) | 100.00 (4/4) |
| `src/screens/help-bubble.tsx` | 89.47 (17/19) | 75.00 (9/12) | 83.33 (5/6) | 89.47 (17/19) |
| `src/screens/legal-documents.ts` | 100.00 (7/7) | — (0/0) | 100.00 (1/1) | 100.00 (7/7) |
| `src/screens/legal-screen.tsx` | 100.00 (13/13) | 100.00 (10/10) | 100.00 (6/6) | 100.00 (13/13) |
| `src/screens/loading-screen.tsx` | 100.00 (22/22) | 90.00 (9/10) | 100.00 (6/6) | 100.00 (22/22) |
| `src/screens/main/ai-input.tsx` | 96.00 (72/75) | 96.72 (59/61) | 88.00 (22/25) | 98.61 (71/72) |
| `src/screens/main/answer-framing.ts` | 96.22 (51/53) | 95.55 (43/45) | 100.00 (17/17) | 95.83 (46/48) |
| `src/screens/main/answer-padding.ts` | 100.00 (7/7) | 100.00 (11/11) | 100.00 (3/3) | 100.00 (7/7) |
| `src/screens/main/answer-presses.ts` | 100.00 (37/37) | 96.66 (29/30) | 92.85 (13/14) | 100.00 (35/35) |
| `src/screens/main/answer/answer-caption.tsx` | 100.00 (11/11) | 100.00 (15/15) | 100.00 (5/5) | 100.00 (10/10) |
| `src/screens/main/answer/answer-frame.tsx` | 100.00 (53/53) | 95.52 (64/67) | 100.00 (13/13) | 100.00 (51/51) |
| `src/screens/main/answer/answer-hints.tsx` | 100.00 (10/10) | 100.00 (8/8) | 100.00 (6/6) | 100.00 (9/9) |
| `src/screens/main/answer/answer-lines.tsx` | 90.90 (10/11) | 83.33 (10/12) | 100.00 (3/3) | 90.90 (10/11) |
| `src/screens/main/answer/answer-press.ts` | 96.29 (26/27) | 96.66 (29/30) | 100.00 (3/3) | 96.29 (26/27) |
| `src/screens/main/answer/answer-rest.ts` | 100.00 (28/28) | 98.07 (51/52) | 100.00 (4/4) | 100.00 (28/28) |
| `src/screens/main/answer/answer-top-card.tsx` | 97.43 (38/39) | 98.03 (50/51) | 100.00 (8/8) | 97.36 (37/38) |
| `src/screens/main/answer/asked-examples.tsx` | 100.00 (8/8) | 100.00 (3/3) | 100.00 (4/4) | 100.00 (8/8) |
| `src/screens/main/answer/band-body.tsx` | 100.00 (42/42) | 97.61 (41/42) | 100.00 (19/19) | 100.00 (39/39) |
| `src/screens/main/answer/band-edge-slide.ts` | 98.11 (52/53) | 85.71 (12/14) | 100.00 (13/13) | 98.00 (49/50) |
| `src/screens/main/answer/band-head-words.tsx` | 100.00 (15/15) | 100.00 (22/22) | 100.00 (6/6) | 100.00 (14/14) |
| `src/screens/main/answer/band-hour-marks.tsx` | 100.00 (10/10) | 100.00 (2/2) | 100.00 (5/5) | 100.00 (10/10) |
| `src/screens/main/answer/band-track.tsx` | 100.00 (26/26) | 100.00 (12/12) | 100.00 (13/13) | 100.00 (23/23) |
| `src/screens/main/answer/booking-band.ts` | 88.88 (32/36) | 61.11 (11/18) | 87.50 (14/16) | 87.87 (29/33) |
| `src/screens/main/answer/booking-bar.tsx` | 100.00 (12/12) | 75.00 (3/4) | 100.00 (3/3) | 100.00 (12/12) |
| `src/screens/main/answer/booking-flag-rows.tsx` | 16.66 (1/6) | 0.00 (0/6) | 0.00 (0/2) | 16.66 (1/6) |
| `src/screens/main/answer/candidate-rows.tsx` | 100.00 (13/13) | 88.88 (24/27) | 100.00 (8/8) | 100.00 (13/13) |
| `src/screens/main/answer/card-caps.ts` | 100.00 (57/57) | 96.07 (49/51) | 100.00 (8/8) | 100.00 (56/56) |
| `src/screens/main/answer/card-drag.ts` | 82.30 (93/113) | 74.19 (69/93) | 83.33 (20/24) | 82.30 (93/113) |
| `src/screens/main/answer/card-flag-rows.tsx` | 100.00 (9/9) | 64.28 (9/14) | 100.00 (4/4) | 100.00 (8/8) |
| `src/screens/main/answer/card-header.tsx` | 95.65 (44/46) | 77.55 (38/49) | 100.00 (13/13) | 95.65 (44/46) |
| `src/screens/main/answer/card-levels.ts` | 100.00 (36/36) | 87.50 (28/32) | 100.00 (10/10) | 100.00 (33/33) |
| `src/screens/main/answer/card-motion.ts` | 90.00 (45/50) | 83.33 (20/24) | 100.00 (13/13) | 90.00 (45/50) |
| `src/screens/main/answer/card-note.tsx` | 100.00 (2/2) | 100.00 (2/2) | 100.00 (1/1) | 100.00 (2/2) |
| `src/screens/main/answer/card-questions.tsx` | 88.63 (39/44) | 80.00 (32/40) | 72.22 (13/18) | 88.63 (39/44) |
| `src/screens/main/answer/card-raise.ts` | 100.00 (17/17) | 100.00 (8/8) | 100.00 (5/5) | 100.00 (17/17) |
| `src/screens/main/answer/card-run.ts` | 92.70 (89/96) | 92.94 (79/85) | 100.00 (18/18) | 92.70 (89/96) |
| `src/screens/main/answer/card-state.ts` | 100.00 (35/35) | 95.00 (19/20) | 100.00 (11/11) | 100.00 (34/34) |
| `src/screens/main/answer/card-top.ts` | 100.00 (4/4) | — (0/0) | 100.00 (2/2) | 100.00 (4/4) |
| `src/screens/main/answer/close-button.tsx` | 100.00 (4/4) | 100.00 (1/1) | 100.00 (2/2) | 100.00 (4/4) |
| `src/screens/main/answer/condition-chip.tsx` | 100.00 (11/11) | 100.00 (7/7) | 100.00 (6/6) | 100.00 (10/10) |
| `src/screens/main/answer/condition-chips.tsx` | 100.00 (30/30) | 98.07 (51/52) | 100.00 (16/16) | 100.00 (29/29) |
| `src/screens/main/answer/dock-chips.tsx` | 100.00 (5/5) | 60.00 (3/5) | 100.00 (2/2) | 100.00 (5/5) |
| `src/screens/main/answer/failed-and-waiting.tsx` | 100.00 (4/4) | — (0/0) | 100.00 (3/3) | 100.00 (3/3) |
| `src/screens/main/answer/folded-height.ts` | 100.00 (9/9) | 100.00 (6/6) | 100.00 (4/4) | 100.00 (9/9) |
| `src/screens/main/answer/follow-up-chips.tsx` | 100.00 (14/14) | 83.33 (5/6) | 100.00 (6/6) | 100.00 (12/12) |
| `src/screens/main/answer/frame-card-parts.ts` | 100.00 (6/6) | 100.00 (2/2) | 50.00 (1/2) | 100.00 (6/6) |
| `src/screens/main/answer/frame-card.tsx` | 100.00 (1/1) | — (0/0) | 100.00 (1/1) | 100.00 (1/1) |
| `src/screens/main/answer/grip-places.ts` | 100.00 (18/18) | 100.00 (28/28) | 100.00 (6/6) | 100.00 (18/18) |
| `src/screens/main/answer/grip-sheet.ts` | 91.89 (34/37) | 82.92 (34/41) | 100.00 (15/15) | 91.42 (32/35) |
| `src/screens/main/answer/held-height.ts` | 100.00 (30/30) | 100.00 (24/24) | 100.00 (7/7) | 100.00 (30/30) |
| `src/screens/main/answer/invitation-frame.tsx` | 100.00 (3/3) | 100.00 (10/10) | 100.00 (1/1) | 100.00 (3/3) |
| `src/screens/main/answer/invited-card.tsx` | 100.00 (11/11) | 100.00 (13/13) | 100.00 (4/4) | 100.00 (11/11) |
| `src/screens/main/answer/join-in-place.tsx` | 100.00 (5/5) | — (0/0) | 100.00 (2/2) | 100.00 (5/5) |
| `src/screens/main/answer/kept-scene.tsx` | 100.00 (8/8) | 100.00 (6/6) | 100.00 (3/3) | 100.00 (7/7) |
| `src/screens/main/answer/keyboard-headline.tsx` | 18.75 (3/16) | 6.06 (2/33) | 66.66 (2/3) | 18.75 (3/16) |
| `src/screens/main/answer/kind-chips.tsx` | 92.59 (25/27) | 85.18 (23/27) | 90.90 (10/11) | 92.00 (23/25) |
| `src/screens/main/answer/leave-button.tsx` | 100.00 (22/22) | 100.00 (22/22) | 100.00 (4/4) | 100.00 (22/22) |
| `src/screens/main/answer/line-types.ts` | 100.00 (3/3) | — (0/0) | — (0/0) | 100.00 (3/3) |
| `src/screens/main/answer/listed-rows.ts` | 100.00 (6/6) | 75.00 (3/4) | 100.00 (4/4) | 100.00 (5/5) |
| `src/screens/main/answer/location-offer.ts` | 100.00 (7/7) | — (0/0) | 100.00 (4/4) | 100.00 (7/7) |
| `src/screens/main/answer/lookup-card.tsx` | 93.02 (40/43) | 91.11 (41/45) | 90.47 (19/21) | 92.68 (38/41) |
| `src/screens/main/answer/low-band.tsx` | 100.00 (8/8) | 85.71 (12/14) | 100.00 (2/2) | 100.00 (8/8) |
| `src/screens/main/answer/made-card.tsx` | 100.00 (3/3) | 100.00 (2/2) | 100.00 (1/1) | 100.00 (3/3) |
| `src/screens/main/answer/made-mark-card.tsx` | 100.00 (8/8) | 60.00 (6/10) | 100.00 (2/2) | 100.00 (8/8) |
| `src/screens/main/answer/made-quest-frame.tsx` | 100.00 (2/2) | 100.00 (2/2) | 100.00 (1/1) | 100.00 (2/2) |
| `src/screens/main/answer/mark-card.tsx` | 96.55 (28/29) | 90.90 (30/33) | 87.50 (7/8) | 96.29 (26/27) |
| `src/screens/main/answer/mark-rows.tsx` | 97.22 (35/36) | 93.10 (27/29) | 100.00 (11/11) | 97.05 (33/34) |
| `src/screens/main/answer/meal-card.ts` | 87.50 (7/8) | 50.00 (1/2) | 75.00 (3/4) | 87.50 (7/8) |
| `src/screens/main/answer/meal-day.ts` | 100.00 (9/9) | 100.00 (8/8) | 100.00 (1/1) | 100.00 (9/9) |
| `src/screens/main/answer/meal-list.tsx` | 94.52 (69/73) | 90.78 (69/76) | 93.93 (31/33) | 94.11 (64/68) |
| `src/screens/main/answer/meal-menu.tsx` | 96.07 (49/51) | 89.23 (58/65) | 92.00 (23/25) | 97.77 (44/45) |
| `src/screens/main/answer/meal-words.ts` | 90.90 (10/11) | 87.50 (14/16) | 100.00 (1/1) | 90.90 (10/11) |
| `src/screens/main/answer/moved-band.ts` | 100.00 (20/20) | 92.30 (24/26) | 100.00 (5/5) | 100.00 (20/20) |
| `src/screens/main/answer/offer-buttons.tsx` | 50.00 (3/6) | 50.00 (1/2) | 33.33 (1/3) | 50.00 (3/6) |
| `src/screens/main/answer/offered-words.tsx` | 100.00 (6/6) | 100.00 (2/2) | 100.00 (3/3) | 100.00 (5/5) |
| `src/screens/main/answer/old-turn-line.tsx` | 100.00 (9/9) | 83.33 (5/6) | 100.00 (4/4) | 100.00 (9/9) |
| `src/screens/main/answer/open-card.tsx` | 98.33 (59/60) | 96.36 (53/55) | 93.33 (14/15) | 98.27 (57/58) |
| `src/screens/main/answer/open-part.tsx` | 100.00 (13/13) | 93.10 (27/29) | 100.00 (3/3) | 100.00 (13/13) |
| `src/screens/main/answer/opened-mark.ts` | 94.11 (16/17) | 86.66 (13/15) | 100.00 (5/5) | 94.11 (16/17) |
| `src/screens/main/answer/over-price-rows.tsx` | 100.00 (10/10) | 66.66 (8/12) | 100.00 (3/3) | 100.00 (10/10) |
| `src/screens/main/answer/party-steps.tsx` | 100.00 (16/16) | 100.00 (11/11) | 87.50 (7/8) | 100.00 (14/14) |
| `src/screens/main/answer/person-rows.tsx` | 100.00 (38/38) | 95.34 (41/43) | 100.00 (12/12) | 100.00 (38/38) |
| `src/screens/main/answer/pick-head.tsx` | 100.00 (47/47) | 98.14 (53/54) | 100.00 (15/15) | 100.00 (45/45) |
| `src/screens/main/answer/pick-time-sheet.tsx` | 79.31 (23/29) | 69.23 (18/26) | 63.63 (7/11) | 79.31 (23/29) |
| `src/screens/main/answer/picking-place.ts` | 100.00 (12/12) | 100.00 (18/18) | 100.00 (3/3) | 100.00 (12/12) |
| `src/screens/main/answer/plan-action.tsx` | 97.08 (100/103) | 98.02 (149/152) | 85.00 (17/20) | 97.02 (98/101) |
| `src/screens/main/answer/plan-card.tsx` | 100.00 (44/44) | 96.87 (93/96) | 100.00 (15/15) | 100.00 (41/41) |
| `src/screens/main/answer/plan-stepper.tsx` | 66.66 (10/15) | 42.10 (8/19) | 33.33 (2/6) | 64.28 (9/14) |
| `src/screens/main/answer/proposal-flag-rows.tsx` | 100.00 (9/9) | 85.71 (12/14) | 100.00 (5/5) | 100.00 (8/8) |
| `src/screens/main/answer/quest-scene-frame.tsx` | 92.10 (35/38) | 81.81 (18/22) | 87.50 (7/8) | 92.10 (35/38) |
| `src/screens/main/answer/quest-steps.tsx` | 100.00 (8/8) | 100.00 (10/10) | 100.00 (3/3) | 100.00 (8/8) |
| `src/screens/main/answer/question-groups.ts` | 100.00 (14/14) | 83.33 (5/6) | 100.00 (7/7) | 100.00 (12/12) |
| `src/screens/main/answer/question-list.tsx` | 100.00 (35/35) | 93.33 (28/30) | 100.00 (19/19) | 100.00 (33/33) |
| `src/screens/main/answer/raise-handle.tsx` | 100.00 (9/9) | — (0/0) | 100.00 (3/3) | 100.00 (8/8) |
| `src/screens/main/answer/received-invitation-card.tsx` | 100.00 (16/16) | 100.00 (21/21) | 100.00 (7/7) | 100.00 (16/16) |
| `src/screens/main/answer/refusal-reply.tsx` | 96.15 (50/52) | 96.36 (53/55) | 93.33 (28/30) | 95.74 (45/47) |
| `src/screens/main/answer/relax-buttons.tsx` | 100.00 (6/6) | 100.00 (6/6) | 100.00 (3/3) | 100.00 (6/6) |
| `src/screens/main/answer/reply-picks.tsx` | 100.00 (17/17) | 95.83 (23/24) | 100.00 (5/5) | 100.00 (16/16) |
| `src/screens/main/answer/reply-steps.tsx` | 87.50 (21/24) | 61.29 (19/31) | 87.50 (7/8) | 90.90 (20/22) |
| `src/screens/main/answer/reply-words.tsx` | 100.00 (60/60) | 94.93 (75/79) | 100.00 (14/14) | 100.00 (54/54) |
| `src/screens/main/answer/room-offer.tsx` | 100.00 (9/9) | 75.00 (3/4) | 100.00 (5/5) | 100.00 (8/8) |
| `src/screens/main/answer/row-four-actions.tsx` | 100.00 (6/6) | 100.00 (2/2) | 66.66 (2/3) | 100.00 (6/6) |
| `src/screens/main/answer/row-four-buttons.tsx` | 96.87 (62/64) | 89.28 (50/56) | 100.00 (17/17) | 96.66 (58/60) |
| `src/screens/main/answer/scene-frame.tsx` | 100.00 (30/30) | 100.00 (12/12) | 100.00 (12/12) | 100.00 (29/29) |
| `src/screens/main/answer/seat-picking.tsx` | 95.83 (23/24) | 71.42 (10/14) | 100.00 (10/10) | 95.23 (20/21) |
| `src/screens/main/answer/sentence-slot.ts` | 100.00 (5/5) | 88.88 (8/9) | 100.00 (4/4) | 100.00 (5/5) |
| `src/screens/main/answer/set-quest-line.tsx` | 100.00 (9/9) | 91.66 (11/12) | 100.00 (2/2) | 100.00 (9/9) |
| `src/screens/main/answer/sheet-hint.tsx` | 96.87 (31/32) | 92.30 (12/13) | 91.66 (11/12) | 96.87 (31/32) |
| `src/screens/main/answer/sheet-link.ts` | 89.28 (25/28) | 68.75 (22/32) | 90.00 (9/10) | 89.28 (25/28) |
| `src/screens/main/answer/skipped-classes.tsx` | 100.00 (23/23) | 100.00 (23/23) | 100.00 (12/12) | 100.00 (23/23) |
| `src/screens/main/answer/steady.ts` | 100.00 (14/14) | 100.00 (10/10) | 100.00 (4/4) | 100.00 (14/14) |
| `src/screens/main/answer/steps-bar.tsx` | 97.05 (66/68) | 77.27 (34/44) | 96.42 (27/28) | 96.72 (59/61) |
| `src/screens/main/answer/steps-strip.tsx` | 88.88 (24/27) | 64.28 (9/14) | 91.66 (11/12) | 88.46 (23/26) |
| `src/screens/main/answer/study-group-act.ts` | 87.93 (51/58) | 80.70 (46/57) | 81.81 (9/11) | 89.47 (51/57) |
| `src/screens/main/answer/study-group-body.tsx` | 90.14 (64/71) | 90.16 (55/61) | 82.60 (19/23) | 91.30 (63/69) |
| `src/screens/main/answer/study-group-booking.ts` | 95.65 (22/23) | 83.87 (26/31) | 88.88 (8/9) | 95.23 (20/21) |
| `src/screens/main/answer/study-group-parts.tsx` | 77.77 (14/18) | 63.63 (14/22) | 100.00 (7/7) | 76.47 (13/17) |
| `src/screens/main/answer/study-group-reopen.ts` | 84.61 (11/13) | 70.00 (7/10) | 100.00 (4/4) | 83.33 (10/12) |
| `src/screens/main/answer/study-group-request.ts` | 94.59 (35/37) | 72.09 (31/43) | 94.11 (16/17) | 93.33 (28/30) |
| `src/screens/main/answer/study-rows.ts` | 100.00 (17/17) | 62.50 (5/8) | 100.00 (12/12) | 100.00 (10/10) |
| `src/screens/main/answer/study-seat.tsx` | 100.00 (5/5) | 100.00 (9/9) | 100.00 (1/1) | 100.00 (5/5) |
| `src/screens/main/answer/study-spaces.tsx` | 100.00 (10/10) | 71.42 (5/7) | 100.00 (4/4) | 100.00 (10/10) |
| `src/screens/main/answer/taken-card.tsx` | 100.00 (10/10) | 86.66 (13/15) | 100.00 (4/4) | 100.00 (9/9) |
| `src/screens/main/answer/time-band.tsx` | 100.00 (57/57) | 96.49 (55/57) | 100.00 (19/19) | 100.00 (56/56) |
| `src/screens/main/answer/time-bar.tsx` | 100.00 (41/41) | 95.55 (43/45) | 93.33 (14/15) | 100.00 (40/40) |
| `src/screens/main/answer/time-card-grip.ts` | 98.31 (117/119) | 84.44 (76/90) | 100.00 (31/31) | 98.19 (109/111) |
| `src/screens/main/answer/time-card-skips.ts` | 100.00 (14/14) | 94.44 (17/18) | 100.00 (2/2) | 100.00 (14/14) |
| `src/screens/main/answer/time-card-strip.tsx` | 100.00 (10/10) | 100.00 (6/6) | 100.00 (4/4) | 100.00 (10/10) |
| `src/screens/main/answer/told-action.ts` | 100.00 (27/27) | 100.00 (24/24) | 100.00 (6/6) | 100.00 (27/27) |
| `src/screens/main/answer/top-stops.tsx` | 100.00 (12/12) | 100.00 (8/8) | 100.00 (4/4) | 100.00 (12/12) |
| `src/screens/main/answer/use-corrections.ts` | 83.01 (44/53) | 83.87 (26/31) | 88.88 (24/27) | 81.25 (39/48) |
| `src/screens/main/answer/use-group-booking.ts` | 89.23 (58/65) | 87.05 (74/85) | 84.21 (16/19) | 91.93 (57/62) |
| `src/screens/main/answer/who-words.ts` | 100.00 (2/2) | — (0/0) | 100.00 (1/1) | 100.00 (2/2) |
| `src/screens/main/answer/words-rest.ts` | 100.00 (33/33) | 90.38 (47/52) | 100.00 (14/14) | 100.00 (28/28) |
| `src/screens/main/ask-about.tsx` | 100.00 (11/11) | 95.45 (21/22) | 100.00 (4/4) | 100.00 (10/10) |
| `src/screens/main/asking-layer.tsx` | 100.00 (33/33) | 100.00 (11/11) | 100.00 (12/12) | 100.00 (31/31) |
| `src/screens/main/bottom-controls.tsx` | 100.00 (9/9) | 100.00 (6/6) | 100.00 (3/3) | 100.00 (9/9) |
| `src/screens/main/card-choices.tsx` | 26.08 (6/23) | 7.69 (1/13) | 8.33 (1/12) | 31.57 (6/19) |
| `src/screens/main/card-detail.tsx` | 81.81 (18/22) | 50.00 (4/8) | 81.81 (9/11) | 80.00 (16/20) |
| `src/screens/main/card-facts.tsx` | 100.00 (19/19) | 100.00 (24/24) | 100.00 (8/8) | 100.00 (17/17) |
| `src/screens/main/card-head.tsx` | 88.57 (31/35) | 70.00 (35/50) | 93.33 (14/15) | 88.23 (30/34) |
| `src/screens/main/card.tsx` | 100.00 (51/51) | 100.00 (78/78) | 100.00 (20/20) | 100.00 (49/49) |
| `src/screens/main/chat-bubbles.tsx` | 80.00 (12/15) | 88.88 (16/18) | 87.50 (7/8) | 80.00 (12/15) |
| `src/screens/main/chat-card-actions.tsx` | 100.00 (27/27) | 96.00 (24/25) | 100.00 (14/14) | 100.00 (24/24) |
| `src/screens/main/chat-cards.tsx` | 100.00 (26/26) | 81.81 (9/11) | 100.00 (9/9) | 100.00 (22/22) |
| `src/screens/main/chat-event-cards.tsx` | 100.00 (9/9) | 50.00 (1/2) | 85.71 (6/7) | 100.00 (7/7) |
| `src/screens/main/chat-markdown.tsx` | 91.80 (112/122) | 88.99 (97/109) | 95.83 (23/24) | 92.37 (109/118) |
| `src/screens/main/chat-proposal-card.tsx` | 95.65 (22/23) | 91.30 (42/46) | 90.00 (9/10) | 100.00 (20/20) |
| `src/screens/main/chat-quest-cards.tsx` | 90.00 (9/10) | 90.00 (9/10) | 100.00 (3/3) | 90.00 (9/10) |
| `src/screens/main/chat-restaurant-cards.tsx` | 100.00 (19/19) | 94.44 (17/18) | 100.00 (10/10) | 100.00 (19/19) |
| `src/screens/main/chat-sheet.tsx` | 100.00 (75/75) | 98.14 (53/54) | 100.00 (27/27) | 100.00 (70/70) |
| `src/screens/main/chat-travel-box.tsx` | 100.00 (11/11) | 100.00 (23/23) | 100.00 (4/4) | 100.00 (11/11) |
| `src/screens/main/context-chip.tsx` | 100.00 (7/7) | 75.00 (6/8) | 100.00 (3/3) | 100.00 (7/7) |
| `src/screens/main/first-run/first-run-ask.tsx` | 95.55 (43/45) | 91.66 (11/12) | 91.66 (22/24) | 97.61 (41/42) |
| `src/screens/main/first-run/interests-hint.tsx` | 100.00 (4/4) | 100.00 (2/2) | 100.00 (2/2) | 100.00 (4/4) |
| `src/screens/main/framed-camera.ts` | 98.59 (70/71) | 98.14 (53/54) | 100.00 (21/21) | 98.55 (68/69) |
| `src/screens/main/friend-list.tsx` | 100.00 (32/32) | 100.00 (19/19) | 100.00 (14/14) | 100.00 (32/32) |
| `src/screens/main/friend-panel-inset.ts` | 100.00 (1/1) | — (0/0) | — (0/0) | 100.00 (1/1) |
| `src/screens/main/friend-panel-requests.tsx` | 90.47 (19/21) | 81.25 (13/16) | 88.88 (8/9) | 90.47 (19/21) |
| `src/screens/main/friend-panel.tsx` | 100.00 (41/41) | 96.77 (30/31) | 100.00 (19/19) | 100.00 (38/38) |
| `src/screens/main/friend-profile.tsx` | 95.23 (20/21) | 85.71 (12/14) | 100.00 (12/12) | 95.00 (19/20) |
| `src/screens/main/input-keyboard.ts` | 100.00 (7/7) | 100.00 (4/4) | 100.00 (3/3) | 100.00 (7/7) |
| `src/screens/main/keyboard-scrim.tsx` | 100.00 (3/3) | — (0/0) | 100.00 (2/2) | 100.00 (3/3) |
| `src/screens/main/kind-square.tsx` | 100.00 (8/8) | 50.00 (1/2) | 100.00 (3/3) | 100.00 (8/8) |
| `src/screens/main/layer-tiles.tsx` | 100.00 (7/7) | 100.00 (20/20) | 100.00 (1/1) | 100.00 (7/7) |
| `src/screens/main/layers.tsx` | 97.29 (72/74) | 96.29 (26/27) | 96.55 (28/29) | 98.52 (67/68) |
| `src/screens/main/layout.ts` | 100.00 (55/55) | 100.00 (32/32) | 100.00 (21/21) | 100.00 (55/55) |
| `src/screens/main/library/act-stage.ts` | 100.00 (31/31) | 100.00 (12/12) | 100.00 (14/14) | 100.00 (26/26) |
| `src/screens/main/library/book-room-card.tsx` | 92.00 (69/75) | 83.78 (62/74) | 80.76 (21/26) | 96.96 (64/66) |
| `src/screens/main/library/book-seat-card.tsx` | 94.54 (52/55) | 92.00 (92/100) | 100.00 (15/15) | 94.54 (52/55) |
| `src/screens/main/library/booked-ticket.tsx` | 100.00 (17/17) | 94.44 (17/18) | 100.00 (6/6) | 100.00 (17/17) |
| `src/screens/main/library/booking-kept.ts` | 100.00 (9/9) | 100.00 (7/7) | 100.00 (3/3) | 100.00 (8/8) |
| `src/screens/main/library/booking-stage.ts` | 94.44 (34/36) | 95.34 (41/43) | 81.25 (13/16) | 94.11 (32/34) |
| `src/screens/main/library/bookings-cards.tsx` | 93.50 (72/77) | 90.35 (103/114) | 96.15 (25/26) | 92.95 (66/71) |
| `src/screens/main/library/chat-library-cards.tsx` | 93.10 (27/29) | 92.68 (38/41) | 100.00 (9/9) | 93.10 (27/29) |
| `src/screens/main/library/floor-cells.tsx` | 100.00 (20/20) | 100.00 (22/22) | 100.00 (13/13) | 100.00 (18/18) |
| `src/screens/main/library/library-done.tsx` | 96.42 (27/28) | 94.87 (37/39) | 81.81 (9/11) | 96.42 (27/28) |
| `src/screens/main/library/library-parts.tsx` | 100.00 (21/21) | 95.91 (47/49) | 100.00 (9/9) | 100.00 (21/21) |
| `src/screens/main/library/own-bubbles.ts` | 100.00 (6/6) | 83.33 (5/6) | 100.00 (4/4) | 100.00 (6/6) |
| `src/screens/main/library/room-ask-more.tsx` | 100.00 (27/27) | 83.33 (10/12) | 100.00 (7/7) | 100.00 (27/27) |
| `src/screens/main/library/room-counting.ts` | 100.00 (65/65) | 100.00 (21/21) | 100.00 (20/20) | 100.00 (62/62) |
| `src/screens/main/library/room-kind-chooser.tsx` | 100.00 (16/16) | 75.00 (6/8) | 100.00 (5/5) | 100.00 (16/16) |
| `src/screens/main/library/room-kind-counts.ts` | 78.57 (11/14) | — (0/0) | 70.00 (7/10) | 76.92 (10/13) |
| `src/screens/main/library/room-list.tsx` | 95.83 (23/24) | 90.47 (19/21) | 100.00 (7/7) | 95.83 (23/24) |
| `src/screens/main/library/room-number-chooser.tsx` | 100.00 (8/8) | 75.00 (3/4) | 100.00 (5/5) | 100.00 (7/7) |
| `src/screens/main/library/room-parts.tsx` | 100.00 (7/7) | 57.14 (4/7) | 100.00 (5/5) | 100.00 (7/7) |
| `src/screens/main/library/room-party.tsx` | 96.62 (86/89) | 88.73 (63/71) | 92.85 (26/28) | 96.51 (83/86) |
| `src/screens/main/library/room-ticket.tsx` | 100.00 (14/14) | 95.65 (22/23) | 100.00 (5/5) | 100.00 (12/12) |
| `src/screens/main/library/room-times.ts` | 100.00 (4/4) | 50.00 (2/4) | 100.00 (2/2) | 100.00 (3/3) |
| `src/screens/main/library/seat-booking.ts` | 96.49 (55/57) | 92.85 (26/28) | 87.50 (7/8) | 96.36 (53/55) |
| `src/screens/main/library/seat-calls.ts` | 100.00 (27/27) | 100.00 (16/16) | 100.00 (6/6) | 100.00 (27/27) |
| `src/screens/main/library/seat-map.tsx` | 97.87 (46/47) | 96.96 (32/33) | 100.00 (10/10) | 97.82 (45/46) |
| `src/screens/main/library/seat-offer.tsx` | 94.44 (17/18) | 90.62 (29/32) | 88.88 (8/9) | 94.44 (17/18) |
| `src/screens/main/library/seat-picker.tsx` | 100.00 (27/27) | 89.47 (17/19) | 100.00 (14/14) | 100.00 (27/27) |
| `src/screens/main/library/seat-room.tsx` | 98.61 (71/72) | 87.87 (58/66) | 100.00 (23/23) | 98.57 (69/70) |
| `src/screens/main/library/seat-ticket.tsx` | 100.00 (18/18) | 95.55 (43/45) | 100.00 (9/9) | 100.00 (18/18) |
| `src/screens/main/library/seats-card.tsx` | 91.66 (44/48) | 82.60 (38/46) | 85.00 (17/20) | 91.11 (41/45) |
| `src/screens/main/library/seats-wait.ts` | 100.00 (9/9) | 50.00 (1/2) | 100.00 (5/5) | 100.00 (9/9) |
| `src/screens/main/library/slot-band.tsx` | 85.00 (51/60) | 64.44 (29/45) | 70.00 (14/20) | 84.48 (49/58) |
| `src/screens/main/library/use-away-seats.ts` | 100.00 (19/19) | 90.00 (18/20) | 100.00 (8/8) | 100.00 (15/15) |
| `src/screens/main/library/use-chooser.tsx` | 92.85 (13/14) | 100.00 (8/8) | 100.00 (7/7) | 92.85 (13/14) |
| `src/screens/main/library/use-confirming.ts` | 92.00 (23/25) | 66.66 (8/12) | 80.00 (4/5) | 92.00 (23/25) |
| `src/screens/main/library/use-library-call.ts` | 97.61 (82/84) | 82.35 (42/51) | 96.66 (29/30) | 97.59 (81/83) |
| `src/screens/main/library/use-room-counts.ts` | 100.00 (21/21) | 100.00 (2/2) | 100.00 (16/16) | 100.00 (17/17) |
| `src/screens/main/library/use-seat-stay.ts` | 100.00 (4/4) | 50.00 (1/2) | 100.00 (4/4) | 100.00 (4/4) |
| `src/screens/main/library/use-seat-zoom.ts` | 98.03 (100/102) | 78.12 (25/32) | 100.00 (27/27) | 97.91 (94/96) |
| `src/screens/main/library/waiting-room-card.tsx` | 75.00 (9/12) | 57.89 (11/19) | 50.00 (2/4) | 81.81 (9/11) |
| `src/screens/main/library/waiting-room.ts` | 85.71 (6/7) | 100.00 (2/2) | 50.00 (1/2) | 100.00 (6/6) |
| `src/screens/main/list-parts.tsx` | 100.00 (24/24) | 100.00 (16/16) | 100.00 (11/11) | 100.00 (23/23) |
| `src/screens/main/location-explanation.tsx` | 100.00 (1/1) | 100.00 (4/4) | 100.00 (1/1) | 100.00 (1/1) |
| `src/screens/main/lowered-away.tsx` | 100.00 (27/27) | 100.00 (15/15) | 100.00 (10/10) | 100.00 (25/25) |
| `src/screens/main/made-quest-line.tsx` | 100.00 (3/3) | 100.00 (2/2) | 100.00 (2/2) | 100.00 (3/3) |
| `src/screens/main/main-map-view.tsx` | 93.10 (27/29) | 75.00 (3/4) | 88.88 (8/9) | 93.10 (27/29) |
| `src/screens/main/main-screen.tsx` | 100.00 (53/53) | 97.43 (38/39) | 100.00 (14/14) | 100.00 (52/52) |
| `src/screens/main/map-bottom.tsx` | 100.00 (45/45) | 98.01 (99/101) | 100.00 (14/14) | 100.00 (45/45) |
| `src/screens/main/map-cover.ts` | 100.00 (19/19) | 100.00 (6/6) | 100.00 (8/8) | 100.00 (19/19) |
| `src/screens/main/map-join.tsx` | 100.00 (16/16) | 90.00 (9/10) | 100.00 (5/5) | 100.00 (15/15) |
| `src/screens/main/meet-button.tsx` | 100.00 (9/9) | 100.00 (2/2) | 100.00 (4/4) | 100.00 (9/9) |
| `src/screens/main/mention-list.tsx` | 100.00 (13/13) | 70.00 (7/10) | 100.00 (5/5) | 100.00 (13/13) |
| `src/screens/main/mention-words.tsx` | 100.00 (4/4) | 100.00 (2/2) | 100.00 (2/2) | 100.00 (4/4) |
| `src/screens/main/my-card.tsx` | 94.73 (18/19) | 83.33 (10/12) | 100.00 (6/6) | 94.73 (18/19) |
| `src/screens/main/party-change.ts` | 93.93 (62/66) | 75.00 (42/56) | 100.00 (22/22) | 93.65 (59/63) |
| `src/screens/main/past-chats.tsx` | 100.00 (27/27) | 92.59 (25/27) | 100.00 (6/6) | 100.00 (27/27) |
| `src/screens/main/place-card.tsx` | 90.47 (38/42) | 86.11 (31/36) | 89.47 (17/19) | 89.47 (34/38) |
| `src/screens/main/place-looks.ts` | 100.00 (1/1) | — (0/0) | — (0/0) | 100.00 (1/1) |
| `src/screens/main/quest-list-rows.ts` | 100.00 (6/6) | 100.00 (4/4) | 100.00 (4/4) | 100.00 (5/5) |
| `src/screens/main/quest-list.tsx` | 96.07 (49/51) | 91.66 (33/36) | 100.00 (15/15) | 95.91 (47/49) |
| `src/screens/main/room-consent.tsx` | 88.57 (62/70) | 76.08 (35/46) | 88.88 (16/18) | 88.40 (61/69) |
| `src/screens/main/room-consented.tsx` | 100.00 (19/19) | 0.00 (0/4) | 100.00 (5/5) | 100.00 (19/19) |
| `src/screens/main/route-link.tsx` | 100.00 (6/6) | 100.00 (2/2) | 100.00 (2/2) | 100.00 (6/6) |
| `src/screens/main/route-with-card.ts` | 100.00 (17/17) | 100.00 (14/14) | 100.00 (5/5) | 100.00 (16/16) |
| `src/screens/main/seen-card.tsx` | 100.00 (11/11) | 100.00 (12/12) | 100.00 (2/2) | 100.00 (11/11) |
| `src/screens/main/step-press.ts` | 100.00 (5/5) | 100.00 (9/9) | 100.00 (3/3) | 100.00 (5/5) |
| `src/screens/main/steps-made.ts` | 94.11 (16/17) | 86.66 (13/15) | 100.00 (8/8) | 92.85 (13/14) |
| `src/screens/main/study-rows.tsx` | 90.00 (27/30) | 96.15 (25/26) | 72.72 (8/11) | 96.42 (27/28) |
| `src/screens/main/thing-card.tsx` | 90.00 (45/50) | 80.55 (29/36) | 100.00 (7/7) | 90.00 (45/50) |
| `src/screens/main/tutorial/guide-actions.tsx` | 100.00 (15/15) | 100.00 (10/10) | 100.00 (5/5) | 100.00 (15/15) |
| `src/screens/main/tutorial/guide-bubble.tsx` | 100.00 (30/30) | 89.47 (68/76) | 100.00 (10/10) | 100.00 (29/29) |
| `src/screens/main/tutorial/guide-facts.tsx` | 100.00 (29/29) | 100.00 (16/16) | 100.00 (9/9) | 100.00 (26/26) |
| `src/screens/main/tutorial/guide-frame.tsx` | 98.38 (61/62) | 89.58 (43/48) | 100.00 (15/15) | 98.36 (60/61) |
| `src/screens/main/tutorial/guide-panel.tsx` | 100.00 (11/11) | 100.00 (10/10) | 100.00 (3/3) | 100.00 (11/11) |
| `src/screens/main/tutorial/guide-parts.tsx` | 89.47 (17/19) | 95.45 (21/22) | 84.61 (11/13) | 89.47 (17/19) |
| `src/screens/main/tutorial/guide-places.ts` | 100.00 (7/7) | 100.00 (4/4) | 100.00 (3/3) | 100.00 (6/6) |
| `src/screens/main/tutorial/scene-marks.ts` | 96.87 (62/64) | 78.43 (40/51) | 100.00 (16/16) | 96.72 (59/61) |
| `src/screens/main/tutorial/tutorial-guide.tsx` | 100.00 (54/54) | 91.17 (31/34) | 100.00 (19/19) | 100.00 (50/50) |
| `src/screens/main/tutorial/tutorial-list-rows.tsx` | 100.00 (5/5) | — (0/0) | 100.00 (3/3) | 100.00 (5/5) |
| `src/screens/main/tutorial/tutorial-list.tsx` | 100.00 (8/8) | 66.66 (2/3) | 100.00 (6/6) | 100.00 (8/8) |
| `src/screens/main/tutorial/tutorial-panel.tsx` | 100.00 (9/9) | 75.00 (3/4) | 100.00 (2/2) | 100.00 (9/9) |
| `src/screens/main/tutorial/tutorial-pill.tsx` | 100.00 (11/11) | 100.00 (6/6) | 100.00 (4/4) | 100.00 (11/11) |
| `src/screens/main/tutorial/tutorial-places.tsx` | 87.50 (14/16) | 77.27 (17/22) | 100.00 (9/9) | 86.66 (13/15) |
| `src/screens/main/tutorial/tutorial-sheet.tsx` | 100.00 (7/7) | 100.00 (6/6) | 100.00 (3/3) | 100.00 (6/6) |
| `src/screens/main/tutorial/use-asked-guide.ts` | 100.00 (35/35) | 96.29 (26/27) | 100.00 (10/10) | 100.00 (32/32) |
| `src/screens/main/tutorial/use-guide-flow.ts` | 100.00 (20/20) | 71.42 (10/14) | 100.00 (13/13) | 100.00 (16/16) |
| `src/screens/main/tutorial/use-guide-map.ts` | 88.40 (61/69) | 85.48 (53/62) | 89.47 (17/19) | 89.39 (59/66) |
| `src/screens/main/tutorial/use-guide-quest.ts` | 100.00 (29/29) | 88.23 (15/17) | 100.00 (9/9) | 100.00 (27/27) |
| `src/screens/main/tutorial/use-guide-route.ts` | 100.00 (10/10) | 100.00 (6/6) | 100.00 (4/4) | 100.00 (10/10) |
| `src/screens/main/tutorial/use-main-tutorial.ts` | 100.00 (3/3) | 100.00 (3/3) | 100.00 (1/1) | 100.00 (3/3) |
| `src/screens/main/tutorial/use-map-tap.ts` | 100.00 (45/45) | 100.00 (17/17) | 100.00 (19/19) | 100.00 (44/44) |
| `src/screens/main/tutorial/use-tutorial-flow.ts` | 86.66 (26/30) | 62.50 (5/8) | 90.90 (10/11) | 85.71 (24/28) |
| `src/screens/main/tutorial/web-links.tsx` | 66.66 (2/3) | 50.00 (1/2) | 50.00 (1/2) | 100.00 (2/2) |
| `src/screens/main/use-active-party-room.tsx` | 90.90 (10/11) | 83.33 (5/6) | 100.00 (4/4) | 90.00 (9/10) |
| `src/screens/main/use-answer-faces.ts` | 98.24 (56/57) | 89.18 (66/74) | 100.00 (20/20) | 98.03 (50/51) |
| `src/screens/main/use-answer-map.ts` | 98.79 (82/83) | 94.87 (74/78) | 96.15 (25/26) | 98.68 (75/76) |
| `src/screens/main/use-answer-walks.ts` | 100.00 (42/42) | 100.00 (17/17) | 100.00 (25/25) | 100.00 (34/34) |
| `src/screens/main/use-asked-bookings.ts` | 100.00 (14/14) | 88.88 (8/9) | 100.00 (4/4) | 100.00 (14/14) |
| `src/screens/main/use-asked-card.ts` | 98.24 (56/57) | 93.47 (43/46) | 100.00 (11/11) | 98.18 (54/55) |
| `src/screens/main/use-asked-person.ts` | 100.00 (11/11) | 100.00 (8/8) | 100.00 (3/3) | 100.00 (10/10) |
| `src/screens/main/use-camera-moves.ts` | 100.00 (41/41) | 91.66 (11/12) | 100.00 (16/16) | 100.00 (41/41) |
| `src/screens/main/use-card-ask.ts` | 95.12 (39/41) | 95.08 (58/61) | 100.00 (9/9) | 95.12 (39/41) |
| `src/screens/main/use-context-chat.ts` | 100.00 (22/22) | 88.46 (23/26) | 100.00 (7/7) | 100.00 (21/21) |
| `src/screens/main/use-invitation-map.ts` | 100.00 (20/20) | 81.81 (9/11) | 100.00 (6/6) | 100.00 (18/18) |
| `src/screens/main/use-kept-conversation.ts` | 93.58 (73/78) | 94.28 (33/35) | 92.85 (26/28) | 94.52 (69/73) |
| `src/screens/main/use-location-explanation.ts` | 92.30 (24/26) | 85.71 (6/7) | 83.33 (10/12) | 95.83 (23/24) |
| `src/screens/main/use-looks-ahead.ts` | 100.00 (10/10) | 100.00 (6/6) | 100.00 (4/4) | 100.00 (10/10) |
| `src/screens/main/use-lookup-map.ts` | 100.00 (30/30) | 91.66 (22/24) | 90.90 (10/11) | 100.00 (28/28) |
| `src/screens/main/use-made-quest-card.ts` | 100.00 (23/23) | 95.65 (22/23) | 100.00 (8/8) | 100.00 (21/21) |
| `src/screens/main/use-made-scene-map.ts` | 97.39 (112/115) | 86.77 (105/121) | 100.00 (26/26) | 97.24 (106/109) |
| `src/screens/main/use-main-layers.ts` | 98.50 (66/67) | 88.09 (37/42) | 100.00 (22/22) | 98.27 (57/58) |
| `src/screens/main/use-main-map.ts` | 100.00 (30/30) | 100.00 (7/7) | 100.00 (12/12) | 100.00 (28/28) |
| `src/screens/main/use-map-view.ts` | 100.00 (65/65) | 100.00 (63/63) | 100.00 (22/22) | 100.00 (58/58) |
| `src/screens/main/use-me.ts` | 97.87 (46/47) | 97.67 (42/43) | 100.00 (12/12) | 97.77 (44/45) |
| `src/screens/main/use-mentions.ts` | 98.00 (49/50) | 90.00 (18/20) | 100.00 (17/17) | 97.95 (48/49) |
| `src/screens/main/use-plan-ask.ts` | 95.45 (21/22) | 66.66 (4/6) | 100.00 (6/6) | 95.45 (21/22) |
| `src/screens/main/use-plan-outcomes.ts` | 100.00 (19/19) | 94.44 (17/18) | 100.00 (5/5) | 100.00 (17/17) |
| `src/screens/main/use-pressed-place.ts` | 96.00 (48/50) | 91.30 (21/23) | 88.23 (15/17) | 95.83 (46/48) |
| `src/screens/main/use-proposal-making.ts` | 96.15 (50/52) | 91.30 (21/23) | 92.85 (13/14) | 96.00 (48/50) |
| `src/screens/main/use-quest-scene.ts` | 97.61 (41/42) | 93.54 (29/31) | 93.33 (14/15) | 97.14 (34/35) |
| `src/screens/main/use-received-invitation.ts` | 98.59 (70/71) | 93.87 (46/49) | 100.00 (20/20) | 98.48 (65/66) |
| `src/screens/main/use-recruiting-scene.ts` | 85.71 (42/49) | 95.23 (20/21) | 80.00 (12/15) | 85.10 (40/47) |
| `src/screens/main/use-rested-labels.ts` | 100.00 (34/34) | 98.36 (60/61) | 100.00 (11/11) | 100.00 (31/31) |
| `src/screens/main/use-room.ts` | 100.00 (32/32) | 89.13 (41/46) | 100.00 (4/4) | 100.00 (32/32) |
| `src/screens/main/use-route.ts` | 95.91 (94/98) | 94.64 (53/56) | 100.00 (26/26) | 95.69 (89/93) |
| `src/screens/main/use-selection.ts` | 98.52 (67/68) | 97.10 (67/69) | 100.00 (17/17) | 98.48 (65/66) |
| `src/screens/main/use-step-answer.ts` | 98.92 (92/93) | 89.18 (99/111) | 100.00 (37/37) | 98.73 (78/79) |
| `src/screens/main/use-things.ts` | 100.00 (99/99) | 93.63 (103/110) | 100.00 (29/29) | 100.00 (90/90) |
| `src/screens/main/use-viewport.ts` | 100.00 (7/7) | 100.00 (4/4) | 100.00 (3/3) | 100.00 (7/7) |
| `src/screens/main/zoom-control.tsx` | 100.00 (6/6) | 100.00 (2/2) | 100.00 (3/3) | 100.00 (6/6) |
| `src/screens/map-check-screen.tsx` | 100.00 (40/40) | 80.00 (8/10) | 100.00 (14/14) | 100.00 (39/39) |
| `src/screens/map-sources-screen.tsx` | 100.00 (5/5) | — (0/0) | 100.00 (3/3) | 100.00 (5/5) |
| `src/screens/master-off-line.tsx` | 100.00 (5/5) | 100.00 (2/2) | 100.00 (2/2) | 100.00 (5/5) |
| `src/screens/me/activity-card.tsx` | 100.00 (9/9) | 100.00 (10/10) | 100.00 (6/6) | 100.00 (9/9) |
| `src/screens/me/background-row.tsx` | 40.90 (9/22) | 37.50 (6/16) | 33.33 (2/6) | 40.90 (9/22) |
| `src/screens/me/build-line.tsx` | 100.00 (8/8) | — (0/0) | 100.00 (4/4) | 100.00 (8/8) |
| `src/screens/me/error-reports-row.tsx` | 100.00 (7/7) | 100.00 (2/2) | 100.00 (4/4) | 100.00 (7/7) |
| `src/screens/me/interests-screen.tsx` | 96.77 (30/31) | 65.00 (13/20) | 94.11 (16/17) | 96.29 (26/27) |
| `src/screens/me/library-card.tsx` | 85.71 (6/7) | 83.33 (5/6) | 75.00 (3/4) | 85.71 (6/7) |
| `src/screens/me/library-section.tsx` | 100.00 (9/9) | 100.00 (11/11) | 100.00 (5/5) | 100.00 (9/9) |
| `src/screens/me/location-sharing-screen.tsx` | 95.00 (19/20) | 68.75 (11/16) | 88.88 (8/9) | 95.00 (19/20) |
| `src/screens/me/me-screen.tsx` | 91.42 (32/35) | 91.66 (11/12) | 87.50 (14/16) | 91.42 (32/35) |
| `src/screens/me/menu-lift.ts` | 100.00 (15/15) | 100.00 (4/4) | 100.00 (3/3) | 100.00 (14/14) |
| `src/screens/me/notifications-screen.tsx` | 97.67 (42/43) | 97.61 (41/42) | 100.00 (15/15) | 97.61 (41/42) |
| `src/screens/me/party-on-button.tsx` | 100.00 (15/15) | 100.00 (11/11) | 100.00 (5/5) | 100.00 (14/14) |
| `src/screens/me/private-zone-row.tsx` | 100.00 (7/7) | 100.00 (6/6) | 100.00 (3/3) | 100.00 (7/7) |
| `src/screens/me/private-zones/private-zones-screen.tsx` | 100.00 (9/9) | 100.00 (6/6) | 100.00 (2/2) | 100.00 (9/9) |
| `src/screens/me/private-zones/use-zone-drawing.ts` | 96.82 (61/63) | 73.68 (14/19) | 100.00 (17/17) | 96.72 (59/61) |
| `src/screens/me/private-zones/zone-layer.tsx` | 75.00 (9/12) | 0.00 (0/2) | 75.00 (6/8) | 81.81 (9/11) |
| `src/screens/me/private-zones/zone-map.tsx` | 100.00 (14/14) | 87.50 (21/24) | 100.00 (5/5) | 100.00 (13/13) |
| `src/screens/me/private-zones/zone-panel.tsx` | 90.00 (27/30) | 91.66 (11/12) | 84.61 (11/13) | 88.88 (24/27) |
| `src/screens/me/profile-edit-screen.tsx` | 91.04 (61/67) | 84.78 (39/46) | 95.23 (20/21) | 90.47 (57/63) |
| `src/screens/me/sending-card.tsx` | 100.00 (2/2) | — (0/0) | 100.00 (1/1) | 100.00 (2/2) |
| `src/screens/me/sharing-card.tsx` | 85.18 (23/27) | 80.76 (21/26) | 88.88 (8/9) | 84.61 (22/26) |
| `src/screens/me/swiped-notice.tsx` | 62.50 (10/16) | 0.00 (0/4) | 50.00 (4/8) | 60.00 (9/15) |
| `src/screens/me/tab-tour-row.tsx` | 100.00 (2/2) | — (0/0) | 100.00 (1/1) | 100.00 (2/2) |
| `src/screens/me/unfinished-switch.tsx` | 100.00 (4/4) | 100.00 (2/2) | 100.00 (1/1) | 100.00 (4/4) |
| `src/screens/me/usage-row.tsx` | 100.00 (19/19) | 83.33 (5/6) | 100.00 (6/6) | 100.00 (19/19) |
| `src/screens/me/use-sharing-switch.ts` | 98.07 (51/52) | 100.00 (24/24) | 92.85 (13/14) | 98.07 (51/52) |
| `src/screens/me/version-line.ts` | 100.00 (6/6) | 100.00 (12/12) | 100.00 (2/2) | 100.00 (6/6) |
| `src/screens/me/version-menu.tsx` | 93.87 (46/49) | 90.00 (27/30) | 90.47 (19/21) | 93.61 (44/47) |
| `src/screens/me/version-rename.tsx` | 87.50 (7/8) | 50.00 (1/2) | 100.00 (4/4) | 87.50 (7/8) |
| `src/screens/me/week-card.tsx` | 100.00 (14/14) | 100.00 (12/12) | 88.88 (8/9) | 100.00 (14/14) |
| `src/screens/me/week-grid.tsx` | 100.00 (34/34) | 90.90 (10/11) | 100.00 (17/17) | 100.00 (33/33) |
| `src/screens/menus/menus-screen.tsx` | 100.00 (56/56) | 97.61 (41/42) | 100.00 (24/24) | 100.00 (52/52) |
| `src/screens/month-calendar.tsx` | 96.96 (32/33) | 93.33 (28/30) | 92.85 (13/14) | 96.96 (32/33) |
| `src/screens/notice-place.ts` | 100.00 (11/11) | 100.00 (8/8) | 100.00 (1/1) | 100.00 (11/11) |
| `src/screens/onboarding/choice-fields.tsx` | 100.00 (15/15) | 100.00 (10/10) | 100.00 (8/8) | 100.00 (15/15) |
| `src/screens/onboarding/field-label.tsx` | 100.00 (3/3) | — (0/0) | 100.00 (1/1) | 100.00 (3/3) |
| `src/screens/onboarding/fixed-field.tsx` | 100.00 (3/3) | — (0/0) | 100.00 (2/2) | 100.00 (3/3) |
| `src/screens/onboarding/foot.tsx` | 88.88 (8/9) | 50.00 (2/4) | 100.00 (2/2) | 88.88 (8/9) |
| `src/screens/onboarding/form.ts` | 100.00 (18/18) | 92.85 (13/14) | 100.00 (10/10) | 100.00 (15/15) |
| `src/screens/onboarding/input.tsx` | 100.00 (1/1) | 100.00 (2/2) | 100.00 (1/1) | 100.00 (1/1) |
| `src/screens/onboarding/interests-section.tsx` | 100.00 (26/26) | 93.75 (15/16) | 100.00 (15/15) | 100.00 (25/25) |
| `src/screens/onboarding/interests.ts` | 100.00 (31/31) | 100.00 (12/12) | 100.00 (10/10) | 100.00 (27/27) |
| `src/screens/onboarding/onboarding-screen.tsx` | 88.88 (16/18) | — (0/0) | 88.88 (8/9) | 88.88 (16/18) |
| `src/screens/onboarding/option-list.tsx` | 71.42 (5/7) | 100.00 (5/5) | 60.00 (3/5) | 71.42 (5/7) |
| `src/screens/onboarding/pill.tsx` | 100.00 (7/7) | 100.00 (19/19) | 100.00 (2/2) | 100.00 (7/7) |
| `src/screens/onboarding/reveal.tsx` | 78.78 (26/33) | 50.00 (4/8) | 66.66 (8/12) | 78.78 (26/33) |
| `src/screens/onboarding/use-onboarding.ts` | 86.20 (25/29) | 83.33 (5/6) | 66.66 (6/9) | 92.59 (25/27) |
| `src/screens/onboarding/year-field.tsx` | 100.00 (15/15) | 100.00 (8/8) | 100.00 (6/6) | 100.00 (15/15) |
| `src/screens/party/find-bar.tsx` | 100.00 (3/3) | — (0/0) | 100.00 (2/2) | 100.00 (3/3) |
| `src/screens/party/find-card.tsx` | 100.00 (5/5) | 100.00 (6/6) | 100.00 (4/4) | 100.00 (5/5) |
| `src/screens/party/find-tab.tsx` | 100.00 (34/34) | 96.42 (27/28) | 100.00 (13/13) | 100.00 (34/34) |
| `src/screens/party/form/event-field.tsx` | 92.68 (38/41) | 80.48 (33/41) | 100.00 (14/14) | 92.50 (37/40) |
| `src/screens/party/form/field-head.tsx` | 100.00 (6/6) | 66.66 (4/6) | 100.00 (2/2) | 100.00 (6/6) |
| `src/screens/party/form/form-start.ts` | 100.00 (12/12) | 100.00 (15/15) | 100.00 (2/2) | 100.00 (12/12) |
| `src/screens/party/form/form-steps.tsx` | 84.21 (48/57) | 88.88 (32/36) | 88.88 (24/27) | 84.90 (45/53) |
| `src/screens/party/form/form-words.ts` | 100.00 (5/5) | 100.00 (8/8) | 100.00 (2/2) | 100.00 (5/5) |
| `src/screens/party/form/friend-picker.tsx` | 81.25 (13/16) | 81.25 (13/16) | 70.00 (7/10) | 92.30 (12/13) |
| `src/screens/party/form/friend-sheet.tsx` | 100.00 (24/24) | 85.71 (12/14) | 100.00 (8/8) | 100.00 (22/22) |
| `src/screens/party/form/kept-height.ts` | 100.00 (5/5) | — (0/0) | 100.00 (3/3) | 100.00 (4/4) |
| `src/screens/party/form/mark.tsx` | 100.00 (7/7) | — (0/0) | 100.00 (2/2) | 100.00 (7/7) |
| `src/screens/party/form/party-form-fields.tsx` | 100.00 (24/24) | 100.00 (21/21) | 100.00 (13/13) | 100.00 (24/24) |
| `src/screens/party/form/party-form-screen.tsx` | 94.11 (64/68) | 83.92 (47/56) | 88.88 (24/27) | 93.84 (61/65) |
| `src/screens/party/form/plan-box.tsx` | 100.00 (17/17) | 96.00 (24/25) | 100.00 (8/8) | 100.00 (17/17) |
| `src/screens/party/form/preview-fields.tsx` | 100.00 (9/9) | 100.00 (14/14) | 100.00 (4/4) | 100.00 (9/9) |
| `src/screens/party/form/proposal-start.ts` | 100.00 (15/15) | 90.00 (9/10) | 100.00 (7/7) | 100.00 (11/11) |
| `src/screens/party/form/small-controls.tsx` | 100.00 (11/11) | 100.00 (12/12) | 100.00 (4/4) | 100.00 (11/11) |
| `src/screens/party/form/use-form-state.ts` | 94.39 (101/107) | 80.41 (78/97) | 93.54 (29/31) | 95.78 (91/95) |
| `src/screens/party/form/use-retry.ts` | 100.00 (15/15) | 100.00 (12/12) | 100.00 (5/5) | 100.00 (15/15) |
| `src/screens/party/form/use-send.ts` | 100.00 (99/99) | 96.66 (58/60) | 100.00 (21/21) | 100.00 (94/94) |
| `src/screens/party/invites-tab.tsx` | 96.66 (29/30) | 63.33 (19/30) | 93.33 (14/15) | 100.00 (29/29) |
| `src/screens/party/join-sheet.tsx` | 100.00 (13/13) | 87.50 (7/8) | 100.00 (7/7) | 100.00 (13/13) |
| `src/screens/party/line-icon.tsx` | 100.00 (5/5) | 50.00 (2/4) | 100.00 (2/2) | 100.00 (5/5) |
| `src/screens/party/live-dot.tsx` | 100.00 (9/9) | — (0/0) | 100.00 (1/1) | 100.00 (9/9) |
| `src/screens/party/mine-card.tsx` | 95.23 (20/21) | 94.44 (17/18) | 100.00 (7/7) | 95.23 (20/21) |
| `src/screens/party/mine-tab.tsx` | 100.00 (29/29) | 87.50 (21/24) | 100.00 (12/12) | 100.00 (27/27) |
| `src/screens/party/official-banner.tsx` | 97.95 (48/49) | 85.71 (18/21) | 100.00 (23/23) | 97.82 (45/46) |
| `src/screens/party/party-screen.tsx` | 100.00 (13/13) | 100.00 (12/12) | 100.00 (5/5) | 100.00 (13/13) |
| `src/screens/party/post-card.tsx` | 83.33 (20/24) | 64.28 (18/28) | 78.57 (11/14) | 83.33 (20/24) |
| `src/screens/party/post-content.tsx` | 46.66 (7/15) | 65.38 (17/26) | 55.55 (5/9) | 46.66 (7/15) |
| `src/screens/party/post-footer.tsx` | 90.00 (18/20) | 88.88 (16/18) | 100.00 (6/6) | 90.00 (18/20) |
| `src/screens/party/post-screen.tsx` | 100.00 (15/15) | 92.30 (24/26) | 100.00 (5/5) | 100.00 (15/15) |
| `src/screens/party/post-sheet.tsx` | 92.30 (12/13) | 83.33 (10/12) | 100.00 (4/4) | 92.30 (12/13) |
| `src/screens/party/quest-photo.tsx` | 92.30 (12/13) | 57.14 (8/14) | 100.00 (5/5) | 92.30 (12/13) |
| `src/screens/party/seekers.tsx` | 100.00 (9/9) | 100.00 (6/6) | 100.00 (4/4) | 100.00 (8/8) |
| `src/screens/party/use-join-flow.tsx` | 100.00 (40/40) | 100.00 (25/25) | 100.00 (11/11) | 100.00 (38/38) |
| `src/screens/party/use-party-actions.ts` | 93.82 (76/81) | 81.48 (22/27) | 100.00 (36/36) | 93.15 (68/73) |
| `src/screens/place-map/place-map-screen.tsx` | 95.45 (21/22) | 81.25 (13/16) | 85.71 (6/7) | 95.45 (21/22) |
| `src/screens/place-map/place-on-map-sheet.tsx` | 100.00 (19/19) | 90.00 (9/10) | 100.00 (8/8) | 100.00 (19/19) |
| `src/screens/place-sheet/place-kind.tsx` | 100.00 (7/7) | 100.00 (6/6) | 100.00 (2/2) | 100.00 (7/7) |
| `src/screens/place-sheet/place-sheet.tsx` | 100.00 (30/30) | 90.47 (38/42) | 100.00 (14/14) | 100.00 (30/30) |
| `src/screens/place-sheet/use-place-sheet.ts` | 95.23 (20/21) | 75.00 (3/4) | 100.00 (13/13) | 94.11 (16/17) |
| `src/screens/places/place-picker.tsx` | 90.00 (18/20) | 77.77 (14/18) | 87.50 (7/8) | 90.00 (18/20) |
| `src/screens/push-check-screen.tsx` | 0.00 (0/14) | 0.00 (0/8) | 0.00 (0/6) | 0.00 (0/14) |
| `src/screens/quests/quest-row.tsx` | 100.00 (9/9) | 95.83 (23/24) | 100.00 (4/4) | 100.00 (9/9) |
| `src/screens/quests/quests-screen.tsx` | 100.00 (45/45) | 94.44 (51/54) | 100.00 (21/21) | 100.00 (39/39) |
| `src/screens/room/activation-box.tsx` | 93.75 (45/48) | 96.96 (32/33) | 94.73 (18/19) | 93.61 (44/47) |
| `src/screens/room/confirm-sheet.tsx` | 100.00 (4/4) | 100.00 (4/4) | 100.00 (2/2) | 100.00 (4/4) |
| `src/screens/room/member-friend-button.tsx` | 97.29 (36/37) | 83.33 (20/24) | 100.00 (15/15) | 96.96 (32/33) |
| `src/screens/room/note-bubble.tsx` | 100.00 (11/11) | 100.00 (2/2) | 100.00 (2/2) | 100.00 (11/11) |
| `src/screens/room/own-note.tsx` | 100.00 (23/23) | 100.00 (12/12) | 100.00 (9/9) | 100.00 (22/22) |
| `src/screens/room/party-asks.ts` | 100.00 (12/12) | 91.66 (11/12) | 100.00 (6/6) | 100.00 (12/12) |
| `src/screens/room/people-sections.tsx` | 98.27 (57/58) | 98.21 (55/56) | 100.00 (26/26) | 98.21 (55/56) |
| `src/screens/room/person-row.tsx` | 100.00 (6/6) | 97.14 (34/35) | 100.00 (2/2) | 100.00 (6/6) |
| `src/screens/room/plan-form.tsx` | 100.00 (41/41) | 93.75 (45/48) | 100.00 (16/16) | 100.00 (39/39) |
| `src/screens/room/plan-section.tsx` | 100.00 (7/7) | 100.00 (6/6) | 100.00 (4/4) | 100.00 (7/7) |
| `src/screens/room/plan-step-row.tsx` | 100.00 (20/20) | 97.36 (37/38) | 100.00 (6/6) | 100.00 (20/20) |
| `src/screens/room/plan-steps.tsx` | 100.00 (34/34) | 98.24 (56/57) | 100.00 (15/15) | 100.00 (34/34) |
| `src/screens/room/room-head.tsx` | 100.00 (19/19) | 94.44 (17/18) | 100.00 (9/9) | 100.00 (19/19) |
| `src/screens/room/room-invite.tsx` | 91.11 (41/45) | 58.82 (20/34) | 100.00 (13/13) | 90.69 (39/43) |
| `src/screens/room/room-screen.tsx` | 98.00 (49/50) | 96.55 (56/58) | 100.00 (15/15) | 98.00 (49/50) |
| `src/screens/room/section-title.tsx` | 100.00 (2/2) | — (0/0) | 100.00 (1/1) | 100.00 (2/2) |
| `src/screens/room/settings-sheet.tsx` | 100.00 (26/26) | 81.25 (13/16) | 100.00 (10/10) | 100.00 (23/23) |
| `src/screens/room/text-row.tsx` | 100.00 (4/4) | 85.71 (12/14) | 100.00 (2/2) | 100.00 (4/4) |
| `src/screens/room/use-party-entry.tsx` | 100.00 (28/28) | 100.00 (14/14) | 100.00 (10/10) | 100.00 (26/26) |
| `src/screens/room/use-quest-change.ts` | 84.61 (11/13) | 100.00 (2/2) | 100.00 (3/3) | 83.33 (10/12) |
| `src/screens/room/use-room-actions.ts` | 100.00 (99/99) | 88.46 (23/26) | 100.00 (51/51) | 100.00 (87/87) |
| `src/screens/shell/ai-raised.tsx` | 100.00 (13/13) | — (0/0) | 87.50 (7/8) | 100.00 (12/12) |
| `src/screens/shell/layout.ts` | 100.00 (3/3) | — (0/0) | 100.00 (2/2) | 100.00 (3/3) |
| `src/screens/shell/main-tab-bar.ts` | 100.00 (20/20) | 100.00 (10/10) | 100.00 (9/9) | 100.00 (20/20) |
| `src/screens/shell/tab-bar.tsx` | 95.83 (23/24) | 95.00 (19/20) | 100.00 (5/5) | 95.83 (23/24) |
| `src/screens/shell/tab-screen.tsx` | 100.00 (12/12) | 100.00 (8/8) | 100.00 (4/4) | 100.00 (12/12) |
| `src/screens/shell/tab-tour.tsx` | 88.57 (31/35) | 95.45 (21/22) | 70.00 (7/10) | 88.57 (31/35) |
| `src/screens/sign-in-button.tsx` | 88.88 (16/18) | 77.77 (7/9) | 100.00 (4/4) | 88.88 (16/18) |
| `src/screens/sign-in-screen.tsx` | 100.00 (22/22) | 100.00 (10/10) | 100.00 (5/5) | 100.00 (22/22) |
| `src/screens/timetable/class-fields.tsx` | 100.00 (42/42) | 93.93 (31/33) | 100.00 (23/23) | 100.00 (38/38) |
| `src/screens/timetable/class-form-screen.tsx` | 93.33 (70/75) | 82.22 (37/45) | 97.22 (35/36) | 92.64 (63/68) |
| `src/screens/timetable/slot-card.tsx` | 86.11 (31/36) | 78.84 (41/52) | 85.71 (12/14) | 86.11 (31/36) |
| `src/screens/timetable/timetable-screen.tsx` | 100.00 (15/15) | 100.00 (14/14) | 100.00 (8/8) | 100.00 (15/15) |
| `src/screens/today/bookings.tsx` | 97.91 (47/48) | 85.00 (34/40) | 100.00 (17/17) | 97.87 (46/47) |
| `src/screens/today/day.tsx` | 98.41 (62/63) | 90.16 (55/61) | 100.00 (30/30) | 98.14 (53/54) |
| `src/screens/today/today-screen.tsx` | 100.00 (47/47) | 91.89 (34/37) | 100.00 (22/22) | 100.00 (45/45) |
| `src/screens/use-loading.ts` | 100.00 (42/42) | 86.66 (13/15) | 100.00 (10/10) | 100.00 (41/41) |
| `src/screens/use-sign-in.ts` | 100.00 (19/19) | 100.00 (6/6) | 100.00 (4/4) | 100.00 (19/19) |
| `src/session/session-events.ts` | 93.75 (15/16) | 50.00 (1/2) | 100.00 (5/5) | 93.75 (15/16) |
| `src/session/session.tsx` | 97.91 (47/48) | 89.28 (25/28) | 100.00 (19/19) | 97.82 (45/46) |
| `src/session/start.ts` | 94.73 (18/19) | 88.00 (22/25) | 100.00 (1/1) | 94.73 (18/19) |
| `src/storage/error-reports.ts` | 100.00 (4/4) | 100.00 (2/2) | 100.00 (2/2) | 100.00 (4/4) |
| `src/storage/first-run.ts` | 90.00 (27/30) | 57.14 (8/14) | 92.30 (12/13) | 92.00 (23/25) |
| `src/storage/guide-layer.ts` | 90.90 (10/11) | 75.00 (6/8) | 100.00 (3/3) | 90.90 (10/11) |
| `src/storage/kept-ids.ts` | 90.90 (20/22) | 83.33 (10/12) | 85.71 (6/7) | 95.00 (19/20) |
| `src/storage/kept.ts` | 97.14 (34/35) | 100.00 (50/50) | 90.90 (10/11) | 100.00 (34/34) |
| `src/storage/map-layers.ts` | 91.66 (22/24) | 94.44 (17/18) | 83.33 (5/6) | 95.65 (22/23) |
| `src/storage/opened-marks.ts` | 73.07 (19/26) | 41.66 (5/12) | 75.00 (6/8) | 78.26 (18/23) |
| `src/storage/reading-notice.ts` | 87.50 (7/8) | — (0/0) | 100.00 (3/3) | 87.50 (7/8) |
| `src/storage/sheet-hint.ts` | 83.33 (5/6) | — (0/0) | 100.00 (3/3) | 83.33 (5/6) |
| `src/storage/tab-tour.ts` | 100.00 (11/11) | 70.00 (7/10) | 100.00 (5/5) | 100.00 (11/11) |
| `src/storage/timetable-versions.ts` | 90.90 (10/11) | 94.11 (16/17) | 100.00 (4/4) | 90.90 (10/11) |
| `src/telemetry/actions.ts` | 100.00 (62/62) | 100.00 (36/36) | 100.00 (18/18) | 100.00 (62/62) |
| `src/telemetry/build.ts` | 100.00 (3/3) | 100.00 (4/4) | 100.00 (2/2) | 100.00 (3/3) |
| `src/telemetry/events.ts` | 90.00 (9/10) | 88.88 (8/9) | 100.00 (5/5) | 88.88 (8/9) |
| `src/telemetry/index.ts` | — (0/0) | — (0/0) | — (0/0) | — (0/0) |
| `src/telemetry/route-breadcrumb.tsx` | 100.00 (8/8) | 100.00 (2/2) | 100.00 (4/4) | 100.00 (7/7) |
| `src/telemetry/scrub.ts` | 97.91 (47/48) | 83.60 (51/61) | 100.00 (15/15) | 97.87 (46/47) |
| `src/telemetry/sending.ts` | 100.00 (1/1) | — (0/0) | 100.00 (1/1) | 100.00 (1/1) |
| `src/telemetry/sentry.ts` | 94.31 (83/88) | 91.07 (51/56) | 91.30 (21/23) | 94.31 (83/88) |
| `src/telemetry/telemetry-boundary.tsx` | 100.00 (8/8) | 100.00 (2/2) | 100.00 (4/4) | 100.00 (8/8) |
| `src/telemetry/usage.ts` | 97.53 (79/81) | 95.74 (45/47) | 90.00 (18/20) | 97.53 (79/81) |
| `src/telemetry/user.ts` | 71.42 (5/7) | 50.00 (1/2) | 100.00 (2/2) | 71.42 (5/7) |
| `src/update/app-version.ts` | 100.00 (39/39) | 100.00 (47/47) | 100.00 (5/5) | 100.00 (38/38) |
| `src/update/update-check.tsx` | 97.43 (38/39) | 90.00 (18/20) | 90.90 (10/11) | 100.00 (38/38) |

## 4. Unit-only coverage

`pnpm test:cov:unit` runs only a package's unit-level tests (Testing Documentation, 2.1, Test levels), with the same coverage settings as `pnpm test:cov`. It ran exactly the unit-level tests of the whole suite in every package. No target is set on these figures. They are low in the servers and admin by design: the servers' rules are tested at the integration level against real databases, and admin's pages through its integration tests.

Beside the file sets of the coverage goals, the unit-only tables print these sets, which have no target: each server's logic (`src/**/*.ts` without controllers, services, gateways, modules, collectors, guards, interceptors, filters, entry points, `**/*.seed.ts`, `src/demo/**` and `src/generated/**`); admin's modules (`src/**` without `**/page.tsx`, `**/layout.tsx` and `**/route.ts`); mobile's state and rules (`src/features`, `src/auth`, `src/session`, `src/storage`, `src/hooks`; printed as "logic" in the unit-only file-set tables, and not the targeted logic set); mobile's API client (`src/api` without `src/api/mock`); mobile's design-system and map (`src/design-system`, `src/map`). These unit-only sets were last worded in commit `3cc027d4`, before the Iteration 2 run. `scripts/coverage-by-file-set.ts` changed once since the Iteration 4 run, in [PR #377](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/377) (2026-11-20), which took out match-server's sets with match-server; the other sets are as they were.

The commands, in the order of the Iteration 5 run, as in Testing Documentation, 2.1, Reproducible commands; flow-tests and the infra checks came between admin's runs and mobile's, and mobile's device runs between its two runs:

```
for p in main-server socket-server worker-server admin; do
  (cd "$p" && pnpm test:cov; node ../scripts/coverage-by-file-set.ts coverage/coverage-summary.json)
  (cd "$p" && pnpm test:cov:unit; node ../scripts/coverage-by-file-set.ts coverage/coverage-summary.json)
done
(cd mobile && pnpm test:cov:unit --maxWorkers=4; node ../scripts/coverage-by-file-set.ts coverage/coverage-summary.json)
(cd mobile && pnpm test:cov --maxWorkers=4; node ../scripts/coverage-by-file-set.ts coverage/coverage-summary.json)
```

Results of the unit-only runs, each with exit 0: main-server 3453 tests in 284 files, of which 409 (31) are the AI evaluations' tooling tests, 24 s; socket-server 44 (3), under 1 s; worker-server 163 (12), 3 s; admin 67 (3), 1 s; mobile 4903 (475), 115 s. The times are each command's own, from start to exit, coverage report included, as the run recorded them to the second. No test failed.

### 4.1 main-server

Unit tests only, `pnpm test:cov:unit`:

```
 Test Files  284 passed (284)
      Tests  3453 passed (3453)
   Start at  02:14:07
   Duration  22.10s (transform 12.50s, setup 0ms, import 89.05s, tests 25.48s, environment 20ms)

 % Coverage report from v8

=============================== Coverage summary ===============================
Statements   : 53.25% ( 8618/16181 )
Branches     : 57.46% ( 7067/12297 )
Functions    : 50.53% ( 2623/5190 )
Lines        : 52.87% ( 7867/14878 )
================================================================================
```

File sets after the unit-only run, `node ../scripts/coverage-by-file-set.ts coverage/coverage-summary.json`:

| File set | Files | Statements | Branches | Functions | Lines |
|---|---|---|---|---|---|
| main-server | 582 | 53.25 % (8618/16181) | 57.46 % (7067/12297) | 50.53 % (2623/5190) | 52.87 % (7867/14878) |
| services, controllers, gateways, collectors and guards | 131 | 5.93 % (279/4701) | 4.57 % (107/2341) | 3.60 % (55/1524) | 6.09 % (270/4431) |
| services, gateways, collectors and guards | 85 | 6.46 % (279/4316) | 4.80 % (107/2226) | 4.23 % (55/1300) | 6.67 % (270/4047) |
| entry points, seeds and command-line scripts | 5 | 0.00 % (0/77) | 0.00 % (0/23) | 0.00 % (0/12) | 0.00 % (0/76) |
| logic | 395 | 74.53 % (8244/11060) | 70.60 % (6941/9831) | 71.16 % (2532/3558) | 74.80 % (7513/10043) |

### 4.2 socket-server

Unit tests only, `pnpm test:cov:unit`:

```
 Test Files  3 passed (3)
      Tests  44 passed (44)
   Start at  02:14:36
   Duration  268ms (transform 75ms, setup 0ms, import 362ms, tests 24ms, environment 0ms)

 % Coverage report from v8

=============================== Coverage summary ===============================
Statements   : 20.43% ( 19/93 )
Branches     : 31.03% ( 9/29 )
Functions    : 12.9% ( 4/31 )
Lines        : 20.87% ( 19/91 )
================================================================================
```

File sets after the unit-only run, `node ../scripts/coverage-by-file-set.ts coverage/coverage-summary.json`:

| File set | Files | Statements | Branches | Functions | Lines |
|---|---|---|---|---|---|
| socket-server | 21 | 20.43 % (19/93) | 31.03 % (9/29) | 12.90 % (4/31) | 20.87 % (19/91) |
| services, controllers, gateways, collectors and guards | 7 | 0.00 % (0/52) | 0.00 % (0/20) | 0.00 % (0/23) | 0.00 % (0/50) |
| services, gateways, collectors and guards | 3 | 0.00 % (0/32) | 0.00 % (0/14) | 0.00 % (0/13) | 0.00 % (0/31) |
| entry points, seeds and command-line scripts | 1 | 0.00 % (0/8) | – (0/0) | 0.00 % (0/1) | 0.00 % (0/8) |
| logic | 8 | 86.36 % (19/22) | 100.00 % (9/9) | 66.66 % (4/6) | 86.36 % (19/22) |

### 4.3 worker-server

Unit tests only, `pnpm test:cov:unit`:

```
 Test Files  12 passed (12)
      Tests  163 passed (163)
   Start at  02:14:46
   Duration  2.56s (transform 524ms, setup 0ms, import 2.63s, tests 6.71s, environment 1ms)

 % Coverage report from v8

=============================== Coverage summary ===============================
Statements   : 49.44% ( 355/718 )
Branches     : 69.15% ( 269/389 )
Functions    : 47.34% ( 89/188 )
Lines        : 50% ( 347/694 )
================================================================================
```

File sets after the unit-only run, `node ../scripts/coverage-by-file-set.ts coverage/coverage-summary.json`:

| File set | Files | Statements | Branches | Functions | Lines |
|---|---|---|---|---|---|
| worker-server | 45 | 49.44 % (355/718) | 69.15 % (269/389) | 47.34 % (89/188) | 50.00 % (347/694) |
| services, controllers, gateways, collectors and guards | 5 | 2.45 % (5/204) | 3.22 % (2/62) | 3.17 % (2/63) | 2.07 % (4/193) |
| services, gateways, collectors and guards | 4 | 2.56 % (5/195) | 3.33 % (2/60) | 3.38 % (2/59) | 2.17 % (4/184) |
| entry points, seeds and command-line scripts | 4 | 0.00 % (0/43) | 0.00 % (0/18) | 0.00 % (0/8) | 0.00 % (0/41) |
| logic | 28 | 76.92 % (350/455) | 86.40 % (267/309) | 74.35 % (87/117) | 77.25 % (343/444) |

### 4.4 admin

Unit tests only, `pnpm test:cov:unit`:

```
 Test Files  3 passed (3)
      Tests  67 passed (67)
   Start at  02:15:02
   Duration  269ms (transform 65ms, setup 0ms, import 86ms, tests 38ms, environment 0ms)

 % Coverage report from v8

=============================== Coverage summary ===============================
Statements   : 5.6% ( 47/839 )
Branches     : 4.7% ( 29/616 )
Functions    : 6.19% ( 20/323 )
Lines        : 5.53% ( 44/795 )
================================================================================
```

File sets after the unit-only run, `node ../scripts/coverage-by-file-set.ts coverage/coverage-summary.json`:

| File set | Files | Statements | Branches | Functions | Lines |
|---|---|---|---|---|---|
| admin | 54 | 5.60 % (47/839) | 4.70 % (29/616) | 6.19 % (20/323) | 5.53 % (44/795) |
| modules | 38 | 6.41 % (47/733) | 5.66 % (29/512) | 7.46 % (20/268) | 6.31 % (44/697) |

### 4.5 mobile (Jest)

Unit tests only, `pnpm test:cov:unit`:

```
=============================== Coverage summary ===============================
Statements   : 52.57% ( 14037/26699 )
Branches     : 49.77% ( 11127/22355 )
Functions    : 47.19% ( 4666/9886 )
Lines        : 52.53% ( 13132/24998 )
================================================================================

Test Suites: 475 passed, 475 total
Tests:       4903 passed, 4903 total
Snapshots:   0 total
Time:        112.152 s
Ran all test suites.
```

File sets after the unit-only run, `node ../scripts/coverage-by-file-set.ts coverage/coverage-summary.json`:

| File set | Files | Statements | Branches | Functions | Lines |
|---|---|---|---|---|---|
| mobile | 1086 | 52.57 % (14037/26699) | 49.77 % (11127/22355) | 47.19 % (4666/9886) | 52.53 % (13132/24998) |
| logic (src/api, src/features) | 396 | 67.17 % (6284/9354) | 67.41 % (5519/8187) | 61.47 % (2307/3753) | 67.21 % (5671/8437) |
| UI (src/screens, src/design-system) | 525 | 41.56 % (5722/13765) | 35.98 % (4283/11901) | 34.74 % (1703/4901) | 41.98 % (5503/13106) |
| I/O wrappers (src/position, src/live) | 16 | 18.80 % (88/468) | 16.05 % (44/274) | 12.98 % (20/154) | 19.24 % (87/452) |
| in-app mock (src/api/mock) | 86 | 51.09 % (796/1558) | 41.33 % (384/929) | 39.68 % (250/630) | 52.89 % (732/1384) |
| route files (src/app) | 35 | 14.03 % (16/114) | 16.00 % (12/75) | 3.77 % (2/53) | 14.03 % (16/114) |
| catalogue (src/catalogue) | 5 | 0.00 % (0/81) | 0.00 % (0/6) | 0.00 % (0/45) | 0.00 % (0/79) |
| logic (src/features, src/auth, src/session, src/storage, src/hooks) | 243 | 70.22 % (5050/7191) | 69.03 % (4400/6374) | 69.40 % (1819/2621) | 69.82 % (4528/6485) |
| API client (src/api without src/api/mock) | 93 | 59.70 % (689/1154) | 70.35 % (871/1238) | 47.28 % (322/681) | 59.87 % (658/1099) |
| design-system and map (src/design-system, src/map) | 82 | 96.94 % (1557/1606) | 91.15 % (1608/1764) | 96.04 % (510/531) | 96.96 % (1503/1550) |

## 5. Every test file

Every test file of each run, from the runners' reports: the JSON reports of Vitest and Jest, the JUnit reports of flow-tests and Maestro, and bats's TAP output.

- **Level** is the file's suffix (`.unit.test`, `.integration.test`, `.e2e.test`; 2.1, Test levels). **Kind** is product, or tooling: tests of the project's own test tools, which 2.2, Test counts, counts apart from the product.
- **Result** counts the file's tests. **Time** is the report's own time for the file, in seconds.
- In 5.1–5.5 the files run in parallel, so their times do not add up to the command's. flow-tests runs one file at a time and Maestro one flow at a time, so in 5.6 the times add up to the report's total (27.18 s for `pnpm test`, 5.69 s for `pnpm test:admin-ui`), and in 5.7 they come to 166.19 s of the report's 166.21 s for the device suite. The rest of each command's time, from its start to its exit as the run recorded them (86 s, 23 s, 14 s), is, for `pnpm test` and `pnpm test:admin-ui`, the global setup, which builds the images and starts the stack, and the teardown; for `pnpm test:device`, installing the APK and starting Maestro.
- The rows are the whole-suite run. The unit-only run ran the same unit-level files with the same counts; its time for each file is the last column, and `—` marks a file it does not run.

### 5.1 main-server

`pnpm test:cov`: 6926 tests in 636 files, of which 1 failed, and 2 files failed before their tests ran (section 6.1).

| File | Level | Kind | Tests | Result | Time (s) | Unit-only (s) |
|---|---|---|---:|---|---:|---:|
| `test/admin-changing-refusals.integration.test.ts` | integration | product | 12 | 12 passed | 0.489 | — |
| `test/admin-friends-refusals.integration.test.ts` | integration | product | 12 | 12 passed | 0.632 | — |
| `test/admin-friendship-ending.integration.test.ts` | integration | product | 6 | 6 passed | 1.157 | — |
| `test/admin-friendships.integration.test.ts` | integration | product | 10 | 10 passed | 2.087 | — |
| `test/admin-global-event-creation.integration.test.ts` | integration | product | 4 | 4 passed | 0.201 | — |
| `test/admin-global-event-edits.integration.test.ts` | integration | product | 9 | 9 passed | 0.562 | — |
| `test/admin-global-event-fields.integration.test.ts` | integration | product | 31 | 31 passed | 1.106 | — |
| `test/admin-global-event-quests.integration.test.ts` | integration | product | 3 | 3 passed | 1.190 | — |
| `test/admin-global-event-signals.integration.test.ts` | integration | product | 10 | 10 passed | 1.866 | — |
| `test/admin-global-event-states.integration.test.ts` | integration | product | 29 | 29 passed | 2.902 | — |
| `test/admin-global-event.integration.test.ts` | integration | product | 7 | 7 passed | 0.185 | — |
| `test/admin-global-events.integration.test.ts` | integration | product | 10 | 10 passed | 0.373 | — |
| `test/admin-log-test.integration.test.ts` | integration | product | 12 | 12 passed | 0.433 | — |
| `test/admin-places.integration.test.ts` | integration | product | 3 | 3 passed | 0.473 | — |
| `test/admin-reading-refusals.integration.test.ts` | integration | product | 15 | 15 passed | 0.655 | — |
| `test/admin-settings.integration.test.ts` | integration | product | 9 | 9 passed | 2.840 | — |
| `test/admin-users.integration.test.ts` | integration | product | 7 | 7 passed | 1.851 | — |
| `test/administrator-auth.integration.test.ts` | integration | product | 21 | 21 passed | 1.534 | — |
| `test/administrators.integration.test.ts` | integration | product | 13 | 13 passed | 5.725 | — |
| `test/all-steps.unit.test.ts` | unit | product | 10 | 10 passed | 0.030 | 0.014 |
| `test/alone-plan.unit.test.ts` | unit | product | 24 | 24 passed | 0.006 | 0.014 |
| `test/alpha-rules.unit.test.ts` | unit | product | 8 | 8 passed | 0.009 | 0.013 |
| `test/anthropic-requests.integration.test.ts` | integration | product | 8 | 8 passed | 2.231 | — |
| `test/asset-links.integration.test.ts` | integration | product | 1 | 1 passed | 0.017 | — |
| `test/assistant-answer-reply.unit.test.ts` | unit | product | 16 | 16 passed | 0.086 | 0.114 |
| `test/assistant-answers-other-meal.integration.test.ts` | integration | product | 2 | 2 passed | 0.495 | — |
| `test/assistant-answers.integration.test.ts` | integration | product | 20 | 20 passed | 4.153 | — |
| `test/assistant-approval-line.integration.test.ts` | integration | product | 9 | 9 passed | 1.306 | — |
| `test/assistant-asked-reply.unit.test.ts` | unit | product | 5 | 5 passed | 0.069 | 0.071 |
| `test/assistant-bare-hours.unit.test.ts` | unit | product | 17 | 17 passed | 0.006 | 0.005 |
| `test/assistant-board-offers.integration.test.ts` | integration | product | 3 | 3 passed | 0.567 | — |
| `test/assistant-cached-prefix.unit.test.ts` | unit | product | 5 | 5 passed | 0.321 | 0.366 |
| `test/assistant-campus-terms.unit.test.ts` | unit | product | 15 | 15 passed | 0.005 | 0.004 |
| `test/assistant-cancel-quest.integration.test.ts` | integration | product | 10 | 10 passed | 6.094 | — |
| `test/assistant-closed-proposals.integration.test.ts` | integration | product | 9 | 9 passed | 1.033 | — |
| `test/assistant-contested-ids.unit.test.ts` | unit | product | 5 | 5 passed | 0.003 | 0.004 |
| `test/assistant-context-lines.unit.test.ts` | unit | product | 12 | 12 passed | 0.065 | 0.073 |
| `test/assistant-day.integration.test.ts` | integration | product | 2 | 2 passed | 0.343 | — |
| `test/assistant-event-card.integration.test.ts` | integration | product | 5 | 5 passed | 0.520 | — |
| `test/assistant-event-card.unit.test.ts` | unit | product | 6 | 6 passed | 0.140 | 0.125 |
| `test/assistant-event-parties.integration.test.ts` | integration | product | 2 | 2 passed | 0.741 | — |
| `test/assistant-events-over-today.integration.test.ts` | integration | product | 4 | 4 passed | 0.490 | — |
| `test/assistant-events.integration.test.ts` | integration | product | 10 | 10 passed | 1.860 | — |
| `test/assistant-follow-up-nulls.integration.test.ts` | integration | product | 20 | 20 passed | 5.512 | — |
| `test/assistant-frame-tools.unit.test.ts` | unit | product | 22 | 22 passed | 0.206 | 0.229 |
| `test/assistant-free-time-cards.integration.test.ts` | integration | product | 4 | 4 passed | 1.634 | — |
| `test/assistant-free-time-friends.integration.test.ts` | integration | product | 1 | 1 passed | 0.794 | — |
| `test/assistant-free-time-meals.integration.test.ts` | integration | product | 9 | 9 passed | 3.476 | — |
| `test/assistant-free-time-shuttle.integration.test.ts` | integration | product | 4 | 4 passed | 1.809 | — |
| `test/assistant-free-time.integration.test.ts` | integration | product | 9 | 9 passed | 3.474 | — |
| `test/assistant-friend-lookup.integration.test.ts` | integration | product | 9 | 9 passed | 3.067 | — |
| `test/assistant-friend-question.unit.test.ts` | unit | product | 9 | 9 passed | 0.003 | 0.003 |
| `test/assistant-friend-reads.unit.test.ts` | unit | product | 3 | 3 passed | 0.018 | 0.013 |
| `test/assistant-global-events.integration.test.ts` | integration | product | 9 | 9 passed | 0.743 | — |
| `test/assistant-guide-card.unit.test.ts` | unit | product | 18 | 18 passed | 0.203 | 0.304 |
| `test/assistant-interest-matches.unit.test.ts` | unit | product | 14 | 14 passed | 0.008 | 0.009 |
| `test/assistant-interests.integration.test.ts` | integration | product | 7 | 7 passed | 1.097 | — |
| `test/assistant-join-or-recruit.integration.test.ts` | integration | product | 24 | 24 passed | 0.823 | — |
| `test/assistant-left-out-class-seat.integration.test.ts` | integration | product | 2 | 2 passed | 0.724 | — |
| `test/assistant-left-out-class.integration.test.ts` | integration | product | 10 | 10 passed | 2.373 | — |
| `test/assistant-library-booking.integration.test.ts` | integration | product | 8 | 8 passed | 0.594 | — |
| `test/assistant-library-cards.integration.test.ts` | integration | product | 8 | 8 passed | 0.792 | — |
| `test/assistant-library-chat.integration.test.ts` | integration | product | 6 | 6 passed | 0.503 | — |
| `test/assistant-library-closed.integration.test.ts` | integration | product | 4 | 4 passed | 0.290 | — |
| `test/assistant-library-companions.integration.test.ts` | integration | product | 6 | 6 passed | 1.381 | — |
| `test/assistant-library-labels.integration.test.ts` | integration | product | 4 | 4 passed | 0.403 | — |
| `test/assistant-library-off.integration.test.ts` | integration | product | 3 | 3 passed | 0.216 | — |
| `test/assistant-library-privacy.integration.test.ts` | integration | product | 1 | 1 passed | 0.242 | — |
| `test/assistant-library-room-fill.integration.test.ts` | integration | product | 4 | 4 passed | 0.314 | — |
| `test/assistant-library-seat-arrival.integration.test.ts` | integration | product | 10 | 10 passed | 3.023 | — |
| `test/assistant-library-seat-status.integration.test.ts` | integration | product | 2 | 2 passed | 0.243 | — |
| `test/assistant-library-spaces.integration.test.ts` | integration | product | 12 | 12 passed | 1.059 | — |
| `test/assistant-limits.integration.test.ts` | integration | product | 13 | 13 passed | 1.860 | — |
| `test/assistant-made-party-change-day.integration.test.ts` | integration | product | 2 | 2 passed | 0.375 | — |
| `test/assistant-made-party-change.integration.test.ts` | integration | product | 13 | 13 passed | 2.108 | — |
| `test/assistant-made-proposal.integration.test.ts` | integration | product | 2 | 2 passed | 0.252 | — |
| `test/assistant-meal-adding.integration.test.ts` | integration | product | 12 | 12 passed | 7.174 | — |
| `test/assistant-meal-after-hours.integration.test.ts` | integration | product | 2 | 2 passed | 0.521 | — |
| `test/assistant-meal-before-event.integration.test.ts` | integration | product | 2 | 2 passed | 0.896 | — |
| `test/assistant-meal-by-clock.integration.test.ts` | integration | product | 3 | 3 passed | 2.004 | — |
| `test/assistant-meal-closed.integration.test.ts` | integration | product | 8 | 8 passed | 1.662 | — |
| `test/assistant-meal-kind.integration.test.ts` | integration | product | 3 | 3 passed | 0.662 | — |
| `test/assistant-meal-menu.integration.test.ts` | integration | product | 4 | 4 passed | 1.484 | — |
| `test/assistant-meal-nearest-first.integration.test.ts` | integration | product | 2 | 2 passed | 0.527 | — |
| `test/assistant-meal-one-sentence.integration.test.ts` | integration | product | 1 | 1 passed | 0.166 | — |
| `test/assistant-meal-origin.integration.test.ts` | integration | product | 3 | 3 passed | 0.744 | — |
| `test/assistant-meal-others.integration.test.ts` | integration | product | 1 | 1 passed | 1.251 | — |
| `test/assistant-meal-pick-people.integration.test.ts` | integration | product | 4 | 4 passed | 1.370 | — |
| `test/assistant-meal-plan-buttons.integration.test.ts` | integration | product | 3 | 3 passed | 0.693 | — |
| `test/assistant-meal-plan.integration.test.ts` | integration | product | 12 | 12 passed | 3.777 | — |
| `test/assistant-meal-price.integration.test.ts` | integration | product | 5 | 5 passed | 0.945 | — |
| `test/assistant-meal-skip-class.integration.test.ts` | integration | product | 10 | 10 passed | 3.825 | — |
| `test/assistant-meal-wish-rules.unit.test.ts` | unit | product | 4 | 4 passed | 0.029 | 0.067 |
| `test/assistant-meet-at.integration.test.ts` | integration | product | 3 | 3 passed | 1.596 | — |
| `test/assistant-meet.integration.test.ts` | integration | product | 7 | 7 passed | 3.759 | — |
| `test/assistant-menu.integration.test.ts` | integration | product | 12 | 12 passed | 3.159 | — |
| `test/assistant-missing-inputs.integration.test.ts` | integration | product | 9 | 9 passed | 2.573 | — |
| `test/assistant-my-party.integration.test.ts` | integration | product | 7 | 7 passed | 2.993 | — |
| `test/assistant-new-quest-settings.integration.test.ts` | integration | product | 3 | 3 passed | 1.516 | — |
| `test/assistant-new-quest.integration.test.ts` | integration | product | 9 | 9 passed | 4.156 | — |
| `test/assistant-no-plan-band-meal.integration.test.ts` | integration | product | 8 | 8 passed | 3.334 | — |
| `test/assistant-no-plan-band.integration.test.ts` | integration | product | 8 | 8 passed | 2.797 | — |
| `test/assistant-own-meal-quest.integration.test.ts` | integration | product | 4 | 4 passed | 1.751 | — |
| `test/assistant-own-meeting.integration.test.ts` | integration | product | 11 | 11 passed | 11.656 | — |
| `test/assistant-past-time.integration.test.ts` | integration | product | 5 | 5 passed | 0.869 | — |
| `test/assistant-past-time.unit.test.ts` | unit | product | 25 | 25 passed | 0.016 | 0.007 |
| `test/assistant-pick-offers.integration.test.ts` | integration | product | 5 | 5 passed | 0.780 | — |
| `test/assistant-plan-changes-guards.integration.test.ts` | integration | product | 7 | 7 passed | 5.203 | — |
| `test/assistant-plan-changes.integration.test.ts` | integration | product | 11 | 11 passed | 4.930 | — |
| `test/assistant-plan-steps.integration.test.ts` | integration | product | 14 | 14 passed | 4.177 | — |
| `test/assistant-proposal-booking.integration.test.ts` | integration | product | 5 | 5 passed | 0.366 | — |
| `test/assistant-proposal-clashes.integration.test.ts` | integration | product | 3 | 3 passed | 0.761 | — |
| `test/assistant-proposals.integration.test.ts` | integration | product | 25 | 25 passed | 1.012 | — |
| `test/assistant-quest-way.integration.test.ts` | integration | product | 6 | 6 passed | 1.208 | — |
| `test/assistant-recruiting-quests.integration.test.ts` | integration | product | 7 | 7 passed | 2.265 | — |
| `test/assistant-recruiting.integration.test.ts` | integration | product | 10 | 10 passed | 14.535 | — |
| `test/assistant-refusal-friend-now.unit.test.ts` | unit | product | 9 | 9 passed | 0.004 | 0.006 |
| `test/assistant-refusal-meet-offer.unit.test.ts` | unit | product | 4 | 4 passed | 0.005 | 0.004 |
| `test/assistant-refusal-over-shown.integration.test.ts` | integration | product | 9 | 9 passed | 3.154 | — |
| `test/assistant-refusals.integration.test.ts` | integration | product | 21 | 21 passed | 2.306 | — |
| `test/assistant-related-quests.integration.test.ts` | integration | product | 3 | 3 passed | 3.024 | — |
| `test/assistant-reply-text.integration.test.ts` | integration | product | 8 | 8 passed | 0.635 | — |
| `test/assistant-request-context.integration.test.ts` | integration | product | 9 | 9 passed | 1.311 | — |
| `test/assistant-resolvers.integration.test.ts` | integration | product | 12 | 12 passed | 1.922 | — |
| `test/assistant-restaurant-card-hours.integration.test.ts` | integration | product | 1 | 1 passed | 0.559 | — |
| `test/assistant-room-booking-bare.unit.test.ts` | unit | product | 16 | 16 passed | 0.252 | 0.248 |
| `test/assistant-same-name-friends.integration.test.ts` | integration | product | 6 | 6 passed | 11.062 | — |
| `test/assistant-schedule.integration.test.ts` | integration | product | 3 | 3 passed | 1.932 | — |
| `test/assistant-search-candidate-fields.integration.test.ts` | integration | product | 9 | 9 passed | 1.951 | — |
| `test/assistant-search-nearby.integration.test.ts` | integration | product | 16 | 16 passed | 2.430 | — |
| `test/assistant-search-none.integration.test.ts` | integration | product | 5 | 5 passed | 7.391 | — |
| `test/assistant-search-ranking.integration.test.ts` | integration | product | 18 | 18 passed | 3.350 | — |
| `test/assistant-search-room.integration.test.ts` | integration | product | 16 | 16 passed | 4.312 | — |
| `test/assistant-search-window.integration.test.ts` | integration | product | 16 | 16 passed | 2.890 | — |
| `test/assistant-search-window.unit.test.ts` | unit | product | 13 | 13 passed | 0.006 | 0.007 |
| `test/assistant-several-answers.integration.test.ts` | integration | product | 6 | 6 passed | 2.584 | — |
| `test/assistant-shared-meal-change.integration.test.ts` | integration | product | 7 | 7 passed | 6.571 | — |
| `test/assistant-steps-chain.integration.test.ts` | integration | product | 11 | 11 passed | 4.843 | — |
| `test/assistant-steps-follow-ups.integration.test.ts` | integration | product | 6 | 6 passed | 2.806 | — |
| `test/assistant-study-area.integration.test.ts` | integration | product | 6 | 6 passed | 1.567 | — |
| `test/assistant-study-group-rules.unit.test.ts` | unit | product | 9 | 9 passed | 0.049 | 0.115 |
| `test/assistant-study-group.integration.test.ts` | integration | product | 3 | 3 passed | 0.862 | — |
| `test/assistant-study-plan-rules.unit.test.ts` | unit | product | 9 | 9 passed | 0.037 | 0.032 |
| `test/assistant-study-plan.integration.test.ts` | integration | product | 4 | 4 passed | 1.356 | — |
| `test/assistant-study-room.integration.test.ts` | integration | product | 6 | 5 passed, **1 failed** | 0.915 | — |
| `test/assistant-study-then-meal.integration.test.ts` | integration | product | 4 | 4 passed | 1.019 | — |
| `test/assistant-taps.integration.test.ts` | integration | product | 13 | 13 passed | 2.679 | — |
| `test/assistant-tutorial-opens-guide.unit.test.ts` | unit | product | 7 | 7 passed | 0.011 | 0.005 |
| `test/assistant-tutorial-order.integration.test.ts` | integration | product | 5 | 5 passed | 1.976 | — |
| `test/assistant-tutorial-rules.unit.test.ts` | unit | product | 3 | 3 passed | 0.207 | 0.265 |
| `test/assistant-tutorial.integration.test.ts` | integration | product | 4 | 4 passed | 0.223 | — |
| `test/assistant-unmet-plans.integration.test.ts` | integration | product | 7 | 7 passed | 11.071 | — |
| `test/assistant-way-shuttle.integration.test.ts` | integration | product | 4 | 4 passed | 0.669 | — |
| `test/assistant-way-time.integration.test.ts` | integration | product | 7 | 7 passed | 1.087 | — |
| `test/assistant-way.integration.test.ts` | integration | product | 13 | 13 passed | 3.139 | — |
| `test/assistant-which-friend.integration.test.ts` | integration | product | 7 | 7 passed | 7.994 | — |
| `test/assistant-wordless-plan-sentence.unit.test.ts` | unit | product | 9 | 9 passed | 0.002 | 0.002 |
| `test/assistant.integration.test.ts` | integration | product | 16 | 16 passed | 0.443 | — |
| `test/attend-taken-alone.integration.test.ts` | integration | product | 6 | 6 passed | 2.112 | — |
| `test/attending-step-busy.unit.test.ts` | unit | product | 3 | 3 passed | 0.003 | 0.002 |
| `test/auth.integration.test.ts` | integration | product | 18 | 18 passed | 1.837 | — |
| `test/band-range.unit.test.ts` | unit | product | 18 | 18 passed | 0.004 | 0.006 |
| `test/better-plan.integration.test.ts` | integration | product | 13 | 13 passed | 6.642 | — |
| `test/bodiless-routes.unit.test.ts` | unit | product | 35 | 35 passed | 0.006 | 0.003 |
| `test/busy-stretches.unit.test.ts` | unit | product | 2 | 2 passed | 0.003 | 0.006 |
| `test/campus-boundary.integration.test.ts` | integration | product | 2 | 2 passed | 0.006 | — |
| `test/candidate-fit.unit.test.ts` | unit | product | 5 | 5 passed | 0.007 | 0.008 |
| `test/carried-conditions.unit.test.ts` | unit | product | 9 | 9 passed | 0.003 | 0.003 |
| `test/choose-plan.unit.test.ts` | unit | product | 19 | 19 passed | 0.053 | 0.088 |
| `test/class-quest-classmates.integration.test.ts` | integration | product | 3 | 3 passed | 1.805 | — |
| `test/class-quest-refusals.integration.test.ts` | integration | product | 56 | 56 passed | 14.966 | — |
| `test/class-quests.integration.test.ts` | integration | product | 14 | 14 passed | 2.917 | — |
| `test/classmates.unit.test.ts` | unit | product | 6 | 6 passed | 0.010 | 0.009 |
| `test/clocks-past-midnight.unit.test.ts` | unit | product | 7 | 7 passed | 0.644 | 0.546 |
| `test/collection-statuses.integration.test.ts` | integration | product | 1 | 1 passed | 0.155 | — |
| `test/collection.integration.test.ts` | integration | product | 13 | 13 passed | 0.783 | — |
| `test/consent-migration.integration.test.ts` | integration | product | 2 | 2 passed | 0.027 | — |
| `test/consent-rule.unit.test.ts` | unit | product | 7 | 7 passed | 0.002 | 0.001 |
| `test/consent.integration.test.ts` | integration | product | 15 | 15 passed | 1.119 | — |
| `test/crash-post.unit.test.ts` | unit | product | 35 | 35 passed | 0.006 | 0.007 |
| `test/cuisine-reading.unit.test.ts` | unit | product | 5 | 5 passed | 0.029 | 0.028 |
| `test/database.integration.test.ts` | integration | product | 1 | 1 passed | 0.178 | — |
| `test/day-item-kind.unit.test.ts` | unit | product | 4 | 4 passed | 0.003 | 0.010 |
| `test/day-kept-quests.unit.test.ts` | unit | product | 6 | 6 passed | 0.006 | 0.005 |
| `test/day-lookup.unit.test.ts` | unit | product | 11 | 11 passed | 0.017 | 0.016 |
| `test/demo-seed.integration.test.ts` | integration | product | 3 | 3 passed | 1.941 | — |
| `test/demo-walk.unit.test.ts` | unit | product | 4 | 4 passed | 0.129 | 0.139 |
| `test/dish-cuisines.integration.test.ts` | integration | product | 3 | 3 passed | 0.341 | — |
| `test/ended-global-events.integration.test.ts` | integration | product | 8 | 8 passed | 0.391 | — |
| `test/eval-actions.unit.test.ts` | unit | tooling (AI evaluation) | 26 | 26 passed | 0.016 | 0.037 |
| `test/eval-approval-line.integration.test.ts` | integration | tooling (AI evaluation) | 2 | 2 passed | 0.979 | — |
| `test/eval-case-fields.integration.test.ts` | integration | tooling (AI evaluation) | 5 | 5 passed | 1.524 | — |
| `test/eval-cases.integration.test.ts` | integration | tooling (AI evaluation) | 28 | 28 passed | 9.977 | — |
| `test/eval-checks.unit.test.ts` | unit | tooling (AI evaluation) | 35 | 35 passed | 0.029 | 0.029 |
| `test/eval-collection-agreement.unit.test.ts` | unit | tooling (AI evaluation) | 7 | 7 passed | 0.004 | 0.004 |
| `test/eval-collection-run-options.unit.test.ts` | unit | tooling (AI evaluation) | 8 | 8 passed | 0.007 | 0.008 |
| `test/eval-collection-run-unpublished.unit.test.ts` | unit | tooling (AI evaluation) | 3 | 3 passed | 0.151 | 0.096 |
| `test/eval-collection-run.unit.test.ts` | unit | tooling (AI evaluation) | 11 | 11 passed | 0.141 | 0.143 |
| `test/eval-collection-score-a.unit.test.ts` | unit | tooling (AI evaluation) | 15 | 15 passed | 0.028 | 0.073 |
| `test/eval-collection-score-b-ai.unit.test.ts` | unit | tooling (AI evaluation) | 13 | 13 passed | 0.006 | 0.009 |
| `test/eval-collection-score-b.unit.test.ts` | unit | tooling (AI evaluation) | 15 | 15 passed | 0.031 | 0.064 |
| `test/eval-collection-score-c.unit.test.ts` | unit | tooling (AI evaluation) | 10 | 10 passed | 0.003 | 0.003 |
| `test/eval-collection-set-c.unit.test.ts` | unit | tooling (AI evaluation) | 14 | 14 passed | 0.282 | 0.194 |
| `test/eval-collection-set.unit.test.ts` | unit | tooling (AI evaluation) | 26 | 26 passed | 0.011 | 0.023 |
| `test/eval-cost.unit.test.ts` | unit | tooling (AI evaluation) | 4 | 4 passed | 0.032 | 0.038 |
| `test/eval-cut-steps.integration.test.ts` | integration | tooling (AI evaluation) | 3 | 3 passed | 1.027 | — |
| `test/eval-free-time-checks.unit.test.ts` | unit | tooling (AI evaluation) | 6 | 6 passed | 0.015 | 0.016 |
| `test/eval-free-time-normalise.unit.test.ts` | unit | tooling (AI evaluation) | 11 | 11 passed | 0.020 | 0.005 |
| `test/eval-large-world-answers.unit.test.ts` | unit | tooling (AI evaluation) | 17 | 17 passed | 0.009 | 0.025 |
| `test/eval-large-world-report.unit.test.ts` | unit | tooling (AI evaluation) | 6 | 6 passed | 0.025 | 0.029 |
| `test/eval-large-world.integration.test.ts` | integration | tooling (AI evaluation) | 84 | 84 passed | 6.221 | — |
| `test/eval-large-world.unit.test.ts` | unit | tooling (AI evaluation) | 30 | 30 passed | 0.641 | 0.654 |
| `test/eval-library-normalise.unit.test.ts` | unit | tooling (AI evaluation) | 18 | 18 passed | 0.020 | 0.029 |
| `test/eval-library-refusals.unit.test.ts` | unit | tooling (AI evaluation) | 4 | 4 passed | 0.014 | 0.019 |
| `test/eval-normalise.unit.test.ts` | unit | tooling (AI evaluation) | 23 | 23 passed | 0.009 | 0.009 |
| `test/eval-observed.unit.test.ts` | unit | tooling (AI evaluation) | 15 | 15 passed | 0.009 | 0.012 |
| `test/eval-options.integration.test.ts` | integration | tooling (AI evaluation) | 33 | 33 passed | 1.185 | — |
| `test/eval-p4-cases.integration.test.ts` | integration | tooling (AI evaluation) | 14 | 14 passed | 31.349 | — |
| `test/eval-p4-histories.integration.test.ts` | integration | tooling (AI evaluation) | 4 | 4 passed | 0.090 | — |
| `test/eval-p4-holdout.integration.test.ts` | integration | tooling (AI evaluation) | 12 | 12 passed | 0.222 | — |
| `test/eval-p4-holdout.unit.test.ts` | unit | tooling (AI evaluation) | 13 | 13 passed | 0.769 | 0.900 |
| `test/eval-p4-report.unit.test.ts` | unit | tooling (AI evaluation) | 14 | 14 passed | 0.052 | 0.111 |
| `test/eval-p5-cases.integration.test.ts` | integration | tooling (AI evaluation) | 23 | 23 passed | 12.387 | — |
| `test/eval-p5-report.unit.test.ts` | unit | tooling (AI evaluation) | 11 | 11 passed | 0.025 | 0.018 |
| `test/eval-p6-suite.unit.test.ts` | unit | tooling (AI evaluation) | 21 | 21 passed | 0.020 | 0.038 |
| `test/eval-p6-world.integration.test.ts` | integration | tooling (AI evaluation) | 4 | 4 passed | 0.130 | — |
| `test/eval-past-times-cases.unit.test.ts` | unit | tooling (AI evaluation) | 2 | 2 passed | 0.824 | 0.746 |
| `test/eval-provider-flags.unit.test.ts` | unit | tooling (AI evaluation) | 10 | 10 passed | 0.012 | 0.009 |
| `test/eval-request-fields.unit.test.ts` | unit | tooling (AI evaluation) | 7 | 7 passed | 0.006 | 0.006 |
| `test/eval-run-score.unit.test.ts` | unit | tooling (AI evaluation) | 11 | 11 passed | 0.005 | 0.004 |
| `test/eval-runner.integration.test.ts` | integration | tooling (AI evaluation) | 12 | 12 passed | 11.814 | — |
| `test/eval-scorecard.integration.test.ts` | integration | tooling (AI evaluation) | 11 | 11 passed | 0.012 | — |
| `test/eval-steps-check.unit.test.ts` | unit | tooling (AI evaluation) | 3 | 3 passed | 0.012 | 0.011 |
| `test/eval-tool-errors.integration.test.ts` | integration | tooling (AI evaluation) | 1 | 1 passed | 0.410 | — |
| `test/event-after-steps.unit.test.ts` | unit | product | 5 | 5 passed | 0.010 | 0.005 |
| `test/event-answer.unit.test.ts` | unit | product | 11 | 11 passed | 0.016 | 0.017 |
| `test/event-fit.unit.test.ts` | unit | product | 18 | 18 passed | 0.008 | 0.007 |
| `test/event-open-times-parties.unit.test.ts` | unit | product | 3 | 3 passed | 0.014 | 0.005 |
| `test/event-open-times.unit.test.ts` | unit | product | 5 | 5 passed | 0.034 | 0.004 |
| `test/event-order.unit.test.ts` | unit | product | 5 | 5 passed | 0.005 | 0.004 |
| `test/event-span.unit.test.ts` | unit | product | 12 | 12 passed | 0.006 | 0.008 |
| `test/event-times.unit.test.ts` | unit | product | 7 | 7 passed | 0.004 | 0.003 |
| `test/facility-booking-file.unit.test.ts` | unit | product | 4 | 4 passed | 0.002 | 0.002 |
| `test/failed-plan-clears.unit.test.ts` | unit | product | 13 | 13 passed | 0.012 | 0.007 |
| `test/fixture-copies.unit.test.ts` | unit | product | 3 | 3 passed | 0.003 | 0.003 |
| `test/flag-time-and-place.unit.test.ts` | unit | product | 2 | 2 passed | 0.006 | 0.006 |
| `test/free-friends-card.unit.test.ts` | unit | product | 17 | 17 passed | 0.030 | 0.064 |
| `test/free-time-judgement.integration.test.ts` | integration | product | 34 | 34 passed | 3.560 | — |
| `test/free-time-origin-fallback.unit.test.ts` | unit | product | 5 | 5 passed | 0.010 | 0.011 |
| `test/friend-answers.integration.test.ts` | integration | product | 9 | 9 passed | 1.736 | — |
| `test/friend-asks.integration.test.ts` | integration | product | 13 | 13 passed | 8.373 | — |
| `test/friend-card.unit.test.ts` | unit | product | 13 | 13 passed | 0.014 | 0.007 |
| `test/friend-concurrency.integration.test.ts` | integration | product | 4 | 4 passed | 1.222 | — |
| `test/friend-id.integration.test.ts` | integration | product | 9 | 9 passed | 1.028 | — |
| `test/friend-level-signals.integration.test.ts` | integration | product | 10 | 10 passed | 6.055 | — |
| `test/friend-level.unit.test.ts` | unit | product | 29 | 29 passed | 0.003 | 0.003 |
| `test/friend-levels-lq4.integration.test.ts` | integration | product | 9 | 9 passed | 5.497 | — |
| `test/friend-levels.integration.test.ts` | integration | product | 34 | 34 passed | 12.383 | — |
| `test/friend-lookup.unit.test.ts` | unit | product | 19 | 19 passed | 0.010 | 0.030 |
| `test/friend-mentions.unit.test.ts` | unit | product | 9 | 9 passed | 0.008 | 0.010 |
| `test/friend-quest-origin.unit.test.ts` | unit | product | 4 | 4 passed | 0.002 | 0.003 |
| `test/friend-requests.integration.test.ts` | integration | product | 16 | 16 passed | 4.172 | — |
| `test/friend-sharing.integration.test.ts` | integration | product | 8 | 8 passed | 2.676 | — |
| `test/friend-signals.integration.test.ts` | integration | product | 7 | 7 passed | 1.242 | — |
| `test/friend-view.integration.test.ts` | integration | product | 9 | 9 passed | 5.448 | — |
| `test/friends-made-notifications.integration.test.ts` | integration | product | 6 | 6 passed | 1.702 | — |
| `test/friends.integration.test.ts` | integration | product | 9 | 9 passed | 1.865 | — |
| `test/gathering-conditions.unit.test.ts` | unit | product | 12 | 12 passed | 0.004 | 0.005 |
| `test/gathering-hand-start.unit.test.ts` | unit | product | 2 | 2 passed | 0.005 | 0.005 |
| `test/gathering-merging-shuttle.unit.test.ts` | unit | product | 8 | 8 passed | 0.007 | 0.006 |
| `test/gathering-order.unit.test.ts` | unit | product | 11 | 11 passed | 0.004 | 0.008 |
| `test/gathering-origin.unit.test.ts` | unit | product | 9 | 9 passed | 0.007 | 0.009 |
| `test/gathering-shuttle.unit.test.ts` | unit | product | 8 | 8 passed | 0.009 | 0.014 |
| `test/gathering-sides.unit.test.ts` | unit | product | 5 | 5 passed | 0.003 | 0.007 |
| `test/gathering-worked-conditions.unit.test.ts` | unit | product | 8 | 8 passed | 0.094 | 0.060 |
| `test/gathering-worked-example.unit.test.ts` | unit | product | 13 | 13 passed | 0.025 | 0.029 |
| `test/gathering.unit.test.ts` | unit | product | 26 | 26 passed | 0.007 | 0.012 |
| `test/geometry.unit.test.ts` | unit | product | 16 | 16 passed | 0.003 | 0.002 |
| `test/global-event-favorites.integration.test.ts` | integration | product | 14 | 14 passed | 1.343 | — |
| `test/global-event-published-at.integration.test.ts` | integration | product | 6 | 6 passed | 2.310 | — |
| `test/global-events.integration.test.ts` | integration | product | 65 | 65 passed | 6.107 | — |
| `test/global-settings-registry.unit.test.ts` | unit | product | 7 | 7 passed | 0.011 | 0.007 |
| `test/global-settings.integration.test.ts` | integration | product | 12 | 12 passed | 2.485 | — |
| `test/hand-end-kept.unit.test.ts` | unit | product | 3 | 3 passed | 0.946 | 0.897 |
| `test/hand-overlap.unit.test.ts` | unit | product | 16 | 16 passed | 0.007 | 0.011 |
| `test/health.integration.test.ts` | integration | product | 6 | 6 passed | 1.223 | — |
| `test/holder-note-notices.integration.test.ts` | integration | product | 8 | 8 passed | 3.892 | — |
| `test/holder-note.integration.test.ts` | integration | product | 22 | 22 passed | 8.148 | — |
| `test/hours-meal-label.unit.test.ts` | unit | product | 11 | 11 passed | 0.011 | 0.009 |
| `test/idempotency.integration.test.ts` | integration | product | 11 | 11 passed | 0.891 | — |
| `test/interest-news.integration.test.ts` | integration | product | 6 | 6 passed | 3.660 | — |
| `test/interest-topics.integration.test.ts` | integration | product | 7 | 7 passed | 10.384 | — |
| `test/interest-topics.unit.test.ts` | unit | product | 18 | 18 passed | 0.042 | 0.059 |
| `test/interests.integration.test.ts` | integration | product | 8 | 8 passed | 1.291 | — |
| `test/invitation-answer-signals.integration.test.ts` | integration | product | 3 | 3 passed | 2.338 | — |
| `test/invitation-answers-notified.integration.test.ts` | integration | product | 6 | 6 passed | 4.003 | — |
| `test/invitation-card.integration.test.ts` | integration | product | 12 | 12 passed | 6.665 | — |
| `test/invitation-inviter-and-full.integration.test.ts` | integration | product | 4 | 4 passed | 2.238 | — |
| `test/invitation-next-sub-quest.integration.test.ts` | integration | product | 3 | 3 passed | 1.244 | — |
| `test/invitation-push.integration.test.ts` | integration | product | 10 | 10 passed | 12.173 | — |
| `test/invite-link-refusals.integration.test.ts` | integration | product | 7 | 7 passed | 1.427 | — |
| `test/invite-links.integration.test.ts` | integration | product | 9 | 9 passed | 2.060 | — |
| `test/invite-page.integration.test.ts` | integration | product | 5 | 5 passed | 0.532 | — |
| `test/invite-page.unit.test.ts` | unit | product | 9 | 9 passed | 0.003 | 0.004 |
| `test/invitee-time-to-leave.integration.test.ts` | integration | product | 8 | 8 passed | 8.588 | — |
| `test/join-request-notifications.integration.test.ts` | integration | product | 7 | 7 passed | 5.095 | — |
| `test/judgement-campus-and-times.integration.test.ts` | integration | product | 2 | 2 passed | 1.084 | — |
| `test/judgement-checks-time-reading.unit.test.ts` | unit | product | 13 | 13 passed | 0.018 | 0.015 |
| `test/judgement-checks.unit.test.ts` | unit | product | 44 | 44 passed | 0.032 | 0.021 |
| `test/judgement-draft-values.unit.test.ts` | unit | product | 3 | 3 passed | 0.002 | 0.002 |
| `test/judgement-failures.integration.test.ts` | integration | product | 11 | 11 passed | 4.061 | — |
| `test/judgement-period.integration.test.ts` | integration | product | 5 | 5 passed | 1.828 | — |
| `test/judgement-period.unit.test.ts` | unit | product | 25 | 25 passed | 0.016 | 0.018 |
| `test/judgement-placement.unit.test.ts` | unit | product | 13 | 13 passed | 0.003 | 0.003 |
| `test/judgement-post.unit.test.ts` | unit | product | 27 | 27 passed | 0.007 | 0.005 |
| `test/judgement-publication.integration.test.ts` | integration | product | 7 | 7 passed | 2.376 | — |
| `test/judgement-sessions.integration.test.ts` | integration | product | 8 | 8 passed | 3.636 | — |
| `test/judgement-settings.integration.test.ts` | integration | product | 10 | 10 passed | 10.029 | — |
| `test/judgement-time-reading.integration.test.ts` | integration | product | 11 | 11 passed | 2.092 | — |
| `test/judgement-time.unit.test.ts` | unit | product | 106 | 106 passed | 0.016 | 0.022 |
| `test/kept-quests-privacy.integration.test.ts` | integration | product | 3 | 3 passed | 1.854 | — |
| `test/korea-time-day-words.unit.test.ts` | unit | product | 8 | 8 passed | 0.005 | 0.003 |
| `test/korean-particles.unit.test.ts` | unit | product | 13 | 13 passed | 0.004 | 0.002 |
| `test/later-day-ends-migration.integration.test.ts` | integration | product | 1 | 1 skipped; **the file failed** | 0.000 | — |
| `test/left-out-class-bands.unit.test.ts` | unit | product | 3 | 3 passed | 0.030 | 0.051 |
| `test/library-app-names.unit.test.ts` | unit | product | 4 | 4 passed | 0.002 | 0.002 |
| `test/library-booking-rules.unit.test.ts` | unit | product | 41 | 41 passed | 0.013 | 0.021 |
| `test/library-card-key.unit.test.ts` | unit | product | 21 | 21 passed | 0.003 | 0.023 |
| `test/library-catalogue.unit.test.ts` | unit | product | 26 | 26 passed | 0.034 | 0.071 |
| `test/library-rules.unit.test.ts` | unit | product | 12 | 12 passed | 0.005 | 0.003 |
| `test/library-seat-status-rules.unit.test.ts` | unit | product | 9 | 9 passed | 0.002 | 0.002 |
| `test/listed-answer-words-rule.unit.test.ts` | unit | product | 5 | 5 passed | 0.136 | 0.116 |
| `test/listed-candidates.unit.test.ts` | unit | product | 4 | 4 passed | 0.015 | 0.007 |
| `test/listed-quest.unit.test.ts` | unit | product | 6 | 6 passed | 0.005 | 0.002 |
| `test/llm-key-per-answer.integration.test.ts` | integration | product | 6 | 6 passed | 12.957 | — |
| `test/lobby.integration.test.ts` | integration | product | 4 | 4 passed | 0.291 | — |
| `test/log-body.unit.test.ts` | unit | product | 23 | 23 passed | 0.007 | 0.011 |
| `test/logger.unit.test.ts` | unit | product | 11 | 11 passed | 0.016 | 0.015 |
| `test/made-party-step-words.unit.test.ts` | unit | product | 2 | 2 passed | 0.004 | 0.020 |
| `test/master-switch.integration.test.ts` | integration | product | 4 | 4 passed | 0.609 | — |
| `test/meal-adding.unit.test.ts` | unit | product | 16 | 16 passed | 0.005 | 0.015 |
| `test/meal-answer-cases.unit.test.ts` | unit | product | 23 | 23 passed | 0.047 | 0.039 |
| `test/meal-answer-conditions.unit.test.ts` | unit | product | 22 | 22 passed | 0.100 | 0.048 |
| `test/meal-answer-fixed-place.unit.test.ts` | unit | product | 11 | 11 passed | 0.025 | 0.017 |
| `test/meal-answer-missing-inputs.unit.test.ts` | unit | product | 17 | 17 passed | 0.049 | 0.019 |
| `test/meal-answer-unmet-reasons.unit.test.ts` | unit | product | 7 | 7 passed | 0.034 | 0.031 |
| `test/meal-answer-unmet.unit.test.ts` | unit | product | 27 | 27 passed | 0.050 | 0.079 |
| `test/meal-answer.unit.test.ts` | unit | product | 17 | 17 passed | 0.071 | 0.108 |
| `test/meal-band-reach.unit.test.ts` | unit | product | 6 | 6 passed | 0.437 | 0.330 |
| `test/meal-by-clock.unit.test.ts` | unit | product | 16 | 16 passed | 0.023 | 0.011 |
| `test/meal-hand-overlap.unit.test.ts` | unit | product | 8 | 8 passed | 0.036 | 0.046 |
| `test/meal-hand-span.unit.test.ts` | unit | product | 2 | 2 passed | 0.027 | 0.018 |
| `test/meal-menu.unit.test.ts` | unit | product | 19 | 19 passed | 0.056 | 0.066 |
| `test/meal-missing-place.unit.test.ts` | unit | product | 13 | 13 passed | 0.005 | 0.002 |
| `test/meal-open-rule.unit.test.ts` | unit | product | 24 | 24 passed | 0.005 | 0.007 |
| `test/meal-price-ceiling.unit.test.ts` | unit | product | 21 | 21 passed | 0.026 | 0.026 |
| `test/meal-price-words.unit.test.ts` | unit | product | 5 | 5 passed | 0.019 | 0.026 |
| `test/meet-answer.unit.test.ts` | unit | product | 18 | 18 passed | 0.082 | 0.085 |
| `test/meet-step-constraints.unit.test.ts` | unit | product | 2 | 2 passed | 0.002 | 0.001 |
| `test/menu-lookup.unit.test.ts` | unit | product | 11 | 11 passed | 0.022 | 0.015 |
| `test/menu-none-lookup.unit.test.ts` | unit | product | 7 | 7 passed | 0.008 | 0.010 |
| `test/menu-without-meal.unit.test.ts` | unit | product | 6 | 6 passed | 0.007 | 0.009 |
| `test/menus-not-posted.unit.test.ts` | unit | product | 7 | 7 passed | 0.014 | 0.012 |
| `test/menus.integration.test.ts` | integration | product | 18 | 18 passed | 0.507 | — |
| `test/model-port-keys.unit.test.ts` | unit | product | 11 | 11 passed | 0.049 | 0.041 |
| `test/model-port.unit.test.ts` | unit | product | 21 | 21 passed | 0.083 | 0.108 |
| `test/named-place.unit.test.ts` | unit | product | 63 | 63 passed | 0.461 | 0.474 |
| `test/new-leader-notice.integration.test.ts` | integration | product | 4 | 4 passed | 1.558 | — |
| `test/new-quest-answer.unit.test.ts` | unit | product | 9 | 9 passed | 0.024 | 0.019 |
| `test/new-quest-fit.unit.test.ts` | unit | product | 17 | 17 passed | 0.008 | 0.020 |
| `test/new-quest-settings.unit.test.ts` | unit | product | 10 | 10 passed | 0.010 | 0.009 |
| `test/next-item-kind.unit.test.ts` | unit | product | 6 | 6 passed | 0.009 | 0.008 |
| `test/no-other-time-offer.unit.test.ts` | unit | product | 6 | 6 passed | 0.013 | 0.025 |
| `test/no-plan-band.unit.test.ts` | unit | product | 7 | 7 passed | 0.007 | 0.006 |
| `test/notification-address.unit.test.ts` | unit | product | 15 | 15 passed | 0.001 | 0.004 |
| `test/notification-read-migration.integration.test.ts` | integration | product | 1 | 1 passed | 0.034 | — |
| `test/notification-room-address.integration.test.ts` | integration | product | 3 | 3 passed | 0.405 | — |
| `test/notification-sender.integration.test.ts` | integration | product | 9 | 9 passed | 1.653 | — |
| `test/notification-ticker.unit.test.ts` | unit | product | 3 | 3 passed | 0.113 | 0.211 |
| `test/notification-words.unit.test.ts` | unit | product | 31 | 31 passed | 0.005 | 0.019 |
| `test/notifications-delete.integration.test.ts` | integration | product | 11 | 11 passed | 1.493 | — |
| `test/notifications-read.integration.test.ts` | integration | product | 7 | 7 passed | 0.789 | — |
| `test/notifications.integration.test.ts` | integration | product | 12 | 12 passed | 2.662 | — |
| `test/onboarding-guard.integration.test.ts` | integration | product | 13 | 13 passed | 1.056 | — |
| `test/onboarding.integration.test.ts` | integration | product | 14 | 14 passed | 2.244 | — |
| `test/order-words.unit.test.ts` | unit | product | 8 | 8 passed | 0.027 | 0.028 |
| `test/other-friends.unit.test.ts` | unit | product | 11 | 11 passed | 0.003 | 0.003 |
| `test/own-event-not-a-clash.unit.test.ts` | unit | product | 8 | 8 passed | 0.006 | 0.006 |
| `test/own-quest-steps.integration.test.ts` | integration | product | 6 | 6 passed | 0.618 | — |
| `test/own-quests.integration.test.ts` | integration | product | 19 | 19 passed | 4.242 | — |
| `test/own-step-busy.unit.test.ts` | unit | product | 5 | 5 passed | 0.004 | 0.002 |
| `test/own-way-late.unit.test.ts` | unit | product | 5 | 5 passed | 0.022 | 0.006 |
| `test/own-way-origin.unit.test.ts` | unit | product | 13 | 13 passed | 0.008 | 0.011 |
| `test/own-way-shuttle.unit.test.ts` | unit | product | 4 | 4 passed | 0.007 | 0.009 |
| `test/own-way-worked-example.unit.test.ts` | unit | product | 8 | 8 passed | 0.011 | 0.008 |
| `test/own-way.unit.test.ts` | unit | product | 9 | 9 passed | 0.007 | 0.006 |
| `test/parties.integration.test.ts` | integration | product | 20 | 20 passed | 7.732 | — |
| `test/party-activation-notice.integration.test.ts` | integration | product | 5 | 5 passed | 2.192 | — |
| `test/party-concurrency.integration.test.ts` | integration | product | 6 | 6 passed | 2.164 | — |
| `test/party-end.integration.test.ts` | integration | product | 5 | 5 passed | 3.004 | — |
| `test/party-entry.integration.test.ts` | integration | product | 20 | 20 passed | 9.102 | — |
| `test/party-gone-notifications.integration.test.ts` | integration | product | 3 | 3 passed | 1.752 | — |
| `test/party-invitations.integration.test.ts` | integration | product | 16 | 16 passed | 6.345 | — |
| `test/party-join-request-answers.integration.test.ts` | integration | product | 12 | 12 passed | 5.195 | — |
| `test/party-join-requests.integration.test.ts` | integration | product | 11 | 11 passed | 4.423 | — |
| `test/party-leader.integration.test.ts` | integration | product | 15 | 15 passed | 9.602 | — |
| `test/party-leaving.integration.test.ts` | integration | product | 10 | 10 passed | 5.291 | — |
| `test/party-list.integration.test.ts` | integration | product | 10 | 10 passed | 8.376 | — |
| `test/party-member-notices.integration.test.ts` | integration | product | 6 | 6 passed | 7.018 | — |
| `test/party-sharing.integration.test.ts` | integration | product | 8 | 8 passed | 3.247 | — |
| `test/party-waiting-ends.integration.test.ts` | integration | product | 6 | 6 passed | 4.116 | — |
| `test/party-word-on-lanes.unit.test.ts` | unit | product | 2 | 2 passed | 0.003 | 0.002 |
| `test/place-at-position.integration.test.ts` | integration | product | 10 | 10 passed | 0.152 | — |
| `test/place-card-facts.unit.test.ts` | unit | product | 8 | 8 passed | 0.014 | 0.006 |
| `test/place-card-friends.unit.test.ts` | unit | product | 6 | 6 passed | 0.007 | 0.006 |
| `test/place-card-here.unit.test.ts` | unit | product | 8 | 8 passed | 0.027 | 0.009 |
| `test/place-card-shuttle.unit.test.ts` | unit | product | 8 | 8 passed | 0.008 | 0.006 |
| `test/place-card.unit.test.ts` | unit | product | 9 | 9 passed | 0.014 | 0.021 |
| `test/place-lookup.integration.test.ts` | integration | product | 11 | 11 passed | 0.044 | — |
| `test/places.integration.test.ts` | integration | product | 8 | 8 passed | 0.167 | — |
| `test/plan-ask-levels.integration.test.ts` | integration | product | 3 | 3 passed | 2.165 | — |
| `test/plan-change-tells.integration.test.ts` | integration | product | 1 | 1 passed | 1.203 | — |
| `test/plan-follow-up-rules.unit.test.ts` | unit | product | 2 | 2 passed | 0.002 | 0.001 |
| `test/plan-quest-kinds.unit.test.ts` | unit | product | 13 | 13 passed | 0.003 | 0.004 |
| `test/plan-reply.unit.test.ts` | unit | product | 15 | 15 passed | 0.024 | 0.023 |
| `test/plan-step-end.unit.test.ts` | unit | product | 5 | 5 passed | 0.004 | 0.002 |
| `test/plan-steps.unit.test.ts` | unit | product | 6 | 6 passed | 0.007 | 0.005 |
| `test/plan-words-friend-names.unit.test.ts` | unit | product | 2 | 2 passed | 0.004 | 0.004 |
| `test/plans-alone-events.integration.test.ts` | integration | product | 6 | 6 passed | 2.410 | — |
| `test/plans-alone-guards.integration.test.ts` | integration | product | 8 | 8 passed | 3.280 | — |
| `test/plans-alone-meal.integration.test.ts` | integration | product | 4 | 4 passed | 2.356 | — |
| `test/plans-alone-study.integration.test.ts` | integration | product | 3 | 3 passed | 0.551 | — |
| `test/plans-meet.integration.test.ts` | integration | product | 7 | 7 passed | 1.603 | — |
| `test/plans-new-quest.integration.test.ts` | integration | product | 8 | 8 passed | 5.271 | — |
| `test/plans.integration.test.ts` | integration | product | 7 | 7 passed | 3.573 | — |
| `test/position-session-end.integration.test.ts` | integration | product | 4 | 4 passed | 1.729 | — |
| `test/position-signals.integration.test.ts` | integration | product | 10 | 10 passed | 4.640 | — |
| `test/position-walks.integration.test.ts` | integration | product | 5 | 5 passed | 2.451 | — |
| `test/positions.integration.test.ts` | integration | product | 14 | 14 passed | 3.847 | — |
| `test/post-sources.unit.test.ts` | unit | product | 7 | 7 passed | 0.003 | 0.003 |
| `test/posthog-client.integration.test.ts` | integration | product | 2 | 2 passed | 0.029 | — |
| `test/posthog-import-boundary.unit.test.ts` | unit | product | 1 | 1 passed | 0.097 | 0.091 |
| `test/presented.unit.test.ts` | unit | product | 16 | 16 passed | 0.004 | 0.007 |
| `test/private-zone-outline.unit.test.ts` | unit | product | 29 | 29 passed | 0.011 | 0.015 |
| `test/private-zone-upload.integration.test.ts` | integration | product | 5 | 5 passed | 3.559 | — |
| `test/private-zones.integration.test.ts` | integration | product | 11 | 11 passed | 1.124 | — |
| `test/profile-privacy.integration.test.ts` | integration | product | 4 | 4 passed | 2.119 | — |
| `test/profile-validation.integration.test.ts` | integration | product | 25 | 25 passed | 2.514 | — |
| `test/profile.integration.test.ts` | integration | product | 17 | 17 passed | 3.022 | — |
| `test/publication-step.integration.test.ts` | integration | product | 16 | 16 passed | 7.582 | — |
| `test/published-global-events.integration.test.ts` | integration | product | 7 | 7 passed | 0.324 | — |
| `test/push-tokens.integration.test.ts` | integration | product | 16 | 16 passed | 4.020 | — |
| `test/push.unit.test.ts` | unit | product | 11 | 11 passed | 0.005 | 0.005 |
| `test/quest-boards.integration.test.ts` | integration | product | 28 | 28 passed | 5.517 | — |
| `test/quest-declines.integration.test.ts` | integration | product | 3 | 3 passed | 0.252 | — |
| `test/quest-done.integration.test.ts` | integration | product | 13 | 13 passed | 4.245 | — |
| `test/quest-drop.integration.test.ts` | integration | product | 7 | 7 passed | 3.021 | — |
| `test/quest-end.integration.test.ts` | integration | product | 6 | 6 passed | 2.010 | — |
| `test/quest-entry-by-answer.integration.test.ts` | integration | product | 10 | 10 passed | 7.386 | — |
| `test/quest-invitation-cancels.integration.test.ts` | integration | product | 9 | 9 passed | 7.220 | — |
| `test/quest-invitations.integration.test.ts` | integration | product | 16 | 16 passed | 8.992 | — |
| `test/quest-join-concurrency.integration.test.ts` | integration | product | 3 | 3 passed | 1.375 | — |
| `test/quest-join-requests-ended.integration.test.ts` | integration | product | 2 | 2 passed | 0.711 | — |
| `test/quest-join-requests.integration.test.ts` | integration | product | 19 | 19 passed | 4.923 | — |
| `test/quest-joining.integration.test.ts` | integration | product | 11 | 11 passed | 4.061 | — |
| `test/quest-late.integration.test.ts` | integration | product | 10 | 10 passed | 3.046 | — |
| `test/quest-leader.integration.test.ts` | integration | product | 9 | 9 passed | 7.568 | — |
| `test/quest-list-ended-today.integration.test.ts` | integration | product | 7 | 7 passed | 1.827 | — |
| `test/quest-members.integration.test.ts` | integration | product | 3 | 3 passed | 1.591 | — |
| `test/quest-party-ends.integration.test.ts` | integration | product | 5 | 5 passed | 3.276 | — |
| `test/quest-removals.integration.test.ts` | integration | product | 8 | 8 passed | 4.461 | — |
| `test/quest-settings.integration.test.ts` | integration | product | 18 | 18 passed | 8.151 | — |
| `test/quest-waiting-requests.integration.test.ts` | integration | product | 4 | 4 passed | 2.280 | — |
| `test/quest-way.unit.test.ts` | unit | product | 13 | 13 passed | 0.017 | 0.020 |
| `test/quests-none.unit.test.ts` | unit | product | 9 | 9 passed | 0.005 | 0.004 |
| `test/quests-plan-joinable.unit.test.ts` | unit | product | 3 | 3 passed | 0.002 | 0.001 |
| `test/quests.integration.test.ts` | integration | product | 14 | 14 passed | 8.989 | — |
| `test/recruiting-answer.unit.test.ts` | unit | product | 7 | 7 passed | 0.011 | 0.013 |
| `test/recruiting-busy-at-start.unit.test.ts` | unit | product | 4 | 4 passed | 0.008 | 0.006 |
| `test/recruiting-fit.unit.test.ts` | unit | product | 15 | 15 passed | 0.006 | 0.007 |
| `test/recruiting-no-day-rule.unit.test.ts` | unit | product | 3 | 3 passed | 0.002 | 0.005 |
| `test/recruiting-quests.integration.test.ts` | integration | product | 6 | 6 passed | 3.564 | — |
| `test/recruiting-steps.unit.test.ts` | unit | product | 3 | 3 passed | 0.004 | 0.003 |
| `test/redis-idempotency-store.integration.test.ts` | integration | product | 19 | 19 passed | 11.253 | — |
| `test/redis-module.integration.test.ts` | integration | product | 1 | 1 passed | 0.155 | — |
| `test/refresh.integration.test.ts` | integration | product | 13 | 13 passed | 3.663 | — |
| `test/request-line-bodies.integration.test.ts` | integration | product | 7 | 7 passed | 6.150 | — |
| `test/request-logging.integration.test.ts` | integration | product | 18 | 18 passed | 0.318 | — |
| `test/resolve-friend-tool.unit.test.ts` | unit | product | 6 | 6 passed | 0.012 | 0.037 |
| `test/resolve-friend-words.unit.test.ts` | unit | product | 7 | 7 passed | 0.002 | 0.004 |
| `test/resolve-place-words.unit.test.ts` | unit | product | 5 | 5 passed | 0.003 | 0.001 |
| `test/restaurant-hours.integration.test.ts` | integration | product | 7 | 7 passed | 0.528 | — |
| `test/restaurant-hours.unit.test.ts` | unit | product | 25 | 25 passed | 0.008 | 0.031 |
| `test/restaurant-places.integration.test.ts` | integration | product | 2 | 2 passed | 0.094 | — |
| `test/room-answer-deadline.unit.test.ts` | unit | product | 6 | 6 passed | 0.003 | 0.003 |
| `test/room-notification-words.unit.test.ts` | unit | product | 9 | 9 passed | 0.008 | 0.009 |
| `test/room-request-answers.integration.test.ts` | integration | product | 9 | 9 passed | 7.632 | — |
| `test/room-request-booked-room.integration.test.ts` | integration | product | 4 | 4 passed | 7.782 | — |
| `test/room-request-companions.integration.test.ts` | integration | product | 7 | 7 passed | 6.936 | — |
| `test/room-request-deadline.integration.test.ts` | integration | product | 6 | 6 passed | 6.096 | — |
| `test/room-request-declines.integration.test.ts` | integration | product | 10 | 10 passed | 12.481 | — |
| `test/room-request-privacy.integration.test.ts` | integration | product | 4 | 4 passed | 7.428 | — |
| `test/room-request-stays.integration.test.ts` | integration | product | 6 | 6 passed | 9.669 | — |
| `test/room-requests.integration.test.ts` | integration | product | 14 | 14 passed | 14.310 | — |
| `test/route-case.integration.test.ts` | integration | product | 1 | 1 passed | 0.099 | — |
| `test/same-event-choice.integration.test.ts` | integration | product | 16 | 16 passed | 6.918 | — |
| `test/same-event-choice.unit.test.ts` | unit | product | 22 | 22 passed | 0.055 | 0.040 |
| `test/same-event-detach.integration.test.ts` | integration | product | 10 | 10 passed | 6.744 | — |
| `test/same-event-judged.integration.test.ts` | integration | product | 10 | 10 passed | 4.264 | — |
| `test/same-event-links.integration.test.ts` | integration | product | 18 | 18 passed | 4.413 | — |
| `test/same-event-queue.integration.test.ts` | integration | product | 12 | 12 passed | 13.832 | — |
| `test/same-event-races.integration.test.ts` | integration | product | 8 | 8 passed | 4.057 | — |
| `test/same-event-titles.integration.test.ts` | integration | product | 16 | 16 passed | 5.342 | — |
| `test/same-event-unplaced.integration.test.ts` | integration | product | 12 | 12 passed | 7.817 | — |
| `test/same-event.unit.test.ts` | unit | product | 30 | 30 passed | 0.005 | 0.007 |
| `test/screen-facts-tools.unit.test.ts` | unit | product | 6 | 6 passed | 0.022 | 0.029 |
| `test/seat-arrival.unit.test.ts` | unit | product | 23 | 23 passed | 0.006 | 0.007 |
| `test/seat-card-arrival.unit.test.ts` | unit | product | 8 | 8 passed | 0.009 | 0.003 |
| `test/seat-leave-by.unit.test.ts` | unit | product | 7 | 7 passed | 0.004 | 0.004 |
| `test/seat-stay-free-time.integration.test.ts` | integration | product | 4 | 4 passed | 1.794 | — |
| `test/seat-stays.integration.test.ts` | integration | product | 5 | 5 passed | 1.067 | — |
| `test/seed-outlines.integration.test.ts` | integration | product | 12 | 12 passed | 4.810 | — |
| `test/seed-place-outlines.integration.test.ts` | integration | product | 12 | 12 passed | 14.589 | — |
| `test/seed.integration.test.ts` | integration | product | 5 | 5 passed | 5.334 | — |
| `test/sentry-alerts-failures.integration.test.ts` | integration | product | 6 | 6 passed | 0.125 | — |
| `test/sentry-alerts-off.integration.test.ts` | integration | product | 3 | 3 passed | 1.471 | — |
| `test/sentry-alerts.integration.test.ts` | integration | product | 13 | 13 passed | 0.419 | — |
| `test/session-verdict.unit.test.ts` | unit | product | 16 | 16 passed | 0.003 | 0.004 |
| `test/session.integration.test.ts` | integration | product | 11 | 11 passed | 2.860 | — |
| `test/settings-extra-snu.unit.test.ts` | unit | product | 6 | 6 passed | 0.008 | 0.008 |
| `test/settings-llm-keys.unit.test.ts` | unit | product | 12 | 12 passed | 0.014 | 0.009 |
| `test/settings-log-format.unit.test.ts` | unit | product | 6 | 6 passed | 0.008 | 0.017 |
| `test/settings-model.unit.test.ts` | unit | product | 15 | 15 passed | 0.031 | 0.012 |
| `test/settings-notifications.unit.test.ts` | unit | product | 9 | 9 passed | 0.010 | 0.008 |
| `test/settings-posthog.unit.test.ts` | unit | product | 7 | 7 passed | 0.020 | 0.014 |
| `test/settings.integration.test.ts` | integration | product | 2 | 2 passed | 1.235 | — |
| `test/settings.unit.test.ts` | unit | product | 67 | 67 passed | 0.023 | 0.052 |
| `test/several-answers-reply.unit.test.ts` | unit | product | 9 | 9 passed | 0.008 | 0.009 |
| `test/shuttle-departures.unit.test.ts` | unit | product | 21 | 21 passed | 0.018 | 0.030 |
| `test/shuttle-fault-free-day.unit.test.ts` | unit | product | 4 | 4 passed | 0.008 | 0.008 |
| `test/shuttle-score.unit.test.ts` | unit | product | 9 | 9 passed | 0.029 | 0.021 |
| `test/shuttle-seed.integration.test.ts` | integration | product | 9 | 9 passed | 14.811 | — |
| `test/shuttle-sets-and-moves.unit.test.ts` | unit | product | 22 | 22 passed | 0.009 | 0.006 |
| `test/shuttle.integration.test.ts` | integration | product | 26 | 26 passed | 1.278 | — |
| `test/sign-out.integration.test.ts` | integration | product | 6 | 6 passed | 1.037 | — |
| `test/signals.integration.test.ts` | integration | product | 3 | 3 passed | 0.158 | — |
| `test/solo-quests.integration.test.ts` | integration | product | 11 | 11 passed | 2.181 | — |
| `test/source-posts-migration.integration.test.ts` | integration | product | 28 | 28 passed | 0.496 | — |
| `test/source-posts.integration.test.ts` | integration | product | 13 | 13 passed | 2.293 | — |
| `test/startup.integration.test.ts` | integration | product | 3 | 3 passed | 7.505 | — |
| `test/step-ahead.unit.test.ts` | unit | product | 6 | 6 passed | 0.004 | 0.006 |
| `test/step-end.unit.test.ts` | unit | product | 13 | 13 passed | 0.014 | 0.020 |
| `test/step-switch-settings.unit.test.ts` | unit | product | 6 | 6 passed | 0.006 | 0.003 |
| `test/step-switches.integration.test.ts` | integration | product | 4 | 4 passed | 2.855 | — |
| `test/steps-added-between.unit.test.ts` | unit | product | 3 | 3 passed | 0.029 | 0.024 |
| `test/steps-follow-ups.unit.test.ts` | unit | product | 8 | 8 passed | 0.035 | 0.015 |
| `test/steps-leave-by.unit.test.ts` | unit | product | 15 | 15 passed | 0.037 | 0.029 |
| `test/steps-of-a-message.unit.test.ts` | unit | product | 5 | 5 passed | 0.007 | 0.003 |
| `test/stored-event-posts.integration.test.ts` | integration | product | 4 | 4 passed | 0.154 | — |
| `test/student-number.unit.test.ts` | unit | product | 24 | 24 passed | 0.003 | 0.015 |
| `test/study-group-answers.integration.test.ts` | integration | product | 6 | 6 passed | 1.964 | — |
| `test/study-group-hand-overlap.unit.test.ts` | unit | product | 1 | 1 passed | 0.001 | 0.001 |
| `test/study-group.unit.test.ts` | unit | product | 10 | 10 passed | 0.027 | 0.023 |
| `test/study-hours.unit.test.ts` | unit | product | 15 | 15 passed | 0.026 | 0.038 |
| `test/study-lookup-hours.unit.test.ts` | unit | product | 3 | 3 passed | 0.022 | 0.006 |
| `test/study-lookup.unit.test.ts` | unit | product | 18 | 18 passed | 0.021 | 0.010 |
| `test/study-near.unit.test.ts` | unit | product | 24 | 24 passed | 0.005 | 0.009 |
| `test/study-pick.unit.test.ts` | unit | product | 14 | 14 passed | 0.013 | 0.025 |
| `test/study-plan-answers.integration.test.ts` | integration | product | 7 | 7 passed | 0.209 | — |
| `test/study-plan.unit.test.ts` | unit | product | 22 | 22 passed | 0.033 | 0.053 |
| `test/study-reply-shape.unit.test.ts` | unit | product | 13 | 13 passed | 0.047 | 0.013 |
| `test/study-room-window.integration.test.ts` | integration | product | 3 | 3 passed | 0.967 | — |
| `test/study-room.unit.test.ts` | unit | product | 18 | 18 passed | 0.008 | 0.007 |
| `test/study-sentence.unit.test.ts` | unit | product | 1 | 1 passed | 0.002 | 0.001 |
| `test/study-small-hours.unit.test.ts` | unit | product | 3 | 3 passed | 0.002 | 0.002 |
| `test/study-spaces-file.unit.test.ts` | unit | product | 12 | 12 passed | 0.050 | 0.052 |
| `test/study-spaces-hours.unit.test.ts` | unit | product | 7 | 7 passed | 0.005 | 0.006 |
| `test/study-spaces.integration.test.ts` | integration | product | 9 | 9 passed | 3.485 | — |
| `test/sub-quest-default-end.integration.test.ts` | integration | product | 9 | 9 passed | 1.810 | — |
| `test/sub-quest-ends-migration.integration.test.ts` | integration | product | 1 | 1 skipped; **the file failed** | 0.000 | — |
| `test/sub-quests.integration.test.ts` | integration | product | 24 | 24 passed | 5.564 | — |
| `test/taken-alone-rule.integration.test.ts` | integration | product | 6 | 6 passed | 2.759 | — |
| `test/taken-off.unit.test.ts` | unit | product | 22 | 22 passed | 0.011 | 0.009 |
| `test/time-card-kept-span.unit.test.ts` | unit | product | 13 | 13 passed | 1.235 | 1.296 |
| `test/time-to-leave.integration.test.ts` | integration | product | 6 | 6 passed | 3.177 | — |
| `test/times-consistent.unit.test.ts` | unit | product | 26 | 26 passed | 0.021 | 0.023 |
| `test/timetable-classes.integration.test.ts` | integration | product | 19 | 19 passed | 2.037 | — |
| `test/timetable-limit.integration.test.ts` | integration | product | 3 | 3 passed | 1.016 | — |
| `test/timetable-overlaps.integration.test.ts` | integration | product | 6 | 6 passed | 0.785 | — |
| `test/timetable-reading-answers.unit.test.ts` | unit | product | 10 | 10 passed | 0.066 | 0.071 |
| `test/timetable-reading-call-bounds.unit.test.ts` | unit | product | 5 | 5 passed | 0.089 | 0.151 |
| `test/timetable-reading-call-failures.unit.test.ts` | unit | product | 4 | 4 passed | 0.109 | 0.102 |
| `test/timetable-reading-checks.unit.test.ts` | unit | product | 22 | 22 passed | 0.017 | 0.030 |
| `test/timetable-reading-everytime-dark-2.unit.test.ts` | unit | product | 1 | 1 passed | 0.027 | 0.012 |
| `test/timetable-reading-grid-calls.unit.test.ts` | unit | product | 4 | 4 passed | 0.047 | 0.054 |
| `test/timetable-reading-grid.unit.test.ts` | unit | product | 10 | 10 passed | 0.004 | 0.004 |
| `test/timetable-reading-kept.unit.test.ts` | unit | product | 9 | 9 passed | 0.022 | 0.030 |
| `test/timetable-reading-log.unit.test.ts` | unit | product | 3 | 3 passed | 0.011 | 0.006 |
| `test/timetable-reading-second-look.unit.test.ts` | unit | product | 8 | 8 passed | 0.007 | 0.021 |
| `test/timetable-reading.integration.test.ts` | integration | product | 10 | 10 passed | 0.834 | — |
| `test/timetable.integration.test.ts` | integration | product | 12 | 12 passed | 3.348 | — |
| `test/tool-input-log.unit.test.ts` | unit | product | 2 | 2 passed | 0.077 | 0.048 |
| `test/tool-input-nulls.unit.test.ts` | unit | product | 3 | 3 passed | 0.077 | 0.063 |
| `test/tool-input-numbers.unit.test.ts` | unit | product | 29 | 29 passed | 0.162 | 0.177 |
| `test/tutorial-content.integration.test.ts` | integration | product | 9 | 9 passed | 3.090 | — |
| `test/tutorial-content.unit.test.ts` | unit | product | 25 | 25 passed | 0.182 | 0.149 |
| `test/tutorial-eligibility.integration.test.ts` | integration | product | 17 | 17 passed | 1.445 | — |
| `test/tutorial-facts.unit.test.ts` | unit | product | 3 | 3 passed | 0.035 | 0.040 |
| `test/tutorial-lookup-times.unit.test.ts` | unit | product | 9 | 9 passed | 0.010 | 0.007 |
| `test/tutorial-lookup.unit.test.ts` | unit | product | 11 | 11 passed | 0.012 | 0.015 |
| `test/tutorial-mock-copy.unit.test.ts` | unit | product | 1 | 1 passed | 0.008 | 0.013 |
| `test/tutorial-order.unit.test.ts` | unit | product | 12 | 12 passed | 0.006 | 0.011 |
| `test/tutorial-progress.integration.test.ts` | integration | product | 29 | 29 passed | 6.452 | — |
| `test/tutorial-removed-quest.integration.test.ts` | integration | product | 2 | 2 passed | 2.680 | — |
| `test/tutorial-state.unit.test.ts` | unit | product | 28 | 28 passed | 0.014 | 0.014 |
| `test/unexpected-errors.integration.test.ts` | integration | product | 7 | 7 passed | 0.038 | — |
| `test/usage-consent.integration.test.ts` | integration | product | 7 | 7 passed | 0.557 | — |
| `test/usage-events.integration.test.ts` | integration | product | 16 | 16 passed | 7.888 | — |
| `test/usage-failures.integration.test.ts` | integration | product | 3 | 3 passed | 0.935 | — |
| `test/usage-plans.integration.test.ts` | integration | product | 2 | 2 passed | 1.345 | — |
| `test/usage-service.unit.test.ts` | unit | product | 7 | 7 passed | 0.008 | 0.004 |
| `test/visibility.integration.test.ts` | integration | product | 201 | 201 passed | 135.733 | — |
| `test/walking-climb.integration.test.ts` | integration | product | 2 | 2 passed | 0.674 | — |
| `test/walking-fit.unit.test.ts` | unit | product | 4 | 4 passed | 0.004 | 0.003 |
| `test/walking-graph.unit.test.ts` | unit | product | 28 | 28 passed | 0.005 | 0.010 |
| `test/walking-route.integration.test.ts` | integration | product | 23 | 23 passed | 0.388 | — |
| `test/walking-score.unit.test.ts` | unit | product | 12 | 12 passed | 0.005 | 0.009 |
| `test/walking-table.unit.test.ts` | unit | product | 3 | 3 passed | 0.461 | 0.409 |
| `test/way-already-there.unit.test.ts` | unit | product | 6 | 6 passed | 0.009 | 0.005 |
| `test/way-another-day.unit.test.ts` | unit | product | 2 | 2 passed | 0.006 | 0.005 |
| `test/way-deadline.unit.test.ts` | unit | product | 17 | 17 passed | 0.012 | 0.021 |
| `test/way-lookup.unit.test.ts` | unit | product | 6 | 6 passed | 0.013 | 0.005 |
| `test/way-shuttle-estimate.unit.test.ts` | unit | product | 21 | 21 passed | 0.014 | 0.012 |
| `test/way-shuttle.unit.test.ts` | unit | product | 11 | 11 passed | 0.013 | 0.023 |
| `test/way-start.unit.test.ts` | unit | product | 6 | 6 passed | 0.009 | 0.004 |
| `test/way-time.unit.test.ts` | unit | product | 25 | 25 passed | 0.021 | 0.010 |

### 5.2 socket-server

`pnpm test:cov`: 68 tests in 9 files.

| File | Level | Tests | Result | Time (s) | Unit-only (s) |
|---|---|---:|---|---:|---:|
| `test/access-token.unit.test.ts` | unit | 12 | 12 passed | 0.012 | 0.009 |
| `test/health.integration.test.ts` | integration | 4 | 4 passed | 0.056 | — |
| `test/logger.unit.test.ts` | unit | 6 | 6 passed | 0.006 | 0.006 |
| `test/settings.integration.test.ts` | integration | 1 | 1 passed | 0.256 | — |
| `test/settings.unit.test.ts` | unit | 26 | 26 passed | 0.018 | 0.007 |
| `test/shuttle.integration.test.ts` | integration | 1 | 1 passed | 0.037 | — |
| `test/signals.integration.test.ts` | integration | 6 | 6 passed | 0.237 | — |
| `test/startup.integration.test.ts` | integration | 1 | 1 passed | 0.408 | — |
| `test/users.integration.test.ts` | integration | 11 | 11 passed | 1.766 | — |

### 5.3 worker-server

`pnpm test:cov`: 234 tests in 19 files.

| File | Level | Tests | Result | Time (s) | Unit-only (s) |
|---|---|---:|---|---:|---:|
| `test/demo-menus.unit.test.ts` | unit | 2 | 2 passed | 1.481 | 1.606 |
| `test/event-collector.integration.test.ts` | integration | 17 | 17 passed | 4.762 | — |
| `test/event-list-page-parser.unit.test.ts` | unit | 7 | 7 passed | 0.238 | 0.405 |
| `test/event-page-parser.unit.test.ts` | unit | 49 | 49 passed | 2.063 | 1.575 |
| `test/extra-snu-collection-problems.integration.test.ts` | integration | 10 | 10 passed | 2.353 | — |
| `test/extra-snu-collector.integration.test.ts` | integration | 13 | 13 passed | 2.578 | — |
| `test/extra-snu-list-page-parser.unit.test.ts` | unit | 4 | 4 passed | 0.110 | 0.227 |
| `test/extra-snu-page-parser.unit.test.ts` | unit | 18 | 18 passed | 0.574 | 0.746 |
| `test/health.integration.test.ts` | integration | 4 | 4 passed | 0.065 | — |
| `test/logger.unit.test.ts` | unit | 6 | 6 passed | 0.013 | 0.006 |
| `test/menu-collector.integration.test.ts` | integration | 14 | 14 passed | 6.857 | — |
| `test/menu-hours.unit.test.ts` | unit | 24 | 24 passed | 0.008 | 0.010 |
| `test/menu-page-parser.unit.test.ts` | unit | 17 | 17 passed | 1.834 | 1.531 |
| `test/settings.integration.test.ts` | integration | 1 | 1 passed | 0.340 | — |
| `test/settings.unit.test.ts` | unit | 18 | 18 passed | 0.010 | 0.010 |
| `test/shuttle-collector.integration.test.ts` | integration | 12 | 12 passed | 1.065 | — |
| `test/shuttle-route-page-parser.unit.test.ts` | unit | 5 | 5 passed | 0.028 | 0.038 |
| `test/shuttle-vehicle-positions-parser.unit.test.ts` | unit | 6 | 6 passed | 0.007 | 0.003 |
| `test/veterinary-menu-page-parser.unit.test.ts` | unit | 7 | 7 passed | 0.362 | 0.538 |

### 5.4 admin

`pnpm test:cov`: 207 tests in 22 files.

| File | Level | Tests | Result | Time (s) | Unit-only (s) |
|---|---|---:|---|---:|---:|
| `__tests__/administrators.integration.test.tsx` | integration | 8 | 8 passed | 0.703 | — |
| `__tests__/collection.integration.test.tsx` | integration | 4 | 4 passed | 0.232 | — |
| `__tests__/event-changes.integration.test.tsx` | integration | 6 | 6 passed | 0.460 | — |
| `__tests__/event-form.integration.test.tsx` | integration | 11 | 11 passed | 0.560 | — |
| `__tests__/event-map.integration.test.tsx` | integration | 4 | 4 passed | 0.260 | — |
| `__tests__/event-page.integration.test.tsx` | integration | 5 | 5 passed | 0.218 | — |
| `__tests__/event-refusals.integration.test.tsx` | integration | 4 | 4 passed | 0.486 | — |
| `__tests__/events.integration.test.tsx` | integration | 12 | 12 passed | 0.632 | — |
| `__tests__/health-answer.unit.test.ts` | unit | 7 | 7 passed | 0.026 | 0.014 |
| `__tests__/judgement-panel.integration.test.tsx` | integration | 19 | 19 passed | 0.899 | — |
| `__tests__/log-test.integration.test.tsx` | integration | 8 | 8 passed | 0.409 | — |
| `__tests__/main-server.unit.test.ts` | unit | 22 | 22 passed | 0.033 | 0.019 |
| `__tests__/new-event.integration.test.tsx` | integration | 3 | 3 passed | 0.406 | — |
| `__tests__/places.integration.test.tsx` | integration | 8 | 8 passed | 0.474 | — |
| `__tests__/same-event-queue.integration.test.tsx` | integration | 10 | 10 passed | 0.583 | — |
| `__tests__/session.integration.test.tsx` | integration | 4 | 4 passed | 0.222 | — |
| `__tests__/settings.integration.test.tsx` | integration | 8 | 8 passed | 0.940 | — |
| `__tests__/sign-in.integration.test.tsx` | integration | 8 | 8 passed | 0.520 | — |
| `__tests__/site-path.unit.test.ts` | unit | 38 | 38 passed | 0.007 | 0.003 |
| `__tests__/site/health.integration.test.ts` | integration | 2 | 2 passed | 0.038 | — |
| `__tests__/site/session.integration.test.ts` | integration | 4 | 4 passed | 0.144 | — |
| `__tests__/users.integration.test.tsx` | integration | 12 | 12 passed | 0.758 | — |

### 5.5 mobile

`pnpm test:cov`: 8062 tests in 912 files, of which 13 failed, and 1 file failed before its tests ran (section 6.2).

| File | Level | Tests | Result | Time (s) | Unit-only (s) |
|---|---|---:|---|---:|---:|
| `__tests__/act-stage.unit.test.ts` | unit | 1 | 1 passed | 0.133 | 0.073 |
| `__tests__/ai-input-mention.integration.test.tsx` | integration | 2 | 2 passed | 28.925 | — |
| `__tests__/ai-input-own-focus.unit.test.tsx` | unit | 4 | 4 passed | 0.716 | 1.119 |
| `__tests__/android-stack.integration.test.tsx` | integration | 3 | 3 passed | 42.782 | — |
| `__tests__/answer-added-after-sending.integration.test.tsx` | integration | 4 | 4 passed | 72.094 | — |
| `__tests__/answer-adding-words.unit.test.ts` | unit | 5 | 5 passed | 0.051 | 0.112 |
| `__tests__/answer-ask-while-waiting.integration.test.tsx` | integration | 5 | 5 passed | 89.306 | — |
| `__tests__/answer-band-a6.integration.test.tsx` | integration | 3 | 3 passed | 62.762 | — |
| `__tests__/answer-band-after-midnight.integration.test.tsx` | integration | 4 | 4 passed | 63.820 | — |
| `__tests__/answer-band-let-go.integration.test.tsx` | integration | 10 | 10 passed | 178.106 | — |
| `__tests__/answer-band-move.integration.test.tsx` | integration | 8 | 8 passed | 102.922 | — |
| `__tests__/answer-bar-of.unit.test.ts` | unit | 4 | 4 passed | 1.320 | 1.033 |
| `__tests__/answer-booked-on-map.integration.test.tsx` | integration | 4 | 4 passed | 74.723 | — |
| `__tests__/answer-booking-on-map-first-frame.integration.test.tsx` | integration | 2 | 2 passed | 32.546 | — |
| `__tests__/answer-booking-on-map-retry.integration.test.tsx` | integration | 6 | 6 passed | 98.923 | — |
| `__tests__/answer-booking-on-map.integration.test.tsx` | integration | 11 | 11 passed | 157.690 | — |
| `__tests__/answer-building-press.integration.test.tsx` | integration | 1 | 1 passed | 17.309 | — |
| `__tests__/answer-camera-events.unit.test.tsx` | unit | 19 | 19 passed | 4.700 | 5.203 |
| `__tests__/answer-camera-kept.integration.test.tsx` | integration | 3 | 3 passed | 53.891 | — |
| `__tests__/answer-camera-stays.integration.test.tsx` | integration | 14 | 14 passed | 246.376 | — |
| `__tests__/answer-candidate-tags.integration.test.tsx` | integration | 4 | 4 passed | 62.574 | — |
| `__tests__/answer-clear-earlier.integration.test.tsx` | integration | 4 | 4 passed | 138.187 | — |
| `__tests__/answer-clears.integration.test.tsx` | integration | 4 | 4 passed | 67.799 | — |
| `__tests__/answer-close-hint-render.integration.test.tsx` | integration | 1 | 1 passed | 22.320 | — |
| `__tests__/answer-close-hint.unit.test.ts` | unit | 2 | 2 passed | 0.233 | 0.251 |
| `__tests__/answer-close-letgo.unit.test.tsx` | unit | 2 | 2 passed | 1.371 | 1.445 |
| `__tests__/answer-conversation-kept.integration.test.tsx` | integration | 9 | 8 passed, **1 failed** | 165.569 | — |
| `__tests__/answer-correct-band.integration.test.tsx` | integration | 5 | 5 passed | 95.435 | — |
| `__tests__/answer-correct-list.integration.test.tsx` | integration | 6 | 6 passed | 99.118 | — |
| `__tests__/answer-correct-origin.integration.test.tsx` | integration | 2 | 2 passed | 47.448 | — |
| `__tests__/answer-correct-people.integration.test.tsx` | integration | 9 | 9 passed | 169.189 | — |
| `__tests__/answer-correct-waiting.integration.test.tsx` | integration | 5 | 5 passed | 95.218 | — |
| `__tests__/answer-correct-words.integration.test.tsx` | integration | 5 | 5 passed | 103.300 | — |
| `__tests__/answer-dock-and-head.integration.test.tsx` | integration | 5 | 5 passed | 71.044 | — |
| `__tests__/answer-earlier-and-headline.integration.test.tsx` | integration | 10 | 10 passed | 169.946 | — |
| `__tests__/answer-events-list.unit.test.tsx` | unit | 9 | 9 passed | 2.430 | 0.684 |
| `__tests__/answer-events.integration.test.tsx` | integration | 7 | 7 passed | 123.572 | — |
| `__tests__/answer-examples.integration.test.tsx` | integration | 4 | 4 passed | 41.707 | — |
| `__tests__/answer-fact-lookup.integration.test.tsx` | integration | 3 | 3 passed | 40.160 | — |
| `__tests__/answer-fact-mark-replaced.integration.test.tsx` | integration | 2 | 2 passed | 35.897 | — |
| `__tests__/answer-facts-on-marks.integration.test.tsx` | integration | 2 | 2 passed | 35.639 | — |
| `__tests__/answer-failure-and-waiting.integration.test.tsx` | integration | 12 | 12 passed | 153.366 | — |
| `__tests__/answer-flag-card.integration.test.tsx` | integration | 4 | 4 passed | 69.241 | — |
| `__tests__/answer-follow-ups.integration.test.tsx` | integration | 3 | 3 passed | 44.906 | — |
| `__tests__/answer-food-kinds.integration.test.tsx` | integration | 10 | 10 passed | 149.079 | — |
| `__tests__/answer-frame-cards.integration.test.tsx` | integration | 8 | 8 passed | 136.292 | — |
| `__tests__/answer-frame-closed-proposal.integration.test.tsx` | integration | 8 | 8 passed | 107.096 | — |
| `__tests__/answer-frame-event-cards.integration.test.tsx` | integration | 5 | 5 passed | 80.443 | — |
| `__tests__/answer-frame-giving-way.integration.test.tsx` | integration | 4 | 4 passed | 61.513 | — |
| `__tests__/answer-frame-library-band-kept.integration.test.tsx` | integration | 3 | 3 passed | 35.556 | — |
| `__tests__/answer-frame-library-book-across-start.integration.test.tsx` | integration | 1 | 1 passed | 16.258 | — |
| `__tests__/answer-frame-library-book.integration.test.tsx` | integration | 14 | 14 passed | 142.859 | — |
| `__tests__/answer-frame-library-bookings.integration.test.tsx` | integration | 13 | 13 passed | 140.882 | — |
| `__tests__/answer-frame-library-finished.integration.test.tsx` | integration | 6 | 6 passed | 68.188 | — |
| `__tests__/answer-frame-library-login-closed.integration.test.tsx` | integration | 5 | 5 passed | 45.557 | — |
| `__tests__/answer-frame-library-login-reopened.integration.test.tsx` | integration | 1 | 1 passed | 16.300 | — |
| `__tests__/answer-frame-library-login.integration.test.tsx` | integration | 3 | 3 passed | 35.274 | — |
| `__tests__/answer-frame-library-room-companions.integration.test.tsx` | integration | 5 | 5 passed | 47.718 | — |
| `__tests__/answer-frame-library-room-reports.integration.test.tsx` | integration | 2 | 2 passed | 40.067 | — |
| `__tests__/answer-frame-library-room-requests.integration.test.tsx` | integration | 6 | 6 passed | 72.135 | — |
| `__tests__/answer-frame-library-room-switch.integration.test.tsx` | integration | 7 | 7 passed | 73.257 | — |
| `__tests__/answer-frame-library-room-window.integration.test.tsx` | integration | 2 | 2 passed | 25.144 | — |
| `__tests__/answer-frame-library-rooms-seats.integration.test.tsx` | integration | 10 | 10 passed | 105.772 | — |
| `__tests__/answer-frame-library-seat-numbers.integration.test.tsx` | integration | 4 | 4 passed | 44.174 | — |
| `__tests__/answer-frame-library-seat-picker.integration.test.tsx` | integration | 5 | 5 passed | 48.019 | — |
| `__tests__/answer-frame-library-seat-stay.integration.test.tsx` | integration | 4 | 4 passed | 66.437 | — |
| `__tests__/answer-frame-library-seat-ticket.integration.test.tsx` | integration | 12 | 12 passed | 107.926 | — |
| `__tests__/answer-frame-library-seat-unread.integration.test.tsx` | integration | 5 | 5 passed | 48.797 | — |
| `__tests__/answer-frame-library-slot-band.integration.test.tsx` | integration | 2 | 2 passed | 20.758 | — |
| `__tests__/answer-frame-library.integration.test.tsx` | integration | 2 | 1 passed, **1 failed** | 39.319 | — |
| `__tests__/answer-frame-map-buttons.integration.test.tsx` | integration | 6 | 6 passed | 88.045 | — |
| `__tests__/answer-frame-markdown.integration.test.tsx` | integration | 3 | 3 passed | 38.155 | — |
| `__tests__/answer-frame-proposal-card.integration.test.tsx` | integration | 11 | 11 passed | 167.467 | — |
| `__tests__/answer-frame-proposal-edit.integration.test.tsx` | integration | 8 | 8 passed | 179.415 | — |
| `__tests__/answer-frame-proposal-retry.integration.test.tsx` | integration | 2 | 2 passed | 48.743 | — |
| `__tests__/answer-frame-quest-cards.integration.test.tsx` | integration | 7 | 7 passed | 92.897 | — |
| `__tests__/answer-frame-restaurant-card.integration.test.tsx` | integration | 7 | 7 passed | 92.690 | — |
| `__tests__/answer-frame-steps.integration.test.tsx` | integration | 5 | 5 passed | 78.817 | — |
| `__tests__/answer-frame-travel-box.integration.test.tsx` | integration | 10 | 10 passed | 120.222 | — |
| `__tests__/answer-frame-tutorial.integration.test.tsx` | integration | 1 | 1 passed | 14.553 | — |
| `__tests__/answer-frame.integration.test.tsx` | integration | 16 | 15 passed, **1 failed** | 190.420 | — |
| `__tests__/answer-friend-chosen.integration.test.tsx` | integration | 7 | 7 passed | 129.923 | — |
| `__tests__/answer-friend-faces.integration.test.tsx` | integration | 6 | 6 passed | 96.006 | — |
| `__tests__/answer-friend-profile.integration.test.tsx` | integration | 7 | 7 passed | 144.486 | — |
| `__tests__/answer-here-alone.integration.test.tsx` | integration | 6 | 5 passed, **1 failed** | 114.375 | — |
| `__tests__/answer-interest-matches.integration.test.tsx` | integration | 2 | 2 passed | 26.923 | — |
| `__tests__/answer-invite-after.integration.test.tsx` | integration | 8 | 8 passed | 158.254 | — |
| `__tests__/answer-invite.integration.test.tsx` | integration | 9 | 9 passed | 148.338 | — |
| `__tests__/answer-kept-quest.integration.test.tsx` | integration | 7 | 7 passed | 99.001 | — |
| `__tests__/answer-layer-scroll.unit.test.tsx` | unit | 6 | 6 passed | 0.116 | 0.092 |
| `__tests__/answer-leave-quest.integration.test.tsx` | integration | 9 | 9 passed | 93.392 | — |
| `__tests__/answer-line-types.unit.test.tsx` | unit | 5 | 5 passed | 0.908 | 1.939 |
| `__tests__/answer-lookup-replies.integration.test.tsx` | integration | 1 | 1 passed | 26.517 | — |
| `__tests__/answer-lookup-server.integration.test.tsx` | integration | 4 | 4 passed | 55.428 | — |
| `__tests__/answer-lookup-words.integration.test.tsx` | integration | 6 | 6 passed | 92.353 | — |
| `__tests__/answer-lookup.integration.test.tsx` | integration | 10 | 10 passed | 128.763 | — |
| `__tests__/answer-made-quest-card.integration.test.tsx` | integration | 11 | 10 passed, **1 failed** | 97.169 | — |
| `__tests__/answer-made-quest-flag.integration.test.tsx` | integration | 8 | 8 passed | 92.173 | — |
| `__tests__/answer-made-quest-line.integration.test.tsx` | integration | 5 | 5 passed | 56.424 | — |
| `__tests__/answer-map-continues.integration.test.tsx` | integration | 6 | 6 passed | 108.904 | — |
| `__tests__/answer-map-hook.unit.test.tsx` | unit | 12 | 12 passed | 2.089 | 1.222 |
| `__tests__/answer-map-level.integration.test.tsx` | integration | 2 | 2 passed | 3.953 | — |
| `__tests__/answer-map-mock.integration.test.tsx` | integration | 3 | 3 passed | 38.565 | — |
| `__tests__/answer-map.integration.test.tsx` | integration | 13 | 13 passed | 226.029 | — |
| `__tests__/answer-mark-people.integration.test.tsx` | integration | 3 | 3 passed | 59.692 | — |
| `__tests__/answer-meal-list-back.integration.test.tsx` | integration | 4 | 4 passed | 71.557 | — |
| `__tests__/answer-meal-list-coral.unit.test.tsx` | unit | 5 | 5 passed | 3.296 | 0.898 |
| `__tests__/answer-meal-list.integration.test.tsx` | integration | 12 | 12 passed | 179.536 | — |
| `__tests__/answer-meal-map-offered.integration.test.tsx` | integration | 4 | 4 passed | 61.327 | — |
| `__tests__/answer-meal-menu-whole.unit.test.tsx` | unit | 1 | 1 passed | 0.941 | 0.786 |
| `__tests__/answer-meal-menus.unit.test.ts` | unit | 16 | 16 passed | 2.883 | 2.230 |
| `__tests__/answer-meal-order.unit.test.ts` | unit | 1 | 1 passed | 0.789 | 1.134 |
| `__tests__/answer-meet-chips.integration.test.tsx` | integration | 8 | 8 passed | 146.681 | — |
| `__tests__/answer-meet-lookup.integration.test.tsx` | integration | 4 | 4 passed | 71.007 | — |
| `__tests__/answer-meet.integration.test.tsx` | integration | 11 | 11 passed | 171.442 | — |
| `__tests__/answer-menu-question.integration.test.tsx` | integration | 2 | 2 passed | 30.281 | — |
| `__tests__/answer-missing-inputs.integration.test.tsx` | integration | 12 | 12 passed | 152.680 | — |
| `__tests__/answer-new-conversation-context.integration.test.tsx` | integration | 2 | 2 passed | 40.139 | — |
| `__tests__/answer-new-party.integration.test.tsx` | integration | 7 | 7 passed | 122.933 | — |
| `__tests__/answer-no-plan-frame.integration.test.tsx` | integration | 6 | 6 passed | 95.297 | — |
| `__tests__/answer-offered-words.integration.test.tsx` | integration | 3 | 3 passed | 47.939 | — |
| `__tests__/answer-padding.unit.test.ts` | unit | 6 | 6 passed | 1.041 | 0.727 |
| `__tests__/answer-parties.integration.test.tsx` | integration | 6 | 6 passed | 89.466 | — |
| `__tests__/answer-party-change.integration.test.tsx` | integration | 11 | 11 passed | 131.983 | — |
| `__tests__/answer-party-scene-entry.unit.test.tsx` | unit | 10 | 10 passed | 1.052 | 1.165 |
| `__tests__/answer-pick.integration.test.tsx` | integration | 7 | 7 passed | 78.868 | — |
| `__tests__/answer-picking-done.integration.test.tsx` | integration | 2 | 2 passed | 49.066 | — |
| `__tests__/answer-picking-on-arrival.integration.test.tsx` | integration | 5 | 5 passed | 87.831 | — |
| `__tests__/answer-picking-opening.integration.test.tsx` | integration | 2 | 2 passed | 28.410 | — |
| `__tests__/answer-picking-sheet.integration.test.tsx` | integration | 0 | **the file failed** | 0.000 | — |
| `__tests__/answer-plan-bottom.integration.test.tsx` | integration | 5 | 5 passed | 82.486 | — |
| `__tests__/answer-plan-card.integration.test.tsx` | integration | 12 | 12 passed | 178.298 | — |
| `__tests__/answer-plan-retry.integration.test.tsx` | integration | 4 | 4 passed | 98.538 | — |
| `__tests__/answer-press-rule.unit.test.tsx` | unit | 10 | 10 passed | 2.289 | 1.364 |
| `__tests__/answer-proposal-on-map.integration.test.tsx` | integration | 5 | 5 passed | 71.686 | — |
| `__tests__/answer-quest-already-set-mock.integration.test.tsx` | integration | 2 | 2 passed | 43.541 | — |
| `__tests__/answer-quest-already-set.integration.test.tsx` | integration | 18 | 17 passed, **1 failed** | 283.688 | — |
| `__tests__/answer-question-list-branch.integration.test.tsx` | integration | 7 | 7 passed | 142.499 | — |
| `__tests__/answer-question-list-rules.integration.test.tsx` | integration | 10 | 10 passed | 243.175 | — |
| `__tests__/answer-question-list.integration.test.tsx` | integration | 9 | 9 passed | 234.401 | — |
| `__tests__/answer-quests-none-recruit.unit.test.tsx` | unit | 8 | 8 passed | 0.877 | 0.765 |
| `__tests__/answer-raise-step.integration.test.tsx` | integration | 3 | 3 passed | 58.565 | — |
| `__tests__/answer-raise.integration.test.tsx` | integration | 11 | 11 passed | 129.279 | — |
| `__tests__/answer-refusal-over-shown.integration.test.tsx` | integration | 5 | 5 passed | 87.539 | — |
| `__tests__/answer-refusal.integration.test.tsx` | integration | 7 | 7 passed | 98.007 | — |
| `__tests__/answer-remove-current-booked.integration.test.tsx` | integration | 1 | 1 passed | 26.986 | — |
| `__tests__/answer-remove-current.integration.test.tsx` | integration | 4 | 4 passed | 70.365 | — |
| `__tests__/answer-row-teller.unit.test.ts` | unit | 4 | 4 passed | 0.047 | 0.097 |
| `__tests__/answer-scene-kept-meal.integration.test.tsx` | integration | 4 | 4 passed | 75.189 | — |
| `__tests__/answer-scene-kept-seat.integration.test.tsx` | integration | 1 | 1 passed | 22.159 | — |
| `__tests__/answer-seat-left-out.integration.test.tsx` | integration | 2 | 2 passed | 32.321 | — |
| `__tests__/answer-seat-together.integration.test.tsx` | integration | 5 | 5 passed | 115.902 | — |
| `__tests__/answer-send-sheet-one-move.integration.test.tsx` | integration | 4 | 4 passed | 60.385 | — |
| `__tests__/answer-sent-height.unit.test.tsx` | unit | 1 | 1 passed | 0.082 | 0.076 |
| `__tests__/answer-sentence-slot.integration.test.tsx` | integration | 6 | 6 passed | 109.259 | — |
| `__tests__/answer-set-quest-meal-dock.integration.test.tsx` | integration | 8 | 8 passed | 121.103 | — |
| `__tests__/answer-sheet-drag.integration.test.tsx` | integration | 19 | 19 passed | 283.164 | — |
| `__tests__/answer-sheet-high-steps.integration.test.tsx` | integration | 1 | 1 passed | 30.063 | — |
| `__tests__/answer-sheet-high.integration.test.tsx` | integration | 1 | 1 passed | 19.069 | — |
| `__tests__/answer-sheet-list-room.integration.test.tsx` | integration | 2 | 2 passed | 30.091 | — |
| `__tests__/answer-sheet-replies.integration.test.tsx` | integration | 11 | 11 passed | 129.487 | — |
| `__tests__/answer-sheet-steady.integration.test.tsx` | integration | 3 | 3 passed | 70.022 | — |
| `__tests__/answer-skipped-classes.integration.test.tsx` | integration | 5 | 5 passed | 69.900 | — |
| `__tests__/answer-spoken-choice.integration.test.tsx` | integration | 5 | 5 passed | 102.050 | — |
| `__tests__/answer-step-top-card.integration.test.tsx` | integration | 4 | 4 passed | 90.627 | — |
| `__tests__/answer-steps-context.integration.test.tsx` | integration | 1 | 1 passed | 21.188 | — |
| `__tests__/answer-steps-gold.integration.test.tsx` | integration | 3 | 3 passed | 65.885 | — |
| `__tests__/answer-steps-icons.integration.test.tsx` | integration | 4 | 4 passed | 75.973 | — |
| `__tests__/answer-steps-live.integration.test.tsx` | integration | 5 | 5 passed | 116.606 | — |
| `__tests__/answer-steps-new-conversation.integration.test.tsx` | integration | 5 | 5 passed | 140.030 | — |
| `__tests__/answer-steps-own-answers.integration.test.tsx` | integration | 8 | 8 passed | 193.722 | — |
| `__tests__/answer-steps-press.integration.test.tsx` | integration | 5 | 5 passed | 91.919 | — |
| `__tests__/answer-steps-study-lunch.integration.test.tsx` | integration | 3 | 3 passed | 85.993 | — |
| `__tests__/answer-steps-withdrawn.integration.test.tsx` | integration | 3 | 3 passed | 81.159 | — |
| `__tests__/answer-study-area.integration.test.tsx` | integration | 9 | 9 passed | 115.051 | — |
| `__tests__/answer-study-group-book.integration.test.tsx` | integration | 7 | 7 passed | 122.037 | — |
| `__tests__/answer-study-group-reopen.integration.test.tsx` | integration | 6 | 6 passed | 75.231 | — |
| `__tests__/answer-study-group-request.integration.test.tsx` | integration | 13 | 13 passed | 196.232 | — |
| `__tests__/answer-study-group-step.integration.test.tsx` | integration | 1 | 1 passed | 17.574 | — |
| `__tests__/answer-study-group.integration.test.tsx` | integration | 9 | 9 passed | 124.297 | — |
| `__tests__/answer-study-list.unit.test.tsx` | unit | 10 | 10 passed | 1.193 | 0.680 |
| `__tests__/answer-study-schedule-mock.integration.test.tsx` | integration | 1 | 1 passed | 19.729 | — |
| `__tests__/answer-study-seat.integration.test.tsx` | integration | 4 | 4 passed | 81.699 | — |
| `__tests__/answer-study-view.unit.test.tsx` | unit | 5 | 5 passed | 1.583 | 1.025 |
| `__tests__/answer-tags-at-rest.unit.test.tsx` | unit | 7 | 7 passed | 1.128 | 0.766 |
| `__tests__/answer-taken-alone.integration.test.tsx` | integration | 13 | 13 passed | 264.745 | — |
| `__tests__/answer-time-bar-ends.integration.test.tsx` | integration | 4 | 4 passed | 59.955 | — |
| `__tests__/answer-time-bar-height.integration.test.tsx` | integration | 1 | 1 passed | 20.320 | — |
| `__tests__/answer-time-bar.integration.test.tsx` | integration | 14 | 14 passed | 179.933 | — |
| `__tests__/answer-top-stops.integration.test.tsx` | integration | 11 | 11 passed | 259.779 | — |
| `__tests__/answer-undo-keeps-outcome.integration.test.tsx` | integration | 1 | 1 passed | 27.001 | — |
| `__tests__/answer-unmet-plans.integration.test.tsx` | integration | 5 | 5 passed | 69.805 | — |
| `__tests__/answer-unseen-and-undo.integration.test.tsx` | integration | 4 | 4 passed | 82.332 | — |
| `__tests__/answer-walks.integration.test.tsx` | integration | 9 | 9 passed | 117.705 | — |
| `__tests__/answer-words-every-kind.unit.test.ts` | unit | 12 | 12 passed | 0.535 | 1.157 |
| `__tests__/answer-words-only-map.integration.test.tsx` | integration | 1 | 1 passed | 15.656 | — |
| `__tests__/answer-words-rest.unit.test.ts` | unit | 11 | 11 passed | 1.158 | 1.709 |
| `__tests__/api/answers-events.unit.test.ts` | unit | 9 | 9 passed | 0.519 | 0.584 |
| `__tests__/api/answers-interests.unit.test.ts` | unit | 35 | 35 passed | 0.711 | 0.699 |
| `__tests__/api/answers-invitation-card.unit.test.ts` | unit | 72 | 72 passed | 0.652 | 0.576 |
| `__tests__/api/answers-late.unit.test.ts` | unit | 4 | 4 passed | 0.812 | 1.137 |
| `__tests__/api/answers-meet.unit.test.ts` | unit | 9 | 9 passed | 1.314 | 0.606 |
| `__tests__/api/answers-new-quest.unit.test.ts` | unit | 12 | 12 passed | 0.489 | 0.625 |
| `__tests__/api/answers-notifications.unit.test.ts` | unit | 26 | 26 passed | 0.146 | 0.158 |
| `__tests__/api/answers-parties-and-places.unit.test.ts` | unit | 160 | 160 passed | 0.084 | 0.070 |
| `__tests__/api/answers-plan-quest.unit.test.ts` | unit | 14 | 14 passed | 0.857 | 0.906 |
| `__tests__/api/answers-plan.unit.test.ts` | unit | 260 | 260 passed | 0.756 | 0.590 |
| `__tests__/api/answers-quests.unit.test.ts` | unit | 161 | 161 passed | 0.091 | 0.066 |
| `__tests__/api/answers-recruiting.unit.test.ts` | unit | 9 | 9 passed | 0.851 | 0.610 |
| `__tests__/api/answers-users.unit.test.ts` | unit | 164 | 164 passed | 0.073 | 0.057 |
| `__tests__/api/client.integration.test.ts` | integration | 14 | 14 passed | 1.633 | — |
| `__tests__/api/day-kept.unit.test.ts` | unit | 7 | 7 passed | 0.695 | 0.627 |
| `__tests__/api/day-lookup.unit.test.ts` | unit | 7 | 7 passed | 0.731 | 0.426 |
| `__tests__/api/errors.unit.test.ts` | unit | 2 | 2 passed | 0.052 | 0.121 |
| `__tests__/api/event-own-times.unit.test.ts` | unit | 5 | 5 passed | 1.024 | 0.861 |
| `__tests__/api/fact-lookup.unit.test.ts` | unit | 5 | 5 passed | 0.789 | 0.796 |
| `__tests__/api/http-renewal.unit.test.ts` | unit | 8 | 8 passed | 0.764 | 0.658 |
| `__tests__/api/http-timeout.unit.test.ts` | unit | 1 | 1 passed | 0.695 | 0.545 |
| `__tests__/api/http-usage.unit.test.ts` | unit | 7 | 7 passed | 0.454 | 0.585 |
| `__tests__/api/meal-answers.unit.test.ts` | unit | 4 | 4 passed | 0.779 | 0.449 |
| `__tests__/api/meal-kind.unit.test.ts` | unit | 6 | 6 passed | 0.566 | 0.544 |
| `__tests__/api/meal-plan-menu.unit.test.ts` | unit | 15 | 15 passed | 0.850 | 0.802 |
| `__tests__/api/meal-set.unit.test.ts` | unit | 7 | 7 passed | 0.682 | 0.542 |
| `__tests__/api/menu-answer-checks.unit.test.ts` | unit | 2 | 2 passed | 2.738 | 1.102 |
| `__tests__/api/menu-lookup-facts.unit.test.ts` | unit | 6 | 6 passed | 1.144 | 0.595 |
| `__tests__/api/missing-input-replies.integration.test.ts` | integration | 6 | 6 passed | 3.019 | — |
| `__tests__/api/missing-inputs.unit.test.ts` | unit | 14 | 14 passed | 0.665 | 0.539 |
| `__tests__/api/mock-assistant.integration.test.ts` | integration | 35 | 35 passed | 1.485 | — |
| `__tests__/api/mock-interests.integration.test.ts` | integration | 6 | 6 passed | 0.572 | — |
| `__tests__/api/mock-invitation-card.integration.test.ts` | integration | 2 | 2 passed | 0.927 | — |
| `__tests__/api/mock-late.integration.test.ts` | integration | 1 | 1 passed | 0.950 | — |
| `__tests__/api/mock-me.integration.test.ts` | integration | 6 | 6 passed | 0.854 | — |
| `__tests__/api/mock-meal-set.unit.test.ts` | unit | 4 | 4 passed | 1.200 | 0.525 |
| `__tests__/api/mock-out-of-reach.unit.test.ts` | unit | 4 | 4 passed | 0.710 | 0.828 |
| `__tests__/api/mock-plan-quest-alone.integration.test.ts` | integration | 3 | 3 passed | 0.597 | — |
| `__tests__/api/mock-plan-quest.integration.test.ts` | integration | 4 | 4 passed | 3.434 | — |
| `__tests__/api/mock-private-zones.integration.test.ts` | integration | 10 | 10 passed | 1.325 | — |
| `__tests__/api/mock-recalculation-meet.unit.test.ts` | unit | 4 | 4 passed | 0.637 | 1.245 |
| `__tests__/api/mock-recalculation.unit.test.ts` | unit | 11 | 11 passed | 0.886 | 0.648 |
| `__tests__/api/mock-row-four.unit.test.ts` | unit | 5 | 5 passed | 0.979 | 0.699 |
| `__tests__/api/mock-study-plan.unit.test.ts` | unit | 7 | 7 passed | 1.371 | 1.293 |
| `__tests__/api/plan-set-related.unit.test.ts` | unit | 9 | 9 passed | 0.719 | 0.710 |
| `__tests__/api/private-zone-outline.unit.test.ts` | unit | 8 | 8 passed | 0.045 | 0.056 |
| `__tests__/api/quest-parts.integration.test.ts` | integration | 8 | 8 passed | 1.204 | — |
| `__tests__/api/recruiting-steps.unit.test.ts` | unit | 7 | 7 passed | 0.738 | 1.078 |
| `__tests__/api/refusal-replies.integration.test.ts` | integration | 20 | 20 passed | 1.100 | — |
| `__tests__/api/refusals.unit.test.ts` | unit | 31 | 31 passed | 0.711 | 0.829 |
| `__tests__/api/reply-answers.integration.test.ts` | integration | 4 | 4 passed | 2.193 | — |
| `__tests__/api/reply-guide.integration.test.ts` | integration | 3 | 3 passed | 1.311 | — |
| `__tests__/api/reply-offers.integration.test.ts` | integration | 6 | 6 passed | 0.971 | — |
| `__tests__/api/reply-step-kinds.unit.test.ts` | unit | 9 | 9 passed | 0.925 | 0.483 |
| `__tests__/api/reply-steps.integration.test.ts` | integration | 4 | 4 passed | 0.752 | — |
| `__tests__/api/restaurant-card-hours.integration.test.ts` | integration | 4 | 4 passed | 0.787 | — |
| `__tests__/api/room-parts.integration.test.ts` | integration | 2 | 2 passed | 0.904 | — |
| `__tests__/api/server-assistant.integration.test.ts` | integration | 13 | 13 passed | 1.184 | — |
| `__tests__/api/server-features.integration.test.ts` | integration | 14 | 14 passed | 1.268 | — |
| `__tests__/api/server-friends.integration.test.ts` | integration | 21 | 21 passed | 1.207 | — |
| `__tests__/api/server-invitation-card.integration.test.ts` | integration | 3 | 3 passed | 0.605 | — |
| `__tests__/api/server-late.integration.test.ts` | integration | 3 | 3 passed | 0.757 | — |
| `__tests__/api/server-me.integration.test.ts` | integration | 13 | 13 passed | 2.237 | — |
| `__tests__/api/server-plan-quest.integration.test.ts` | integration | 7 | 7 passed | 0.692 | — |
| `__tests__/api/server-session.integration.test.ts` | integration | 13 | 13 passed | 1.471 | — |
| `__tests__/api/server-tutorial.integration.test.ts` | integration | 13 | 13 passed | 1.165 | — |
| `__tests__/api/sign-in.integration.test.ts` | integration | 17 | 17 passed | 2.065 | — |
| `__tests__/api/skipped-classes.unit.test.ts` | unit | 7 | 7 passed | 0.619 | 0.854 |
| `__tests__/api/study-book-card.unit.test.ts` | unit | 3 | 3 passed | 1.238 | 0.455 |
| `__tests__/api/study-lookups.unit.test.ts` | unit | 6 | 6 passed | 0.551 | 0.738 |
| `__tests__/api/tap-lookups.unit.test.ts` | unit | 26 | 26 passed | 1.129 | 0.841 |
| `__tests__/api/tutorial-guide-answers.unit.test.ts` | unit | 3 | 3 passed | 0.572 | 0.642 |
| `__tests__/api/tutorial-lookup.unit.test.ts` | unit | 1 | 1 passed | 3.580 | 0.688 |
| `__tests__/api/unmet-plan-replies.integration.test.ts` | integration | 6 | 6 passed | 2.354 | — |
| `__tests__/api/way-lookups.unit.test.ts` | unit | 15 | 15 passed | 0.583 | 0.503 |
| `__tests__/app-version.unit.test.ts` | unit | 30 | 30 passed | 0.048 | 0.125 |
| `__tests__/asked-guide-resume.unit.test.tsx` | unit | 2 | 2 passed | 0.962 | 0.799 |
| `__tests__/asking-halo.unit.test.tsx` | unit | 7 | 7 passed | 1.193 | 0.981 |
| `__tests__/asking-mark.unit.test.tsx` | unit | 15 | 15 passed | 1.473 | 0.672 |
| `__tests__/auth/google-sign-in.integration.test.ts` | integration | 23 | 23 passed | 1.289 | — |
| `__tests__/auth/google.unit.test.ts` | unit | 10 | 10 passed | 0.165 | 0.076 |
| `__tests__/auth/id-token.unit.test.ts` | unit | 18 | 18 passed | 0.117 | 0.067 |
| `__tests__/auth/server-sign-in.integration.test.ts` | integration | 13 | 13 passed | 0.893 | — |
| `__tests__/background-sharing.integration.test.ts` | integration | 16 | 16 passed | 0.981 | — |
| `__tests__/band-edge-slide.unit.test.ts` | unit | 4 | 4 passed | 0.312 | 0.394 |
| `__tests__/band-move.unit.test.ts` | unit | 35 | 35 passed | 0.897 | 0.484 |
| `__tests__/building-card-buttons.integration.test.tsx` | integration | 9 | 9 passed | 107.641 | — |
| `__tests__/building-card.integration.test.tsx` | integration | 6 | 6 passed | 46.358 | — |
| `__tests__/building-press.integration.test.tsx` | integration | 15 | 15 passed | 120.336 | — |
| `__tests__/card-caps-high.unit.test.ts` | unit | 4 | 4 passed | 1.473 | 0.727 |
| `__tests__/card-context-chip.integration.test.tsx` | integration | 10 | 10 passed | 148.550 | — |
| `__tests__/card-drag.unit.test.ts` | unit | 6 | 6 passed | 0.162 | 1.132 |
| `__tests__/card-facts-one-weight.unit.test.tsx` | unit | 7 | 7 passed | 0.270 | 0.410 |
| `__tests__/card-follows-input.integration.test.tsx` | integration | 2 | 2 passed | 29.063 | — |
| `__tests__/card-frame-height.unit.test.tsx` | unit | 1 | 1 passed | 0.703 | 1.076 |
| `__tests__/card-head.unit.test.tsx` | unit | 8 | 8 passed | 1.354 | 0.713 |
| `__tests__/card-levels.unit.test.ts` | unit | 24 | 24 passed | 0.061 | 0.052 |
| `__tests__/card-login-and-waiting.unit.test.tsx` | unit | 2 | 2 passed | 1.094 | 1.533 |
| `__tests__/card-route-line.unit.test.tsx` | unit | 10 | 10 passed | 1.047 | 1.193 |
| `__tests__/card-run-landed.unit.test.ts` | unit | 2 | 2 passed | 0.162 | 0.255 |
| `__tests__/card-two-cells.unit.test.tsx` | unit | 6 | 6 passed | 0.900 | 1.562 |
| `__tests__/catalogue.integration.test.tsx` | integration | 3 | 3 passed | 3.295 | — |
| `__tests__/chat-markdown.unit.test.ts` | unit | 10 | 10 passed | 0.334 | 0.302 |
| `__tests__/condition-chips.unit.test.tsx` | unit | 20 | 20 passed | 2.289 | 1.847 |
| `__tests__/consent-account.integration.test.tsx` | integration | 16 | 16 passed | 60.999 | — |
| `__tests__/consent-carried-over.integration.test.tsx` | integration | 3 | 3 passed | 20.557 | — |
| `__tests__/consent-usage-mock.integration.test.tsx` | integration | 6 | 6 passed | 19.731 | — |
| `__tests__/consent.integration.test.tsx` | integration | 19 | 19 passed | 10.584 | — |
| `__tests__/controls-follow-lowered.unit.test.tsx` | unit | 2 | 2 passed | 0.779 | 1.606 |
| `__tests__/day-calendar.unit.test.tsx` | unit | 14 | 14 passed | 9.421 | 3.985 |
| `__tests__/day-strip-chosen.unit.test.tsx` | unit | 2 | 2 passed | 0.444 | 0.369 |
| `__tests__/design-system/app-bar.unit.test.tsx` | unit | 5 | 5 passed | 0.494 | 0.424 |
| `__tests__/design-system/avatar.unit.test.tsx` | unit | 3 | 3 passed | 0.103 | 0.298 |
| `__tests__/design-system/badge.unit.test.tsx` | unit | 1 | 1 passed | 0.126 | 0.104 |
| `__tests__/design-system/bottom-nav.unit.test.tsx` | unit | 11 | 11 passed | 0.508 | 0.493 |
| `__tests__/design-system/bottom-sheet-pull-body.unit.test.tsx` | unit | 13 | 13 passed | 0.727 | 0.352 |
| `__tests__/design-system/bottom-sheet-swipe.unit.test.tsx` | unit | 8 | 8 passed | 0.813 | 0.893 |
| `__tests__/design-system/bottom-sheet.unit.test.tsx` | unit | 5 | 5 passed | 0.732 | 0.636 |
| `__tests__/design-system/button-row.unit.test.tsx` | unit | 19 | 19 passed | 1.305 | 0.803 |
| `__tests__/design-system/button.unit.test.tsx` | unit | 5 | 5 passed | 0.433 | 0.419 |
| `__tests__/design-system/candidate-label-line.unit.test.tsx` | unit | 1 | 1 passed | 0.129 | 0.103 |
| `__tests__/design-system/chat-input.unit.test.tsx` | unit | 4 | 4 passed | 0.513 | 0.488 |
| `__tests__/design-system/chip-row.unit.test.tsx` | unit | 10 | 10 passed | 1.030 | 0.433 |
| `__tests__/design-system/chip.unit.test.tsx` | unit | 4 | 4 passed | 0.669 | 0.519 |
| `__tests__/design-system/choice-grid-person.unit.test.tsx` | unit | 6 | 6 passed | 0.838 | 0.712 |
| `__tests__/design-system/choice-grid.unit.test.tsx` | unit | 17 | 17 passed | 1.015 | 0.433 |
| `__tests__/design-system/dialog.unit.test.tsx` | unit | 7 | 7 passed | 0.422 | 0.450 |
| `__tests__/design-system/event-card.unit.test.tsx` | unit | 2 | 2 passed | 0.130 | 0.107 |
| `__tests__/design-system/footer-floor.unit.test.tsx` | unit | 10 | 10 passed | 0.167 | 0.166 |
| `__tests__/design-system/full-screen-panel.unit.test.tsx` | unit | 12 | 12 passed | 0.451 | 0.300 |
| `__tests__/design-system/glass.unit.test.tsx` | unit | 8 | 8 passed | 0.203 | 0.130 |
| `__tests__/design-system/icon.unit.test.tsx` | unit | 5 | 5 passed | 0.269 | 0.139 |
| `__tests__/design-system/info-line.unit.test.tsx` | unit | 2 | 2 passed | 0.358 | 0.410 |
| `__tests__/design-system/label-opens-kept.unit.test.tsx` | unit | 3 | 3 passed | 0.150 | 0.288 |
| `__tests__/design-system/list-row.unit.test.tsx` | unit | 7 | 7 passed | 0.351 | 0.287 |
| `__tests__/design-system/map-answer-box.unit.test.ts` | unit | 13 | 13 passed | 0.247 | 0.241 |
| `__tests__/design-system/map-answer-coral.unit.test.tsx` | unit | 6 | 6 passed | 0.478 | 0.950 |
| `__tests__/design-system/map-answer-lookup.unit.test.tsx` | unit | 5 | 5 passed | 0.441 | 0.486 |
| `__tests__/design-system/map-answer-marks.unit.test.tsx` | unit | 18 | 18 passed | 0.603 | 0.354 |
| `__tests__/design-system/map-answer-meal-rim.unit.test.tsx` | unit | 9 | 9 passed | 2.383 | 0.609 |
| `__tests__/design-system/map-answer-study.unit.test.tsx` | unit | 6 | 6 passed | 0.578 | 0.473 |
| `__tests__/design-system/map-answer.unit.test.tsx` | unit | 32 | 32 passed | 1.001 | 10.580 |
| `__tests__/design-system/map-mark.unit.test.tsx` | unit | 18 | 18 passed | 0.488 | 0.349 |
| `__tests__/design-system/map-person.unit.test.tsx` | unit | 13 | 13 passed | 0.490 | 0.358 |
| `__tests__/design-system/map-pin.unit.test.tsx` | unit | 7 | 7 passed | 0.215 | 0.188 |
| `__tests__/design-system/map-tag.unit.test.tsx` | unit | 31 | 31 passed | 0.666 | 0.752 |
| `__tests__/design-system/round-glyph.unit.test.tsx` | unit | 8 | 8 passed | 0.395 | 0.380 |
| `__tests__/design-system/round-number.unit.test.tsx` | unit | 6 | 6 passed | 1.084 | 0.561 |
| `__tests__/design-system/scaled-text.unit.test.tsx` | unit | 10 | 10 passed | 0.085 | 0.185 |
| `__tests__/design-system/search-field.unit.test.tsx` | unit | 3 | 3 passed | 0.307 | 0.346 |
| `__tests__/design-system/segmented-tabs.unit.test.tsx` | unit | 3 | 3 passed | 0.213 | 0.217 |
| `__tests__/design-system/sheet-ground.unit.test.tsx` | unit | 3 | 3 passed | 0.691 | 0.660 |
| `__tests__/design-system/sheet-scroll.unit.test.tsx` | unit | 2 | 2 passed | 0.104 | 0.115 |
| `__tests__/design-system/side-panel.unit.test.tsx` | unit | 3 | 3 passed | 0.594 | 0.481 |
| `__tests__/design-system/states.unit.test.tsx` | unit | 5 | 5 passed | 0.472 | 0.410 |
| `__tests__/design-system/switch.unit.test.tsx` | unit | 2 | 2 passed | 0.126 | 0.110 |
| `__tests__/design-system/text-entry-overlay.unit.test.tsx` | unit | 2 | 2 passed | 0.643 | 0.277 |
| `__tests__/design-system/text-entry.unit.test.tsx` | unit | 3 | 3 passed | 0.660 | 0.539 |
| `__tests__/design-system/text-field.unit.test.tsx` | unit | 3 | 3 passed | 0.152 | 1.406 |
| `__tests__/design-system/toast.unit.test.tsx` | unit | 17 | 17 passed | 2.636 | 0.365 |
| `__tests__/design-system/trailing-centred.unit.test.tsx` | unit | 3 | 3 passed | 0.558 | 0.871 |
| `__tests__/design-system/waiting-dots.unit.test.tsx` | unit | 3 | 3 passed | 0.245 | 0.267 |
| `__tests__/dining-layer.integration.test.tsx` | integration | 10 | 8 passed, **2 failed** | 115.072 | — |
| `__tests__/empty-states-and-links.integration.test.tsx` | integration | 4 | 4 passed | 55.879 | — |
| `__tests__/event-description-lines.unit.test.ts` | unit | 5 | 5 passed | 0.070 | 0.068 |
| `__tests__/event-detail-sheet.integration.test.tsx` | integration | 6 | 6 passed | 69.081 | — |
| `__tests__/event-favorites.integration.test.tsx` | integration | 9 | 9 passed | 101.522 | — |
| `__tests__/event-quest-alone.integration.test.tsx` | integration | 1 | 1 passed | 13.456 | — |
| `__tests__/events-party-form.integration.test.tsx` | integration | 12 | 12 passed | 178.185 | — |
| `__tests__/events-recruiting.integration.test.tsx` | integration | 20 | 19 passed, **1 failed** | 308.402 | — |
| `__tests__/events-sheet-back.integration.test.tsx` | integration | 4 | 4 passed | 76.556 | — |
| `__tests__/events-sheet-room.integration.test.tsx` | integration | 3 | 3 passed | 39.288 | — |
| `__tests__/events-starred.integration.test.tsx` | integration | 4 | 4 passed | 51.243 | — |
| `__tests__/events-tab.integration.test.tsx` | integration | 18 | 18 passed | 226.596 | — |
| `__tests__/features/answer-band-rules.unit.test.ts` | unit | 5 | 5 passed | 0.040 | 0.197 |
| `__tests__/features/answer-camera.unit.test.ts` | unit | 16 | 16 passed | 0.798 | 0.585 |
| `__tests__/features/answer-candidate-capsule.unit.test.ts` | unit | 14 | 14 passed | 1.320 | 0.787 |
| `__tests__/features/answer-candidate-tags.unit.test.ts` | unit | 11 | 11 passed | 0.898 | 0.467 |
| `__tests__/features/answer-capsule-clock.unit.test.tsx` | unit | 4 | 4 passed | 0.663 | 1.212 |
| `__tests__/features/answer-frame.unit.test.ts` | unit | 7 | 7 passed | 1.306 | 0.668 |
| `__tests__/features/answer-group-framing.unit.test.ts` | unit | 3 | 3 passed | 1.252 | 1.428 |
| `__tests__/features/answer-label-edges.unit.test.ts` | unit | 14 | 14 passed | 0.975 | 0.643 |
| `__tests__/features/answer-label-number-only.unit.test.ts` | unit | 2 | 2 passed | 0.387 | 0.577 |
| `__tests__/features/answer-labels-font-scale.unit.test.ts` | unit | 12 | 12 passed | 0.900 | 0.587 |
| `__tests__/features/answer-labels.unit.test.ts` | unit | 17 | 17 passed | 1.501 | 13.885 |
| `__tests__/features/answer-marks-boundaries.unit.test.ts` | unit | 23 | 23 passed | 2.280 | 0.536 |
| `__tests__/features/answer-marks-faces.unit.test.ts` | unit | 10 | 10 passed | 1.573 | 1.382 |
| `__tests__/features/answer-marks-invited.unit.test.ts` | unit | 7 | 7 passed | 0.963 | 0.615 |
| `__tests__/features/answer-marks-kept.unit.test.ts` | unit | 10 | 10 passed | 0.861 | 0.950 |
| `__tests__/features/answer-marks-lookup.unit.test.ts` | unit | 19 | 19 passed | 0.754 | 0.583 |
| `__tests__/features/answer-marks-scene.unit.test.ts` | unit | 5 | 5 passed | 1.120 | 0.844 |
| `__tests__/features/answer-marks.unit.test.ts` | unit | 19 | 19 passed | 1.463 | 13.862 |
| `__tests__/features/answer-meal-coral-no-menus.unit.test.tsx` | unit | 6 | 6 passed | 1.564 | 0.758 |
| `__tests__/features/answer-meal-coral.unit.test.ts` | unit | 3 | 3 passed | 0.904 | 1.097 |
| `__tests__/features/answer-meal-leg-paths.unit.test.ts` | unit | 4 | 4 passed | 1.312 | 0.655 |
| `__tests__/features/answer-meal-legs.unit.test.ts` | unit | 35 | 35 passed | 1.639 | 1.038 |
| `__tests__/features/answer-meal-route.unit.test.ts` | unit | 13 | 13 passed | 2.812 | 0.719 |
| `__tests__/features/answer-meal-shuttle-leg.unit.test.ts` | unit | 12 | 12 passed | 1.196 | 0.480 |
| `__tests__/features/answer-meal-start.unit.test.ts` | unit | 8 | 8 passed | 0.800 | 0.583 |
| `__tests__/features/answer-minutes-each.unit.test.ts` | unit | 3 | 3 passed | 1.141 | 0.604 |
| `__tests__/features/answer-pick-room.unit.test.ts` | unit | 5 | 5 passed | 1.480 | 0.559 |
| `__tests__/features/answer-rooms.unit.test.ts` | unit | 5 | 5 passed | 1.357 | 0.748 |
| `__tests__/features/answer-route-rule.unit.test.ts` | unit | 4 | 4 passed | 2.409 | 0.749 |
| `__tests__/features/answer-study-pick.unit.test.ts` | unit | 4 | 4 passed | 0.759 | 1.044 |
| `__tests__/features/answer-tone.unit.test.tsx` | unit | 8 | 8 passed | 1.037 | 0.704 |
| `__tests__/features/answer-walks.unit.test.ts` | unit | 13 | 13 passed | 0.053 | 0.050 |
| `__tests__/features/asked-again.unit.test.ts` | unit | 10 | 10 passed | 1.976 | 0.536 |
| `__tests__/features/band-after-midnight.unit.test.ts` | unit | 9 | 9 passed | 0.045 | 0.062 |
| `__tests__/features/band-edges.unit.test.ts` | unit | 11 | 11 passed | 0.053 | 0.063 |
| `__tests__/features/band-hour-marks.unit.test.ts` | unit | 8 | 8 passed | 0.054 | 0.066 |
| `__tests__/features/band-moving-words.unit.test.ts` | unit | 4 | 4 passed | 1.153 | 0.671 |
| `__tests__/features/band-past-midnight.unit.test.ts` | unit | 16 | 16 passed | 0.117 | 0.079 |
| `__tests__/features/band-reach.unit.test.ts` | unit | 7 | 7 passed | 0.054 | 0.067 |
| `__tests__/features/band-words.unit.test.ts` | unit | 7 | 7 passed | 0.041 | 0.060 |
| `__tests__/features/booked-room-place.unit.test.ts` | unit | 6 | 6 passed | 1.549 | 0.719 |
| `__tests__/features/booking-day.unit.test.ts` | unit | 13 | 13 passed | 0.077 | 0.078 |
| `__tests__/features/booking-range.unit.test.ts` | unit | 8 | 8 passed | 0.060 | 0.053 |
| `__tests__/features/card-context.unit.test.ts` | unit | 23 | 23 passed | 0.092 | 0.096 |
| `__tests__/features/card-sent.unit.test.ts` | unit | 4 | 4 passed | 0.414 | 0.305 |
| `__tests__/features/chat-history.unit.test.ts` | unit | 5 | 5 passed | 1.190 | 1.215 |
| `__tests__/features/class-marks.unit.test.ts` | unit | 4 | 4 passed | 1.008 | 0.925 |
| `__tests__/features/conversation-answers.unit.test.ts` | unit | 11 | 11 passed | 0.872 | 0.918 |
| `__tests__/features/day-and-clock.unit.test.ts` | unit | 7 | 7 passed | 0.050 | 0.038 |
| `__tests__/features/day-words.unit.test.ts` | unit | 7 | 7 passed | 0.034 | 0.060 |
| `__tests__/features/dining-adapter.unit.test.ts` | unit | 19 | 19 passed | 0.859 | 0.579 |
| `__tests__/features/event-date.unit.test.ts` | unit | 15 | 15 passed | 0.047 | 0.048 |
| `__tests__/features/events-adapter.unit.test.ts` | unit | 47 | 47 passed | 0.132 | 0.075 |
| `__tests__/features/face-groups.unit.test.tsx` | unit | 10 | 10 passed | 2.671 | 0.718 |
| `__tests__/features/first-run-rules.unit.test.ts` | unit | 11 | 11 passed | 0.038 | 0.044 |
| `__tests__/features/follow-ups.unit.test.ts` | unit | 19 | 19 passed | 0.794 | 0.710 |
| `__tests__/features/friend-profile.unit.test.ts` | unit | 11 | 11 passed | 0.752 | 1.702 |
| `__tests__/features/friends-adapter.unit.test.ts` | unit | 26 | 26 passed | 0.774 | 0.737 |
| `__tests__/features/group-marks.unit.test.ts` | unit | 5 | 5 passed | 0.043 | 0.056 |
| `__tests__/features/group-press-level.unit.test.ts` | unit | 7 | 7 passed | 1.286 | 1.881 |
| `__tests__/features/hand-time-overlap.unit.test.ts` | unit | 13 | 13 passed | 0.040 | 0.045 |
| `__tests__/features/held-alone.unit.test.ts` | unit | 5 | 5 passed | 0.891 | 1.844 |
| `__tests__/features/interest-mark-cards.unit.test.ts` | unit | 19 | 19 passed | 0.807 | 0.467 |
| `__tests__/features/interest-marks-pending.unit.test.tsx` | unit | 1 | 1 passed | 1.112 | 0.713 |
| `__tests__/features/interest-marks.unit.test.ts` | unit | 15 | 15 passed | 0.947 | 0.552 |
| `__tests__/features/interests-adapter.unit.test.ts` | unit | 6 | 6 passed | 0.048 | 0.047 |
| `__tests__/features/invited-friends.unit.test.ts` | unit | 12 | 12 passed | 0.152 | 0.088 |
| `__tests__/features/invited-words.unit.test.ts` | unit | 4 | 4 passed | 0.037 | 0.051 |
| `__tests__/features/kept-answers.unit.test.ts` | unit | 10 | 10 passed | 1.219 | 0.516 |
| `__tests__/features/kept-quest-step.unit.test.ts` | unit | 4 | 4 passed | 0.104 | 0.092 |
| `__tests__/features/left-out-classes.unit.test.ts` | unit | 5 | 5 passed | 0.067 | 0.062 |
| `__tests__/features/listed-answer-marks.unit.test.ts` | unit | 6 | 6 passed | 0.779 | 0.566 |
| `__tests__/features/made-quests.unit.test.ts` | unit | 13 | 13 passed | 0.064 | 0.107 |
| `__tests__/features/main-controls-data.integration.test.tsx` | integration | 3 | 3 passed | 1.104 | — |
| `__tests__/features/map-adapter-people.unit.test.ts` | unit | 14 | 14 passed | 1.676 | 0.683 |
| `__tests__/features/map-adapter-places.unit.test.ts` | unit | 11 | 11 passed | 1.534 | 0.442 |
| `__tests__/features/map-event-pins.unit.test.ts` | unit | 4 | 4 passed | 0.116 | 0.091 |
| `__tests__/features/mark-group-looks.unit.test.tsx` | unit | 7 | 7 passed | 0.670 | 1.140 |
| `__tests__/features/mark-groups.unit.test.ts` | unit | 15 | 15 passed | 0.064 | 0.052 |
| `__tests__/features/matches-friend.unit.test.ts` | unit | 8 | 8 passed | 0.090 | 0.123 |
| `__tests__/features/matches-words.unit.test.ts` | unit | 25 | 25 passed | 0.044 | 0.060 |
| `__tests__/features/meal-kinds.unit.test.ts` | unit | 7 | 7 passed | 0.093 | 0.090 |
| `__tests__/features/meal-menus.unit.test.ts` | unit | 6 | 6 passed | 0.698 | 0.623 |
| `__tests__/features/meal-next-run-into.unit.test.ts` | unit | 3 | 3 passed | 0.086 | 0.088 |
| `__tests__/features/meal-offered.unit.test.ts` | unit | 4 | 4 passed | 0.765 | 0.493 |
| `__tests__/features/meal-pick-label.unit.test.ts` | unit | 6 | 6 passed | 1.543 | 0.658 |
| `__tests__/features/meal-price.unit.test.ts` | unit | 16 | 16 passed | 3.081 | 0.451 |
| `__tests__/features/mine-card-line.unit.test.ts` | unit | 3 | 3 passed | 0.073 | 0.101 |
| `__tests__/features/mine-ended-today.unit.test.ts` | unit | 1 | 1 passed | 0.053 | 0.057 |
| `__tests__/features/next-quest.unit.test.ts` | unit | 3 | 3 passed | 0.080 | 0.071 |
| `__tests__/features/notifications-adapter.unit.test.ts` | unit | 24 | 24 passed | 1.210 | 1.023 |
| `__tests__/features/notifications-count.unit.test.ts` | unit | 1 | 1 passed | 0.533 | 1.191 |
| `__tests__/features/notifications-days.unit.test.ts` | unit | 8 | 8 passed | 0.699 | 1.081 |
| `__tests__/features/notifications-interest.unit.test.ts` | unit | 2 | 2 passed | 0.714 | 0.617 |
| `__tests__/features/notifications-leave-by.unit.test.ts` | unit | 6 | 6 passed | 0.974 | 1.552 |
| `__tests__/features/notifications-members.unit.test.ts` | unit | 4 | 4 passed | 1.051 | 1.833 |
| `__tests__/features/one-far-size.unit.test.tsx` | unit | 11 | 11 passed | 2.238 | 1.107 |
| `__tests__/features/own-party.unit.test.ts` | unit | 5 | 5 passed | 0.080 | 0.079 |
| `__tests__/features/parties-adapter.unit.test.ts` | unit | 10 | 10 passed | 0.147 | 0.151 |
| `__tests__/features/party-finding.unit.test.ts` | unit | 3 | 3 passed | 0.334 | 0.267 |
| `__tests__/features/party-form-steps.unit.test.ts` | unit | 4 | 4 passed | 0.087 | 0.101 |
| `__tests__/features/party-making-steps.unit.test.ts` | unit | 5 | 5 passed | 0.094 | 0.117 |
| `__tests__/features/party-retry.unit.test.ts` | unit | 8 | 8 passed | 0.065 | 0.065 |
| `__tests__/features/party-scene-own-day.unit.test.ts` | unit | 5 | 5 passed | 0.054 | 0.112 |
| `__tests__/features/party-scene.unit.test.ts` | unit | 14 | 14 passed | 0.044 | 0.062 |
| `__tests__/features/party-step-end.unit.test.ts` | unit | 14 | 14 passed | 0.159 | 0.078 |
| `__tests__/features/people-picking-where-from.unit.test.ts` | unit | 4 | 4 passed | 0.214 | 0.081 |
| `__tests__/features/people-picking.unit.test.ts` | unit | 21 | 21 passed | 0.070 | 0.512 |
| `__tests__/features/place-at-steady.unit.test.tsx` | unit | 2 | 2 passed | 1.095 | 0.635 |
| `__tests__/features/place-groups.unit.test.ts` | unit | 10 | 10 passed | 0.136 | 0.070 |
| `__tests__/features/place-search.unit.test.ts` | unit | 11 | 11 passed | 1.143 | 0.734 |
| `__tests__/features/place-tabs.unit.test.ts` | unit | 11 | 11 passed | 0.863 | 0.498 |
| `__tests__/features/plan-input-meet.unit.test.ts` | unit | 11 | 11 passed | 1.027 | 0.526 |
| `__tests__/features/plan-input-start.unit.test.ts` | unit | 4 | 4 passed | 1.387 | 0.725 |
| `__tests__/features/plan-input.unit.test.ts` | unit | 13 | 13 passed | 0.047 | 0.046 |
| `__tests__/features/plan-invitation-left.unit.test.tsx` | unit | 4 | 4 passed | 0.623 | 0.770 |
| `__tests__/features/plan-invitation-standings.unit.test.tsx` | unit | 5 | 5 passed | 0.747 | 0.944 |
| `__tests__/features/plan-invitation.unit.test.tsx` | unit | 14 | 14 passed | 0.626 | 1.084 |
| `__tests__/features/plan-steps.unit.test.ts` | unit | 10 | 10 passed | 0.042 | 0.061 |
| `__tests__/features/post-overlap.unit.test.ts` | unit | 2 | 2 passed | 0.322 | 0.320 |
| `__tests__/features/pressed-place-mark.unit.test.ts` | unit | 4 | 4 passed | 1.271 | 0.867 |
| `__tests__/features/private-zone-lines.unit.test.ts` | unit | 5 | 5 passed | 0.530 | 0.450 |
| `__tests__/features/private-zone-thinning.unit.test.ts` | unit | 4 | 4 passed | 0.053 | 0.052 |
| `__tests__/features/quest-card-lines.unit.test.ts` | unit | 9 | 9 passed | 2.514 | 0.717 |
| `__tests__/features/quest-one-day.unit.test.ts` | unit | 12 | 12 passed | 0.127 | 0.078 |
| `__tests__/features/quest-rows.unit.test.ts` | unit | 17 | 17 passed | 0.091 | 0.265 |
| `__tests__/features/recalculated-words.unit.test.ts` | unit | 14 | 14 passed | 1.068 | 0.453 |
| `__tests__/features/red-follows.unit.test.ts` | unit | 3 | 3 passed | 0.290 | 0.376 |
| `__tests__/features/relaxed-plan.unit.test.ts` | unit | 10 | 10 passed | 0.671 | 0.386 |
| `__tests__/features/room-adapter-activation.unit.test.ts` | unit | 11 | 11 passed | 0.054 | 0.059 |
| `__tests__/features/room-adapter.unit.test.ts` | unit | 36 | 36 passed | 0.080 | 0.100 |
| `__tests__/features/room-request-flag.unit.test.ts` | unit | 18 | 18 passed | 0.986 | 0.662 |
| `__tests__/features/route-button-word.unit.test.ts` | unit | 10 | 10 passed | 0.653 | 1.268 |
| `__tests__/features/row-four-inputs.unit.test.ts` | unit | 9 | 9 passed | 3.749 | 0.608 |
| `__tests__/features/scene-bubbles.unit.test.ts` | unit | 9 | 9 passed | 1.341 | 2.566 |
| `__tests__/features/schedules-alone.unit.test.ts` | unit | 7 | 7 passed | 0.715 | 0.735 |
| `__tests__/features/screen-data-failure.integration.test.tsx` | integration | 8 | 8 passed | 1.579 | — |
| `__tests__/features/screen-data.integration.test.tsx` | integration | 11 | 10 passed, **1 failed** | 1.572 | — |
| `__tests__/features/seen-of-me.unit.test.ts` | unit | 7 | 7 passed | 0.047 | 0.070 |
| `__tests__/features/set-quest.unit.test.ts` | unit | 11 | 11 passed | 2.409 | 0.679 |
| `__tests__/features/settings-missing.unit.test.ts` | unit | 3 | 3 passed | 0.869 | 0.973 |
| `__tests__/features/short-name.unit.test.ts` | unit | 4 | 4 passed | 0.038 | 0.050 |
| `__tests__/features/shown-answer-move.unit.test.ts` | unit | 7 | 7 passed | 0.889 | 0.559 |
| `__tests__/features/shown-answer-picking.unit.test.ts` | unit | 5 | 5 passed | 0.875 | 0.464 |
| `__tests__/features/shown-answer-recalculation.unit.test.ts` | unit | 13 | 13 passed | 1.198 | 0.357 |
| `__tests__/features/shown-answer-replies.unit.test.ts` | unit | 6 | 6 passed | 1.515 | 0.764 |
| `__tests__/features/shown-answer-undo.unit.test.ts` | unit | 5 | 5 passed | 1.272 | 0.683 |
| `__tests__/features/shown-answer.unit.test.ts` | unit | 14 | 14 passed | 0.779 | 0.481 |
| `__tests__/features/shuttle-adapter.unit.test.ts` | unit | 23 | 23 passed | 0.809 | 0.591 |
| `__tests__/features/step-choice.unit.test.ts` | unit | 12 | 12 passed | 3.954 | 1.394 |
| `__tests__/features/step-marks.unit.test.ts` | unit | 21 | 21 passed | 1.038 | 0.792 |
| `__tests__/features/steps-context.unit.test.ts` | unit | 5 | 5 passed | 0.724 | 0.621 |
| `__tests__/features/steps-live.unit.test.ts` | unit | 7 | 7 passed | 4.878 | 0.610 |
| `__tests__/features/study-area.unit.test.ts` | unit | 12 | 12 passed | 0.695 | 0.551 |
| `__tests__/features/study-marks.unit.test.tsx` | unit | 7 | 7 passed | 3.453 | 0.722 |
| `__tests__/features/things-flags-over-pins.unit.test.tsx` | unit | 6 | 6 passed | 0.949 | 1.433 |
| `__tests__/features/time-band.unit.test.ts` | unit | 37 | 37 passed | 0.069 | 0.074 |
| `__tests__/features/time-card-kept-span.unit.test.ts` | unit | 16 | 16 passed | 0.863 | 0.290 |
| `__tests__/features/time-range.unit.test.ts` | unit | 21 | 21 passed | 0.059 | 0.069 |
| `__tests__/features/turn-outcome.unit.test.ts` | unit | 11 | 11 passed | 4.738 | 18.831 |
| `__tests__/features/turn.unit.test.ts` | unit | 9 | 9 passed | 0.092 | 0.055 |
| `__tests__/features/tutorial-guide.unit.test.ts` | unit | 5 | 5 passed | 0.067 | 0.111 |
| `__tests__/features/tutorial-rules.unit.test.ts` | unit | 8 | 8 passed | 0.043 | 0.047 |
| `__tests__/features/typing-words.unit.test.ts` | unit | 6 | 6 passed | 0.039 | 0.194 |
| `__tests__/features/walking-route.integration.test.tsx` | integration | 7 | 7 passed | 1.795 | — |
| `__tests__/features/whole-campus-zoom.unit.test.ts` | unit | 3 | 3 passed | 0.836 | 0.780 |
| `__tests__/fit-sheet-first-frame.unit.test.ts` | unit | 3 | 3 passed | 1.082 | 0.876 |
| `__tests__/fixture-copies.unit.test.ts` | unit | 3 | 3 passed | 0.097 | 0.080 |
| `__tests__/frame-card-height.unit.test.tsx` | unit | 2 | 2 passed | 2.195 | 1.111 |
| `__tests__/frame-card-high.unit.test.tsx` | unit | 10 | 10 passed | 1.614 | 0.596 |
| `__tests__/frame-card-laid-once.unit.test.tsx` | unit | 4 | 4 passed | 1.482 | 0.740 |
| `__tests__/frame-card-low-band.unit.test.tsx` | unit | 5 | 5 passed | 0.746 | 1.081 |
| `__tests__/frame-card-opens-in-place.unit.test.tsx` | unit | 2 | 2 passed | 0.835 | 1.086 |
| `__tests__/frame-card-sheet.unit.test.tsx` | unit | 14 | 14 passed | 2.164 | 15.618 |
| `__tests__/frame-card-steady.unit.test.tsx` | unit | 2 | 2 passed | 1.095 | 0.638 |
| `__tests__/friend-card-from-list.integration.test.tsx` | integration | 9 | 9 passed | 109.483 | — |
| `__tests__/friend-card-mention.integration.test.tsx` | integration | 4 | 4 passed | 43.972 | — |
| `__tests__/friend-card-tap-mock.integration.test.tsx` | integration | 1 | 1 passed | 14.737 | — |
| `__tests__/friend-card-tap.integration.test.tsx` | integration | 2 | 2 passed | 22.897 | — |
| `__tests__/friend-moment-faces.unit.test.tsx` | unit | 5 | 5 passed | 0.997 | 0.825 |
| `__tests__/friend-moment-mock.integration.test.tsx` | integration | 2 | 2 passed | 38.746 | — |
| `__tests__/friend-moment.integration.test.tsx` | integration | 6 | 6 passed | 57.539 | — |
| `__tests__/friend-panel-card.integration.test.tsx` | integration | 3 | 3 passed | 36.757 | — |
| `__tests__/friend-panel-requests.integration.test.tsx` | integration | 17 | 17 passed | 123.907 | — |
| `__tests__/friend-panel-sent.integration.test.tsx` | integration | 4 | 4 passed | 32.116 | — |
| `__tests__/friend-panel.integration.test.tsx` | integration | 13 | 13 passed | 106.691 | — |
| `__tests__/friend-profile.integration.test.tsx` | integration | 3 | 3 passed | 34.377 | — |
| `__tests__/friend-requests.integration.test.tsx` | integration | 5 | 5 passed | 47.042 | — |
| `__tests__/friend-seen-card-party.integration.test.tsx` | integration | 4 | 4 passed | 47.469 | — |
| `__tests__/friend-seen-card.integration.test.tsx` | integration | 16 | 16 passed | 197.536 | — |
| `__tests__/friend-sheet-asked.unit.test.ts` | unit | 3 | 3 passed | 3.785 | 0.669 |
| `__tests__/friends-add.integration.test.tsx` | integration | 21 | 21 passed | 163.468 | — |
| `__tests__/friends-list.integration.test.tsx` | integration | 8 | 8 passed | 83.342 | — |
| `__tests__/friends-server.integration.test.tsx` | integration | 19 | 19 passed | 175.394 | — |
| `__tests__/grip-places.unit.test.ts` | unit | 21 | 21 passed | 0.615 | 0.651 |
| `__tests__/guide-camera-back.unit.test.tsx` | unit | 2 | 2 passed | 1.099 | 1.501 |
| `__tests__/guide-facts.unit.test.tsx` | unit | 2 | 2 passed | 0.335 | 0.260 |
| `__tests__/guide-fit-insets.unit.test.ts` | unit | 4 | 4 passed | 1.528 | 0.726 |
| `__tests__/guide-gives-way.unit.test.tsx` | unit | 2 | 2 passed | 0.147 | 0.077 |
| `__tests__/guide-layer-switch.integration.test.tsx` | integration | 5 | 5 passed | 51.744 | — |
| `__tests__/guide-list-scroll.integration.test.tsx` | integration | 2 | 2 passed | 24.220 | — |
| `__tests__/guide-route.unit.test.tsx` | unit | 2 | 2 passed | 0.178 | 0.148 |
| `__tests__/guide-scene-label.unit.test.ts` | unit | 4 | 4 passed | 0.529 | 0.267 |
| `__tests__/guide-scene-marks.integration.test.tsx` | integration | 2 | 2 passed | 24.397 | — |
| `__tests__/guide-sheet-motion.integration.test.tsx` | integration | 3 | 3 passed | 29.890 | — |
| `__tests__/guide-step-height.integration.test.tsx` | integration | 5 | 5 passed | 67.039 | — |
| `__tests__/hooks/back-to-close-paused.unit.test.tsx` | unit | 2 | 2 passed | 0.788 | 0.509 |
| `__tests__/hooks/use-reveal-focused.unit.test.tsx` | unit | 5 | 5 passed | 0.227 | 0.141 |
| `__tests__/input-box-capitals.unit.test.tsx` | unit | 8 | 8 passed | 0.181 | 0.160 |
| `__tests__/interest-marks.integration.test.tsx` | integration | 7 | 7 passed | 63.120 | — |
| `__tests__/invitation-card-answers.integration.test.tsx` | integration | 8 | 8 passed | 108.595 | — |
| `__tests__/invitation-card-ended.integration.test.tsx` | integration | 4 | 4 passed | 57.538 | — |
| `__tests__/invitation-card.integration.test.tsx` | integration | 17 | 17 passed | 211.604 | — |
| `__tests__/invitation-cards-known.unit.test.tsx` | unit | 1 | 1 passed | 0.843 | 1.079 |
| `__tests__/invite-link-cold-start.integration.test.tsx` | integration | 8 | 8 passed | 50.139 | — |
| `__tests__/join-flow-forgets.unit.test.tsx` | unit | 1 | 1 passed | 2.439 | 0.485 |
| `__tests__/join-flow.unit.test.tsx` | unit | 7 | 7 passed | 2.346 | 4.489 |
| `__tests__/join-in-place.unit.test.ts` | unit | 8 | 8 passed | 0.683 | 0.766 |
| `__tests__/layer-stack-kept.unit.test.tsx` | unit | 3 | 3 passed | 1.213 | 0.898 |
| `__tests__/layers.integration.test.tsx` | integration | 17 | 17 passed | 145.389 | — |
| `__tests__/library-after-booking.unit.test.ts` | unit | 10 | 10 passed | 0.051 | 0.048 |
| `__tests__/library-booking-guard.unit.test.ts` | unit | 4 | 4 passed | 1.589 | 0.671 |
| `__tests__/library-call-script.unit.test.ts` | unit | 14 | 14 passed | 0.211 | 0.161 |
| `__tests__/library-card-arrival.unit.test.ts` | unit | 3 | 3 passed | 0.041 | 0.061 |
| `__tests__/library-cards.unit.test.ts` | unit | 16 | 16 passed | 0.093 | 0.087 |
| `__tests__/library-client.integration.test.ts` | integration | 17 | 17 passed | 0.375 | — |
| `__tests__/library-hidden-transport.unit.test.ts` | unit | 20 | 20 passed | 0.112 | 0.077 |
| `__tests__/library-kiosk-walk.unit.test.ts` | unit | 5 | 5 passed | 0.056 | 0.104 |
| `__tests__/library-login-alert.integration.test.tsx` | integration | 7 | 7 passed | 0.961 | — |
| `__tests__/library-login-alert.unit.test.ts` | unit | 21 | 21 passed | 0.299 | 0.250 |
| `__tests__/library-login-check.unit.test.ts` | unit | 4 | 4 passed | 0.060 | 0.058 |
| `__tests__/library-login-cover.integration.test.tsx` | integration | 6 | 6 passed | 1.333 | — |
| `__tests__/library-login-fit.unit.test.tsx` | unit | 5 | 5 passed | 0.758 | 1.749 |
| `__tests__/library-read-confirm.unit.test.ts` | unit | 11 | 11 passed | 0.224 | 0.148 |
| `__tests__/library-room-choosers.unit.test.tsx` | unit | 9 | 9 passed | 1.304 | 0.601 |
| `__tests__/library-room-companions.unit.test.ts` | unit | 12 | 12 passed | 0.152 | 0.081 |
| `__tests__/library-room-kind-counts.unit.test.ts` | unit | 3 | 3 passed | 0.711 | 0.492 |
| `__tests__/library-room-reports.unit.test.ts` | unit | 3 | 3 passed | 0.477 | 1.173 |
| `__tests__/library-room-ticket.unit.test.tsx` | unit | 7 | 7 passed | 5.327 | 0.538 |
| `__tests__/library-room-window.unit.test.ts` | unit | 19 | 19 passed | 0.058 | 0.064 |
| `__tests__/library-seat-edges.unit.test.ts` | unit | 11 | 11 passed | 0.050 | 0.262 |
| `__tests__/library-seat-names.unit.test.ts` | unit | 8 | 8 passed | 0.077 | 0.074 |
| `__tests__/library-seat-number-size.unit.test.ts` | unit | 4 | 4 passed | 0.037 | 0.051 |
| `__tests__/library-seat-pinch.unit.test.tsx` | unit | 13 | 13 passed | 1.674 | 1.213 |
| `__tests__/library-seat-renders.unit.test.tsx` | unit | 2 | 2 passed | 3.235 | 1.402 |
| `__tests__/library-seat-rooms.unit.test.ts` | unit | 18 | 18 passed | 0.070 | 0.072 |
| `__tests__/library-seat-ticket.unit.test.tsx` | unit | 4 | 4 passed | 2.228 | 0.727 |
| `__tests__/library-seat-zoom.unit.test.ts` | unit | 8 | 8 passed | 0.086 | 0.077 |
| `__tests__/library-seats-wait.unit.test.ts` | unit | 3 | 3 passed | 1.037 | 0.628 |
| `__tests__/library-session.integration.test.tsx` | integration | 7 | 7 passed | 0.709 | — |
| `__tests__/library-sign-out.integration.test.tsx` | integration | 11 | 11 passed | 0.920 | — |
| `__tests__/library-slot-band.unit.test.ts` | unit | 12 | 12 passed | 0.059 | 0.069 |
| `__tests__/library-study-replies.unit.test.ts` | unit | 3 | 3 passed | 1.113 | 0.660 |
| `__tests__/library/mock-login-start.unit.test.ts` | unit | 2 | 2 passed | 0.053 | 0.216 |
| `__tests__/live.integration.test.tsx` | integration | 19 | 19 passed | 132.889 | — |
| `__tests__/live/connection.unit.test.ts` | unit | 7 | 7 passed | 0.097 | 0.066 |
| `__tests__/live/invitation-answers.unit.test.ts` | unit | 8 | 8 passed | 0.066 | 0.052 |
| `__tests__/live/late-reports.unit.test.ts` | unit | 9 | 9 passed | 0.110 | 0.132 |
| `__tests__/loading.integration.test.tsx` | integration | 9 | 9 passed | 14.516 | — |
| `__tests__/location-off-question.integration.test.tsx` | integration | 10 | 10 passed | 109.665 | — |
| `__tests__/location-sharing-levels.integration.test.tsx` | integration | 2 | 2 passed | 26.277 | — |
| `__tests__/location-sharing-screen.integration.test.tsx` | integration | 6 | 6 passed | 62.856 | — |
| `__tests__/lookup-map-hook.unit.test.tsx` | unit | 6 | 6 passed | 1.594 | 1.140 |
| `__tests__/lowered-away.unit.test.tsx` | unit | 3 | 3 passed | 1.414 | 0.441 |
| `__tests__/main-card-holder-note.integration.test.tsx` | integration | 13 | 12 passed, **1 failed** | 131.537 | — |
| `__tests__/main-card.integration.test.tsx` | integration | 14 | 14 passed | 133.959 | — |
| `__tests__/main-chat.integration.test.tsx` | integration | 4 | 4 passed | 77.923 | — |
| `__tests__/main-class-row-card.integration.test.tsx` | integration | 7 | 7 passed | 70.008 | — |
| `__tests__/main-controls.integration.test.tsx` | integration | 18 | 18 passed | 138.861 | — |
| `__tests__/main-credit.integration.test.tsx` | integration | 2 | 2 passed | 32.510 | — |
| `__tests__/main-event-point.integration.test.tsx` | integration | 4 | 4 passed | 34.623 | — |
| `__tests__/main-first-run-answers.integration.test.tsx` | integration | 7 | 7 passed | 85.260 | — |
| `__tests__/main-first-run.integration.test.tsx` | integration | 9 | 9 passed | 107.297 | — |
| `__tests__/main-friend-levels.integration.test.tsx` | integration | 3 | 3 passed | 26.577 | — |
| `__tests__/main-keyboard-down.integration.test.tsx` | integration | 16 | 16 passed | 139.267 | — |
| `__tests__/main-layout.unit.test.ts` | unit | 32 | 32 passed | 0.254 | 0.253 |
| `__tests__/main-lists.integration.test.tsx` | integration | 17 | 16 passed, **1 failed** | 138.295 | — |
| `__tests__/main-location.integration.test.tsx` | integration | 10 | 10 passed | 69.480 | — |
| `__tests__/main-looks.integration.test.tsx` | integration | 1 | 1 passed | 2.431 | — |
| `__tests__/main-map-moves.unit.test.tsx` | unit | 11 | 11 passed | 0.371 | 0.383 |
| `__tests__/main-markers.integration.test.tsx` | integration | 10 | 10 passed | 78.868 | — |
| `__tests__/main-place-group.integration.test.tsx` | integration | 5 | 5 passed | 60.032 | — |
| `__tests__/main-position.integration.test.tsx` | integration | 9 | 9 passed | 46.494 | — |
| `__tests__/main-room-consent.integration.test.tsx` | integration | 4 | 4 passed | 38.362 | — |
| `__tests__/main-room.integration.test.tsx` | integration | 16 | 16 passed | 91.471 | — |
| `__tests__/main-route-clear.integration.test.tsx` | integration | 7 | 7 passed | 76.587 | — |
| `__tests__/main-route.integration.test.tsx` | integration | 15 | 15 passed | 127.146 | — |
| `__tests__/main-selection.unit.test.tsx` | unit | 10 | 10 passed | 3.825 | 0.723 |
| `__tests__/main-tab-bar.unit.test.tsx` | unit | 2 | 2 passed | 0.717 | 0.291 |
| `__tests__/main-walk.integration.test.tsx` | integration | 5 | 5 passed | 25.122 | — |
| `__tests__/main.integration.test.tsx` | integration | 9 | 9 passed | 50.443 | — |
| `__tests__/map-ageing.integration.test.tsx` | integration | 3 | 3 passed | 42.871 | — |
| `__tests__/map-answer-look.unit.test.tsx` | unit | 4 | 4 passed | 1.186 | 0.833 |
| `__tests__/map-camera-area.integration.test.tsx` | integration | 4 | 4 passed | 3.836 | — |
| `__tests__/map-camera.unit.test.tsx` | unit | 14 | 14 passed | 0.599 | 0.580 |
| `__tests__/map-check.integration.test.tsx` | integration | 6 | 6 passed | 2.398 | — |
| `__tests__/map-event-card.integration.test.tsx` | integration | 6 | 6 passed | 83.820 | — |
| `__tests__/map-glide.unit.test.tsx` | unit | 5 | 5 passed | 0.723 | 0.492 |
| `__tests__/map-native-gone-view.unit.test.tsx` | unit | 9 | 9 passed | 0.785 | 0.437 |
| `__tests__/map-native-scale.unit.test.tsx` | unit | 10 | 10 passed | 2.588 | 0.813 |
| `__tests__/map-native-view.unit.test.tsx` | unit | 10 | 10 passed | 0.399 | 0.380 |
| `__tests__/map-native.unit.test.tsx` | unit | 2 | 2 passed | 0.327 | 0.480 |
| `__tests__/map-opening-level.unit.test.ts` | unit | 2 | 2 passed | 0.630 | 0.278 |
| `__tests__/map-opens-at-place.unit.test.tsx` | unit | 8 | 8 passed | 0.947 | 0.451 |
| `__tests__/map-point.unit.test.ts` | unit | 4 | 4 passed | 0.087 | 0.087 |
| `__tests__/map-sources.integration.test.tsx` | integration | 5 | 5 passed | 35.871 | — |
| `__tests__/map-tap.unit.test.ts` | unit | 11 | 11 passed | 0.111 | 0.087 |
| `__tests__/map.unit.test.tsx` | unit | 14 | 14 passed | 1.183 | 0.937 |
| `__tests__/mark-card-side.unit.test.ts` | unit | 4 | 4 passed | 0.486 | 0.787 |
| `__tests__/marker-images-answer.unit.test.tsx` | unit | 3 | 3 passed | 0.414 | 0.417 |
| `__tests__/marker-images-order.unit.test.tsx` | unit | 5 | 5 passed | 1.847 | 0.292 |
| `__tests__/marker-images.unit.test.tsx` | unit | 4 | 4 passed | 0.766 | 0.358 |
| `__tests__/marker-looks-answer.unit.test.ts` | unit | 16 | 16 passed | 0.382 | 0.603 |
| `__tests__/marker-looks.unit.test.tsx` | unit | 11 | 11 passed | 3.209 | 0.531 |
| `__tests__/master-off-line.integration.test.tsx` | integration | 2 | 2 passed | 25.617 | — |
| `__tests__/master-switch.integration.test.tsx` | integration | 7 | 7 passed | 84.346 | — |
| `__tests__/me-background-row.integration.test.tsx` | integration | 4 | 4 passed | 70.248 | — |
| `__tests__/me-cards.integration.test.tsx` | integration | 2 | 2 passed | 23.473 | — |
| `__tests__/me-interests.integration.test.tsx` | integration | 8 | 8 passed | 79.732 | — |
| `__tests__/me-usage-row.integration.test.tsx` | integration | 7 | 7 passed | 67.173 | — |
| `__tests__/me-usage-sending.integration.test.tsx` | integration | 2 | 2 passed | 29.827 | — |
| `__tests__/me-version-line.unit.test.ts` | unit | 5 | 5 passed | 0.063 | 0.058 |
| `__tests__/me-versions.integration.test.tsx` | integration | 10 | 10 passed | 118.379 | — |
| `__tests__/me-week-card.integration.test.tsx` | integration | 8 | 8 passed | 84.176 | — |
| `__tests__/me.integration.test.tsx` | integration | 17 | 17 passed | 177.882 | — |
| `__tests__/meal-list-price.unit.test.tsx` | unit | 10 | 10 passed | 0.759 | 0.775 |
| `__tests__/meal-ways.unit.test.tsx` | unit | 4 | 4 passed | 1.032 | 0.704 |
| `__tests__/meal-words.unit.test.ts` | unit | 9 | 9 passed | 0.860 | 0.550 |
| `__tests__/mentions.unit.test.ts` | unit | 26 | 26 passed | 0.065 | 0.065 |
| `__tests__/menu-lift.unit.test.ts` | unit | 4 | 4 passed | 0.347 | 0.332 |
| `__tests__/menus-meals-and-head.integration.test.tsx` | integration | 9 | 9 passed | 81.341 | — |
| `__tests__/menus-screen.integration.test.tsx` | integration | 17 | 17 passed | 153.946 | — |
| `__tests__/my-own-dot-card.integration.test.tsx` | integration | 6 | 6 passed | 76.124 | — |
| `__tests__/my-own-dot.integration.test.tsx` | integration | 13 | 13 passed | 111.362 | — |
| `__tests__/native-intent.unit.test.ts` | unit | 7 | 7 passed | 0.092 | 0.090 |
| `__tests__/native-ocr.unit.test.ts` | unit | 3 | 3 passed | 0.073 | 0.127 |
| `__tests__/notice-place.unit.test.ts` | unit | 6 | 6 passed | 0.327 | 0.585 |
| `__tests__/notice-words-fit.unit.test.ts` | unit | 69 | 69 passed | 0.171 | 0.214 |
| `__tests__/notifications-by-day.integration.test.tsx` | integration | 3 | 3 passed | 43.942 | — |
| `__tests__/notifications-delete-all.integration.test.tsx` | integration | 4 | 4 passed | 53.282 | — |
| `__tests__/notifications-delete.integration.test.tsx` | integration | 4 | 4 passed | 56.765 | — |
| `__tests__/notifications-join-requests.integration.test.tsx` | integration | 5 | 5 passed | 69.089 | — |
| `__tests__/notifications-kept.integration.test.tsx` | integration | 9 | 9 passed | 103.940 | — |
| `__tests__/notifications-new-mark.integration.test.tsx` | integration | 4 | 4 passed | 51.066 | — |
| `__tests__/notifications-party-on.integration.test.tsx` | integration | 7 | 7 passed | 89.196 | — |
| `__tests__/notifications-room.integration.test.tsx` | integration | 5 | 5 passed | 71.851 | — |
| `__tests__/notifications.integration.test.tsx` | integration | 14 | 14 passed | 177.095 | — |
| `__tests__/onboarding-fields.integration.test.tsx` | integration | 4 | 4 passed | 11.611 | — |
| `__tests__/onboarding-interests.integration.test.tsx` | integration | 9 | 9 passed | 29.538 | — |
| `__tests__/onboarding-rules.integration.test.tsx` | integration | 9 | 9 passed | 2.225 | — |
| `__tests__/onboarding.integration.test.tsx` | integration | 9 | 9 passed | 14.304 | — |
| `__tests__/own-together-row.unit.test.tsx` | unit | 7 | 7 passed | 1.456 | 0.822 |
| `__tests__/own-together.unit.test.ts` | unit | 3 | 3 passed | 1.782 | 0.607 |
| `__tests__/party-end-refetch.unit.test.ts` | unit | 1 | 1 passed | 0.899 | 0.553 |
| `__tests__/party-find-full-asked.integration.test.tsx` | integration | 6 | 6 passed | 86.915 | — |
| `__tests__/party-find-mock.integration.test.tsx` | integration | 12 | 12 passed | 136.743 | — |
| `__tests__/party-find-sheet.integration.test.tsx` | integration | 12 | 12 passed | 169.139 | — |
| `__tests__/party-find.integration.test.tsx` | integration | 16 | 16 passed | 150.338 | — |
| `__tests__/party-form-day-needs-time.integration.test.tsx` | integration | 4 | 4 passed | 57.619 | — |
| `__tests__/party-form-edit.integration.test.tsx` | integration | 10 | 10 passed | 121.610 | — |
| `__tests__/party-form-inner-back.integration.test.tsx` | integration | 3 | 3 passed | 49.795 | — |
| `__tests__/party-form-keeps-place.integration.test.tsx` | integration | 2 | 2 passed | 29.338 | — |
| `__tests__/party-form-lost-answer.integration.test.tsx` | integration | 2 | 2 passed | 44.576 | — |
| `__tests__/party-form-own-party.integration.test.tsx` | integration | 10 | 10 passed | 149.319 | — |
| `__tests__/party-form-parts.integration.test.tsx` | integration | 4 | 4 passed | 55.487 | — |
| `__tests__/party-form-picker-back.integration.test.tsx` | integration | 1 | 1 passed | 17.195 | — |
| `__tests__/party-form-place-saving.integration.test.tsx` | integration | 7 | 7 passed | 88.571 | — |
| `__tests__/party-form-place-sheet.integration.test.tsx` | integration | 8 | 8 passed | 132.596 | — |
| `__tests__/party-form-preview.integration.test.tsx` | integration | 9 | 9 passed | 101.311 | — |
| `__tests__/party-form-steps.integration.test.tsx` | integration | 7 | 7 passed | 102.816 | — |
| `__tests__/party-form.integration.test.tsx` | integration | 17 | 17 passed | 238.758 | — |
| `__tests__/party-gone.integration.test.tsx` | integration | 11 | 11 passed | 157.787 | — |
| `__tests__/party-header-search.integration.test.tsx` | integration | 8 | 8 passed | 98.892 | — |
| `__tests__/party-invites.integration.test.tsx` | integration | 13 | 13 passed | 140.129 | — |
| `__tests__/party-member-card-mention.integration.test.tsx` | integration | 2 | 2 passed | 21.437 | — |
| `__tests__/party-mine-activation.integration.test.tsx` | integration | 5 | 5 passed | 52.705 | — |
| `__tests__/party-mine-cards.integration.test.tsx` | integration | 6 | 6 passed | 64.116 | — |
| `__tests__/party-mine-count.integration.test.tsx` | integration | 2 | 2 passed | 24.250 | — |
| `__tests__/party-mine-mock.integration.test.tsx` | integration | 2 | 2 passed | 22.916 | — |
| `__tests__/party-mine.integration.test.tsx` | integration | 12 | 12 passed | 115.433 | — |
| `__tests__/party-post.integration.test.tsx` | integration | 16 | 16 passed | 194.226 | — |
| `__tests__/party-removed.integration.test.tsx` | integration | 4 | 4 passed | 58.343 | — |
| `__tests__/party-routes.unit.test.ts` | unit | 1 | 1 passed | 0.036 | 0.062 |
| `__tests__/party-sent-requests.integration.test.tsx` | integration | 7 | 7 passed | 89.491 | — |
| `__tests__/person-rows.unit.test.tsx` | unit | 8 | 8 passed | 0.849 | 0.522 |
| `__tests__/picking-place.unit.test.ts` | unit | 8 | 8 passed | 0.120 | 0.091 |
| `__tests__/place-card-actions.unit.test.ts` | unit | 5 | 5 passed | 1.142 | 2.494 |
| `__tests__/plan-card-lines.unit.test.ts` | unit | 2 | 2 passed | 1.026 | 0.932 |
| `__tests__/plan-levels-question.integration.test.tsx` | integration | 7 | 7 passed | 47.185 | — |
| `__tests__/position-accuracy-dialog.integration.test.tsx` | integration | 2 | 2 passed | 16.947 | — |
| `__tests__/position-sending.integration.test.tsx` | integration | 12 | 12 passed | 159.077 | — |
| `__tests__/private-party.integration.test.tsx` | integration | 6 | 6 passed | 86.751 | — |
| `__tests__/private-solo-quest.integration.test.tsx` | integration | 6 | 6 passed | 77.666 | — |
| `__tests__/private-zone-projection.unit.test.ts` | unit | 8 | 8 passed | 0.076 | 0.074 |
| `__tests__/private-zones-drawing.integration.test.tsx` | integration | 8 | 8 passed | 62.563 | — |
| `__tests__/private-zones-list.integration.test.tsx` | integration | 5 | 5 passed | 44.591 | — |
| `__tests__/profile-edit-library.integration.test.tsx` | integration | 7 | 7 passed | 80.020 | — |
| `__tests__/profile-edit.integration.test.tsx` | integration | 4 | 4 passed | 52.689 | — |
| `__tests__/proposal-scene.unit.test.ts` | unit | 5 | 5 passed | 0.878 | 0.711 |
| `__tests__/push/ask-for-push-plans.integration.test.tsx` | integration | 5 | 5 passed | 81.764 | — |
| `__tests__/push/ask-for-push-unavailable.integration.test.tsx` | integration | 3 | 3 passed | 54.729 | — |
| `__tests__/push/ask-for-push.integration.test.tsx` | integration | 17 | 17 passed | 283.075 | — |
| `__tests__/push/card-address.unit.test.ts` | unit | 24 | 24 passed | 0.098 | 0.074 |
| `__tests__/push/device.unit.test.ts` | unit | 18 | 18 passed | 0.182 | 0.134 |
| `__tests__/push/notification-links.integration.test.tsx` | integration | 14 | 14 passed | 145.069 | — |
| `__tests__/push/notification-room-links.integration.test.tsx` | integration | 2 | 2 passed | 29.389 | — |
| `__tests__/push/push-registration.integration.test.tsx` | integration | 15 | 15 passed | 118.924 | — |
| `__tests__/push/push-unregister-owed.integration.test.tsx` | integration | 7 | 7 passed | 77.615 | — |
| `__tests__/quest-groups.integration.test.tsx` | integration | 1 | 1 passed | 12.163 | — |
| `__tests__/quest-row-press.unit.test.ts` | unit | 4 | 4 passed | 0.352 | 0.324 |
| `__tests__/quest-scene-action.unit.test.tsx` | unit | 4 | 4 passed | 0.602 | 0.920 |
| `__tests__/quest-steps.unit.test.tsx` | unit | 6 | 6 passed | 0.323 | 0.314 |
| `__tests__/quests-done.integration.test.tsx` | integration | 11 | 11 passed | 117.210 | — |
| `__tests__/quests-screen.integration.test.tsx` | integration | 13 | 12 passed, **1 failed** | 133.407 | — |
| `__tests__/received-invitation-card.unit.test.tsx` | unit | 18 | 18 passed | 2.203 | 1.287 |
| `__tests__/recruiting-gives-way.unit.test.ts` | unit | 3 | 3 passed | 0.714 | 1.132 |
| `__tests__/refusal-reply.unit.test.tsx` | unit | 18 | 18 passed | 0.705 | 1.770 |
| `__tests__/requests-shown.unit.test.ts` | unit | 6 | 6 passed | 0.107 | 0.081 |
| `__tests__/rested-view.unit.test.tsx` | unit | 4 | 4 passed | 0.525 | 0.639 |
| `__tests__/room-activation-master.integration.test.tsx` | integration | 7 | 7 passed | 103.341 | — |
| `__tests__/room-activation.integration.test.tsx` | integration | 15 | 15 passed | 193.009 | — |
| `__tests__/room-cleaned.integration.test.tsx` | integration | 14 | 14 passed | 180.369 | — |
| `__tests__/room-counting.unit.test.ts` | unit | 6 | 6 passed | 0.083 | 0.066 |
| `__tests__/room-counts-hook.unit.test.tsx` | unit | 1 | 1 passed | 3.098 | 2.112 |
| `__tests__/room-done.integration.test.tsx` | integration | 3 | 3 passed | 40.625 | — |
| `__tests__/room-event.integration.test.tsx` | integration | 4 | 4 passed | 55.930 | — |
| `__tests__/room-holder-note.integration.test.tsx` | integration | 12 | 12 passed | 170.021 | — |
| `__tests__/room-joining.integration.test.tsx` | integration | 10 | 10 passed | 145.153 | — |
| `__tests__/room-keyboard.integration.test.tsx` | integration | 2 | 2 passed | 25.400 | — |
| `__tests__/room-member-requests.integration.test.tsx` | integration | 8 | 8 passed | 99.512 | — |
| `__tests__/room-member-row.integration.test.tsx` | integration | 5 | 5 passed | 75.832 | — |
| `__tests__/room-people.integration.test.tsx` | integration | 15 | 15 passed | 198.087 | — |
| `__tests__/room-place-sheet.integration.test.tsx` | integration | 14 | 14 passed | 203.899 | — |
| `__tests__/room-plan-untimed.integration.test.tsx` | integration | 2 | 2 passed | 30.534 | — |
| `__tests__/room-plan.integration.test.tsx` | integration | 15 | 15 passed | 205.315 | — |
| `__tests__/room-typed-place.integration.test.tsx` | integration | 14 | 14 passed | 221.021 | — |
| `__tests__/room-walking.integration.test.tsx` | integration | 10 | 10 passed | 155.864 | — |
| `__tests__/room-wireframe.integration.test.tsx` | integration | 15 | 15 passed | 196.356 | — |
| `__tests__/route-padding.unit.test.ts` | unit | 1 | 1 passed | 0.475 | 0.418 |
| `__tests__/route-ride-failed.unit.test.tsx` | unit | 3 | 3 passed | 2.024 | 0.701 |
| `__tests__/seat-status-own-turn.unit.test.ts` | unit | 7 | 7 passed | 1.090 | 2.065 |
| `__tests__/sentence-slot-said.unit.test.tsx` | unit | 3 | 3 passed | 1.234 | 0.757 |
| `__tests__/server-app.integration.test.tsx` | integration | 8 | 8 passed | 37.412 | — |
| `__tests__/sheet-slide-down.integration.test.tsx` | integration | 2 | 2 passed | 29.948 | — |
| `__tests__/shell.integration.test.tsx` | integration | 22 | 22 passed | 137.337 | — |
| `__tests__/shuttle-in-service.unit.test.tsx` | unit | 2 | 2 passed | 1.500 | 0.722 |
| `__tests__/shuttle-layer.integration.test.tsx` | integration | 10 | 10 passed | 162.185 | — |
| `__tests__/shuttle-notice.integration.test.tsx` | integration | 8 | 8 passed | 98.917 | — |
| `__tests__/shuttle-vehicles.integration.test.tsx` | integration | 9 | 9 passed | 142.132 | — |
| `__tests__/sign-in.integration.test.tsx` | integration | 17 | 17 passed | 5.881 | — |
| `__tests__/skipped-line.unit.test.tsx` | unit | 7 | 7 passed | 1.397 | 1.147 |
| `__tests__/solo-quest-edit.integration.test.tsx` | integration | 5 | 5 passed | 67.938 | — |
| `__tests__/stale-card-mention.integration.test.tsx` | integration | 4 | 4 passed | 37.890 | — |
| `__tests__/step-press.unit.test.ts` | unit | 5 | 5 passed | 0.055 | 0.094 |
| `__tests__/step-row-one-chevron.unit.test.tsx` | unit | 2 | 2 passed | 0.532 | 0.764 |
| `__tests__/step-top-card.unit.test.ts` | unit | 5 | 5 passed | 1.662 | 1.524 |
| `__tests__/step-when.unit.test.ts` | unit | 3 | 3 passed | 0.049 | 0.037 |
| `__tests__/steps-answer.unit.test.ts` | unit | 2 | 2 passed | 0.719 | 0.467 |
| `__tests__/steps-bar-words.unit.test.ts` | unit | 3 | 3 passed | 0.888 | 1.465 |
| `__tests__/steps-caret.unit.test.ts` | unit | 3 | 3 passed | 1.746 | 1.097 |
| `__tests__/storage/kept-answer-switch.integration.test.ts` | integration | 2 | 2 passed | 0.097 | — |
| `__tests__/storage/kept-ids.integration.test.ts` | integration | 2 | 2 passed | 0.104 | — |
| `__tests__/storage/map-layers.integration.test.ts` | integration | 5 | 5 passed | 0.119 | — |
| `__tests__/study-group-answers.unit.test.ts` | unit | 21 | 21 passed | 1.141 | 0.506 |
| `__tests__/study-group-booking.unit.test.ts` | unit | 5 | 5 passed | 0.915 | 1.543 |
| `__tests__/study-icon.unit.test.tsx` | unit | 2 | 2 passed | 0.584 | 0.327 |
| `__tests__/study-layer.integration.test.tsx` | integration | 12 | 12 passed | 193.994 | — |
| `__tests__/study-seat-status.integration.test.tsx` | integration | 4 | 4 passed | 80.604 | — |
| `__tests__/study-seats-line.unit.test.tsx` | unit | 3 | 3 passed | 0.809 | 0.589 |
| `__tests__/swipe.integration.test.tsx` | integration | 20 | 20 passed | 189.088 | — |
| `__tests__/tab-tour.integration.test.tsx` | integration | 8 | 8 passed | 93.547 | — |
| `__tests__/taken-alone-counts.integration.test.tsx` | integration | 7 | 7 passed | 80.440 | — |
| `__tests__/telemetry/actions.unit.test.ts` | unit | 32 | 32 passed | 0.486 | 0.392 |
| `__tests__/telemetry/build-line-test-error.integration.test.tsx` | integration | 3 | 3 passed | 1.773 | — |
| `__tests__/telemetry/error-reports-switch.integration.test.tsx` | integration | 5 | 5 passed | 54.426 | — |
| `__tests__/telemetry/route-pattern.unit.test.ts` | unit | 3 | 3 passed | 0.369 | 0.386 |
| `__tests__/telemetry/scrub.unit.test.ts` | unit | 18 | 18 passed | 0.119 | 0.071 |
| `__tests__/telemetry/sending.unit.test.ts` | unit | 9 | 9 passed | 0.226 | 0.135 |
| `__tests__/telemetry/sentry-import-boundary.unit.test.ts` | unit | 20 | 20 passed | 0.453 | 0.864 |
| `__tests__/telemetry/sentry-user.integration.test.tsx` | integration | 4 | 4 passed | 36.479 | — |
| `__tests__/telemetry/sentry.unit.test.ts` | unit | 18 | 18 passed | 0.174 | 0.135 |
| `__tests__/telemetry/telemetry-boundary.integration.test.tsx` | integration | 3 | 3 passed | 1.228 | — |
| `__tests__/telemetry/usage-events.unit.test.ts` | unit | 6 | 6 passed | 0.114 | 0.109 |
| `__tests__/telemetry/usage.unit.test.ts` | unit | 15 | 15 passed | 0.155 | 0.108 |
| `__tests__/text-input-focus.unit.test.tsx` | unit | 16 | 16 passed | 0.996 | 1.786 |
| `__tests__/text-inputs-not-autofilled.unit.test.tsx` | unit | 6 | 6 passed | 0.819 | 1.897 |
| `__tests__/time-band-edge-slide.unit.test.tsx` | unit | 1 | 1 passed | 3.592 | 0.536 |
| `__tests__/time-band-equal-starts.unit.test.tsx` | unit | 1 | 1 passed | 0.366 | 0.450 |
| `__tests__/time-band-hatch.unit.test.tsx` | unit | 13 | 13 passed | 0.620 | 0.455 |
| `__tests__/time-band-hours.unit.test.tsx` | unit | 2 | 2 passed | 0.432 | 0.466 |
| `__tests__/time-band-now.unit.test.tsx` | unit | 3 | 3 passed | 0.332 | 0.308 |
| `__tests__/time-band-overlap.unit.test.tsx` | unit | 4 | 4 passed | 0.492 | 0.479 |
| `__tests__/time-band-past-midnight.unit.test.tsx` | unit | 4 | 4 passed | 0.539 | 0.493 |
| `__tests__/time-band-words.unit.test.tsx` | unit | 7 | 7 passed | 1.372 | 0.716 |
| `__tests__/time-band.unit.test.tsx` | unit | 20 | 20 passed | 0.695 | 0.477 |
| `__tests__/time-card-grip-run.unit.test.ts` | unit | 3 | 3 passed | 0.409 | 0.330 |
| `__tests__/time-card-grip.unit.test.ts` | unit | 11 | 11 passed | 0.365 | 0.450 |
| `__tests__/time-card-skips.unit.test.ts` | unit | 6 | 6 passed | 1.455 | 0.835 |
| `__tests__/timetable-class-form.unit.test.ts` | unit | 8 | 8 passed | 0.136 | 0.073 |
| `__tests__/timetable-class-slots.integration.test.tsx` | integration | 6 | 6 passed | 76.233 | — |
| `__tests__/timetable-import-no-reading.integration.test.tsx` | integration | 10 | 10 passed | 109.548 | — |
| `__tests__/timetable-import-plan.unit.test.ts` | unit | 8 | 8 passed | 2.644 | 8.196 |
| `__tests__/timetable-import.integration.test.tsx` | integration | 13 | 13 passed | 140.082 | — |
| `__tests__/timetable-ocr-drawn-cases.unit.test.ts` | unit | 16 | 16 passed | 3.465 | 4.101 |
| `__tests__/timetable-ocr-everytime-dark-2.unit.test.ts` | unit | 2 | 2 passed | 0.449 | 1.980 |
| `__tests__/timetable-ocr-grid-geometry.unit.test.ts` | unit | 12 | 12 passed | 6.378 | 2.279 |
| `__tests__/timetable-ocr-grid.unit.test.ts` | unit | 4 | 4 passed | 0.923 | 1.456 |
| `__tests__/timetable-server-reading.unit.test.ts` | unit | 8 | 8 passed | 1.649 | 0.535 |
| `__tests__/timetable-server.integration.test.tsx` | integration | 4 | 4 passed | 13.333 | — |
| `__tests__/timetable-versions-refused.integration.test.ts` | integration | 11 | 11 passed | 0.947 | — |
| `__tests__/timetable-versions-sync.integration.test.ts` | integration | 17 | 17 passed | 1.537 | — |
| `__tests__/timetable-versions.integration.test.ts` | integration | 14 | 14 passed | 1.064 | — |
| `__tests__/timetable-week.unit.test.ts` | unit | 6 | 6 passed | 0.047 | 0.052 |
| `__tests__/timetable.integration.test.tsx` | integration | 15 | 15 passed | 197.281 | — |
| `__tests__/today-bookings-after-chat.integration.test.tsx` | integration | 2 | 2 passed | 36.348 | — |
| `__tests__/today-bookings.integration.test.tsx` | integration | 11 | 11 passed | 154.492 | — |
| `__tests__/today-day-now.unit.test.tsx` | unit | 1 | 1 passed | 0.807 | 0.504 |
| `__tests__/today.integration.test.tsx` | integration | 15 | 15 passed | 160.482 | — |
| `__tests__/tutorial-asked-guide.integration.test.tsx` | integration | 4 | 4 passed | 66.704 | — |
| `__tests__/tutorial-guide-every-item.integration.test.tsx` | integration | 10 | 10 passed | 112.808 | — |
| `__tests__/tutorial-guide-place-card.integration.test.tsx` | integration | 3 | 3 passed | 33.099 | — |
| `__tests__/tutorial-guide-sheet.integration.test.tsx` | integration | 8 | 8 passed | 84.548 | — |
| `__tests__/tutorial-guide-tile.integration.test.tsx` | integration | 6 | 6 passed | 54.624 | — |
| `__tests__/tutorial-guide-to-quest.integration.test.tsx` | integration | 4 | 4 passed | 40.572 | — |
| `__tests__/tutorial-guide-ways-out.integration.test.tsx` | integration | 4 | 4 passed | 64.450 | — |
| `__tests__/tutorial-guide.integration.test.tsx` | integration | 11 | 11 passed | 125.696 | — |
| `__tests__/tutorial-list.integration.test.tsx` | integration | 15 | 15 passed | 120.793 | — |
| `__tests__/tutorial-map-tap.integration.test.tsx` | integration | 1 | 1 passed | 23.129 | — |
| `__tests__/tutorial-pill-away.integration.test.tsx` | integration | 1 | 1 passed | 10.524 | — |
| `__tests__/tutorial-places-on-campus.unit.test.ts` | unit | 1 | 1 passed | 0.066 | 0.070 |
| `__tests__/tutorial-sheet.integration.test.tsx` | integration | 3 | 3 passed | 41.487 | — |
| `__tests__/two-counts.integration.test.tsx` | integration | 6 | 6 passed | 55.417 | — |
| `__tests__/update-check.integration.test.tsx` | integration | 12 | 12 passed | 0.913 | — |
| `__tests__/usage-assistant-actions.integration.test.tsx` | integration | 4 | 4 passed | 71.663 | — |
| `__tests__/usage-friend-actions.integration.test.tsx` | integration | 4 | 4 passed | 39.497 | — |
| `__tests__/usage-party-actions.integration.test.tsx` | integration | 6 | 6 passed | 93.243 | — |
| `__tests__/usage-party-form.integration.test.tsx` | integration | 4 | 4 passed | 66.861 | — |
| `__tests__/usage-seat-booking.integration.test.tsx` | integration | 5 | 5 passed | 56.924 | — |
| `__tests__/use-card-ask.unit.test.tsx` | unit | 10 | 10 passed | 1.516 | 0.749 |
| `__tests__/web-cookies.unit.test.ts` | unit | 3 | 3 passed | 0.075 | 0.068 |
| `__tests__/with-position.unit.test.ts` | unit | 5 | 5 passed | 1.147 | 0.855 |

### 5.6 flow-tests

`pnpm test` and `pnpm test:admin-ui`, both in `flow-tests/`.

| Command | File | Level | Kind | Tests | Result | Time (s) |
|---|---|---|---|---:|---|---:|
| `pnpm test:admin-ui` | `test/admin-ui/global-events.e2e.test.ts` | end-to-end | product | 2 | 2 passed | 5.694 |
| `pnpm test` | `test/campus-services.e2e.test.ts` | end-to-end | product | 1 | 1 passed | 1.069 |
| `pnpm test` | `test/deploy-stack.e2e.test.ts` | end-to-end | product | 6 | 6 passed | 15.509 |
| `pnpm test` | `test/event.e2e.test.ts` | end-to-end | product | 1 | 1 passed | 1.889 |
| `pnpm test` | `test/friend.e2e.test.ts` | end-to-end | product | 1 | 1 passed | 4.818 |
| `pnpm test` | `test/plan-invitation.e2e.test.ts` | end-to-end | product | 1 | 1 passed | 1.336 |
| `pnpm test` | `test/quest-group.e2e.test.ts` | end-to-end | product | 1 | 1 passed | 0.343 |
| `pnpm test` | `test/session.e2e.test.ts` | end-to-end | product | 1 | 1 passed | 1.758 |
| `pnpm test` | `test/stack.integration.test.ts` | integration | tooling (harness self-test) | 2 | 2 passed | 0.456 |

Each test, with its result and time, as the JUnit reports give them:

| Command | File | Test | Result | Time (s) |
|---|---|---|---|---:|
| `pnpm test:admin-ui` | `test/admin-ui/global-events.e2e.test.ts` | W1: an Administrator publishes a Draft on the admin site, and a connected User is told and sees it | passed | 3.187 |
| `pnpm test:admin-ui` | `test/admin-ui/global-events.e2e.test.ts` | W2: a Draft without a start or a position cannot be published, the site names what is missing, and no User is told | passed | 2.506 |
| `pnpm test` | `test/campus-services.e2e.test.ts` | a student finds today's menus and a shuttle at its stop, collected by the worker | passed | 1.068 |
| `pnpm test` | `test/deploy-stack.e2e.test.ts` | Through the proxy, `/deploy-status` serves a JSON file placed in the status folder, and `/apk/` lists a file placed in the APK folder. | passed | 0.144 |
| `pnpm test` | `test/deploy-stack.e2e.test.ts` | Through the proxy, `/health/ready` answers 200 from the main server. | passed | 0.174 |
| `pnpm test` | `test/deploy-stack.e2e.test.ts` | Through the proxy, `/socket.io/?EIO=4&transport=polling` answers an engine.io handshake, and a socket.io client connecting over the WebSocket transport with a bad token receives the socket server's connection error, which shows the upgrade reached it. | passed | 0.168 |
| `pnpm test` | `test/deploy-stack.e2e.test.ts` | Through the proxy, an unknown path gets the main server's 404 body, not Caddy's. | passed | 0.124 |
| `pnpm test` | `test/deploy-stack.e2e.test.ts` | `docker compose config` shows the proxy as the only service with a published port, every service with `restart: unless-stopped`, and the json-file log limits on every service. | passed | 0.208 |
| `pnpm test` | `test/deploy-stack.e2e.test.ts` | `docker compose config` with the demo profile lists `demo-seed` and `demo-walker` and not `demo-menus`; without the profile it lists none of the three. | passed | 0.317 |
| `pnpm test` | `test/event.e2e.test.ts` | a student recruits a 파티 for an event, another joins, and they meet in its Party on the way there | passed | 1.888 |
| `pnpm test` | `test/friend.e2e.test.ts` | two Friends from an Invite Link see each other, and stop seeing each other when they part | passed | 4.817 |
| `pnpm test` | `test/plan-invitation.e2e.test.ts` | a Plan becomes a Quest, and the invited Friend reads their own way and accepts | passed | 1.336 |
| `pnpm test` | `test/quest-group.e2e.test.ts` | a Leader accepts two Users into an Approval Quest and ends it with its Party, and the others are told each time | passed | 0.343 |
| `pnpm test` | `test/session.e2e.test.ts` | a sign-in on a second phone ends the first phone's Session, and only the second phone's positions reach a Friend | passed | 1.758 |
| `pnpm test` | `test/stack.integration.test.ts` | a stack of its own project, Compose files and settings file gets the generated values and the caller's | passed | 0.252 |
| `pnpm test` | `test/stack.integration.test.ts` | docker compose runs on the flow stack when no stack is named | passed | 0.203 |

### 5.7 mobile: device runs

`pnpm test:device` in `mobile/`: the Maestro flows on the Android emulator.

| File | Flow | Result | Time (s) | Failure |
|---|---|---|---:|---|
| `maestro/integration/m1-first-run.yaml` | M1 first run, then a relaunch to the map | **failed** | 54.054 | `Element not found: Text matching regex: 경제학부` |
| `maestro/integration/m2-invite-link-cold-start.yaml` | M2 an Invite Link opened on a cold start | **failed** | 55.703 | `Element not found: Text matching regex: 경제학부` |
| `maestro/integration/m2-invite-link-warm-start.yaml` | M2 an Invite Link opened on a warm start | **failed** | 56.433 | `Element not found: Text matching regex: 경제학부` |

### 5.8 infra: bats

`bats --recursive infra/deploy .github/release .github/ci infra/production/terraform/fluent-bit-pipeline` on the Mac. The 19 tests marked **not ok** fail only on macOS and pass in CI (section 6.8). The 51 manifest checks of `targets.sh` are in section 6.9.

| # | Test | Folder | Result |
|---:|---|---|---|
| 1 | a fresh settings file holds every variable of the contract; the generated values are present, non-empty and distinct; exactly KAKAO_REST_API_KEY, INITIAL_ADMINISTRATOR_EMAILS and DEMO_ACCOUNT_EMAILS are CHANGE_ME; PUBLIC_URL, the two Google client ids, the fingerprints and COMPOSE_PROFILES have the spec's fixed values; the AI's keys are empty | `infra/deploy` | ok |
| 2 | the key pair is a P-256 pair in one-line PEM form that openssl reads back as PKCS8 private and SPKI public keys, and the public key matches the private | `infra/deploy` | ok |
| 3 | a second run leaves an existing settings file byte for byte as it was | `infra/deploy` | ok |
| 4 | with fakes for apt-get, git, systemctl and install, a first run installs the three packages and jq, clones, installs the five units and enables only the two timers; a second run on a prepared machine installs nothing again and fails nothing | `infra/deploy` | ok |
| 5 | the folders are created with the team group, the secrets and backups folders closed to others, the rest group-writable and readable by others | `infra/deploy` | ok |
| 6 | the unit files carry the schedule of the spec's "Timers" and the deploy service points its environment at the settings file, the status folder and the backups folder of the contract | `infra/deploy` | ok |
| 7 | the redeploy service writes the request file into the deploy service's status folder, then starts the deploy service without waiting for it, and nothing enables it | `infra/deploy` | ok |
| 8 | the settings example names the variables of a fresh settings file, each under a comment of its own | `infra/deploy` | ok |
| 9 | a team group of root stops the bootstrap before it changes anything | `infra/deploy` | ok |
| 10 | the settings file belongs to the team group and is closed to others | `infra/deploy` | ok |
| 11 | with the fakes, a successful run calls fetch, the check-suites and check-runs requests, the dump, reset and clean, compose build, compose up, the two smoke requests, the prunes, in that order, and writes a status file with every field of the spec's "The status file" and recreatedServices taken from Compose's output | `infra/deploy` | ok |
| 12 | a run that deploys logs a line for each of the eight steps, the clean among them, in their order | `infra/deploy` | ok |
| 13 | the tip equal to the last deployed commit gives up-to-date and no other command runs | `infra/deploy` | ok |
| 14 | all five required checks success gives deploy; one missing or in_progress gives waiting-for-ci; one failure gives ci-failed and the commit is not looked at again; a failed admin or mobile check alone still gives deploy | `infra/deploy` | ok |
| 15 | a required check that passed on one push of the commit counts as passed, though its run on another push failed | `infra/deploy` | ok |
| 16 | only the check runs of pushes to a Main, to development or to main count; the merge queue's or a working branch's may have skipped work or run only the unit tests | `infra/deploy` | ok |
| 17 | a required check whose only run was cancelled, went stale or awaits an action gives waiting-for-ci, also beside a failed run; failure, timed_out, startup_failure, neutral and skipped give ci-failed | `infra/deploy` | ok |
| 18 | after a failed build, attempts 1 and 2 retry the same commit, attempt 3 gives held, and a new tip clears the hold | `infra/deploy` | ok |
| 19 | a build that fails runs no compose up, so the containers that ran before keep running; a compose up that fails after the build gives unhealthy, deployedCommit stays the commit deployed before, recreatedServices comes from that compose up, and the commit is retried and held as after a failed build | `infra/deploy` | ok |
| 20 | nine dumps give the two oldest for deletion; no running database gives no dump | `infra/deploy` | ok |
| 21 | a run with a running database leaves the newest seven dumps, its own among them | `infra/deploy` | ok |
| 22 | CHANGE_ME in the settings file gives secrets-missing and no docker call | `infra/deploy` | ok |
| 23 | the exit status is non-zero for build-failed, unhealthy and secrets-missing, zero otherwise | `infra/deploy` | ok |
| 24 | a check-runs request that GitHub refuses, as it does past the hourly limit, gives waiting-for-ci | `infra/deploy` | ok |
| 25 | a failed fetch exits non-zero and leaves the status file as it was | `infra/deploy` | ok |
| 26 | a socket server answer that is not an engine.io handshake gives unhealthy | `infra/deploy` | ok |
| 27 | a held commit is tried again from attempt 1 by a run that finds the request file, which the run removes; without the file, a run under systemd, as systemctl start snu-now-deploy starts one, leaves it held | `infra/deploy` | ok |
| 28 | a run outside systemd, as sudo bash deploy.sh starts one, asks GitHub again about a ci-failed commit | `infra/deploy` | ok |
| 29 | the name check accepts a server's tag, an app tag and an all tag, and gives the servers, the app and the image tag | `.github/release` | **not ok** |
| 30 | the name check refuses every other name, a branch among them | `.github/release` | ok |
| 31 | the app's update is published when both fingerprints are the latest native build's | `.github/release` | ok |
| 32 | a changed native part with an unchanged version fails, in a Release and in CI, saying to raise version and make a native Release | `.github/release` | ok |
| 33 | a changed native part with a lower version, a commit from before the latest native Release, fails a Release and is behind in CI | `.github/release` | ok |
| 34 | a changed native part with a raised version is published, saying a new native build is needed | `.github/release` | ok |
| 35 | a missing, empty or unreadable app-version.json, or a malformed version, fails | `.github/release` | ok |
| 36 | a pushed Release whose commit is behind the published update's skips, and every other push publishes | `.github/release` | ok |
| 37 | a Release run by hand always publishes, even an older commit's | `.github/release` | ok |
| 38 | the published updates pass when each platform's runtime version is its fingerprint | `.github/release` | ok |
| 39 | the published updates fail when a runtime version is not its fingerprint, or a platform is missing | `.github/release` | **not ok** |
| 40 | an APK that embeds the computed fingerprint and is signed by the shared debug key passes | `.github/release` | ok |
| 41 | an APK's signer is read from build-tools 37's and from an SDK range's lines too | `.github/release` | ok |
| 42 | an APK with another or no embedded fingerprint, or another, a second or no signer, fails | `.github/release` | ok |
| 43 | the new app-version.json gives the build's version, fingerprints and APK, and keeps the old minimum | `.github/release` | ok |
| 44 | a new app-version.json fails without a readable old file, or with a malformed version, fingerprint or address | `.github/release` | ok |
| 45 | without SENTRY_AUTH_TOKEN, the APK's upload and the update's are skipped with a notice and the job goes on | `.github/release` | ok |
| 46 | with SENTRY_AUTH_TOKEN, the APK's build uploads, and needs the organisation and the project, printing no token | `.github/release` | ok |
| 47 | with SENTRY_AUTH_TOKEN, the update's source maps are uploaded once from mobile/, the token passed by environment alone | `.github/release` | **not ok** |
| 48 | with SENTRY_AUTH_TOKEN, a failed upload fails the job, saying the update is out and how to upload again | `.github/release` | **not ok** |
| 49 | with SENTRY_AUTH_TOKEN, an export without a bundle or with a bundle without its map, or a missing variable, fails the same way before any upload | `.github/release` | **not ok** |
| 50 | the gate goes on once every CI job of the commit has passed, and only reads CI's runs and their jobs | `.github/release` | **not ok** |
| 51 | a job that failed in every run of the commit stops the gate | `.github/release` | **not ok** |
| 52 | the runs of the merge queue and of a working branch's push are not read, since their jobs may skip work | `.github/release` | **not ok** |
| 53 | the runs of pushes to a Main, to main and to development are read, since they run the full level | `.github/release` | **not ok** |
| 54 | the tag's run at the full level, whose app integration test jobs skip their work and report success, lets the Release go on | `.github/release` | **not ok** |
| 55 | a run started by hand or by the nightly is not read, on the tag or on a Main, whichever way it ended | `.github/release` | **not ok** |
| 56 | a nightly run still going on the commit, or none at all, holds up no Release | `.github/release` | **not ok** |
| 57 | a run started by hand on the tag does not stand for the tag's own run, which is waited for | `.github/release` | **not ok** |
| 58 | a job that failed in a Main's run but still runs on the tag's is waited for, and one success of each job is enough | `.github/release` | **not ok** |
| 59 | a run that has not listed its jobs yet keeps a job that failed elsewhere waiting | `.github/release` | **not ok** |
| 60 | a job that failed in a Main's run is waited for until GitHub lists the tag's run | `.github/release` | **not ok** |
| 61 | the gate waits while the commit has no CI run, and fails once its limit passes | `.github/release` | ok |
| 62 | a run cancelled by a newer push to its branch is waited for, not failed | `.github/release` | **not ok** |
| 63 | GitHub not answering is waited for | `.github/release` | **not ok** |
| 64 | the secrets files hold every parameter, the database addresses with their passwords encoded, and the key pair with its line breaks, and no value is printed | `.github/release` | ok |
| 65 | a parameter the Release does not read, such as a retired server's, reaches no secrets file | `.github/release` | ok |
| 66 | a missing parameter, a key without line breaks, a value over two lines, or no database endpoint fails, naming the parameter and printing no value | `.github/release` | ok |
| 67 | every llm-key-<name> parameter is one LLM_KEYS line, a JSON object of name to key sorted by name, beside OPENROUTER_API_KEY, and no key is printed | `.github/release` | ok |
| 68 | the crash alerts' Sentry secret and Slack webhook, when stored, are their lines, and no value is printed | `.github/release` | ok |
| 69 | the PostHog project token, when stored, is its line, and no value is printed | `.github/release` | ok |
| 70 | a crash alerts' parameter over two lines fails, naming it and printing no value | `.github/release` | ok |
| 71 | a key's name outside lowercase letters, digits and dashes, the name default, or a value with whitespace, a quote or a backslash fails, naming the parameter and printing no value | `.github/release` | ok |
| 72 | after a rollout, only the generated ConfigMaps and Secrets that no Deployment and no pod names, and that are not new, are chosen for deletion | `.github/release` | **not ok** |
| 73 | CI's own files reach every job, as does a path that no rule names | `.github/ci` | ok |
| 74 | .nvmrc reaches every job that sets up Node | `.github/ci` | ok |
| 75 | scripts/ reaches the seven packages' checks, whose lint runs its test-level check | `.github/ci` | ok |
| 76 | main-server's seed also reaches the app's check and tests, which read its JSON | `.github/ci` | ok |
| 77 | main-server's .env.example also reaches deploy-scripts, whose bootstrap tests read it | `.github/ci` | ok |
| 78 | a server's folder, Markdown in it too, reaches that server and flow-tests | `.github/ci` | ok |
| 79 | admin/ reaches admin, and mobile/ the app's check, tests and fingerprint, Markdown in them too | `.github/ci` | ok |
| 80 | flow-tests/, the compose files and infra/proxy/ reach flow-tests | `.github/ci` | ok |
| 81 | infra/postgres/ reaches main-server, whose tests build the database's image, and flow-tests | `.github/ci` | ok |
| 82 | the Dev Server's scripts, Production's Terraform and Production's manifests each reach their own job | `.github/ci` | ok |
| 83 | the Release script reaches release-script and app-fingerprint, the Release workflow release-script, and the nightly's none | `.github/ci` | ok |
| 84 | notes, documents, agent settings and Markdown outside the packages reach no job | `.github/ci` | ok |
| 85 | a working branch's push gives unit tests only, also when CI's own files change | `.github/ci` | ok |
| 86 | a push to a Main, main or development, a tag and any other event give every test | `.github/ci` | ok |
| 87 | the level comes from the event and the ref alone, so GITHUB_REF_NAME and GITHUB_SHA cannot raise it | `.github/ci` | ok |
| 88 | a skip appends exactly one run=false and tests= after what GITHUB_OUTPUT held, prints one notice and exits 0 | `.github/ci` | ok |
| 89 | a run appends exactly one run=true and tests= and prints one plain line that says why | `.github/ci` | ok |
| 90 | without GITHUB_OUTPUT, the decision is printed as run= and tests= after the line that says why | `.github/ci` | ok |
| 91 | an unwritable GITHUB_OUTPUT still exits 0, and the line says that the job does its work | `.github/ci` | ok |
| 92 | a failure after the decision was recorded adds no second run= or tests= line, and the script still exits 0 | `.github/ci` | ok |
| 93 | a % or a line break in a branch or a path is escaped, so that the decision stays one line | `.github/ci` | ok |
| 94 | Main's changes after a branch left it do not count for the branch | `.github/ci` | ok |
| 95 | a branch that took Main in by a merge counts only its own changes | `.github/ci` | ok |
| 96 | a branch stacked on another counts both branches' changes | `.github/ci` | ok |
| 97 | with two merge bases, a path changed from either one counts | `.github/ci` | ok |
| 98 | a file moved out of a folder still reaches that folder's jobs | `.github/ci` | ok |
| 99 | a path with a space or a Korean name is matched by its real folder | `.github/ci` | ok |
| 100 | the .agents symlink to the shared skills reaches no job | `.github/ci` | ok |
| 101 | a blobless clone made like CI's gives the same decisions as a full clone | `.github/ci` | ok |
| 102 | a branch of any line is compared with that line's Main, so ci-trial/<name> with ci-trial/Main | `.github/ci` | ok |
| 103 | the merge queue runs the jobs its merge group's paths reach, with unit tests only, as on a pull request's push | `.github/ci` | ok |
| 104 | a merge group that changes only documents skips every job, with a notice that names its base | `.github/ci` | ok |
| 105 | a merge group counts the paths changed since its base, its own only when the base is the group ahead of it | `.github/ci` | ok |
| 106 | a merge group that changes CI's own files runs every job with unit tests only | `.github/ci` | ok |
| 107 | a merge group whose base is missing, malformed or unreadable runs every job with unit tests only | `.github/ci` | ok |
| 108 | in the merge queue, a shallow checkout or a failing git runs every job with unit tests only | `.github/ci` | ok |
| 109 | a run started by hand or by the nightly, or by any event but a push and the merge queue, runs every job with the app's and main-server's integration tests | `.github/ci` | ok |
| 110 | a tag's push, such as a Release's, runs the full level: every job but the app's integration tests | `.github/ci` | ok |
| 111 | a GITHUB_REF_NAME that does not name GITHUB_REF runs every job | `.github/ci` | ok |
| 112 | a push to main or development runs the full level, and another branch without a slash the basic level | `.github/ci` | ok |
| 113 | a push to a Main runs the full level, whatever its line, and a deeper .../Main the basic level | `.github/ci` | ok |
| 114 | no run asks GitHub anything: a working branch's push, a Main's push or the merge queue | `.github/ci` | ok |
| 115 | a branch whose Main is missing runs every job | `.github/ci` | ok |
| 116 | a branch whose Main is not a commit runs every job | `.github/ci` | ok |
| 117 | a commit already on Main runs every job, even pushed on a working branch | `.github/ci` | ok |
| 118 | a commit already on another line's Main, on development or on main runs every job | `.github/ci` | ok |
| 119 | a branch that shares no history with Main runs every job | `.github/ci` | ok |
| 120 | a change to ci.yml runs every job | `.github/ci` | ok |
| 121 | a change under .github/ci/ runs every job | `.github/ci` | ok |
| 122 | a changed path that no rule names runs every job | `.github/ci` | ok |
| 123 | an unknown job key, or none, runs the job | `.github/ci` | ok |
| 124 | git failing for for-each-ref --contains, for merge-base --all or for diff runs every job | `.github/ci` | ok |
| 125 | git missing from PATH, or a pushed commit that git cannot read, runs every job | `.github/ci` | ok |
| 126 | a shallow checkout runs every job | `.github/ci` | ok |
| 127 | a failure inside the script runs the job, and the script still exits 0 | `.github/ci` | ok |
| 128 | info is dropped, and warn, error and fatal are kept | `infra/production/terraform/fluent-bit-pipeline` | ok |
| 129 | a line that is not JSON is dropped | `infra/production/terraform/fluent-bit-pipeline` | ok |
| 130 | a file of another namespace, or of another container, is not read | `infra/production/terraform/fluent-bit-pipeline` | ok |
| 131 | the worker and socket servers' warnings are kept, each with its own server | `infra/production/terraform/fluent-bit-pipeline` | ok |
| 132 | each server has a throttle of its own | `infra/production/terraform/fluent-bit-pipeline` | ok |
| 133 | a kept record has only server, level, context, req_id, message and stack, in that order | `infra/production/terraform/fluent-bit-pipeline` | ok |
| 134 | a request's bodies and its User never reach the output | `infra/production/terraform/fluent-bit-pipeline` | ok |
| 135 | a burst of 30 warnings within a minute lets 10 through, and a minute later 10 more | `infra/production/terraform/fluent-bit-pipeline` | ok |
| 136 | the whole pipeline, Slack output included, passes Fluent Bit's configuration check with a stand-in webhook | `infra/production/terraform/fluent-bit-pipeline` | ok |

## 6. Other outputs of the run

The outputs that 2.2 refers to beside the coverage reports, copied as described in 1.1.

### 6.1 main-server: the failing tests

Vitest's summary of `pnpm test:cov` in main-server: `Tests 1 failed | 6923 passed | 2 skipped (6926)`, in `Test Files 3 failed | 633 passed (636)`. The failing test, by file, describe block and name: `test/assistant-study-room.integration.test.ts` > An app that does not draw answers > "is given today's tools and rules, without the study tool". `test/later-day-ends-migration.integration.test.ts` and `test/sub-quest-ends-migration.integration.test.ts` failed before their one test ran, on the same error, and Vitest counts those tests as skipped. All are integration tests, so the unit-only run does not run them.

Vitest's failure blocks, from its "Failed Suites" heading to the rule that closes the last block, whole. Where Vitest printed the absolute path of a file on the measuring machine, it is shortened here to the repository-relative path, `main-server/test/later-day-ends-migration.integration.test.ts` and `main-server/test/sub-quest-ends-migration.integration.test.ts`, and nothing else in those lines is changed:

```
⎯⎯⎯⎯⎯⎯ Failed Suites 2 ⎯⎯⎯⎯⎯⎯⎯

 FAIL  |integration| test/later-day-ends-migration.integration.test.ts [ test/later-day-ends-migration.integration.test.ts ]
PrismaClientKnownRequestError: 
Invalid `prisma.quest.create()` invocation in
main-server/test/later-day-ends-migration.integration.test.ts:40:22

  37 const leader = await prisma.user.create({
  38   data: { googleSubject: '100000000000000000302', email: 'f@snu.ac.kr', friendId: 'FFFFFFFF' },
  39 });
→ 40 await prisma.quest.create(
The column `quests.done_at` does not exist in the current database.
 ❯ vn.handleRequestError node_modules/.pnpm/@prisma+client@7.10.0_prisma@7.10.0_@types+react@19.3.0_magicast@0.5.5_react-dom@19.3.0_b4b0516d759246a7ca6c6437d993d2f4/node_modules/@prisma/client/src/runtime/RequestHandler.ts:238:12
 ❯ vn.handleAndLogRequestError node_modules/.pnpm/@prisma+client@7.10.0_prisma@7.10.0_@types+react@19.3.0_magicast@0.5.5_react-dom@19.3.0_b4b0516d759246a7ca6c6437d993d2f4/node_modules/@prisma/client/src/runtime/RequestHandler.ts:184:11
 ❯ vn.request node_modules/.pnpm/@prisma+client@7.10.0_prisma@7.10.0_@types+react@19.3.0_magicast@0.5.5_react-dom@19.3.0_b4b0516d759246a7ca6c6437d993d2f4/node_modules/@prisma/client/src/runtime/RequestHandler.ts:153:11
 ❯ a node_modules/.pnpm/@prisma+client@7.10.0_prisma@7.10.0_@types+react@19.3.0_magicast@0.5.5_react-dom@19.3.0_b4b0516d759246a7ca6c6437d993d2f4/node_modules/@prisma/client/src/runtime/getPrismaClient.ts:1014:23
 ❯ test/later-day-ends-migration.integration.test.ts:40:3
     38|     data: { googleSubject: '100000000000000000302', email: 'f@snu.ac.k…
     39|   });
     40|   await prisma.quest.create({ data: { title: '전시', leaderId: leader.id…
       |   ^
     41|
     42|   migrate(url.toString());

⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯[1/3]⎯

 FAIL  |integration| test/sub-quest-ends-migration.integration.test.ts [ test/sub-quest-ends-migration.integration.test.ts ]
PrismaClientKnownRequestError: 
Invalid `prisma.quest.create()` invocation in
main-server/test/sub-quest-ends-migration.integration.test.ts:49:22

  46 const leader = await prisma.user.create({
  47   data: { googleSubject: '100000000000000000301', email: 'e@snu.ac.kr', friendId: 'EEEEEEEE' },
  48 });
→ 49 await prisma.quest.create(
The column `quests.done_at` does not exist in the current database.
 ❯ vn.handleRequestError node_modules/.pnpm/@prisma+client@7.10.0_prisma@7.10.0_@types+react@19.3.0_magicast@0.5.5_react-dom@19.3.0_b4b0516d759246a7ca6c6437d993d2f4/node_modules/@prisma/client/src/runtime/RequestHandler.ts:238:12
 ❯ vn.handleAndLogRequestError node_modules/.pnpm/@prisma+client@7.10.0_prisma@7.10.0_@types+react@19.3.0_magicast@0.5.5_react-dom@19.3.0_b4b0516d759246a7ca6c6437d993d2f4/node_modules/@prisma/client/src/runtime/RequestHandler.ts:184:11
 ❯ vn.request node_modules/.pnpm/@prisma+client@7.10.0_prisma@7.10.0_@types+react@19.3.0_magicast@0.5.5_react-dom@19.3.0_b4b0516d759246a7ca6c6437d993d2f4/node_modules/@prisma/client/src/runtime/RequestHandler.ts:153:11
 ❯ a node_modules/.pnpm/@prisma+client@7.10.0_prisma@7.10.0_@types+react@19.3.0_magicast@0.5.5_react-dom@19.3.0_b4b0516d759246a7ca6c6437d993d2f4/node_modules/@prisma/client/src/runtime/getPrismaClient.ts:1014:23
 ❯ test/sub-quest-ends-migration.integration.test.ts:49:3
     47|     data: { googleSubject: '100000000000000000301', email: 'e@snu.ac.k…
     48|   });
     49|   await prisma.quest.create({
       |   ^
     50|     data: {
     51|       title: '스터디',

⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯[2/3]⎯


⎯⎯⎯⎯⎯⎯⎯ Failed Tests 1 ⎯⎯⎯⎯⎯⎯⎯

 FAIL  |integration| test/assistant-study-room.integration.test.ts > An app that does not draw answers > is given today's tools and rules, without the study tool
AssertionError: expected [ 'getMenus', 'getShuttle', …(24) ] to deeply equal [ 'getMenus', 'getShuttle', …(23) ]

- Expected
+ Received

@@ -7,10 +7,11 @@
    "searchRecruitingQuests",
    "showQuests",
    "resolveFriend",
    "resolvePlace",
    "resolveGlobalEvent",
+   "readGlobalEvent",
    "proposeQuest",
    "getMyDay",
    "findFreeTimeEvents",
    "findFreeFriends",
    "findMealRestaurants",

 ❯ test/assistant-study-room.integration.test.ts:146:30
    144|     await postAssistantMessages(stage.app, people.me.accessToken, ask(…
    145|
    146|     expect(givenToolNames()).toEqual(TODAYS_TOOLS);
       |                              ^
    147|     expect(stage.model.system()).toContain(LIBRARY_RULES);
    148|     expect(stage.model.system()).not.toContain('proposeStudyRoom');

⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯[3/3]⎯
```

Run again alone after the measurement, 05:03 KST, not part of it: the 3 files with Vitest, without coverage. They failed the same way, the same test on the same assertion and the two files on the same error before their test ran. Vitest's summary:

```
 Test Files  3 failed (3)
      Tests  1 failed | 5 passed | 2 skipped (8)
```

### 6.2 mobile (Jest): the failing tests

Jest's summary of `pnpm test:cov` in mobile: `Test Suites: 13 failed, 899 passed, 912 total`, `Tests: 13 failed, 8049 passed, 8062 total`. The failing tests, by file, describe block and name: `__tests__/answer-conversation-kept.integration.test.tsx` > the map while the frame is hidden > "draws the answer and fits the camera to it again once the chip "이어서" shows the frame", `__tests__/answer-frame-library.integration.test.tsx` > 관정관's 좌석 현황 > "asks the Assistant and shows the frame, not the chat sheet", `__tests__/answer-frame.integration.test.tsx` > what gives way to the frame > "opens no card on a press on a marker", `__tests__/answer-here-alone.integration.test.tsx` > what "퀘스트에 넣기" leaves as it was > "keeps the Plan on a failure and says so", `__tests__/answer-made-quest-card.integration.test.tsx` > the map under a made Quest's card > "moves no camera on a signal and a read of the Quests, and changes 민수's chip", `__tests__/answer-quest-already-set.integration.test.tsx` > the row above the input beside a lunch the User holds > "puts 그대로 두기 at the left of 바꾸기 on one row, in two equal cells", `__tests__/dining-layer.integration.test.tsx` > a 식당's card > "names one restaurant, its Place and the meals it serves today, at the bottom of the map as every card", `__tests__/dining-layer.integration.test.tsx` > a 식당's card > "names the Place and each restaurant when two share it", `__tests__/events-recruiting.integration.test.tsx` > the sheet of the Quests gathering for an event > "starts the first row right at the head's rule, as the rows follow each other", `__tests__/features/screen-data.integration.test.tsx` > the cards of the map > "has a card for the Global Event, the Party, the Shared Quest, each Friend on the map and the other member of the Party, in that order", `__tests__/main-card-holder-note.integration.test.tsx` > a person's card with the 파티 activated > "asks the main server for nothing more", `__tests__/main-lists.integration.test.tsx` > a press on a Friend's row before the map's cards came > "opens nothing when the card was closed or another was asked for before the cards came" and `__tests__/quests-screen.integration.test.tsx` > a press of a row of the Quest list on the whole screen > "closes it and opens the Quest's scene on the map for any other row".
`__tests__/answer-picking-sheet.integration.test.tsx` failed before its tests ran.

The first lines of Jest's block for `__tests__/answer-conversation-kept.integration.test.tsx`: the test's name and the error message. The rest of the block, 15 lines, is left out.

```
  ● the map while the frame is hidden › draws the answer and fits the camera to it again once the chip "이어서" shows the frame

    expect(received).toBeGreaterThan(expected)
```

The first lines of Jest's block for `__tests__/answer-frame-library.integration.test.tsx`: the test's name and the error message. The rest of the block, 613 lines, is left out.

```
  ● 관정관's 좌석 현황 › asks the Assistant and shows the frame, not the chat sheet

    Unable to find an element with text: 관정도서관 좌석 현황 보여줘
```

The first lines of Jest's block for `__tests__/answer-frame.integration.test.tsx`: the test's name and the error message. The rest of the block, 576 lines, is left out.

```
  ● what gives way to the frame › opens no card on a press on a marker

    Unable to find an element with role: button, name: 파티 · 저녁 약속
```

The first lines of Jest's block for `__tests__/answer-here-alone.integration.test.tsx`: the test's name and the error message. The rest of the block, 16 lines, is left out.

```
  ● what "퀘스트에 넣기" leaves as it was › keeps the Plan on a failure and says so

    `render` function has not been called
```

The first lines of Jest's block for `__tests__/answer-made-quest-card.integration.test.tsx`: the test's name and the error message. The rest of the block, 15 lines, is left out.

```
  ● the map under a made Quest's card › moves no camera on a signal and a read of the Quests, and changes 민수's chip

    expect(jest.fn()).toHaveBeenCalledTimes(expected)
```

The first lines of Jest's block for `__tests__/answer-quest-already-set.integration.test.tsx`: the test's name and the error message. The rest of the block, 16 lines, is left out.

```
  ● the row above the input beside a lunch the User holds › puts 그대로 두기 at the left of 바꾸기 on one row, in two equal cells

    expect(received).toMatchObject(expected)
```

The first lines of Jest's block for `__tests__/dining-layer.integration.test.tsx`: the test's name and the error message. The rest of the block, 17 lines, is left out.

```
  ● a 식당's card › names one restaurant, its Place and the meals it serves today, at the bottom of the map as every card

    expect(instance).toHaveTextContent()
```

The first lines of Jest's block for `__tests__/dining-layer.integration.test.tsx`: the test's name and the error message. The rest of the block, 17 lines, is left out.

```
  ● a 식당's card › names the Place and each restaurant when two share it

    expect(instance).toHaveTextContent()
```

The first lines of Jest's block for `__tests__/events-recruiting.integration.test.tsx`: the test's name and the error message. The rest of the block, 17 lines, is left out.

```
  ● the sheet of the Quests gathering for an event › starts the first row right at the head's rule, as the rows follow each other

    expect(instance).toHaveStyle()
```

The first lines of Jest's block for `__tests__/features/screen-data.integration.test.tsx`: the test's name and the error message. The rest of the block, 27 lines, is left out.

```
  ● the cards of the map › has a card for the Global Event, the Party, the Shared Quest, each Friend on the map and the other member of the Party, in that order

    expect(received).toEqual(expected) // deep equality
```

The first lines of Jest's block for `__tests__/main-card-holder-note.integration.test.tsx`: the test's name and the error message. The rest of the block, 21 lines, is left out.

```
  ● a person's card with the 파티 activated › asks the main server for nothing more

    expect(received).toEqual(expected) // deep equality
```

The first lines of Jest's block for `__tests__/main-lists.integration.test.tsx`: the test's name and the error message. The rest of the block, 14 lines, is left out.

```
  ● a press on a Friend's row before the map's cards came › opens nothing when the card was closed or another was asked for before the cards came

    expect(received).toBeNull()
```

The first lines of Jest's block for `__tests__/quests-screen.integration.test.tsx`: the test's name and the error message. The rest of the block, 990 lines, is left out.

```
  ● a press of a row of the Quest list on the whole screen › closes it and opens the Quest's scene on the map for any other row

    Unable to find an element with role: tab, name: 지도
```

The first lines of Jest's message for `__tests__/answer-picking-sheet.integration.test.tsx`:

```
  ● Test suite failed to run
    A jest worker process (pid=87142) was terminated by another process: signal=SIGSEGV, exitCode=null. Operating system logs may contain more information on why this occurred.
      at ChildProcessWorker._onExit (node_modules/.pnpm/jest-worker@29.7.0/node_modules/jest-worker/build/workers/ChildProcessWorker.js:370:23)
```

The crash came while the AI evaluations of section 3 ran beside the suite (02:44–04:33 KST). Run again alone after the measurement, 05:03–05:21 KST, not part of it: the 13 failed files, with Jest in one process (`--runInBand`) and without coverage. The 12 files failed with the same 13 tests and no other, and `__tests__/answer-picking-sheet.integration.test.tsx` passed. Jest's line for each file and its totals:

```
FAIL integration __tests__/events-recruiting.integration.test.tsx (204.252 s)
FAIL integration __tests__/answer-quest-already-set.integration.test.tsx (166.771 s)
FAIL integration __tests__/answer-frame.integration.test.tsx (114.513 s)
FAIL integration __tests__/answer-conversation-kept.integration.test.tsx (104.625 s)
FAIL integration __tests__/main-lists.integration.test.tsx (71.895 s)
FAIL integration __tests__/quests-screen.integration.test.tsx (79.057 s)
FAIL integration __tests__/main-card-holder-note.integration.test.tsx (85.68 s)
FAIL integration __tests__/dining-layer.integration.test.tsx (75.08 s)
FAIL integration __tests__/answer-here-alone.integration.test.tsx (74.641 s)
FAIL integration __tests__/answer-made-quest-card.integration.test.tsx (63.06 s)
FAIL integration __tests__/answer-frame-library.integration.test.tsx (18.927 s)
FAIL integration __tests__/features/screen-data.integration.test.tsx
PASS integration __tests__/answer-picking-sheet.integration.test.tsx (14.88 s)
Test Suites: 12 failed, 1 passed, 13 total
Tests:       13 failed, 134 passed, 147 total
```

### 6.3 mobile (Jest): warnings in the log

The log has one warning from Jest, "A worker process has failed to exit gracefully and has been force exited." The same log holds 988 warnings that tests printed through `console.error`: 120 React's "An update to … inside a test was not wrapped in act(...)" (MainStage 48, ToastShown 22, Animated(View) 11, ToastProvider 11, SwipedNotice 5, HookContainer 4, BottomSheet 2, DayRow 2, SeatPart 2, WeekCard 2, EdgeClose 1, HiddenLibraryView 1, MainMapView 1, MapAnswerLabel 1, MapBottom 1, PlainMap 1, QuestList 1, SidePanel 1, TabEdgeBack 1, TabTour 1, TabTourProvider 1) and 868 "[react-native-gesture-handler] Some of the callbacks in the gesture are worklets and some are not. Either make sure that all calbacks are marked as 'worklet' if you wish to run them on the UI thread or use '.runOnJS(true)' modifier on the gesture explicitly to run all callbacks on the JS thread.", and 511 through `console.warn`, "[Reanimated] Reading from `value` during component render." (410), "[Reanimated] Writing to `value` during component render." (78), React Native's "InteractionManager has been deprecated and will be removed in a future release." (11), "[Reanimated] scrollTo() is not supported with Jest." (11) and "Background location is limited in Expo Go:" (1). They fail no test, and the unit-only log has 97.

### 6.4 mobile: device runs, the JUnit report

The text every failing step waits for, "경제학부", is the 학과 that the sign-in subflow picks from the department list on the 프로필 만들기 screen (`mobile/maestro/subflows/sign-in.yaml`: `tapOn: '학과'`, then short swipes until "경제학부" is visible, then `tapOn: '경제학부'`). Since [PR #372](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/372) (2026-11-19) the screen takes the name and the department from the SNU account and shows both as fixed fields with a lock (`mobile/src/screens/onboarding/fixed-field.tsx`), so there is no list; the screenshot Maestro took at the failing step shows the empty, locked 학과 field. The flows failed the same way in the Iteration 4 run ([Iteration 4 Coverage Details](https://github.com/snuhcs-course/swpp-2026-project-team-09/wiki/Testing-Documentation-%E2%80%93-Iteration-4-Coverage-Details#64-mobile-device-runs-the-junit-report), 6.4); since then two pull requests changed the subflows, [#803](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/803) and [#998](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/998), and the 학과 step is unchanged at `0c7bd80f`. Section 6.5 runs the same flows without that step.

The JUnit report Maestro wrote, `report.xml`, whole: the suite's totals, and each flow's name, file, time in seconds, status (`SUCCESS` or `ERROR`) and failure message:

```
<?xml version='1.0' encoding='UTF-8'?>
<testsuites>
  <testsuite name="Test Suite" device="Medium_Phone" tests="3" failures="3" time="166.212" timestamp="2026-12-04T02:31:42">
    <testcase id="M2 an Invite Link opened on a warm start" name="M2 an Invite Link opened on a warm start" classname="M2 an Invite Link opened on a warm start" file="maestro/integration/m2-invite-link-warm-start.yaml" time="56.433" timestamp="2026-12-04T02:31:42" status="ERROR">
      <failure>Element not found: Text matching regex: 경제학부</failure>
    </testcase>
    <testcase id="M2 an Invite Link opened on a cold start" name="M2 an Invite Link opened on a cold start" classname="M2 an Invite Link opened on a cold start" file="maestro/integration/m2-invite-link-cold-start.yaml" time="55.703" timestamp="2026-12-04T02:32:38" status="ERROR">
      <failure>Element not found: Text matching regex: 경제학부</failure>
    </testcase>
    <testcase id="M1 first run, then a relaunch to the map" name="M1 first run, then a relaunch to the map" classname="M1 first run, then a relaunch to the map" file="maestro/integration/m1-first-run.yaml" time="54.054" timestamp="2026-12-04T02:33:34" status="ERROR">
      <failure>Element not found: Text matching regex: 경제학부</failure>
    </testcase>
  </testsuite>
</testsuites>
```

### 6.5 mobile: device runs without the 학과 step

Run once right after the measurement, on the same emulator, with the 학과 step taken out of `mobile/maestro/subflows/sign-in.yaml` in a working copy only: its lines 28–41, from `- tapOn: '학과'` up to, not including, `- tapOn: '저장하고 시작하기'` (the tap on 학과, the swipes to 경제학부, the tap on it and its screenshot). `pnpm test:device` then installed the same APK again and ran the flows. The file was restored afterwards with `git checkout`, and `git status` shows it unchanged. This run is not part of the measurement, and 2.2 reports the measured run. 2.1, Reproducible commands, gives it as one line:

`(cd mobile && sed -i '' '28,41d' maestro/subflows/sign-in.yaml && pnpm test:device; git checkout -- maestro/subflows/sign-in.yaml)`

The change in the working copy, as `git diff --stat` and `git diff` printed it before the run:

```diff
 mobile/maestro/subflows/sign-in.yaml | 14 --------------
 1 file changed, 14 deletions(-)
diff --git a/mobile/maestro/subflows/sign-in.yaml b/mobile/maestro/subflows/sign-in.yaml
index 09215c829..e9e4d344a 100644
--- a/mobile/maestro/subflows/sign-in.yaml
+++ b/mobile/maestro/subflows/sign-in.yaml
@@ -25,20 +25,6 @@ appId: com.bonnieandclaude.snunow
 - assertVisible: '프로필 만들기'
 - assertVisible: '안진영'
 - takeScreenshot: ${SHOTS}-onboarding
-- tapOn: '학과'
-# The list scrolls inside the form. scrollUntilVisible swipes from the screen's centre and flings past rows, so short,
-# slow swipes move it instead, inside it as it lies on the pinned emulator's screen.
-- repeat:
-    while:
-      notVisible: '경제학부'
-    times: 10
-    commands:
-      - swipe:
-          start: 50%, 58%
-          end: 50%, 42%
-          duration: 1500
-- tapOn: '경제학부'
-- takeScreenshot: ${SHOTS}-department
 - tapOn: '저장하고 시작하기'
 - assertVisible: '내 위치를 지도에 표시할까요?'
 - tapOn: '나중에'
```

The console output of `pnpm test:device` (`mobile/scripts/test-device.sh`):

```
$ ./scripts/test-device.sh
Performing Streamed Install
Success
test:device: results in mobile/device-results/2026-12-04T023442-0c7bd80f9
Waiting for flows to complete...
[Passed] M2 an Invite Link opened on a warm start (36s)
[Passed] M2 an Invite Link opened on a cold start (36s)
[Passed] M1 first run, then a relaunch to the map (24s)
3/3 Flows Passed in 1m 37s
```

Its JUnit report, `report.xml`, whole:

```
<?xml version='1.0' encoding='UTF-8'?>
<testsuites>
  <testsuite name="Test Suite" device="Medium_Phone" tests="3" failures="0" time="96.649" timestamp="2026-12-04T02:34:46">
    <testcase id="M2 an Invite Link opened on a warm start" name="M2 an Invite Link opened on a warm start" classname="M2 an Invite Link opened on a warm start" file="maestro/integration/m2-invite-link-warm-start.yaml" time="36.319" timestamp="2026-12-04T02:34:46" status="SUCCESS"/>
    <testcase id="M2 an Invite Link opened on a cold start" name="M2 an Invite Link opened on a cold start" classname="M2 an Invite Link opened on a cold start" file="maestro/integration/m2-invite-link-cold-start.yaml" time="36.316" timestamp="2026-12-04T02:35:22" status="SUCCESS"/>
    <testcase id="M1 first run, then a relaunch to the map" name="M1 first run, then a relaunch to the map" classname="M1 first run, then a relaunch to the map" file="maestro/integration/m1-first-run.yaml" time="23.99" timestamp="2026-12-04T02:35:58" status="SUCCESS"/>
  </testsuite>
</testsuites>
```

The console output of both runs, then a screenshot from each run: the measured run at its failing step, where 학과 is a locked field (M1; both M2 flows stop at the same screen), and the run without the step, where an Invite Link that starts the stopped app opens the accept screen, "유지안님의 친구 초대", and a relaunch after the first run opens the map.

![pnpm test:device at 0c7bd80f: 3 of 3 flows failed at the 학과 step; without the step, 3 of 3 passed](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-5/testing/results-device.png)

![The locked 학과 field at the failing step; M2 on a cold start and M1 passing without the step](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-5/testing/device-m1-m2.png)

### 6.6 flow-tests: JUnit totals

The JUnit report's totals, its `<testsuites>` line:

```
<testsuites name="vitest tests" tests="14" failures="0" errors="0" time="27.177398665">
```

Vitest's Duration, 110.74s, counts from Vitest's start, so it includes the global setup (`test/global-setup.ts`), which builds the images and starts the stack with `docker compose up --build --wait` before the first test. `tests`, 27.18 s, the same as the JUnit report's time, is the time the test files ran. The 14 tests in 8 files include the harness self-test (`test/stack.integration.test.ts`, 2 tests in 1 file), tooling that 2.2, Test counts, counts apart from the 12 end-to-end tests in 7 files.

### 6.7 flow-tests: admin UI, JUnit totals

The JUnit report's totals, its `<testsuites>` line:

```
<testsuites name="vitest tests" tests="2" failures="0" errors="0" time="5.694182833">
```

Vitest's Duration, 27.93s, counts from Vitest's start, so it includes the global setup (`test/admin-ui/global-setup.ts`), which builds the images and starts the stack with `docker compose up --build --wait` before the first test. `tests`, 5.69 s, the same as the JUnit report's time, is the time the test files ran.

### 6.8 infra: bats, the failing tests' output

bats prints TAP: a plan line, then one `ok` or `not ok` line per test; TAP has no totals line. Below are the plan line and each failing test's `not ok` line, with at most three lines bats printed under it: the file and line, the command that failed, and the first line of the test's error output, where there is one. 3 further lines, `date`'s usage text under `not ok 72`, are left out. Where bats printed the absolute path of the file on the measuring machine, it is shortened here to the repository-relative path, `.github/release/test/release.bats`, and nothing else in those lines is changed. bats exited with status 1.

```
1..136
not ok 29 the name check accepts a server's tag, an app tag and an all tag, and gives the servers, the app and the image tag
# (in test file .github/release/test/release.bats, line 104)
#   `[ "$output" = $'servers=[]\napp=true\nimage-tag=app-26.11.13-2' ]' failed
not ok 39 the published updates fail when a runtime version is not its fingerprint, or a platform is missing
# (in test file .github/release/test/release.bats, line 260)
#   `[ "$status" -eq 1 ]' failed
not ok 47 with SENTRY_AUTH_TOKEN, the update's source maps are uploaded once from mobile/, the token passed by environment alone
# (in test file .github/release/test/release.bats, line 458)
#   `[ "$status" -eq 0 ]' failed
not ok 48 with SENTRY_AUTH_TOKEN, a failed upload fails the job, saying the update is out and how to upload again
# (in test file .github/release/test/release.bats, line 474)
#   `[ "$status" -eq 1 ]' failed
not ok 49 with SENTRY_AUTH_TOKEN, an export without a bundle or with a bundle without its map, or a missing variable, fails the same way before any upload
# (in test file .github/release/test/release.bats, line 487)
#   `[ "$status" -eq 1 ]' failed
not ok 50 the gate goes on once every CI job of the commit has passed, and only reads CI's runs and their jobs
# (in test file .github/release/test/release.bats, line 509)
#   `mapfile -t jobs < <(ci_jobs completed success)' failed with status 127
# .github/release/test/release.bats: line 509: mapfile: command not found
not ok 51 a job that failed in every run of the commit stops the gate
# (in test file .github/release/test/release.bats, line 524)
#   `mapfile -t jobs < <(ci_jobs completed success mobile; echo 'mobile completed failure')' failed with status 127
# .github/release/test/release.bats: line 524: mapfile: command not found
not ok 52 the runs of the merge queue and of a working branch's push are not read, since their jobs may skip work
# (in test file .github/release/test/release.bats, line 537)
#   `mapfile -t failed < <(ci_jobs completed success mobile; echo 'mobile completed failure')' failed with status 127
# .github/release/test/release.bats: line 537: mapfile: command not found
not ok 53 the runs of pushes to a Main, to main and to development are read, since they run the full level
# (in test file .github/release/test/release.bats, line 555)
#   `mapfile -t failed < <(ci_jobs completed success mobile; echo 'mobile completed failure')' failed with status 127
# .github/release/test/release.bats: line 555: mapfile: command not found
not ok 54 the tag's run at the full level, whose app integration test jobs skip their work and report success, lets the Release go on
# (in test file .github/release/test/release.bats, line 577)
#   `mapfile -t jobs < <(ci_jobs completed success; for shard in 1 2 3 4; do echo "mobile-tests ($shard/4) completed success"; done)' failed with status 127
# .github/release/test/release.bats: line 577: mapfile: command not found
not ok 55 a run started by hand or by the nightly is not read, on the tag or on a Main, whichever way it ended
# (in test file .github/release/test/release.bats, line 589)
#   `mapfile -t failed < <(ci_jobs completed success; echo 'mobile-tests (2/4) completed failure')' failed with status 127
# .github/release/test/release.bats: line 589: mapfile: command not found
not ok 56 a nightly run still going on the commit, or none at all, holds up no Release
# (in test file .github/release/test/release.bats, line 616)
#   `mapfile -t passed < <(ci_jobs completed success; echo 'mobile-tests (1/4) completed success')' failed with status 127
# .github/release/test/release.bats: line 616: mapfile: command not found
not ok 57 a run started by hand on the tag does not stand for the tag's own run, which is waited for
# (in test file .github/release/test/release.bats, line 630)
#   `mapfile -t jobs < <(ci_jobs completed success)' failed with status 127
# .github/release/test/release.bats: line 630: mapfile: command not found
not ok 58 a job that failed in a Main's run but still runs on the tag's is waited for, and one success of each job is enough
# (in test file .github/release/test/release.bats, line 644)
#   `mapfile -t branch_jobs < <(ci_jobs completed success mobile; echo 'mobile completed failure')' failed with status 127
# .github/release/test/release.bats: line 644: mapfile: command not found
not ok 59 a run that has not listed its jobs yet keeps a job that failed elsewhere waiting
# (in test file .github/release/test/release.bats, line 659)
#   `mapfile -t branch_jobs < <(ci_jobs completed success mobile; echo 'mobile completed failure')' failed with status 127
# .github/release/test/release.bats: line 659: mapfile: command not found
not ok 60 a job that failed in a Main's run is waited for until GitHub lists the tag's run
# (in test file .github/release/test/release.bats, line 674)
#   `mapfile -t branch_jobs < <(ci_jobs completed success mobile; echo 'mobile completed failure')' failed with status 127
# .github/release/test/release.bats: line 674: mapfile: command not found
not ok 62 a run cancelled by a newer push to its branch is waited for, not failed
# (in test file .github/release/test/release.bats, line 699)
#   `mapfile -t jobs < <(ci_jobs completed success flow-tests; echo 'flow-tests completed cancelled')' failed with status 127
# .github/release/test/release.bats: line 699: mapfile: command not found
not ok 63 GitHub not answering is waited for
# (in test file .github/release/test/release.bats, line 711)
#   `mapfile -t jobs < <(ci_jobs completed success)' failed with status 127
# .github/release/test/release.bats: line 711: mapfile: command not found
not ok 72 after a rollout, only the generated ConfigMaps and Secrets that no Deployment and no pod names, and that are not new, are chosen for deletion
# (in test file .github/release/test/release.bats, line 883)
#   `now=$(date -u -d 2026-11-13T03:00:00Z +%s)' failed
# date: illegal option -- d
```

Counted from its lines: 117 `ok` and 19 `not ok` of 136. Tests 1–28 are `infra/deploy`'s, all `ok`; 29–72 are `.github/release`'s, 25 `ok` and 19 `not ok`; 73–127 are `.github/ci`'s, all `ok`; 128–136 are `infra/production/terraform/fluent-bit-pipeline`'s, all `ok`. The 19 `not ok` are all in `.github/release/test/release.bats`.

The causes, from the lines above: 13 tests call `mapfile`, which macOS's `/bin/bash` 3.2 lacks (it exists from bash 4); 1 calls GNU `date -d`, which BSD `date` lacks. `not ok 29` and `not ok 39` fail at the same assertions as `not ok 28` and `not ok 38` in the Iteration 3 run, where running `release.sh` with macOS's `/bin/bash` 3.2.57 showed the causes ([Iteration 3 Coverage Details](https://github.com/snuhcs-course/swpp-2026-project-team-09/wiki/Testing-Documentation-%E2%80%93-Iteration-3-Coverage-Details#66-infra-bats-the-failing-tests-output), 6.6): for `not ok 29`, bash before 4.4 treats an empty array as unset under `set -u`; for `not ok 39`, bash 3.2 has no associative arrays (`local -A`). They were not rerun outside bats at `0c7bd80f`. `not ok 47`, `not ok 48` and `not ok 49` are new in Iteration 5; after its TAP, bats printed 2 warnings (BW01) that `run`'s command, `release.sh upload-update-sourcemaps`, exited with code 127, "Command not found". Run outside bats after the measurement with macOS's `/bin/bash` 3.2.57, the three variables of these tests set to stand-ins, `release.sh upload-update-sourcemaps` showed the causes: for `not ok 47`, `release.sh` itself calls `mapfile` (its line 544) once the export folder exists, so `release.sh upload-update-sourcemaps` stops with "mapfile: command not found" and exits 127 where the test expects 0; for `not ok 48`, the same `mapfile` at `release.sh` line 544 makes it exit 127 where the test expects 1; for `not ok 49`, with no export folder, the list of bundles stays empty, and bash before 4.4 treats an empty array as unset under `set -u`: `release.sh` printed "bundles[@]: unbound variable" and exited 0 where the test expects 1.

In CI run [47151221968](https://github.com/snuhcs-course/swpp-2026-project-team-09/actions/runs/47151221968) at the same commit, the main line's push run, on Ubuntu 26.04 with bats 1.13.0, the job `deploy-scripts` printed `ok` for all 28 tests of `bats --recursive infra/deploy`, `release-script` for all 99 of `bats --recursive .github/release .github/ci`, and `terraform` for all 9 of `bats --recursive fluent-bit-pipeline`, run in `infra/production/terraform`.

### 6.9 infra: manifest checks

targets.sh prints one `ok:` or `not ok:` line per check, and a line `<n> failed` only when a check fails. Its whole output, 53 lines, 50 `ok:` and 1 `not ok:`, and the line `1 failed`; exit 1. The temporary path that `sed` printed at the start of its message is shown as `<tmp>`, as in 2.2, and nothing else is changed:

```
ok: main-server renders
ok: socket-server renders
ok: worker-server renders
ok: admin renders
ok: all renders
ok: main-server holds the shared objects and its servers' Deployments and Services
ok: main-server sets its servers' images and leaves redis:8
ok: main-server refers only to its ConfigMap and its Secret
ok: main-server holds only objects in snunow
ok: socket-server holds the shared objects and its servers' Deployments and Services
ok: socket-server sets its servers' images and leaves redis:8
ok: socket-server refers only to its ConfigMap and its Secret
ok: socket-server holds only objects in snunow
ok: worker-server holds the shared objects and its servers' Deployments and Services
ok: worker-server sets its servers' images and leaves redis:8
ok: worker-server refers only to its ConfigMap and its Secret
ok: worker-server holds only objects in snunow
ok: admin holds the shared objects and its servers' Deployments and Services
ok: admin sets its servers' images and leaves redis:8
ok: admin refers only to its ConfigMap and its Secret
ok: admin holds only objects in snunow
ok: all holds the shared objects and its servers' Deployments and Services
ok: all sets its servers' images and leaves redis:8
ok: all refers only to its ConfigMap and its Secret
ok: all holds only objects in snunow
ok: main-server names its ConfigMap and Secret as all does
ok: main-server holds the same policies as all
ok: socket-server names its ConfigMap and Secret as all does
ok: socket-server holds the same policies as all
ok: worker-server names its ConfigMap and Secret as all does
ok: worker-server holds the same policies as all
ok: admin names its ConfigMap and Secret as all does
ok: admin holds the same policies as all
ok: all's policies allow exactly the listed connections
ok: every Service's port is its pods' container port
ok: main-server passes the main server OPENROUTER_API_KEY and LLM_KEYS from the Secret
ok: main-server passes the main server SENTRY_WEBHOOK_SECRET and APP_CRASH_SLACK_WEBHOOK from the Secret
ok: main-server passes the main server POSTHOG_PROJECT_TOKEN from the Secret, empty while its parameter is absent
ok: all passes the main server OPENROUTER_API_KEY and LLM_KEYS from the Secret
ok: all passes the main server SENTRY_WEBHOOK_SECRET and APP_CRASH_SLACK_WEBHOOK from the Secret
ok: all passes the main server POSTHOG_PROJECT_TOKEN from the Secret, empty while its parameter is absent
sed: 1: "<tmp> ...": invalid command code f
not ok: main-server passes the main server a stored POSTHOG_PROJECT_TOKEN from the Secret
ok: main-server sets main-server's LOG_FORMAT to json
ok: all sets main-server's LOG_FORMAT to json
ok: socket-server sets socket-server's LOG_FORMAT to json
ok: all sets socket-server's LOG_FORMAT to json
ok: worker-server sets worker-server's LOG_FORMAT to json
ok: all sets worker-server's LOG_FORMAT to json
ok: git ignores secrets.env
ok: git ignores access-token-private-key.pem
ok: git ignores access-token-public-key.pem
1 failed
```

The failed check copies the manifests and stores a stand-in token with `sed -i 's/…/…/' <file>` (`infra/production/k8s/test/targets.sh` line 172, added in [PR #601](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/601), 2026-11-26): GNU `sed -i` takes no suffix, while macOS's BSD `sed` reads the script as the suffix and the file name as the script, hence the "invalid command code" line printed before the `not ok:` line.

In the same CI run, [47151221968](https://github.com/snuhcs-course/swpp-2026-project-team-09/actions/runs/47151221968), the job `manifests` printed `ok:` for all 51 checks of `infra/production/k8s/test/targets.sh`, on Ubuntu with GNU sed.
