# Testing Documentation – Iteration 4 Coverage Details

The details behind [Testing Documentation](https://github.com/snuhcs-course/swpp-2026-project-team-09/wiki/Testing-Documentation), 2.2 Results, Iteration 4: coverage per folder and per file, the unit-only runs, every test file, and the outputs that 2.2 points to. All figures are from one run at [`dc4336b4`](https://github.com/snuhcs-course/swpp-2026-project-team-09/commit/dc4336b491979781ae5f19b86240fd43c1f67a1a) on `4.0/Main`, the squash merge of [PR #374](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/374), 2026-11-20, 17:50–20:27 KST, on a MacBook Air (Apple M2, 24 GB, macOS 27.2.1) with Node 24.14.0 and pnpm 12.6.0. The commands are in [Testing Documentation](https://github.com/snuhcs-course/swpp-2026-project-team-09/wiki/Testing-Documentation), 2.1, Reproducible commands. The Iteration 3 run's details stay on [Testing Documentation – Iteration 3 Coverage Details](https://github.com/snuhcs-course/swpp-2026-project-team-09/wiki/Testing-Documentation-%E2%80%93-Iteration-3-Coverage-Details). Pull requests merged into `4.0/Main` after the run, [#376](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/376), [#377](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/377) and [#378](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/378), are not in these figures.

**Outcome:** every coverage target is met on the whole suite, and flow-tests and the end-to-end journeys pass. One goal is not met: the device runs, whose 3 of 3 flows fail at the 학과 step that PR #372 removed (6.4); run without that step, all 3 pass (6.5). Tests fail in main-server (1, 6.1) and mobile (1, 6.2). Infra's bats tests pass 114 of 114 in CI at the same commit and 102 of 114 on the Mac, where macOS's bash and `date` lack features they use, and its 47 manifest checks pass.

## Contents

1. [How to read this page](#1-how-to-read-this-page)
2. [Coverage per folder](#2-coverage-per-folder): [main-server](#21-main-server) · [match-server](#22-match-server) · [socket-server](#23-socket-server) · [worker-server](#24-worker-server) · [admin](#25-admin) · [mobile](#26-mobile)
3. [Coverage per file](#3-coverage-per-file): [main-server](#31-main-server) · [match-server](#32-match-server) · [socket-server](#33-socket-server) · [worker-server](#34-worker-server) · [admin](#35-admin) · [mobile](#36-mobile)
4. [Unit-only coverage](#4-unit-only-coverage)
5. [Every test file](#5-every-test-file): [main-server](#51-main-server) · [match-server](#52-match-server) · [socket-server](#53-socket-server) · [worker-server](#54-worker-server) · [admin](#55-admin) · [mobile](#56-mobile) · [flow-tests](#57-flow-tests) · [mobile: device runs](#58-mobile-device-runs) · [infra: bats](#59-infra-bats)
6. [Other outputs of the run](#6-other-outputs-of-the-run): [main-server: the failing test](#61-main-server-the-failing-test) · [mobile (Jest): the failing tests](#62-mobile-jest-the-failing-tests) · [mobile (Jest): warnings in the log](#63-mobile-jest-warnings-in-the-log) · [mobile: device runs, the JUnit report](#64-mobile-device-runs-the-junit-report) · [mobile: device runs without the 학과 step](#65-mobile-device-runs-without-the-학과-step) · [flow-tests: JUnit totals](#66-flow-tests-junit-totals) · [flow-tests: admin UI, JUnit totals](#67-flow-tests-admin-ui-junit-totals) · [infra: bats, the failing tests' output](#68-infra-bats-the-failing-tests-output) · [infra: manifest checks](#69-infra-manifest-checks) · [match-server: one line that varies between runs](#610-match-server-one-line-that-varies-between-runs)

## 1. How to read this page

- **Whole suite** is `pnpm test:cov` in each package: its unit and integration tests together. Every target in 2.1 is judged on it, and its package totals are the Actual column of 2.2's summary table. **Unit-only** is `pnpm test:cov:unit`: only the package's unit-level tests, with the same coverage settings and no target.
- **Coverage cells** read `% (covered/total)`, floored to two decimals as the coverage tools print them. `—` means there is nothing to count (0 of 0), which the HTML reports show as 100 %. The four columns are the tools' four measures: statements, branches, functions and lines.
- **Files measured:** every `.ts` and `.tsx` file under each package's `src/`, except `src/generated/**` (main-server's and match-server's Prisma Client, which `pnpm install` generates and git does not track) and `.d.ts` declarations. Files that no test loads are listed too, at 0 %.
- Sections 2 and 3 give the whole suite only. The unit-only figures are per package and per file set, in section 4.

### 1.1 How the outputs were copied

Each block below is the tool's own text output, copied verbatim from the run at [`dc4336b4`](https://github.com/snuhcs-course/swpp-2026-project-team-09/commit/dc4336b491979781ae5f19b86240fd43c1f67a1a). Terminal colour codes are stripped and nothing else is changed; where a line is left out, the text says which. In the run, the Vitest and Jest commands also had reporter flags that save a JSON or JUnit copy of the results (for example `pnpm test:cov --reporter=default --reporter=json --outputFile.json=…`, and `--json --outputFile=…` for Jest); those flags change no figure. mobile's run also had `--maxWorkers=4`, which changes no figure either: a first run beside the AI evaluations, on a machine short of memory, was stopped after 7 test files timed out, and the run reported here ran alone.

Vitest (the four servers, admin and flow-tests) prints its test summary (Test Files, Tests, Start at, Duration) and then the coverage summary; Jest (mobile) prints the coverage summary first and then its test summary (Test Suites, Tests, Snapshots, Time); the one line in each that names the run's JSON report file is left out. The coverage tools floor each percentage to two decimals and drop trailing zeros, with covered/total beside it; Duration and Time are the runners' own timings. After each coverage block comes the table that `node ../scripts/coverage-by-file-set.ts coverage/coverage-summary.json` printed in the same package after that run, before the next one: each file set of the coverage goals, and the sets reported for the unit-only runs, with its file count and the same floored figures, written with two decimals, a space before %, and `– (0/0)` where a set has nothing to count.

## 2. Coverage per folder

Each package's folders, as its HTML coverage report lists them. A folder's figures sum the files directly in it, not those of its subfolders. The last row is the package total, the coverage tool's own. Whole suite, `pnpm test:cov`.

### 2.1 main-server

457 files in 69 folders.

| Folder | Files | Statements % | Branches % | Functions % | Lines % |
|---|---:|---:|---:|---:|---:|
| `src` | 7 | 2.38 (4/168) | 6.25 (3/48) | 5.26 (2/38) | 2.58 (4/155) |
| `src/administrators` | 3 | 100.00 (33/33) | 90.00 (9/10) | 100.00 (16/16) | 100.00 (31/31) |
| `src/administrators/dto` | 2 | 100.00 (2/2) | — (0/0) | 100.00 (1/1) | 100.00 (2/2) |
| `src/assistant` | 18 | 95.89 (350/365) | 93.51 (202/216) | 99.09 (109/110) | 95.88 (326/340) |
| `src/assistant/chat` | 1 | 100.00 (27/27) | 100.00 (18/18) | 100.00 (9/9) | 100.00 (27/27) |
| `src/assistant/dto` | 4 | 100.00 (42/42) | 93.33 (14/15) | 100.00 (9/9) | 100.00 (40/40) |
| `src/assistant/events` | 5 | 98.00 (197/201) | 89.37 (185/207) | 100.00 (63/63) | 97.87 (184/188) |
| `src/assistant/free-time` | 12 | 98.40 (370/376) | 89.78 (246/274) | 98.56 (137/139) | 98.83 (339/343) |
| `src/assistant/gathering` | 18 | 98.28 (974/991) | 92.06 (858/932) | 98.03 (300/306) | 98.41 (871/885) |
| `src/assistant/interests` | 1 | 80.00 (12/15) | 50.00 (2/4) | 100.00 (5/5) | 80.00 (12/15) |
| `src/assistant/library` | 17 | 96.34 (739/767) | 87.32 (675/773) | 99.50 (200/201) | 96.12 (695/723) |
| `src/assistant/lookup` | 32 | 97.82 (1172/1198) | 90.14 (915/1015) | 98.26 (340/346) | 97.85 (1095/1119) |
| `src/assistant/recruiting` | 8 | 95.03 (364/383) | 81.18 (302/372) | 98.41 (124/126) | 94.84 (331/349) |
| `src/assistant/refusals` | 5 | 100.00 (130/130) | 95.19 (99/104) | 100.00 (46/46) | 100.00 (114/114) |
| `src/assistant/tools` | 16 | 98.36 (301/306) | 92.33 (253/274) | 100.00 (102/102) | 98.24 (280/285) |
| `src/assistant/tutorial` | 2 | 100.00 (14/14) | 91.66 (11/12) | 100.00 (5/5) | 100.00 (13/13) |
| `src/auth` | 12 | 95.36 (185/194) | 91.95 (80/87) | 95.45 (42/44) | 95.33 (184/193) |
| `src/auth/dto` | 6 | 100.00 (2/2) | — (0/0) | — (0/0) | 100.00 (2/2) |
| `src/collection` | 4 | 100.00 (20/20) | 84.61 (11/13) | 100.00 (11/11) | 100.00 (20/20) |
| `src/collection/dto` | 2 | 100.00 (1/1) | — (0/0) | — (0/0) | 100.00 (1/1) |
| `src/common` | 28 | 99.08 (216/218) | 95.45 (63/66) | 98.86 (87/88) | 99.02 (203/205) |
| `src/demo` | 4 | 97.39 (112/115) | 74.46 (35/47) | 100.00 (38/38) | 97.22 (105/108) |
| `src/friends` | 9 | 99.54 (221/222) | 91.39 (85/93) | 100.00 (83/83) | 99.53 (213/214) |
| `src/friends/dto` | 2 | 100.00 (10/10) | 75.00 (3/4) | 100.00 (4/4) | 100.00 (10/10) |
| `src/global-events` | 25 | 98.12 (1152/1174) | 92.80 (826/890) | 98.98 (390/394) | 98.03 (1049/1070) |
| `src/global-events/dto` | 6 | 100.00 (34/34) | 94.87 (37/39) | 100.00 (15/15) | 100.00 (32/32) |
| `src/global-settings` | 6 | 98.37 (121/123) | 92.30 (60/65) | 100.00 (34/34) | 98.30 (116/118) |
| `src/global-settings/dto` | 1 | 100.00 (1/1) | — (0/0) | — (0/0) | 100.00 (1/1) |
| `src/health` | 2 | 100.00 (12/12) | — (0/0) | 100.00 (5/5) | 100.00 (12/12) |
| `src/interests` | 7 | 92.77 (154/166) | 82.14 (46/56) | 96.42 (54/56) | 92.81 (142/153) |
| `src/interests/dto` | 1 | 100.00 (2/2) | — (0/0) | — (0/0) | 100.00 (2/2) |
| `src/invite-links` | 6 | 100.00 (62/62) | 95.00 (19/20) | 100.00 (20/20) | 100.00 (62/62) |
| `src/invite-links/dto` | 1 | — (0/0) | — (0/0) | — (0/0) | — (0/0) |
| `src/library` | 14 | 94.79 (510/538) | 85.32 (221/259) | 97.04 (164/169) | 94.78 (473/499) |
| `src/library/dto` | 2 | 100.00 (4/4) | — (0/0) | — (0/0) | 100.00 (4/4) |
| `src/lobby` | 3 | 100.00 (11/11) | 50.00 (2/4) | 100.00 (4/4) | 100.00 (11/11) |
| `src/lobby/dto` | 1 | — (0/0) | — (0/0) | — (0/0) | — (0/0) |
| `src/location-sharing` | 9 | 99.59 (248/249) | 96.37 (133/138) | 100.00 (70/70) | 99.57 (232/233) |
| `src/location-sharing/dto` | 3 | 100.00 (5/5) | — (0/0) | — (0/0) | 100.00 (5/5) |
| `src/matching` | 5 | 100.00 (114/114) | 95.83 (46/48) | 100.00 (30/30) | 100.00 (112/112) |
| `src/matching/dto` | 2 | 100.00 (9/9) | — (0/0) | 100.00 (1/1) | 100.00 (9/9) |
| `src/menus` | 6 | 100.00 (73/73) | 85.00 (17/20) | 100.00 (31/31) | 100.00 (69/69) |
| `src/menus/dto` | 2 | 100.00 (18/18) | 100.00 (2/2) | 100.00 (10/10) | 100.00 (15/15) |
| `src/notifications` | 10 | 97.56 (120/123) | 86.41 (70/81) | 100.00 (38/38) | 97.54 (119/122) |
| `src/notifications/dto` | 1 | — (0/0) | — (0/0) | — (0/0) | — (0/0) |
| `src/parties` | 10 | 98.80 (332/336) | 91.93 (114/124) | 100.00 (103/103) | 98.76 (321/325) |
| `src/parties/dto` | 4 | 100.00 (21/21) | 100.00 (8/8) | 100.00 (12/12) | 100.00 (21/21) |
| `src/places` | 7 | 99.48 (192/193) | 95.37 (103/108) | 100.00 (74/74) | 99.41 (171/172) |
| `src/places/dto` | 3 | 100.00 (4/4) | — (0/0) | 100.00 (2/2) | 100.00 (4/4) |
| `src/plans` | 13 | 97.05 (428/441) | 91.22 (260/285) | 97.47 (116/119) | 96.86 (402/415) |
| `src/plans/dto` | 4 | 100.00 (6/6) | — (0/0) | 100.00 (1/1) | 100.00 (6/6) |
| `src/push` | 5 | 90.47 (76/84) | 72.22 (26/36) | 87.50 (21/24) | 91.02 (71/78) |
| `src/push/dto` | 1 | 100.00 (1/1) | — (0/0) | — (0/0) | 100.00 (1/1) |
| `src/quests` | 19 | 98.19 (597/608) | 93.75 (240/256) | 98.21 (220/224) | 98.24 (560/570) |
| `src/quests/dto` | 3 | 100.00 (56/56) | 93.02 (40/43) | 100.00 (22/22) | 100.00 (54/54) |
| `src/shuttle` | 5 | 96.87 (93/96) | 80.76 (21/26) | 97.61 (41/42) | 96.47 (82/85) |
| `src/shuttle/dto` | 4 | 100.00 (9/9) | — (0/0) | 100.00 (3/3) | 100.00 (8/8) |
| `src/study-spaces` | 4 | 97.64 (83/85) | 90.00 (45/50) | 100.00 (20/20) | 97.59 (81/83) |
| `src/study-spaces/dto` | 1 | — (0/0) | — (0/0) | — (0/0) | — (0/0) |
| `src/timetable` | 3 | 97.95 (48/49) | 83.33 (15/18) | 100.00 (22/22) | 97.77 (44/45) |
| `src/timetable-reading` | 10 | 96.85 (492/508) | 84.46 (386/457) | 98.57 (138/140) | 96.75 (447/462) |
| `src/timetable/dto` | 2 | 100.00 (25/25) | 92.30 (12/13) | 100.00 (16/16) | 100.00 (21/21) |
| `src/travel` | 5 | 98.98 (196/198) | 82.95 (73/88) | 100.00 (39/39) | 98.91 (183/185) |
| `src/tutorial` | 6 | 99.38 (161/162) | 96.34 (79/82) | 100.00 (62/62) | 99.33 (149/150) |
| `src/tutorial/dto` | 1 | 100.00 (1/1) | — (0/0) | — (0/0) | 100.00 (1/1) |
| `src/users` | 5 | 98.24 (56/57) | 91.66 (33/36) | 100.00 (22/22) | 98.18 (54/55) |
| `src/users/dto` | 5 | 100.00 (16/16) | 100.00 (6/6) | 100.00 (9/9) | 100.00 (15/15) |
| `src/walking-route` | 3 | 100.00 (28/28) | 87.50 (7/8) | 100.00 (7/7) | 100.00 (27/27) |
| `src/walking-route/dto` | 3 | 100.00 (13/13) | 100.00 (3/3) | 100.00 (5/5) | 100.00 (11/11) |
| **total** | 457 | 96.23 (11082/11515) | 89.37 (7019/7853) | 97.77 (3554/3635) | 96.22 (10301/10705) |

### 2.2 match-server

19 files in 5 folders.

| Folder | Files | Statements % | Branches % | Functions % | Lines % |
|---|---:|---:|---:|---:|---:|
| `src` | 2 | 28.57 (2/7) | — (0/0) | 0.00 (0/1) | 28.57 (2/7) |
| `src/common` | 5 | 100.00 (24/24) | 84.61 (11/13) | 100.00 (7/7) | 100.00 (23/23) |
| `src/health` | 2 | 100.00 (9/9) | — (0/0) | 100.00 (4/4) | 100.00 (8/8) |
| `src/matching` | 9 | 97.15 (205/211) | 83.33 (45/54) | 96.72 (59/61) | 97.46 (192/197) |
| `src/matching/dto` | 1 | 100.00 (3/3) | 100.00 (5/5) | 100.00 (1/1) | 100.00 (3/3) |
| **total** | 19 | 95.66 (243/254) | 84.72 (61/72) | 95.94 (71/74) | 95.79 (228/238) |

### 2.3 socket-server

20 files in 9 folders.

| Folder | Files | Statements % | Branches % | Functions % | Lines % |
|---|---:|---:|---:|---:|---:|
| `src` | 2 | 20.00 (2/10) | — (0/0) | 0.00 (0/1) | 20.00 (2/10) |
| `src/common` | 3 | 90.90 (10/11) | 100.00 (2/2) | 100.00 (3/3) | 90.90 (10/11) |
| `src/health` | 2 | 100.00 (10/10) | — (0/0) | 100.00 (4/4) | 100.00 (9/9) |
| `src/shuttle` | 3 | 100.00 (10/10) | 50.00 (2/4) | 100.00 (3/3) | 100.00 (10/10) |
| `src/shuttle/dto` | 1 | — (0/0) | — (0/0) | — (0/0) | — (0/0) |
| `src/signals` | 3 | 100.00 (17/17) | 80.00 (8/10) | 100.00 (4/4) | 100.00 (16/16) |
| `src/signals/dto` | 1 | — (0/0) | — (0/0) | — (0/0) | — (0/0) |
| `src/users` | 4 | 100.00 (32/32) | 84.61 (11/13) | 100.00 (15/15) | 100.00 (32/32) |
| `src/users/dto` | 1 | — (0/0) | — (0/0) | — (0/0) | — (0/0) |
| **total** | 20 | 90.00 (81/90) | 79.31 (23/29) | 96.66 (29/30) | 89.77 (79/88) |

### 2.4 worker-server

43 files in 9 folders.

| Folder | Files | Statements % | Branches % | Functions % | Lines % |
|---|---:|---:|---:|---:|---:|
| `src` | 5 | 46.66 (21/45) | 38.88 (7/18) | 62.50 (5/8) | 44.18 (19/43) |
| `src/common` | 10 | 83.18 (94/113) | 54.16 (13/24) | 78.57 (22/28) | 83.63 (92/110) |
| `src/event` | 10 | 98.88 (354/358) | 93.57 (233/249) | 100.00 (81/81) | 98.84 (343/347) |
| `src/event/dto` | 2 | 100.00 (3/3) | — (0/0) | — (0/0) | 100.00 (3/3) |
| `src/health` | 2 | 100.00 (11/11) | 100.00 (2/2) | 100.00 (4/4) | 100.00 (11/11) |
| `src/menu` | 7 | 100.00 (114/114) | 92.42 (61/66) | 100.00 (48/48) | 100.00 (106/106) |
| `src/menu/dto` | 1 | 100.00 (2/2) | — (0/0) | — (0/0) | 100.00 (2/2) |
| `src/shuttle` | 4 | 100.00 (53/53) | 100.00 (22/22) | 100.00 (17/17) | 100.00 (53/53) |
| `src/shuttle/dto` | 2 | — (0/0) | — (0/0) | — (0/0) | — (0/0) |
| **total** | 43 | 93.27 (652/699) | 88.71 (338/381) | 95.16 (177/186) | 93.18 (629/675) |

### 2.5 admin

51 files in 17 folders.

| Folder | Files | Statements % | Branches % | Functions % | Lines % |
|---|---:|---:|---:|---:|---:|
| `src` | 5 | 59.09 (65/110) | 75.67 (28/37) | 50.98 (26/51) | 58.71 (64/109) |
| `src/app` | 1 | 0.00 (0/2) | — (0/0) | 0.00 (0/1) | 0.00 (0/2) |
| `src/app/(signed-in)` | 5 | 91.89 (34/37) | 88.63 (39/44) | 89.47 (17/19) | 91.89 (34/37) |
| `src/app/(signed-in)/administrators` | 4 | 90.69 (39/43) | 78.12 (25/32) | 100.00 (12/12) | 90.00 (36/40) |
| `src/app/(signed-in)/collection` | 1 | 100.00 (22/22) | 87.50 (28/32) | 100.00 (11/11) | 100.00 (22/22) |
| `src/app/(signed-in)/events` | 4 | 71.91 (64/89) | 82.50 (66/80) | 87.09 (27/31) | 71.59 (63/88) |
| `src/app/(signed-in)/events/[id]` | 5 | 93.75 (135/144) | 82.87 (121/146) | 100.00 (54/54) | 93.18 (123/132) |
| `src/app/(signed-in)/events/new` | 3 | 86.48 (32/37) | 65.38 (17/26) | 100.00 (10/10) | 85.71 (30/35) |
| `src/app/(signed-in)/places` | 3 | 32.32 (32/99) | 35.13 (13/37) | 57.57 (19/33) | 29.78 (28/94) |
| `src/app/(signed-in)/queue` | 3 | 95.34 (41/43) | 73.52 (25/34) | 100.00 (18/18) | 94.87 (37/39) |
| `src/app/(signed-in)/settings` | 4 | 94.54 (52/55) | 66.66 (30/45) | 95.83 (23/24) | 96.00 (48/50) |
| `src/app/(signed-in)/users` | 3 | 100.00 (14/14) | 83.33 (5/6) | 100.00 (9/9) | 100.00 (12/12) |
| `src/app/(signed-in)/users/[id]` | 3 | 90.16 (55/61) | 70.96 (22/31) | 96.15 (25/26) | 89.09 (49/55) |
| `src/app/health` | 1 | 100.00 (7/7) | 100.00 (4/4) | 100.00 (3/3) | 100.00 (5/5) |
| `src/app/health/live` | 1 | 0.00 (0/1) | — (0/0) | 0.00 (0/1) | 0.00 (0/1) |
| `src/app/health/ready` | 1 | 0.00 (0/6) | 0.00 (0/2) | 0.00 (0/2) | 0.00 (0/6) |
| `src/app/sign-in` | 4 | 81.63 (40/49) | 77.77 (35/45) | 90.90 (10/11) | 81.63 (40/49) |
| **total** | 51 | 77.16 (632/819) | 76.20 (458/601) | 83.54 (264/316) | 76.15 (591/776) |

### 2.6 mobile

723 files in 71 folders.

| Folder | Files | Statements % | Branches % | Functions % | Lines % |
|---|---:|---:|---:|---:|---:|
| `src` | 5 | 75.32 (58/77) | 75.00 (27/36) | 86.11 (31/36) | 79.16 (57/72) |
| `src/api` | 37 | 98.11 (365/372) | 94.23 (98/104) | 97.02 (228/235) | 98.26 (339/345) |
| `src/api/mock` | 19 | 73.49 (660/898) | 62.00 (297/479) | 72.87 (317/435) | 73.63 (567/770) |
| `src/api/mock/data` | 47 | 92.80 (232/250) | 73.11 (68/93) | 100.00 (57/57) | 92.71 (229/247) |
| `src/api/quest-parts` | 13 | 99.12 (113/114) | 89.06 (57/64) | 100.00 (58/58) | 99.02 (102/103) |
| `src/api/server` | 30 | 97.85 (592/605) | 97.71 (811/830) | 98.01 (346/353) | 97.78 (575/588) |
| `src/app` | 10 | 52.63 (20/38) | 62.50 (20/32) | 66.66 (8/12) | 52.63 (20/38) |
| `src/app/(signed-in)` | 8 | 100.00 (42/42) | 96.66 (29/30) | 100.00 (17/17) | 100.00 (42/42) |
| `src/app/(signed-in)/(tabs)` | 5 | 100.00 (16/16) | 100.00 (7/7) | 100.00 (12/12) | 100.00 (16/16) |
| `src/app/(signed-in)/boards` | 2 | 100.00 (4/4) | 75.00 (3/4) | 100.00 (2/2) | 100.00 (4/4) |
| `src/app/(signed-in)/invite` | 1 | 100.00 (2/2) | — (0/0) | 100.00 (1/1) | 100.00 (2/2) |
| `src/app/(signed-in)/me` | 4 | 100.00 (4/4) | — (0/0) | 100.00 (4/4) | 100.00 (4/4) |
| `src/app/(signed-in)/me/friends` | 3 | 100.00 (3/3) | — (0/0) | 100.00 (3/3) | 100.00 (3/3) |
| `src/app/(signed-in)/me/timetable` | 2 | 100.00 (3/3) | 100.00 (2/2) | 100.00 (2/2) | 100.00 (3/3) |
| `src/app/(signed-in)/post` | 1 | 100.00 (2/2) | — (0/0) | 100.00 (1/1) | 100.00 (2/2) |
| `src/app/(signed-in)/room` | 1 | 100.00 (2/2) | — (0/0) | 100.00 (1/1) | 100.00 (2/2) |
| `src/app/legal` | 1 | 100.00 (2/2) | 100.00 (2/2) | 100.00 (1/1) | 100.00 (2/2) |
| `src/auth` | 5 | 94.69 (125/132) | 93.06 (94/101) | 90.62 (29/32) | 94.65 (124/131) |
| `src/catalogue` | 4 | 85.33 (64/75) | 50.00 (2/4) | 78.57 (33/42) | 87.67 (64/73) |
| `src/design-system` | 37 | 99.20 (499/503) | 97.77 (572/585) | 100.00 (162/162) | 99.18 (488/492) |
| `src/features/assistant` | 29 | 98.55 (1093/1109) | 92.15 (822/892) | 99.07 (427/431) | 98.38 (976/992) |
| `src/features/dining` | 2 | 98.57 (69/70) | 94.44 (51/54) | 100.00 (29/29) | 98.30 (58/59) |
| `src/features/events` | 3 | 98.68 (75/76) | 86.41 (70/81) | 100.00 (36/36) | 98.59 (70/71) |
| `src/features/first-run` | 2 | 97.87 (46/47) | 97.05 (33/34) | 94.11 (16/17) | 100.00 (44/44) |
| `src/features/friends` | 11 | 96.22 (102/106) | 96.55 (84/87) | 93.87 (46/49) | 96.90 (94/97) |
| `src/features/interests` | 2 | 100.00 (18/18) | 100.00 (4/4) | 100.00 (9/9) | 100.00 (15/15) |
| `src/features/map` | 14 | 99.30 (429/432) | 92.55 (373/403) | 99.43 (176/177) | 99.47 (381/383) |
| `src/features/notifications` | 3 | 98.07 (51/52) | 96.07 (49/51) | 100.00 (32/32) | 97.72 (43/44) |
| `src/features/parties` | 3 | 93.75 (15/16) | 90.90 (10/11) | 90.00 (9/10) | 92.85 (13/14) |
| `src/features/party` | 8 | 98.05 (303/309) | 83.13 (286/344) | 99.27 (136/137) | 98.19 (272/277) |
| `src/features/places` | 3 | 94.11 (48/51) | 84.21 (32/38) | 95.23 (20/21) | 95.83 (46/48) |
| `src/features/private-zones` | 3 | 96.47 (82/85) | 78.57 (22/28) | 100.00 (24/24) | 95.94 (71/74) |
| `src/features/quests` | 11 | 98.72 (310/314) | 93.98 (297/316) | 100.00 (108/108) | 98.59 (281/285) |
| `src/features/sharing` | 1 | 96.29 (26/27) | 100.00 (6/6) | 90.90 (10/11) | 100.00 (24/24) |
| `src/features/shuttle` | 3 | 99.28 (139/140) | 80.00 (60/75) | 100.00 (45/45) | 99.23 (129/130) |
| `src/features/study` | 2 | 88.13 (52/59) | 71.11 (32/45) | 92.85 (26/28) | 86.79 (46/53) |
| `src/features/tab-tour` | 2 | 95.00 (38/40) | 92.59 (25/27) | 90.90 (10/11) | 97.36 (37/38) |
| `src/features/timetable` | 8 | 97.38 (335/344) | 85.64 (179/209) | 99.21 (126/127) | 97.48 (310/318) |
| `src/features/timetable-ocr` | 17 | 96.29 (936/972) | 83.33 (725/870) | 97.35 (221/227) | 96.00 (842/877) |
| `src/features/tutorial` | 4 | 96.92 (126/130) | 93.75 (90/96) | 100.00 (54/54) | 96.49 (110/114) |
| `src/hooks` | 6 | 98.96 (96/97) | 87.17 (34/39) | 100.00 (42/42) | 98.95 (95/96) |
| `src/library` | 18 | 95.28 (505/530) | 88.55 (209/236) | 96.49 (165/171) | 95.76 (498/520) |
| `src/library/cards` | 11 | 99.61 (258/259) | 88.07 (192/218) | 99.22 (128/129) | 99.56 (230/231) |
| `src/live` | 5 | 93.66 (133/142) | 84.00 (84/100) | 97.95 (48/49) | 93.47 (129/138) |
| `src/map` | 13 | 98.10 (414/422) | 95.49 (297/311) | 97.14 (136/140) | 98.24 (392/399) |
| `src/navigation` | 2 | 92.50 (37/40) | 85.00 (17/20) | 100.00 (14/14) | 92.30 (36/39) |
| `src/position` | 11 | 90.15 (293/325) | 85.63 (149/174) | 86.53 (90/104) | 90.41 (283/313) |
| `src/push` | 6 | 98.12 (209/213) | 98.11 (104/106) | 96.72 (59/61) | 98.12 (209/213) |
| `src/screens` | 14 | 83.01 (259/312) | 69.42 (84/121) | 82.17 (83/101) | 83.06 (255/307) |
| `src/screens/events` | 10 | 92.05 (139/151) | 83.03 (93/112) | 85.45 (47/55) | 92.66 (139/150) |
| `src/screens/friends` | 10 | 94.56 (261/276) | 83.06 (152/183) | 93.54 (116/124) | 94.57 (244/258) |
| `src/screens/main` | 63 | 97.44 (1789/1836) | 92.51 (1248/1349) | 97.56 (600/615) | 97.54 (1709/1752) |
| `src/screens/main/answer` | 37 | 98.81 (668/676) | 91.71 (620/676) | 98.90 (271/274) | 98.76 (640/648) |
| `src/screens/main/first-run` | 2 | 95.83 (46/48) | 92.85 (13/14) | 92.30 (24/26) | 97.77 (44/45) |
| `src/screens/main/library` | 26 | 95.07 (753/792) | 85.28 (597/700) | 92.19 (260/282) | 95.62 (721/754) |
| `src/screens/main/tutorial` | 18 | 95.89 (514/536) | 88.08 (451/512) | 95.56 (194/203) | 96.23 (485/504) |
| `src/screens/me` | 24 | 92.04 (463/503) | 85.32 (285/334) | 91.00 (182/200) | 91.78 (447/487) |
| `src/screens/me/private-zones` | 5 | 93.98 (125/133) | 83.07 (54/65) | 91.11 (41/45) | 94.44 (119/126) |
| `src/screens/menus` | 1 | 100.00 (34/34) | 97.05 (33/34) | 100.00 (18/18) | 100.00 (30/30) |
| `src/screens/onboarding` | 15 | 93.72 (209/223) | 91.22 (104/114) | 90.62 (87/96) | 94.36 (201/213) |
| `src/screens/party` | 14 | 93.98 (344/366) | 85.93 (281/327) | 95.48 (169/177) | 94.54 (329/348) |
| `src/screens/party/form` | 11 | 96.24 (333/346) | 81.98 (223/272) | 94.48 (120/127) | 97.20 (313/322) |
| `src/screens/place-map` | 1 | 96.29 (26/27) | 83.33 (15/18) | 83.33 (5/6) | 96.29 (26/27) |
| `src/screens/places` | 1 | 96.66 (29/30) | 90.00 (18/20) | 90.90 (10/11) | 96.66 (29/30) |
| `src/screens/quests` | 1 | 100.00 (23/23) | 92.85 (26/28) | 100.00 (11/11) | 100.00 (20/20) |
| `src/screens/room` | 10 | 97.75 (348/356) | 91.63 (285/311) | 96.87 (155/160) | 97.61 (328/336) |
| `src/screens/shell` | 5 | 94.59 (70/74) | 97.36 (37/38) | 88.88 (24/27) | 94.59 (70/74) |
| `src/screens/timetable` | 3 | 95.23 (120/126) | 91.01 (81/89) | 96.77 (60/62) | 94.95 (113/119) |
| `src/session` | 3 | 96.25 (77/80) | 87.27 (48/55) | 100.00 (25/25) | 96.15 (75/78) |
| `src/storage` | 9 | 83.42 (146/175) | 78.01 (110/141) | 88.13 (52/59) | 85.88 (140/163) |
| `src/update` | 2 | 98.71 (77/78) | 97.01 (65/67) | 93.75 (15/16) | 100.00 (76/76) |
| **total** | 723 | 94.80 (15899/16770) | 88.46 (11348/12828) | 94.52 (6124/6479) | 95.03 (14932/15712) |

## 3. Coverage per file

Every measured file (section 1), by path. The file sets of 2.1's coverage goals sum these files; the sets' figures are in 2.2, File-set goals. Whole suite, `pnpm test:cov`.

### 3.1 main-server

457 files.

| File | Statements % | Branches % | Functions % | Lines % |
|---|---:|---:|---:|---:|
| `src/administrators/administrators.controller.ts` | 100.00 (6/6) | — (0/0) | 100.00 (5/5) | 100.00 (5/5) |
| `src/administrators/administrators.module.ts` | 100.00 (2/2) | — (0/0) | — (0/0) | 100.00 (2/2) |
| `src/administrators/administrators.service.ts` | 100.00 (25/25) | 90.00 (9/10) | 100.00 (11/11) | 100.00 (24/24) |
| `src/administrators/dto/administrator.dto.ts` | 100.00 (1/1) | — (0/0) | 100.00 (1/1) | 100.00 (1/1) |
| `src/administrators/dto/register-administrator.dto.ts` | 100.00 (1/1) | — (0/0) | — (0/0) | 100.00 (1/1) |
| `src/app.module.ts` | 100.00 (3/3) | 100.00 (2/2) | 100.00 (1/1) | 100.00 (3/3) |
| `src/assistant/adapter.ts` | 97.59 (81/83) | 96.96 (64/66) | 100.00 (24/24) | 97.50 (78/80) |
| `src/assistant/approval-line.ts` | 100.00 (14/14) | 81.81 (9/11) | 100.00 (4/4) | 100.00 (11/11) |
| `src/assistant/assistant.controller.ts` | 100.00 (25/25) | 100.00 (19/19) | 100.00 (4/4) | 100.00 (25/25) |
| `src/assistant/assistant.module.ts` | 100.00 (4/4) | — (0/0) | 100.00 (2/2) | 100.00 (4/4) |
| `src/assistant/assistant.service.ts` | 100.00 (48/48) | 100.00 (21/21) | 100.00 (9/9) | 100.00 (48/48) |
| `src/assistant/campus-terms.ts` | 100.00 (5/5) | 100.00 (2/2) | 100.00 (3/3) | 100.00 (5/5) |
| `src/assistant/chat/chat-assistant.ts` | 100.00 (27/27) | 100.00 (18/18) | 100.00 (9/9) | 100.00 (27/27) |
| `src/assistant/context-lines.ts` | 66.66 (18/27) | 75.00 (12/16) | 75.00 (3/4) | 68.00 (17/25) |
| `src/assistant/dto/answer.dto.ts` | 100.00 (9/9) | — (0/0) | — (0/0) | 100.00 (9/9) |
| `src/assistant/dto/assistant-messages.dto.ts` | 100.00 (15/15) | 100.00 (6/6) | 100.00 (6/6) | 100.00 (13/13) |
| `src/assistant/dto/lookup.dto.ts` | — (0/0) | — (0/0) | — (0/0) | — (0/0) |
| `src/assistant/dto/plan-input.dto.ts` | 100.00 (18/18) | 88.88 (8/9) | 100.00 (3/3) | 100.00 (18/18) |
| `src/assistant/events/event-answer.ts` | 98.03 (50/51) | 94.82 (55/58) | 100.00 (12/12) | 97.91 (47/48) |
| `src/assistant/events/event-fit.ts` | 100.00 (59/59) | 91.78 (67/73) | 100.00 (21/21) | 100.00 (55/55) |
| `src/assistant/events/event-scene.ts` | 100.00 (47/47) | 90.90 (40/44) | 100.00 (17/17) | 100.00 (43/43) |
| `src/assistant/events/event-tools.ts` | 94.44 (17/18) | 88.88 (16/18) | 100.00 (5/5) | 94.11 (16/17) |
| `src/assistant/events/events-plan.service.ts` | 92.30 (24/26) | 50.00 (7/14) | 100.00 (8/8) | 92.00 (23/25) |
| `src/assistant/facility-booking.ts` | 100.00 (11/11) | 100.00 (6/6) | 100.00 (5/5) | 100.00 (10/10) |
| `src/assistant/feature.ts` | 100.00 (7/7) | — (0/0) | 100.00 (3/3) | 100.00 (6/6) |
| `src/assistant/found-ids.ts` | 100.00 (26/26) | 87.50 (7/8) | 100.00 (13/13) | 100.00 (22/22) |
| `src/assistant/free-time/candidate-fit.ts` | 100.00 (30/30) | 96.77 (30/31) | 100.00 (6/6) | 100.00 (30/30) |
| `src/assistant/free-time/candidates.ts` | 100.00 (44/44) | 91.66 (44/48) | 100.00 (10/10) | 100.00 (44/44) |
| `src/assistant/free-time/free-time-rules.ts` | 100.00 (3/3) | — (0/0) | — (0/0) | 100.00 (3/3) |
| `src/assistant/free-time/free-time-services.ts` | — (0/0) | — (0/0) | — (0/0) | — (0/0) |
| `src/assistant/free-time/free-time-tools.ts` | 100.00 (51/51) | 97.43 (38/39) | 100.00 (16/16) | 100.00 (48/48) |
| `src/assistant/free-time/free-time.ts` | 100.00 (26/26) | 87.50 (14/16) | 100.00 (12/12) | 100.00 (26/26) |
| `src/assistant/free-time/meal-fit.ts` | 96.00 (72/75) | 91.52 (54/59) | 94.28 (33/35) | 98.27 (57/58) |
| `src/assistant/free-time/meal-tools.ts` | 96.84 (92/95) | 74.07 (40/54) | 100.00 (38/38) | 96.42 (81/84) |
| `src/assistant/free-time/restaurant-card.ts` | 100.00 (5/5) | 50.00 (1/2) | 100.00 (3/3) | 100.00 (5/5) |
| `src/assistant/free-time/tool-parts.ts` | 100.00 (17/17) | 100.00 (12/12) | 100.00 (4/4) | 100.00 (17/17) |
| `src/assistant/free-time/travel-boxes.ts` | 100.00 (12/12) | 100.00 (8/8) | 100.00 (8/8) | 100.00 (10/10) |
| `src/assistant/free-time/user-day.service.ts` | 100.00 (18/18) | 100.00 (5/5) | 100.00 (7/7) | 100.00 (18/18) |
| `src/assistant/gathering/answer-words.ts` | 98.03 (50/51) | 89.36 (42/47) | 100.00 (19/19) | 97.67 (42/43) |
| `src/assistant/gathering/gathering.ts` | 100.00 (100/100) | 98.21 (110/112) | 100.00 (33/33) | 100.00 (85/85) |
| `src/assistant/gathering/meal-after-hours.ts` | 100.00 (8/8) | 100.00 (10/10) | 100.00 (2/2) | 100.00 (8/8) |
| `src/assistant/gathering/meal-answer.ts` | 98.64 (146/148) | 94.37 (151/160) | 96.55 (28/29) | 99.27 (137/138) |
| `src/assistant/gathering/meal-menu.ts` | 98.14 (53/54) | 95.83 (46/48) | 100.00 (18/18) | 97.87 (46/47) |
| `src/assistant/gathering/meal-plan.service.ts` | 97.59 (81/83) | 89.09 (49/55) | 100.00 (31/31) | 97.22 (70/72) |
| `src/assistant/gathering/meal-scene.ts` | 100.00 (78/78) | 97.18 (69/71) | 100.00 (17/17) | 100.00 (75/75) |
| `src/assistant/gathering/meet-answer.ts` | 100.00 (34/34) | 100.00 (12/12) | 100.00 (13/13) | 100.00 (31/31) |
| `src/assistant/gathering/meet-gathering.ts` | 100.00 (21/21) | 83.33 (10/12) | 100.00 (13/13) | 100.00 (17/17) |
| `src/assistant/gathering/meet-plan.service.ts` | 96.96 (32/33) | 66.66 (4/6) | 100.00 (11/11) | 96.55 (28/29) |
| `src/assistant/gathering/meet-tools.ts` | 84.37 (27/32) | 66.66 (22/33) | 80.00 (8/10) | 86.20 (25/29) |
| `src/assistant/gathering/missing-inputs.ts` | 100.00 (23/23) | 90.62 (29/32) | 100.00 (5/5) | 100.00 (21/21) |
| `src/assistant/gathering/place-naming.ts` | 100.00 (8/8) | 100.00 (2/2) | 100.00 (6/6) | 100.00 (8/8) |
| `src/assistant/gathering/plan-conditions.ts` | 100.00 (12/12) | 83.33 (10/12) | 100.00 (2/2) | 100.00 (12/12) |
| `src/assistant/gathering/plan-parts.ts` | 100.00 (57/57) | 90.00 (54/60) | 100.00 (17/17) | 100.00 (48/48) |
| `src/assistant/gathering/plan-tools.ts` | 98.52 (67/68) | 92.64 (63/68) | 100.00 (24/24) | 98.41 (62/63) |
| `src/assistant/gathering/unmet-plans.ts` | 100.00 (67/67) | 92.72 (51/55) | 100.00 (19/19) | 100.00 (57/57) |
| `src/assistant/gathering/unmet-words.ts` | 96.49 (110/114) | 90.51 (124/137) | 91.89 (34/37) | 97.05 (99/102) |
| `src/assistant/interests/interest-tools.ts` | 80.00 (12/15) | 50.00 (2/4) | 100.00 (5/5) | 80.00 (12/15) |
| `src/assistant/korea-time.ts` | 100.00 (8/8) | — (0/0) | 100.00 (4/4) | 100.00 (8/8) |
| `src/assistant/library/booking-rules.ts` | 96.61 (114/118) | 92.42 (122/132) | 100.00 (21/21) | 96.52 (111/115) |
| `src/assistant/library/catalogue-file.ts` | 98.27 (57/58) | 94.00 (94/100) | 100.00 (12/12) | 98.27 (57/58) |
| `src/assistant/library/catalogue.ts` | 97.29 (72/74) | 91.22 (52/57) | 100.00 (22/22) | 96.96 (64/66) |
| `src/assistant/library/find-library-free-slots.ts` | 89.28 (25/28) | 80.95 (17/21) | 100.00 (5/5) | 89.28 (25/28) |
| `src/assistant/library/find-library-space.ts` | 100.00 (46/46) | 92.59 (25/27) | 100.00 (16/16) | 100.00 (38/38) |
| `src/assistant/library/free-time-port.ts` | 100.00 (3/3) | — (0/0) | 100.00 (2/2) | 100.00 (3/3) |
| `src/assistant/library/library-card-tools.ts` | 97.61 (41/42) | 93.75 (30/32) | 100.00 (8/8) | 97.61 (41/42) |
| `src/assistant/library/library-card.ts` | 94.73 (36/38) | 91.80 (56/61) | 100.00 (12/12) | 94.59 (35/37) |
| `src/assistant/library/library-parts.ts` | 98.21 (55/56) | 90.00 (54/60) | 100.00 (16/16) | 98.14 (53/54) |
| `src/assistant/library/library-rules.ts` | 100.00 (4/4) | 100.00 (1/1) | 100.00 (1/1) | 100.00 (4/4) |
| `src/assistant/library/library-tools.ts` | 100.00 (3/3) | 75.00 (3/4) | 100.00 (2/2) | 100.00 (3/3) |
| `src/assistant/library/propose-library-booking.ts` | 97.05 (66/68) | 87.14 (61/70) | 100.00 (13/13) | 96.96 (64/66) |
| `src/assistant/library/propose-study-room.ts` | 89.47 (85/95) | 55.42 (46/83) | 100.00 (27/27) | 88.23 (75/85) |
| `src/assistant/library/seat-arrival.ts` | 97.05 (33/34) | 93.93 (31/33) | 85.71 (6/7) | 97.05 (33/34) |
| `src/assistant/library/study-pick.ts` | 100.00 (70/70) | 92.06 (58/63) | 100.00 (25/25) | 100.00 (61/61) |
| `src/assistant/library/study-room.ts` | 96.29 (26/27) | 86.20 (25/29) | 100.00 (10/10) | 96.15 (25/26) |
| `src/assistant/library/window-opening.ts` | 100.00 (3/3) | — (0/0) | 100.00 (2/2) | 100.00 (3/3) |
| `src/assistant/lookup/card.ts` | 100.00 (4/4) | 100.00 (1/1) | 100.00 (3/3) | 100.00 (2/2) |
| `src/assistant/lookup/day-lookup.ts` | 100.00 (55/55) | 87.09 (27/31) | 100.00 (23/23) | 100.00 (48/48) |
| `src/assistant/lookup/day-tools.ts` | 81.81 (9/11) | 50.00 (2/4) | 100.00 (2/2) | 81.81 (9/11) |
| `src/assistant/lookup/day.service.ts` | 90.90 (10/11) | 50.00 (1/2) | 100.00 (4/4) | 90.90 (10/11) |
| `src/assistant/lookup/friend-lookup.ts` | 100.00 (89/89) | 98.01 (99/101) | 100.00 (21/21) | 100.00 (86/86) |
| `src/assistant/lookup/friend-tools.ts` | 100.00 (12/12) | 100.00 (6/6) | 100.00 (2/2) | 100.00 (12/12) |
| `src/assistant/lookup/friend-unseen.ts` | 100.00 (12/12) | 85.71 (12/14) | 100.00 (5/5) | 100.00 (10/10) |
| `src/assistant/lookup/friend.service.ts` | 96.42 (27/28) | 72.22 (13/18) | 100.00 (11/11) | 96.29 (26/27) |
| `src/assistant/lookup/lookup-services.ts` | 100.00 (8/8) | — (0/0) | 100.00 (1/1) | 100.00 (8/8) |
| `src/assistant/lookup/menu-lookup.ts` | 100.00 (31/31) | 78.12 (25/32) | 100.00 (12/12) | 100.00 (26/26) |
| `src/assistant/lookup/menu-tools.ts` | 83.78 (31/37) | 53.84 (14/26) | 100.00 (8/8) | 82.35 (28/34) |
| `src/assistant/lookup/menu.service.ts` | 87.09 (27/31) | 85.71 (12/14) | 80.00 (8/10) | 88.00 (22/25) |
| `src/assistant/lookup/place-lookup.ts` | 100.00 (84/84) | 98.07 (102/104) | 100.00 (24/24) | 100.00 (82/82) |
| `src/assistant/lookup/place.service.ts` | 100.00 (28/28) | 72.72 (16/22) | 100.00 (10/10) | 100.00 (26/26) |
| `src/assistant/lookup/quest-way-tools.ts` | 100.00 (10/10) | — (0/0) | 100.00 (4/4) | 100.00 (9/9) |
| `src/assistant/lookup/quest-way.ts` | 98.46 (64/65) | 95.74 (90/94) | 100.00 (14/14) | 98.41 (62/63) |
| `src/assistant/lookup/shuttle-lookup.ts` | 100.00 (64/64) | 85.71 (54/63) | 100.00 (13/13) | 100.00 (61/61) |
| `src/assistant/lookup/shuttle-trip.ts` | 100.00 (17/17) | 87.50 (14/16) | 100.00 (7/7) | 100.00 (15/15) |
| `src/assistant/lookup/study-lookup.ts` | 98.43 (63/64) | 86.00 (43/50) | 100.00 (23/23) | 98.24 (56/57) |
| `src/assistant/lookup/study-near.ts` | 100.00 (30/30) | 92.50 (37/40) | 100.00 (9/9) | 100.00 (26/26) |
| `src/assistant/lookup/study-tools.ts` | 100.00 (15/15) | 83.33 (5/6) | 100.00 (3/3) | 100.00 (15/15) |
| `src/assistant/lookup/study.service.ts` | 100.00 (9/9) | 75.00 (3/4) | 100.00 (2/2) | 100.00 (9/9) |
| `src/assistant/lookup/tutorial-lookup.ts` | 97.14 (68/70) | 81.81 (36/44) | 96.00 (24/25) | 98.41 (62/63) |
| `src/assistant/lookup/tutorial-order-tools.ts` | 100.00 (12/12) | 90.00 (9/10) | 100.00 (2/2) | 100.00 (12/12) |
| `src/assistant/lookup/tutorial-order.service.ts` | 96.87 (31/32) | 75.00 (12/16) | 100.00 (12/12) | 96.66 (29/30) |
| `src/assistant/lookup/tutorial-order.ts` | 100.00 (73/73) | 100.00 (50/50) | 100.00 (16/16) | 100.00 (69/69) |
| `src/assistant/lookup/tutorial-words.ts` | 96.36 (53/55) | 89.13 (41/46) | 92.00 (23/25) | 95.91 (47/49) |
| `src/assistant/lookup/way-lookup.ts` | 99.05 (105/106) | 98.75 (79/80) | 94.44 (17/18) | 99.04 (104/105) |
| `src/assistant/lookup/way-naming.ts` | 96.29 (26/27) | 89.47 (17/19) | 100.00 (11/11) | 95.83 (23/24) |
| `src/assistant/lookup/way-tools.ts` | 97.05 (33/34) | 85.29 (29/34) | 100.00 (5/5) | 97.05 (33/34) |
| `src/assistant/lookup/way.service.ts` | 91.66 (22/24) | 84.61 (11/13) | 100.00 (9/9) | 91.66 (22/24) |
| `src/assistant/lookup/way.ts` | 100.00 (50/50) | 100.00 (55/55) | 100.00 (12/12) | 100.00 (46/46) |
| `src/assistant/model-port.module.ts` | 100.00 (2/2) | — (0/0) | — (0/0) | 100.00 (2/2) |
| `src/assistant/model-port.ts` | 100.00 (23/23) | 100.00 (6/6) | 100.00 (7/7) | 100.00 (21/21) |
| `src/assistant/others-text.ts` | 83.33 (5/6) | 50.00 (1/2) | 100.00 (1/1) | 83.33 (5/6) |
| `src/assistant/plan-answers.service.ts` | 100.00 (14/14) | 100.00 (8/8) | 100.00 (2/2) | 100.00 (14/14) |
| `src/assistant/proposal.ts` | 100.00 (10/10) | 100.00 (8/8) | 100.00 (6/6) | 100.00 (8/8) |
| `src/assistant/provider-failures.ts` | 90.00 (27/30) | 85.18 (23/27) | 100.00 (8/8) | 90.00 (27/30) |
| `src/assistant/recruiting/new-quest-answer.ts` | 97.33 (73/75) | 79.76 (67/84) | 100.00 (19/19) | 97.18 (69/71) |
| `src/assistant/recruiting/new-quest-fit.ts` | 97.72 (43/44) | 87.23 (41/47) | 100.00 (15/15) | 97.43 (38/39) |
| `src/assistant/recruiting/new-quest-plan.service.ts` | 90.32 (56/62) | 68.75 (33/48) | 100.00 (18/18) | 88.88 (48/54) |
| `src/assistant/recruiting/new-quest-tools.ts` | 88.23 (45/51) | 86.11 (62/72) | 85.71 (12/14) | 89.79 (44/49) |
| `src/assistant/recruiting/quest-answer.ts` | 96.87 (31/32) | 87.09 (27/31) | 100.00 (9/9) | 96.77 (30/31) |
| `src/assistant/recruiting/quest-fit.ts` | 95.45 (42/44) | 91.89 (34/37) | 100.00 (18/18) | 94.73 (36/38) |
| `src/assistant/recruiting/quests-plan.service.ts` | 98.24 (56/57) | 66.66 (22/33) | 100.00 (27/27) | 98.00 (49/50) |
| `src/assistant/recruiting/recruiting-tools.ts` | 100.00 (18/18) | 80.00 (16/20) | 100.00 (6/6) | 100.00 (17/17) |
| `src/assistant/refusals/friend-question.ts` | 100.00 (22/22) | 100.00 (23/23) | 100.00 (8/8) | 100.00 (20/20) |
| `src/assistant/refusals/refusal-tools.ts` | 100.00 (50/50) | 84.84 (28/33) | 100.00 (13/13) | 100.00 (44/44) |
| `src/assistant/refusals/refusal.dto.ts` | 100.00 (5/5) | — (0/0) | — (0/0) | 100.00 (5/5) |
| `src/assistant/refusals/refusals.ts` | 100.00 (51/51) | 100.00 (45/45) | 100.00 (24/24) | 100.00 (43/43) |
| `src/assistant/refusals/relax.dto.ts` | 100.00 (2/2) | 100.00 (3/3) | 100.00 (1/1) | 100.00 (2/2) |
| `src/assistant/run-messages.ts` | 100.00 (22/22) | 100.00 (16/16) | 100.00 (11/11) | 100.00 (15/15) |
| `src/assistant/tools/fresh-ids.ts` | 76.92 (10/13) | 62.50 (5/8) | 100.00 (5/5) | 70.00 (7/10) |
| `src/assistant/tools/get-menus.ts` | 100.00 (17/17) | 91.66 (11/12) | 100.00 (10/10) | 100.00 (16/16) |
| `src/assistant/tools/get-shuttle.ts` | 100.00 (9/9) | 100.00 (4/4) | 100.00 (3/3) | 100.00 (9/9) |
| `src/assistant/tools/propose-quest.ts` | 97.91 (94/96) | 91.17 (93/102) | 100.00 (21/21) | 97.75 (87/89) |
| `src/assistant/tools/resolve-friend.ts` | 100.00 (32/32) | 96.15 (25/26) | 100.00 (12/12) | 100.00 (29/29) |
| `src/assistant/tools/resolve-global-event.ts` | 100.00 (12/12) | 84.61 (11/13) | 100.00 (5/5) | 100.00 (12/12) |
| `src/assistant/tools/resolve-place.ts` | 100.00 (13/13) | 100.00 (6/6) | 100.00 (5/5) | 100.00 (12/12) |
| `src/assistant/tools/resolved.ts` | 100.00 (11/11) | 100.00 (8/8) | 100.00 (3/3) | 100.00 (10/10) |
| `src/assistant/tools/search-candidates.ts` | 100.00 (14/14) | 88.23 (15/17) | 100.00 (6/6) | 100.00 (13/13) |
| `src/assistant/tools/search-global-events.ts` | 100.00 (19/19) | 83.33 (10/12) | 100.00 (7/7) | 100.00 (19/19) |
| `src/assistant/tools/search-recruiting-quests.ts` | 100.00 (28/28) | 97.05 (33/34) | 100.00 (8/8) | 100.00 (28/28) |
| `src/assistant/tools/search-window.ts` | 100.00 (16/16) | 100.00 (26/26) | 100.00 (7/7) | 100.00 (16/16) |
| `src/assistant/tools/show-global-events.ts` | 100.00 (9/9) | — (0/0) | 100.00 (4/4) | 100.00 (7/7) |
| `src/assistant/tools/show-on-map.ts` | 100.00 (7/7) | 100.00 (6/6) | 100.00 (2/2) | 100.00 (7/7) |
| `src/assistant/tools/show-quests.ts` | 100.00 (9/9) | — (0/0) | 100.00 (4/4) | 100.00 (7/7) |
| `src/assistant/tools/which-friend.ts` | 100.00 (1/1) | — (0/0) | — (0/0) | 100.00 (1/1) |
| `src/assistant/tutorial/get-tutorial.ts` | 100.00 (13/13) | 91.66 (11/12) | 100.00 (5/5) | 100.00 (12/12) |
| `src/assistant/tutorial/tutorial-rules.ts` | 100.00 (1/1) | — (0/0) | — (0/0) | 100.00 (1/1) |
| `src/auth/access-token.guard.ts` | 100.00 (30/30) | 100.00 (22/22) | 100.00 (4/4) | 100.00 (30/30) |
| `src/auth/administrator-auth.controller.ts` | 100.00 (6/6) | 50.00 (1/2) | 100.00 (4/4) | 100.00 (6/6) |
| `src/auth/administrator-auth.service.ts` | 95.23 (20/21) | 90.00 (9/10) | 100.00 (4/4) | 95.23 (20/21) |
| `src/auth/administrator.guard.ts` | 100.00 (18/18) | 100.00 (8/8) | 100.00 (3/3) | 100.00 (18/18) |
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
| `src/auth/match-server.guard.ts` | 100.00 (10/10) | 83.33 (5/6) | 100.00 (3/3) | 100.00 (10/10) |
| `src/auth/sessions.service.ts` | 95.23 (20/21) | 100.00 (2/2) | 85.71 (6/7) | 95.00 (19/20) |
| `src/auth/worker.guard.ts` | 100.00 (10/10) | 83.33 (5/6) | 100.00 (3/3) | 100.00 (10/10) |
| `src/build-walking-table.ts` | 0.00 (0/88) | 0.00 (0/23) | 0.00 (0/25) | 0.00 (0/76) |
| `src/collection/admin-collection.controller.ts` | 100.00 (3/3) | — (0/0) | 100.00 (2/2) | 100.00 (3/3) |
| `src/collection/collection.controller.ts` | 100.00 (4/4) | 50.00 (1/2) | 100.00 (2/2) | 100.00 (4/4) |
| `src/collection/collection.module.ts` | 100.00 (2/2) | — (0/0) | — (0/0) | 100.00 (2/2) |
| `src/collection/collection.service.ts` | 100.00 (11/11) | 90.90 (10/11) | 100.00 (7/7) | 100.00 (11/11) |
| `src/collection/dto/collection-failed.dto.ts` | 100.00 (1/1) | — (0/0) | — (0/0) | 100.00 (1/1) |
| `src/collection/dto/collection-status.dto.ts` | — (0/0) | — (0/0) | — (0/0) | — (0/0) |
| `src/common/administrator-only.decorator.ts` | 100.00 (2/2) | — (0/0) | 100.00 (1/1) | 100.00 (1/1) |
| `src/common/ai-keys.module.ts` | 100.00 (3/3) | — (0/0) | 100.00 (1/1) | 100.00 (3/3) |
| `src/common/allow-before-onboarding.decorator.ts` | 100.00 (4/4) | — (0/0) | 100.00 (2/2) | 100.00 (3/3) |
| `src/common/campus-boundary.module.ts` | 100.00 (3/3) | — (0/0) | 100.00 (1/1) | 100.00 (3/3) |
| `src/common/campus-boundary.ts` | 100.00 (7/7) | 100.00 (2/2) | 100.00 (4/4) | 100.00 (6/6) |
| `src/common/current-administrator.decorator.ts` | 100.00 (2/2) | — (0/0) | 100.00 (1/1) | 100.00 (2/2) |
| `src/common/current-user.decorator.ts` | 100.00 (2/2) | — (0/0) | 100.00 (1/1) | 100.00 (2/2) |
| `src/common/degrees-query.ts` | 100.00 (3/3) | — (0/0) | — (0/0) | 100.00 (3/3) |
| `src/common/geometry.ts` | 100.00 (46/46) | 90.90 (20/22) | 100.00 (12/12) | 100.00 (42/42) |
| `src/common/http-adapter.ts` | 100.00 (1/1) | — (0/0) | 100.00 (1/1) | 100.00 (1/1) |
| `src/common/json-body-limit.ts` | 100.00 (5/5) | — (0/0) | 100.00 (1/1) | 100.00 (5/5) |
| `src/common/llm-keys.ts` | 100.00 (17/17) | 100.00 (8/8) | 100.00 (2/2) | 100.00 (17/17) |
| `src/common/match-server-only.decorator.ts` | 100.00 (2/2) | — (0/0) | 100.00 (1/1) | 100.00 (1/1) |
| `src/common/messaging.module.ts` | 100.00 (4/4) | — (0/0) | 100.00 (2/2) | 100.00 (4/4) |
| `src/common/messaging.ts` | 100.00 (1/1) | — (0/0) | 100.00 (1/1) | 100.00 (1/1) |
| `src/common/prisma.module.ts` | 100.00 (2/2) | — (0/0) | — (0/0) | 100.00 (2/2) |
| `src/common/prisma.service.ts` | 100.00 (5/5) | 50.00 (1/2) | 100.00 (3/3) | 100.00 (5/5) |
| `src/common/public.decorator.ts` | 100.00 (2/2) | — (0/0) | 100.00 (1/1) | 100.00 (1/1) |
| `src/common/redis-idempotency.store.ts` | 100.00 (19/19) | 100.00 (4/4) | 100.00 (6/6) | 100.00 (19/19) |
| `src/common/redis.module.ts` | 100.00 (5/5) | — (0/0) | 100.00 (3/3) | 100.00 (5/5) |
| `src/common/route-access.ts` | 100.00 (2/2) | 100.00 (2/2) | 100.00 (1/1) | 100.00 (2/2) |
| `src/common/search-sql.ts` | 100.00 (28/28) | 100.00 (10/10) | 100.00 (14/14) | 100.00 (27/27) |
| `src/common/seed-directory.ts` | 100.00 (2/2) | — (0/0) | 100.00 (1/1) | 100.00 (2/2) |
| `src/common/seoul-day.ts` | 100.00 (2/2) | — (0/0) | 100.00 (1/1) | 100.00 (2/2) |
| `src/common/settings.ts` | 97.29 (36/37) | 100.00 (10/10) | 100.00 (23/23) | 97.14 (34/35) |
| `src/common/signals.module.ts` | 100.00 (2/2) | — (0/0) | — (0/0) | 100.00 (2/2) |
| `src/common/signals.service.ts` | 87.50 (7/8) | 100.00 (6/6) | 66.66 (2/3) | 87.50 (7/8) |
| `src/common/worker-only.decorator.ts` | 100.00 (2/2) | — (0/0) | 100.00 (1/1) | 100.00 (1/1) |
| `src/demo-seed.ts` | 0.00 (0/29) | 0.00 (0/6) | 0.00 (0/4) | 0.00 (0/29) |
| `src/demo-walk.ts` | 0.00 (0/31) | 0.00 (0/14) | 0.00 (0/5) | 0.00 (0/30) |
| `src/demo/demo-data.ts` | 100.00 (7/7) | — (0/0) | 100.00 (1/1) | 100.00 (7/7) |
| `src/demo/demo-quests.ts` | 100.00 (1/1) | — (0/0) | — (0/0) | 100.00 (1/1) |
| `src/demo/demo.seed.ts` | 97.29 (72/74) | 76.92 (20/26) | 100.00 (26/26) | 97.18 (69/71) |
| `src/demo/walk.ts` | 96.96 (32/33) | 71.42 (15/21) | 100.00 (11/11) | 96.55 (28/29) |
| `src/friends/admin-friends.controller.ts` | 100.00 (7/7) | — (0/0) | 100.00 (5/5) | 100.00 (7/7) |
| `src/friends/admin-friends.service.ts` | 100.00 (27/27) | 84.21 (16/19) | 100.00 (10/10) | 100.00 (25/25) |
| `src/friends/dto/friend-view.dto.ts` | — (0/0) | — (0/0) | — (0/0) | — (0/0) |
| `src/friends/dto/friends.dto.ts` | 100.00 (10/10) | 75.00 (3/4) | 100.00 (4/4) | 100.00 (10/10) |
| `src/friends/fellow-holders.ts` | 100.00 (3/3) | 100.00 (2/2) | 100.00 (1/1) | 100.00 (3/3) |
| `src/friends/friend-asks.controller.ts` | 100.00 (6/6) | 50.00 (1/2) | 100.00 (4/4) | 100.00 (6/6) |
| `src/friends/friend-asks.service.ts` | 100.00 (30/30) | 90.00 (9/10) | 100.00 (12/12) | 100.00 (27/27) |
| `src/friends/friend-view.service.ts` | 100.00 (18/18) | 83.33 (5/6) | 100.00 (4/4) | 100.00 (17/17) |
| `src/friends/friends.controller.ts` | 100.00 (13/13) | 75.00 (3/4) | 100.00 (11/11) | 100.00 (13/13) |
| `src/friends/friends.module.ts` | 100.00 (2/2) | — (0/0) | — (0/0) | 100.00 (2/2) |
| `src/friends/friends.service.ts` | 99.13 (115/116) | 98.00 (49/50) | 100.00 (36/36) | 99.12 (113/114) |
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
| `src/global-events/global-events.service.ts` | 98.80 (83/84) | 96.36 (53/55) | 100.00 (34/34) | 98.68 (75/76) |
| `src/global-events/judgement-answer.ts` | 100.00 (5/5) | 100.00 (2/2) | 100.00 (1/1) | 100.00 (5/5) |
| `src/global-events/judgement-checks.ts` | 99.27 (137/138) | 97.85 (137/140) | 98.36 (60/61) | 99.09 (109/110) |
| `src/global-events/judgement-model.ts` | 100.00 (3/3) | — (0/0) | 100.00 (1/1) | 100.00 (3/3) |
| `src/global-events/judgement-post.ts` | 100.00 (6/6) | — (0/0) | 100.00 (2/2) | 100.00 (6/6) |
| `src/global-events/judgement-time.ts` | 98.07 (102/104) | 96.36 (106/110) | 100.00 (22/22) | 98.00 (98/100) |
| `src/global-events/judgements.service.ts` | 97.14 (68/70) | 83.72 (36/43) | 100.00 (22/22) | 96.96 (64/66) |
| `src/global-events/named-place.ts` | 100.00 (99/99) | 100.00 (52/52) | 100.00 (35/35) | 100.00 (82/82) |
| `src/global-events/post-sources.ts` | 100.00 (2/2) | — (0/0) | — (0/0) | 100.00 (2/2) |
| `src/global-events/publication-step.service.ts` | 98.40 (123/125) | 94.87 (74/78) | 100.00 (26/26) | 98.34 (119/121) |
| `src/global-events/ranked-search.ts` | 100.00 (5/5) | 83.33 (5/6) | 100.00 (3/3) | 100.00 (5/5) |
| `src/global-events/same-event-choice.ts` | 100.00 (64/64) | 95.55 (43/45) | 100.00 (27/27) | 100.00 (56/56) |
| `src/global-events/same-event-choices.service.ts` | 95.58 (65/68) | 86.36 (38/44) | 88.23 (15/17) | 96.87 (62/64) |
| `src/global-events/same-event-queue.service.ts` | 94.02 (63/67) | 81.57 (31/38) | 100.00 (19/19) | 93.65 (59/63) |
| `src/global-events/same-event.ts` | 97.89 (93/95) | 94.59 (70/74) | 97.36 (37/38) | 97.61 (82/84) |
| `src/global-events/session-comparison.ts` | 100.00 (39/39) | 93.33 (42/45) | 100.00 (7/7) | 100.00 (37/37) |
| `src/global-events/session-settling.ts` | 93.67 (74/79) | 79.51 (66/83) | 100.00 (15/15) | 93.67 (74/79) |
| `src/global-events/session-verdict.ts` | 100.00 (17/17) | 100.00 (5/5) | 100.00 (8/8) | 100.00 (12/12) |
| `src/global-events/step-lock.ts` | 100.00 (5/5) | — (0/0) | 100.00 (2/2) | 100.00 (5/5) |
| `src/global-events/times-consistent.ts` | 100.00 (28/28) | 94.28 (33/35) | 100.00 (15/15) | 100.00 (26/26) |
| `src/global-settings/admin-settings.controller.ts` | 88.88 (8/9) | 50.00 (1/2) | 100.00 (4/4) | 88.88 (8/9) |
| `src/global-settings/dto/admin-settings.dto.ts` | 100.00 (1/1) | — (0/0) | — (0/0) | 100.00 (1/1) |
| `src/global-settings/global-settings.module.ts` | 100.00 (3/3) | — (0/0) | 100.00 (1/1) | 100.00 (3/3) |
| `src/global-settings/global-settings.service.ts` | 98.52 (67/68) | 90.62 (29/32) | 100.00 (16/16) | 98.46 (64/65) |
| `src/global-settings/registered-settings.ts` | 100.00 (11/11) | 75.00 (3/4) | 100.00 (7/7) | 100.00 (9/9) |
| `src/global-settings/registry.ts` | 100.00 (30/30) | 100.00 (27/27) | 100.00 (5/5) | 100.00 (30/30) |
| `src/global-settings/setting-refused.ts` | 100.00 (2/2) | — (0/0) | 100.00 (1/1) | 100.00 (2/2) |
| `src/health/health.controller.ts` | 100.00 (10/10) | — (0/0) | 100.00 (5/5) | 100.00 (10/10) |
| `src/health/health.module.ts` | 100.00 (2/2) | — (0/0) | — (0/0) | 100.00 (2/2) |
| `src/interests/dto/interest.dto.ts` | 100.00 (2/2) | — (0/0) | — (0/0) | 100.00 (2/2) |
| `src/interests/interests.controller.ts` | 100.00 (7/7) | 50.00 (1/2) | 100.00 (5/5) | 100.00 (7/7) |
| `src/interests/interests.module.ts` | 100.00 (2/2) | — (0/0) | — (0/0) | 100.00 (2/2) |
| `src/interests/interests.service.ts` | 93.65 (59/63) | 80.95 (17/21) | 100.00 (22/22) | 92.85 (52/56) |
| `src/interests/topics-reader.ts` | 94.11 (16/17) | 75.00 (3/4) | 100.00 (4/4) | 93.75 (15/16) |
| `src/interests/topics-step.service.ts` | 90.90 (50/55) | 87.50 (14/16) | 92.85 (13/14) | 90.74 (49/54) |
| `src/interests/topics-timer.ts` | 75.00 (6/8) | 50.00 (2/4) | 75.00 (3/4) | 85.71 (6/7) |
| `src/interests/topics.ts` | 100.00 (14/14) | 100.00 (9/9) | 100.00 (7/7) | 100.00 (11/11) |
| `src/invite-links/asset-links.controller.ts` | 100.00 (4/4) | — (0/0) | 100.00 (2/2) | 100.00 (4/4) |
| `src/invite-links/dto/invite-links.dto.ts` | — (0/0) | — (0/0) | — (0/0) | — (0/0) |
| `src/invite-links/invite-links.controller.ts` | 100.00 (6/6) | 50.00 (1/2) | 100.00 (4/4) | 100.00 (6/6) |
| `src/invite-links/invite-links.module.ts` | 100.00 (2/2) | — (0/0) | — (0/0) | 100.00 (2/2) |
| `src/invite-links/invite-links.service.ts` | 100.00 (37/37) | 100.00 (16/16) | 100.00 (11/11) | 100.00 (37/37) |
| `src/invite-links/invite-page.controller.ts` | 100.00 (5/5) | — (0/0) | 100.00 (1/1) | 100.00 (5/5) |
| `src/invite-links/invite-page.ts` | 100.00 (8/8) | 100.00 (2/2) | 100.00 (2/2) | 100.00 (8/8) |
| `src/library/dto/room-request.dto.ts` | 100.00 (3/3) | — (0/0) | — (0/0) | 100.00 (3/3) |
| `src/library/dto/seat-stay.dto.ts` | 100.00 (1/1) | — (0/0) | — (0/0) | 100.00 (1/1) |
| `src/library/room-answer-deadline.ts` | 100.00 (6/6) | 100.00 (4/4) | 100.00 (1/1) | 100.00 (6/6) |
| `src/library/room-bookings.service.ts` | 94.73 (72/76) | 84.61 (22/26) | 95.45 (21/22) | 95.65 (66/69) |
| `src/library/room-companions-out.ts` | 97.91 (47/48) | 92.59 (25/27) | 95.83 (23/24) | 100.00 (40/40) |
| `src/library/room-consents.service.ts` | 96.77 (30/31) | 94.44 (17/18) | 100.00 (7/7) | 96.66 (29/30) |
| `src/library/room-request-parts.ts` | 94.54 (52/55) | 80.55 (29/36) | 100.00 (25/25) | 93.87 (46/49) |
| `src/library/room-request-sync.module.ts` | 100.00 (3/3) | — (0/0) | 100.00 (1/1) | 100.00 (3/3) |
| `src/library/room-request-sync.service.ts` | 94.07 (127/135) | 85.07 (57/67) | 97.56 (40/41) | 93.60 (117/125) |
| `src/library/room-requests.controller.ts` | 93.33 (14/15) | — (0/0) | 90.90 (10/11) | 93.33 (14/15) |
| `src/library/room-requests.module.ts` | 100.00 (2/2) | — (0/0) | — (0/0) | 100.00 (2/2) |
| `src/library/room-requests.service.ts` | 93.75 (105/112) | 84.31 (43/51) | 96.15 (25/26) | 93.33 (98/105) |
| `src/library/seat-leave-by.ts` | 100.00 (10/10) | 100.00 (10/10) | 100.00 (3/3) | 100.00 (10/10) |
| `src/library/seat-stays.controller.ts` | 100.00 (4/4) | 50.00 (1/2) | 100.00 (2/2) | 100.00 (4/4) |
| `src/library/seat-stays.module.ts` | 100.00 (2/2) | — (0/0) | — (0/0) | 100.00 (2/2) |
| `src/library/seat-stays.service.ts` | 92.30 (36/39) | 72.22 (13/18) | 100.00 (6/6) | 92.30 (36/39) |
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
| `src/main.ts` | 0.00 (0/6) | — (0/0) | 0.00 (0/1) | 0.00 (0/6) |
| `src/matching/dto/match-server-calls.dto.ts` | 100.00 (7/7) | — (0/0) | 100.00 (1/1) | 100.00 (7/7) |
| `src/matching/dto/matching-request.dto.ts` | 100.00 (2/2) | — (0/0) | — (0/0) | 100.00 (2/2) |
| `src/matching/match-server.ts` | 100.00 (27/27) | 100.00 (16/16) | 100.00 (3/3) | 100.00 (27/27) |
| `src/matching/matches.controller.ts` | 100.00 (4/4) | 50.00 (1/2) | 100.00 (2/2) | 100.00 (4/4) |
| `src/matching/matching.controller.ts` | 100.00 (10/10) | 50.00 (1/2) | 100.00 (8/8) | 100.00 (10/10) |
| `src/matching/matching.module.ts` | 100.00 (2/2) | — (0/0) | — (0/0) | 100.00 (2/2) |
| `src/matching/matching.service.ts` | 100.00 (71/71) | 100.00 (28/28) | 100.00 (17/17) | 100.00 (69/69) |
| `src/menus/dto/menus-collected.dto.ts` | 100.00 (12/12) | — (0/0) | 100.00 (6/6) | 100.00 (9/9) |
| `src/menus/dto/restaurant-menus.dto.ts` | 100.00 (6/6) | 100.00 (2/2) | 100.00 (4/4) | 100.00 (6/6) |
| `src/menus/menus.controller.ts` | 100.00 (5/5) | 50.00 (1/2) | 100.00 (3/3) | 100.00 (5/5) |
| `src/menus/menus.module.ts` | 100.00 (2/2) | — (0/0) | — (0/0) | 100.00 (2/2) |
| `src/menus/menus.service.ts` | 100.00 (27/27) | 100.00 (2/2) | 100.00 (13/13) | 100.00 (25/25) |
| `src/menus/open-rule.ts` | 100.00 (2/2) | — (0/0) | 100.00 (2/2) | 100.00 (1/1) |
| `src/menus/restaurant-hours.ts` | 100.00 (27/27) | 91.66 (11/12) | 100.00 (9/9) | 100.00 (26/26) |
| `src/menus/restaurant-places.ts` | 100.00 (10/10) | 75.00 (3/4) | 100.00 (4/4) | 100.00 (10/10) |
| `src/notifications/card-address.ts` | 100.00 (5/5) | 100.00 (4/4) | 100.00 (1/1) | 100.00 (5/5) |
| `src/notifications/dto/notification.dto.ts` | — (0/0) | — (0/0) | — (0/0) | — (0/0) |
| `src/notifications/notification-sender.module.ts` | 100.00 (2/2) | — (0/0) | — (0/0) | 100.00 (2/2) |
| `src/notifications/notification-sender.ts` | 86.95 (20/23) | 16.66 (1/6) | 100.00 (4/4) | 86.95 (20/23) |
| `src/notifications/notification-store.ts` | 100.00 (12/12) | 75.00 (3/4) | 100.00 (7/7) | 100.00 (12/12) |
| `src/notifications/notification-ticker.ts` | 100.00 (9/9) | 75.00 (3/4) | 100.00 (4/4) | 100.00 (8/8) |
| `src/notifications/notification-words.ts` | 100.00 (44/44) | 95.91 (47/49) | 100.00 (10/10) | 100.00 (44/44) |
| `src/notifications/notification.ts` | 100.00 (1/1) | 100.00 (3/3) | 100.00 (1/1) | 100.00 (1/1) |
| `src/notifications/notifications.controller.ts` | 100.00 (4/4) | 50.00 (1/2) | 100.00 (2/2) | 100.00 (4/4) |
| `src/notifications/notifications.module.ts` | 100.00 (2/2) | — (0/0) | — (0/0) | 100.00 (2/2) |
| `src/notifications/notifications.service.ts` | 100.00 (21/21) | 88.88 (8/9) | 100.00 (9/9) | 100.00 (21/21) |
| `src/parties/arrivals.service.ts` | 100.00 (44/44) | 90.32 (28/31) | 100.00 (11/11) | 100.00 (41/41) |
| `src/parties/dto/invitations.dto.ts` | 100.00 (2/2) | — (0/0) | 100.00 (2/2) | 100.00 (2/2) |
| `src/parties/dto/join-requests.dto.ts` | 100.00 (4/4) | — (0/0) | 100.00 (3/3) | 100.00 (4/4) |
| `src/parties/dto/party-requests.dto.ts` | 100.00 (5/5) | — (0/0) | — (0/0) | 100.00 (5/5) |
| `src/parties/dto/party.dto.ts` | 100.00 (10/10) | 100.00 (8/8) | 100.00 (7/7) | 100.00 (10/10) |
| `src/parties/invitations.controller.ts` | 100.00 (7/7) | 50.00 (1/2) | 100.00 (5/5) | 100.00 (7/7) |
| `src/parties/invitations.service.ts` | 97.29 (36/37) | 91.66 (11/12) | 100.00 (9/9) | 97.22 (35/36) |
| `src/parties/join-requests.controller.ts` | 100.00 (9/9) | 50.00 (1/2) | 100.00 (7/7) | 100.00 (9/9) |
| `src/parties/join-requests.service.ts` | 98.24 (56/57) | 95.00 (19/20) | 100.00 (14/14) | 98.18 (54/55) |
| `src/parties/leader.service.ts` | 96.72 (59/61) | 87.50 (14/16) | 100.00 (15/15) | 96.66 (58/60) |
| `src/parties/parties.controller.ts` | 100.00 (14/14) | 50.00 (1/2) | 100.00 (11/11) | 100.00 (14/14) |
| `src/parties/parties.module.ts` | 100.00 (2/2) | — (0/0) | — (0/0) | 100.00 (2/2) |
| `src/parties/parties.service.ts` | 100.00 (93/93) | 100.00 (38/38) | 100.00 (25/25) | 100.00 (91/91) |
| `src/parties/refusals.ts` | 100.00 (12/12) | 100.00 (1/1) | 100.00 (6/6) | 100.00 (10/10) |
| `src/places/admin-places.controller.ts` | 100.00 (3/3) | — (0/0) | 100.00 (2/2) | 100.00 (3/3) |
| `src/places/dto/admin-place.dto.ts` | 100.00 (2/2) | — (0/0) | 100.00 (1/1) | 100.00 (2/2) |
| `src/places/dto/place-at.dto.ts` | 100.00 (1/1) | — (0/0) | — (0/0) | 100.00 (1/1) |
| `src/places/dto/place.dto.ts` | 100.00 (1/1) | — (0/0) | 100.00 (1/1) | 100.00 (1/1) |
| `src/places/place-lookup.ts` | 98.21 (55/56) | 94.82 (55/58) | 100.00 (19/19) | 98.03 (50/51) |
| `src/places/place-outlines.ts` | 100.00 (57/57) | 100.00 (26/26) | 100.00 (20/20) | 100.00 (48/48) |
| `src/places/places.controller.ts` | 100.00 (7/7) | 75.00 (3/4) | 100.00 (4/4) | 100.00 (7/7) |
| `src/places/places.module.ts` | 100.00 (2/2) | — (0/0) | — (0/0) | 100.00 (2/2) |
| `src/places/places.seed.ts` | 100.00 (48/48) | 100.00 (6/6) | 100.00 (20/20) | 100.00 (44/44) |
| `src/places/places.service.ts` | 100.00 (20/20) | 92.85 (13/14) | 100.00 (9/9) | 100.00 (17/17) |
| `src/plans/alone-plan.ts` | 100.00 (39/39) | 96.87 (31/32) | 100.00 (9/9) | 100.00 (36/36) |
| `src/plans/better-plan.controller.ts` | 100.00 (7/7) | 50.00 (3/6) | 100.00 (3/3) | 100.00 (7/7) |
| `src/plans/better-plan.service.ts` | 94.20 (65/69) | 85.71 (24/28) | 100.00 (18/18) | 93.65 (59/63) |
| `src/plans/dto/better-plan.dto.ts` | — (0/0) | — (0/0) | — (0/0) | — (0/0) |
| `src/plans/dto/invitation-card.dto.ts` | 100.00 (2/2) | — (0/0) | 100.00 (1/1) | 100.00 (2/2) |
| `src/plans/dto/late.dto.ts` | 100.00 (2/2) | — (0/0) | — (0/0) | 100.00 (2/2) |
| `src/plans/dto/plan-quest.dto.ts` | 100.00 (2/2) | — (0/0) | — (0/0) | 100.00 (2/2) |
| `src/plans/invitation-card.controller.ts` | 100.00 (5/5) | 83.33 (5/6) | 100.00 (2/2) | 100.00 (5/5) |
| `src/plans/invitation-card.service.ts` | 90.00 (18/20) | 62.50 (5/8) | 80.00 (4/5) | 90.00 (18/20) |
| `src/plans/invitee-time-to-leave.service.ts` | 96.77 (30/31) | 82.35 (14/17) | 100.00 (8/8) | 96.55 (28/29) |
| `src/plans/late.controller.ts` | 100.00 (4/4) | 50.00 (1/2) | 100.00 (2/2) | 100.00 (4/4) |
| `src/plans/late.service.ts` | 93.10 (27/29) | 50.00 (1/2) | 83.33 (5/6) | 92.85 (26/28) |
| `src/plans/own-way-reader.service.ts` | 96.29 (26/27) | 76.47 (13/17) | 100.00 (12/12) | 96.29 (26/27) |
| `src/plans/own-way.ts` | 100.00 (103/103) | 99.09 (109/110) | 100.00 (25/25) | 100.00 (95/95) |
| `src/plans/plans.controller.ts` | 100.00 (4/4) | 50.00 (1/2) | 100.00 (2/2) | 100.00 (4/4) |
| `src/plans/plans.module.ts` | 100.00 (2/2) | — (0/0) | — (0/0) | 100.00 (2/2) |
| `src/plans/plans.service.ts` | 97.02 (98/101) | 96.36 (53/55) | 96.29 (26/27) | 96.84 (92/95) |
| `src/push/dto/push-token.dto.ts` | 100.00 (1/1) | — (0/0) | — (0/0) | 100.00 (1/1) |
| `src/push/expo-push.ts` | 96.66 (29/30) | 90.90 (20/22) | 100.00 (5/5) | 96.55 (28/29) |
| `src/push/messages.ts` | 100.00 (1/1) | — (0/0) | 100.00 (1/1) | 100.00 (1/1) |
| `src/push/push.controller.ts` | 100.00 (4/4) | 50.00 (1/2) | 100.00 (2/2) | 100.00 (4/4) |
| `src/push/push.module.ts` | 100.00 (2/2) | — (0/0) | — (0/0) | 100.00 (2/2) |
| `src/push/push.service.ts` | 85.10 (40/47) | 41.66 (5/12) | 81.25 (13/16) | 85.71 (36/42) |
| `src/quests/class-quests.service.ts` | 100.00 (26/26) | 80.95 (17/21) | 100.00 (12/12) | 100.00 (23/23) |
| `src/quests/clock.ts` | 100.00 (3/3) | — (0/0) | 100.00 (1/1) | 100.00 (2/2) |
| `src/quests/dto/quest-requests.dto.ts` | 100.00 (13/13) | 100.00 (4/4) | 100.00 (2/2) | 100.00 (13/13) |
| `src/quests/dto/quest.dto.ts` | 100.00 (38/38) | 92.30 (36/39) | 100.00 (18/18) | 100.00 (36/36) |
| `src/quests/dto/waiting.dto.ts` | 100.00 (5/5) | — (0/0) | 100.00 (2/2) | 100.00 (5/5) |
| `src/quests/invitations.controller.ts` | 100.00 (9/9) | 50.00 (1/2) | 100.00 (7/7) | 100.00 (9/9) |
| `src/quests/invitations.service.ts` | 97.50 (78/80) | 90.90 (20/22) | 100.00 (23/23) | 97.36 (74/76) |
| `src/quests/join-requests.controller.ts` | 100.00 (10/10) | 50.00 (1/2) | 100.00 (8/8) | 100.00 (10/10) |
| `src/quests/join-requests.service.ts` | 95.89 (70/73) | 89.28 (25/28) | 100.00 (20/20) | 95.65 (66/69) |
| `src/quests/leader.service.ts` | 98.43 (63/64) | 100.00 (31/31) | 94.73 (18/19) | 98.41 (62/63) |
| `src/quests/matching-quests.service.ts` | 97.43 (38/39) | 94.44 (17/18) | 100.00 (16/16) | 97.14 (34/35) |
| `src/quests/quests.controller.ts` | 100.00 (23/23) | — (0/0) | 100.00 (17/17) | 100.00 (23/23) |
| `src/quests/quests.module.ts` | 100.00 (2/2) | — (0/0) | — (0/0) | 100.00 (2/2) |
| `src/quests/quests.service.ts` | 99.01 (101/102) | 97.14 (34/35) | 100.00 (35/35) | 98.94 (94/95) |
| `src/quests/recruiting-search.ts` | 100.00 (15/15) | 100.00 (17/17) | 100.00 (6/6) | 100.00 (15/15) |
| `src/quests/recruiting.service.ts` | 98.73 (78/79) | 93.18 (41/44) | 96.15 (25/26) | 100.00 (71/71) |
| `src/quests/refusals.ts` | 100.00 (18/18) | 100.00 (1/1) | 100.00 (9/9) | 100.00 (15/15) |
| `src/quests/removals.ts` | 100.00 (1/1) | — (0/0) | 100.00 (1/1) | 100.00 (1/1) |
| `src/quests/sub-quest-columns.ts` | 100.00 (5/5) | 100.00 (24/24) | 100.00 (1/1) | 100.00 (5/5) |
| `src/quests/sub-quest-order.ts` | 100.00 (3/3) | 100.00 (1/1) | 100.00 (2/2) | 100.00 (2/2) |
| `src/quests/sub-quests.service.ts` | 98.03 (50/51) | 100.00 (10/10) | 94.44 (17/18) | 97.95 (48/49) |
| `src/quests/taken-alone.ts` | 80.00 (4/5) | — (0/0) | 66.66 (2/3) | 80.00 (4/5) |
| `src/seed.ts` | 0.00 (0/10) | 0.00 (0/2) | 0.00 (0/1) | 0.00 (0/10) |
| `src/shuttle/dto/shuttle-route.dto.ts` | 100.00 (2/2) | — (0/0) | 100.00 (1/1) | 100.00 (2/2) |
| `src/shuttle/dto/shuttle-stops-collected.dto.ts` | 100.00 (2/2) | — (0/0) | — (0/0) | 100.00 (2/2) |
| `src/shuttle/dto/shuttle-vehicle.dto.ts` | 100.00 (1/1) | — (0/0) | — (0/0) | 100.00 (1/1) |
| `src/shuttle/dto/shuttle-vehicles-collected.dto.ts` | 100.00 (4/4) | — (0/0) | 100.00 (2/2) | 100.00 (3/3) |
| `src/shuttle/shuttle-timing.ts` | 100.00 (14/14) | 87.50 (7/8) | 100.00 (7/7) | 100.00 (12/12) |
| `src/shuttle/shuttle.controller.ts` | 100.00 (7/7) | 50.00 (1/2) | 100.00 (5/5) | 100.00 (7/7) |
| `src/shuttle/shuttle.module.ts` | 100.00 (2/2) | — (0/0) | — (0/0) | 100.00 (2/2) |
| `src/shuttle/shuttle.seed.ts` | 96.00 (24/25) | 50.00 (1/2) | 100.00 (11/11) | 95.23 (20/21) |
| `src/shuttle/shuttle.service.ts` | 95.83 (46/48) | 85.71 (12/14) | 94.73 (18/19) | 95.34 (41/43) |
| `src/study-spaces/dto/study-spaces.dto.ts` | — (0/0) | — (0/0) | — (0/0) | — (0/0) |
| `src/study-spaces/study-spaces-file.ts` | 98.07 (51/52) | 94.73 (36/38) | 100.00 (7/7) | 98.03 (50/51) |
| `src/study-spaces/study-spaces.controller.ts` | 100.00 (4/4) | 50.00 (1/2) | 100.00 (2/2) | 100.00 (4/4) |
| `src/study-spaces/study-spaces.module.ts` | 100.00 (3/3) | — (0/0) | 100.00 (1/1) | 100.00 (3/3) |
| `src/study-spaces/study-spaces.service.ts` | 96.15 (25/26) | 80.00 (8/10) | 100.00 (10/10) | 96.00 (24/25) |
| `src/timetable-reading/grid-mapping.ts` | 98.94 (94/95) | 85.52 (65/76) | 100.00 (31/31) | 98.73 (78/79) |
| `src/timetable-reading/grid-reading.ts` | 100.00 (59/59) | 86.95 (40/46) | 100.00 (16/16) | 100.00 (57/57) |
| `src/timetable-reading/labels.ts` | 97.29 (72/74) | 89.18 (66/74) | 100.00 (15/15) | 96.96 (64/66) |
| `src/timetable-reading/reading-checks.ts` | 98.90 (90/91) | 89.47 (85/95) | 100.00 (23/23) | 98.79 (82/83) |
| `src/timetable-reading/reading-model.ts` | 91.42 (32/35) | 92.85 (13/14) | 92.85 (13/14) | 91.17 (31/34) |
| `src/timetable-reading/second-look.ts` | 98.57 (69/70) | 78.65 (70/89) | 100.00 (24/24) | 98.41 (62/63) |
| `src/timetable-reading/timetable-reading.controller.ts` | 100.00 (7/7) | 50.00 (1/2) | 100.00 (2/2) | 100.00 (7/7) |
| `src/timetable-reading/timetable-reading.module.ts` | 100.00 (2/2) | — (0/0) | — (0/0) | 100.00 (2/2) |
| `src/timetable-reading/timetable-reading.service.ts` | 89.18 (66/74) | 75.40 (46/61) | 92.85 (13/14) | 90.00 (63/70) |
| `src/timetable-reading/unreadable-image.exception.ts` | 100.00 (1/1) | — (0/0) | 100.00 (1/1) | 100.00 (1/1) |
| `src/timetable/dto/save-class.dto.ts` | 100.00 (11/11) | 100.00 (7/7) | 100.00 (6/6) | 100.00 (10/10) |
| `src/timetable/dto/timetable.dto.ts` | 100.00 (14/14) | 83.33 (5/6) | 100.00 (10/10) | 100.00 (11/11) |
| `src/timetable/timetable.controller.ts` | 100.00 (8/8) | 50.00 (1/2) | 100.00 (6/6) | 100.00 (8/8) |
| `src/timetable/timetable.module.ts` | 100.00 (2/2) | — (0/0) | — (0/0) | 100.00 (2/2) |
| `src/timetable/timetable.service.ts` | 97.43 (38/39) | 87.50 (14/16) | 100.00 (16/16) | 97.14 (34/35) |
| `src/travel/judgement-constants.ts` | 100.00 (9/9) | — (0/0) | — (0/0) | 100.00 (9/9) |
| `src/travel/travel.module.ts` | 100.00 (3/3) | — (0/0) | 100.00 (1/1) | 100.00 (3/3) |
| `src/travel/travel.ts` | 98.24 (56/57) | 86.66 (26/30) | 100.00 (14/14) | 98.14 (53/54) |
| `src/travel/walking-graph.ts` | 99.20 (125/126) | 81.03 (47/58) | 100.00 (24/24) | 99.13 (115/116) |
| `src/travel/walking-table.ts` | 100.00 (3/3) | — (0/0) | — (0/0) | 100.00 (3/3) |
| `src/tutorial/dto/tutorial.dto.ts` | 100.00 (1/1) | — (0/0) | — (0/0) | 100.00 (1/1) |
| `src/tutorial/tutorial-content.ts` | 98.11 (52/53) | 93.10 (27/29) | 100.00 (17/17) | 97.91 (47/48) |
| `src/tutorial/tutorial-guide.ts` | 100.00 (27/27) | 100.00 (16/16) | 100.00 (7/7) | 100.00 (25/25) |
| `src/tutorial/tutorial-state.ts` | 100.00 (13/13) | 100.00 (21/21) | 100.00 (5/5) | 100.00 (12/12) |
| `src/tutorial/tutorial.controller.ts` | 100.00 (9/9) | 50.00 (1/2) | 100.00 (7/7) | 100.00 (9/9) |
| `src/tutorial/tutorial.module.ts` | 100.00 (3/3) | — (0/0) | 100.00 (1/1) | 100.00 (3/3) |
| `src/tutorial/tutorial.service.ts` | 100.00 (57/57) | 100.00 (14/14) | 100.00 (25/25) | 100.00 (53/53) |
| `src/users/account-profile.ts` | 100.00 (5/5) | 100.00 (10/10) | 100.00 (3/3) | 100.00 (5/5) |
| `src/users/dto/complete-onboarding.dto.ts` | 100.00 (1/1) | — (0/0) | — (0/0) | 100.00 (1/1) |
| `src/users/dto/onboarding.dto.ts` | — (0/0) | — (0/0) | — (0/0) | — (0/0) |
| `src/users/dto/profile.dto.ts` | 100.00 (3/3) | 100.00 (2/2) | 100.00 (2/2) | 100.00 (3/3) |
| `src/users/dto/update-profile.dto.ts` | 100.00 (12/12) | 100.00 (4/4) | 100.00 (7/7) | 100.00 (11/11) |
| `src/users/dto/user.dto.ts` | — (0/0) | — (0/0) | — (0/0) | — (0/0) |
| `src/users/friend-id.ts` | 100.00 (4/4) | — (0/0) | 100.00 (2/2) | 100.00 (3/3) |
| `src/users/users.controller.ts` | 100.00 (8/8) | 50.00 (1/2) | 100.00 (5/5) | 100.00 (8/8) |
| `src/users/users.module.ts` | 100.00 (2/2) | — (0/0) | — (0/0) | 100.00 (2/2) |
| `src/users/users.service.ts` | 97.36 (37/38) | 91.66 (22/24) | 100.00 (12/12) | 97.29 (36/37) |
| `src/walking-route/dto/kakao-walk-answer.dto.ts` | 100.00 (5/5) | — (0/0) | — (0/0) | 100.00 (5/5) |
| `src/walking-route/dto/walking-route-query.dto.ts` | 100.00 (1/1) | — (0/0) | — (0/0) | 100.00 (1/1) |
| `src/walking-route/dto/walking-route.dto.ts` | 100.00 (7/7) | 100.00 (3/3) | 100.00 (5/5) | 100.00 (5/5) |
| `src/walking-route/walking-route.controller.ts` | 100.00 (4/4) | 50.00 (1/2) | 100.00 (2/2) | 100.00 (4/4) |
| `src/walking-route/walking-route.module.ts` | 100.00 (2/2) | — (0/0) | — (0/0) | 100.00 (2/2) |
| `src/walking-route/walking-route.service.ts` | 100.00 (22/22) | 100.00 (6/6) | 100.00 (5/5) | 100.00 (21/21) |

### 3.2 match-server

19 files.

| File | Statements % | Branches % | Functions % | Lines % |
|---|---:|---:|---:|---:|
| `src/app.module.ts` | 100.00 (2/2) | — (0/0) | — (0/0) | 100.00 (2/2) |
| `src/common/main-server.guard.ts` | 100.00 (12/12) | 90.90 (10/11) | 100.00 (3/3) | 100.00 (12/12) |
| `src/common/prisma.module.ts` | 100.00 (2/2) | — (0/0) | — (0/0) | 100.00 (2/2) |
| `src/common/prisma.service.ts` | 100.00 (5/5) | 50.00 (1/2) | 100.00 (3/3) | 100.00 (5/5) |
| `src/common/public.decorator.ts` | 100.00 (3/3) | — (0/0) | 100.00 (1/1) | 100.00 (2/2) |
| `src/common/settings.ts` | 100.00 (2/2) | — (0/0) | — (0/0) | 100.00 (2/2) |
| `src/health/health.controller.ts` | 100.00 (7/7) | — (0/0) | 100.00 (4/4) | 100.00 (6/6) |
| `src/health/health.module.ts` | 100.00 (2/2) | — (0/0) | — (0/0) | 100.00 (2/2) |
| `src/main.ts` | 0.00 (0/5) | — (0/0) | 0.00 (0/1) | 0.00 (0/5) |
| `src/matching/dto/matching-request.dto.ts` | 100.00 (3/3) | 100.00 (5/5) | 100.00 (1/1) | 100.00 (3/3) |
| `src/matching/grouping.ts` | — (0/0) | — (0/0) | — (0/0) | — (0/0) |
| `src/matching/hashtag-grouping.ts` | 100.00 (20/20) | 100.00 (2/2) | 100.00 (5/5) | 100.00 (16/16) |
| `src/matching/main-server-refusal.ts` | 100.00 (2/2) | — (0/0) | 100.00 (1/1) | 100.00 (2/2) |
| `src/matching/main-server.ts` | 86.36 (19/22) | 70.00 (7/10) | 75.00 (3/4) | 90.47 (19/21) |
| `src/matching/matching.controller.ts` | 100.00 (7/7) | 50.00 (1/2) | 100.00 (5/5) | 100.00 (7/7) |
| `src/matching/matching.module.ts` | 100.00 (2/2) | — (0/0) | — (0/0) | 100.00 (2/2) |
| `src/matching/matching.service.ts` | 95.65 (22/23) | 80.00 (8/10) | 100.00 (8/8) | 95.45 (21/22) |
| `src/matching/placement.service.ts` | 100.00 (47/47) | 83.33 (10/12) | 100.00 (13/13) | 100.00 (43/43) |
| `src/matching/round.service.ts` | 97.72 (86/88) | 94.44 (17/18) | 96.00 (24/25) | 97.61 (82/84) |

### 3.3 socket-server

20 files.

| File | Statements % | Branches % | Functions % | Lines % |
|---|---:|---:|---:|---:|
| `src/app.module.ts` | 100.00 (2/2) | — (0/0) | — (0/0) | 100.00 (2/2) |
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

### 3.4 worker-server

43 files.

| File | Statements % | Branches % | Functions % | Lines % |
|---|---:|---:|---:|---:|
| `src/app.module.ts` | 100.00 (2/2) | — (0/0) | — (0/0) | 100.00 (2/2) |
| `src/collect-sources.ts` | 100.00 (19/19) | 87.50 (7/8) | 100.00 (5/5) | 100.00 (17/17) |
| `src/collect.ts` | 0.00 (0/7) | 0.00 (0/4) | 0.00 (0/1) | 0.00 (0/7) |
| `src/common/browser-pages.module.ts` | 100.00 (2/2) | — (0/0) | — (0/0) | 100.00 (2/2) |
| `src/common/browser-pages.ts` | 93.75 (15/16) | 100.00 (2/2) | 80.00 (4/5) | 93.75 (15/16) |
| `src/common/chromium.ts` | 15.78 (3/19) | 0.00 (0/6) | 0.00 (0/4) | 15.78 (3/19) |
| `src/common/collector.ts` | 100.00 (11/11) | 50.00 (2/4) | 100.00 (2/2) | 100.00 (11/11) |
| `src/common/main-server.module.ts` | 100.00 (2/2) | — (0/0) | — (0/0) | 100.00 (2/2) |
| `src/common/main-server.ts` | 94.28 (33/35) | 62.50 (5/8) | 88.88 (8/9) | 97.05 (33/34) |
| `src/common/page-fetcher.module.ts` | 100.00 (2/2) | — (0/0) | — (0/0) | 100.00 (2/2) |
| `src/common/page-fetcher.ts` | 100.00 (21/21) | 100.00 (4/4) | 100.00 (6/6) | 100.00 (19/19) |
| `src/common/seoul-day.ts` | 100.00 (2/2) | — (0/0) | 100.00 (1/1) | 100.00 (2/2) |
| `src/common/settings.ts` | 100.00 (3/3) | — (0/0) | 100.00 (1/1) | 100.00 (3/3) |
| `src/demo-menus.ts` | 0.00 (0/12) | 0.00 (0/6) | 0.00 (0/1) | 0.00 (0/12) |
| `src/event/dto/events-collected.dto.ts` | 100.00 (2/2) | — (0/0) | — (0/0) | 100.00 (2/2) |
| `src/event/dto/stored-event-posts.dto.ts` | 100.00 (1/1) | — (0/0) | — (0/0) | 100.00 (1/1) |
| `src/event/event-list-page.parser.ts` | 100.00 (14/14) | 92.85 (13/14) | 100.00 (2/2) | 100.00 (14/14) |
| `src/event/event-page.parser.ts` | 97.91 (47/48) | 93.54 (29/31) | 100.00 (12/12) | 97.91 (47/48) |
| `src/event/event-time.ts` | 98.33 (59/60) | 94.31 (83/88) | 100.00 (6/6) | 98.33 (59/60) |
| `src/event/event.collector.ts` | 100.00 (64/64) | 95.83 (23/24) | 100.00 (16/16) | 100.00 (60/60) |
| `src/event/event.module.ts` | 100.00 (2/2) | — (0/0) | — (0/0) | 100.00 (2/2) |
| `src/event/events-list.ts` | 100.00 (4/4) | — (0/0) | 100.00 (3/3) | 100.00 (4/4) |
| `src/event/extra-snu-list-page.parser.ts` | 90.90 (10/11) | 75.00 (6/8) | 100.00 (2/2) | 90.90 (10/11) |
| `src/event/extra-snu-list.ts` | 100.00 (6/6) | — (0/0) | 100.00 (3/3) | 100.00 (5/5) |
| `src/event/extra-snu-page.parser.ts` | 98.55 (68/69) | 92.30 (48/52) | 100.00 (19/19) | 98.46 (64/65) |
| `src/event/extra-snu.collector.ts` | 100.00 (80/80) | 96.87 (31/32) | 100.00 (18/18) | 100.00 (78/78) |
| `src/health/health.controller.ts` | 100.00 (9/9) | 100.00 (2/2) | 100.00 (4/4) | 100.00 (9/9) |
| `src/health/health.module.ts` | 100.00 (2/2) | — (0/0) | — (0/0) | 100.00 (2/2) |
| `src/main.ts` | 0.00 (0/5) | — (0/0) | 0.00 (0/1) | 0.00 (0/5) |
| `src/menu/dto/menus-collected.dto.ts` | 100.00 (2/2) | — (0/0) | — (0/0) | 100.00 (2/2) |
| `src/menu/menu-hours.ts` | 100.00 (14/14) | 100.00 (21/21) | 100.00 (5/5) | 100.00 (14/14) |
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

### 3.5 admin

51 files.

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
| `src/main-server.ts` | 69.38 (34/49) | 100.00 (17/17) | 50.00 (15/30) | 68.75 (33/48) |
| `src/seoul-time.ts` | 100.00 (7/7) | — (0/0) | 100.00 (4/4) | 100.00 (7/7) |
| `src/session.ts` | 95.45 (21/22) | 87.50 (7/8) | 100.00 (6/6) | 95.45 (21/22) |

### 3.6 mobile

723 files.

| File | Statements % | Branches % | Functions % | Lines % |
|---|---:|---:|---:|---:|
| `src/api/assistant-types.ts` | 94.44 (17/18) | 93.75 (15/16) | 83.33 (5/6) | 100.00 (16/16) |
| `src/api/client.ts` | 94.91 (112/118) | 100.00 (2/2) | 94.78 (109/115) | 94.91 (112/118) |
| `src/api/errors.ts` | 100.00 (6/6) | 100.00 (7/7) | 100.00 (2/2) | 100.00 (6/6) |
| `src/api/idempotency-key.ts` | 100.00 (6/6) | 50.00 (1/2) | 100.00 (2/2) | 100.00 (5/5) |
| `src/api/interest-types.ts` | — (0/0) | — (0/0) | — (0/0) | — (0/0) |
| `src/api/invitation-card-types.ts` | — (0/0) | — (0/0) | — (0/0) | — (0/0) |
| `src/api/late-types.ts` | — (0/0) | — (0/0) | — (0/0) | — (0/0) |
| `src/api/library-card-types.ts` | — (0/0) | — (0/0) | — (0/0) | — (0/0) |
| `src/api/lookup-types.ts` | — (0/0) | — (0/0) | — (0/0) | — (0/0) |
| `src/api/matching-types.ts` | — (0/0) | — (0/0) | — (0/0) | — (0/0) |
| `src/api/meet-plan-types.ts` | — (0/0) | — (0/0) | — (0/0) | — (0/0) |
| `src/api/menu-types.ts` | — (0/0) | — (0/0) | — (0/0) | — (0/0) |
| `src/api/mock/answer.ts` | 100.00 (11/11) | 100.00 (8/8) | 100.00 (3/3) | 100.00 (11/11) |
| `src/api/mock/assistant.ts` | 81.65 (89/109) | 76.10 (86/113) | 70.00 (21/30) | 81.63 (80/98) |
| `src/api/mock/client.ts` | 90.55 (115/127) | 69.23 (18/26) | 90.29 (93/103) | 91.83 (90/98) |
| `src/api/mock/data/better-plan.ts` | 100.00 (3/3) | — (0/0) | — (0/0) | 100.00 (3/3) |
| `src/api/mock/data/boards.ts` | 100.00 (17/17) | 70.00 (7/10) | 100.00 (7/7) | 100.00 (16/16) |
| `src/api/mock/data/changed-plan-quest.ts` | 100.00 (3/3) | — (0/0) | — (0/0) | 100.00 (3/3) |
| `src/api/mock/data/day-lookup.ts` | 80.00 (4/5) | 50.00 (1/2) | 100.00 (1/1) | 80.00 (4/5) |
| `src/api/mock/data/events-answer.ts` | 75.00 (3/4) | 50.00 (1/2) | 100.00 (1/1) | 75.00 (3/4) |
| `src/api/mock/data/finding.ts` | 100.00 (2/2) | — (0/0) | — (0/0) | 100.00 (2/2) |
| `src/api/mock/data/frame.ts` | 100.00 (3/3) | — (0/0) | 100.00 (1/1) | 100.00 (3/3) |
| `src/api/mock/data/friend-lookup.ts` | 80.00 (4/5) | 50.00 (1/2) | 100.00 (1/1) | 80.00 (4/5) |
| `src/api/mock/data/friends.ts` | 100.00 (16/16) | 100.00 (10/10) | 100.00 (4/4) | 100.00 (16/16) |
| `src/api/mock/data/invitation-card.ts` | 100.00 (1/1) | — (0/0) | — (0/0) | 100.00 (1/1) |
| `src/api/mock/data/late-way.ts` | 100.00 (1/1) | — (0/0) | — (0/0) | 100.00 (1/1) |
| `src/api/mock/data/library.ts` | 100.00 (9/9) | 100.00 (1/1) | 100.00 (1/1) | 100.00 (9/9) |
| `src/api/mock/data/meal-answer-plan-1.ts` | 100.00 (1/1) | — (0/0) | — (0/0) | 100.00 (1/1) |
| `src/api/mock/data/meal-answer-plan-2.ts` | 100.00 (1/1) | — (0/0) | — (0/0) | 100.00 (1/1) |
| `src/api/mock/data/meal-answer-plan-3.ts` | 100.00 (1/1) | — (0/0) | — (0/0) | 100.00 (1/1) |
| `src/api/mock/data/meal-answer-plan-4.ts` | 100.00 (1/1) | — (0/0) | — (0/0) | 100.00 (1/1) |
| `src/api/mock/data/meal-answer-plan-5.ts` | 100.00 (1/1) | — (0/0) | — (0/0) | 100.00 (1/1) |
| `src/api/mock/data/meal-answer.ts` | 100.00 (2/2) | — (0/0) | — (0/0) | 100.00 (2/2) |
| `src/api/mock/data/meal-answers.ts` | 88.88 (8/9) | 75.00 (3/4) | 100.00 (1/1) | 88.88 (8/9) |
| `src/api/mock/data/meet-answer.ts` | 80.00 (4/5) | 75.00 (3/4) | 100.00 (1/1) | 80.00 (4/5) |
| `src/api/mock/data/menu-lookup.ts` | 80.00 (4/5) | 50.00 (1/2) | 100.00 (1/1) | 80.00 (4/5) |
| `src/api/mock/data/menus.ts` | 100.00 (12/12) | 100.00 (5/5) | 100.00 (7/7) | 100.00 (12/12) |
| `src/api/mock/data/missing-inputs.ts` | 87.50 (7/8) | 75.00 (3/4) | 100.00 (2/2) | 87.50 (7/8) |
| `src/api/mock/data/new-quest-answer.ts` | 75.00 (3/4) | 50.00 (1/2) | 100.00 (1/1) | 75.00 (3/4) |
| `src/api/mock/data/past-quests.ts` | 100.00 (5/5) | — (0/0) | — (0/0) | 100.00 (5/5) |
| `src/api/mock/data/places.ts` | 100.00 (2/2) | — (0/0) | 100.00 (1/1) | 100.00 (2/2) |
| `src/api/mock/data/plan-quest.ts` | 100.00 (3/3) | — (0/0) | — (0/0) | 100.00 (3/3) |
| `src/api/mock/data/quest-parts.ts` | 100.00 (15/15) | — (0/0) | 100.00 (3/3) | 100.00 (15/15) |
| `src/api/mock/data/quests-answer.ts` | 75.00 (3/4) | 50.00 (1/2) | 100.00 (1/1) | 75.00 (3/4) |
| `src/api/mock/data/quests.ts` | 100.00 (11/11) | — (0/0) | 100.00 (1/1) | 100.00 (11/11) |
| `src/api/mock/data/refusals.ts` | 90.00 (9/10) | 88.88 (8/9) | 100.00 (3/3) | 90.00 (9/10) |
| `src/api/mock/data/room-parts.ts` | 100.00 (1/1) | — (0/0) | — (0/0) | 100.00 (1/1) |
| `src/api/mock/data/shuttle.ts` | 85.71 (6/7) | 50.00 (1/2) | 100.00 (1/1) | 85.71 (6/7) |
| `src/api/mock/data/study-lookup.ts` | 90.00 (9/10) | 83.33 (5/6) | 100.00 (4/4) | 88.88 (8/9) |
| `src/api/mock/data/study-spaces.ts` | 100.00 (7/7) | — (0/0) | 100.00 (2/2) | 100.00 (7/7) |
| `src/api/mock/data/taken-alone-meal.ts` | 100.00 (6/6) | 75.00 (3/4) | 100.00 (2/2) | 100.00 (5/5) |
| `src/api/mock/data/taken-alone.ts` | 100.00 (4/4) | 50.00 (1/2) | 100.00 (1/1) | 100.00 (4/4) |
| `src/api/mock/data/tap-lookups.ts` | 85.71 (6/7) | 50.00 (1/2) | 100.00 (2/2) | 85.71 (6/7) |
| `src/api/mock/data/timetable.ts` | 100.00 (1/1) | — (0/0) | — (0/0) | 100.00 (1/1) |
| `src/api/mock/data/tutorial-lookup.ts` | 80.00 (4/5) | 50.00 (1/2) | 100.00 (1/1) | 80.00 (4/5) |
| `src/api/mock/data/tutorial-quests-first.ts` | 100.00 (1/1) | — (0/0) | — (0/0) | 100.00 (1/1) |
| `src/api/mock/data/tutorial-quests-last.ts` | 100.00 (1/1) | — (0/0) | — (0/0) | 100.00 (1/1) |
| `src/api/mock/data/tutorial.ts` | 88.88 (8/9) | 62.50 (5/8) | 100.00 (2/2) | 88.88 (8/9) |
| `src/api/mock/data/unmet-plans.ts` | 85.71 (6/7) | 75.00 (3/4) | 100.00 (1/1) | 85.71 (6/7) |
| `src/api/mock/data/waiting.ts` | 100.00 (2/2) | — (0/0) | — (0/0) | 100.00 (2/2) |
| `src/api/mock/data/way-lookup.ts` | 80.00 (4/5) | 50.00 (1/2) | 100.00 (1/1) | 80.00 (4/5) |
| `src/api/mock/data/way-lookups.ts` | 87.50 (7/8) | 50.00 (1/2) | 100.00 (2/2) | 87.50 (7/8) |
| `src/api/mock/events.ts` | 7.89 (3/38) | 0.00 (0/21) | 6.66 (1/15) | 9.09 (3/33) |
| `src/api/mock/friendships.ts` | 87.21 (116/133) | 67.69 (44/65) | 93.22 (55/59) | 86.84 (99/114) |
| `src/api/mock/global-events.ts` | 56.25 (9/16) | 0.00 (0/4) | 57.14 (4/7) | 57.14 (8/14) |
| `src/api/mock/interests.ts` | 92.50 (37/40) | 100.00 (10/10) | 84.21 (16/19) | 100.00 (32/32) |
| `src/api/mock/invitation-card.ts` | 100.00 (1/1) | — (0/0) | 100.00 (1/1) | 100.00 (1/1) |
| `src/api/mock/library-replies.ts` | 71.87 (23/32) | 45.45 (10/22) | 100.00 (5/5) | 70.96 (22/31) |
| `src/api/mock/party.ts` | 26.92 (14/52) | 24.13 (7/29) | 38.23 (13/34) | 24.39 (10/41) |
| `src/api/mock/plan-quest.ts` | 79.31 (23/29) | 83.33 (10/12) | 76.92 (10/13) | 84.00 (21/25) |
| `src/api/mock/private-zones.ts` | 100.00 (51/51) | 92.85 (26/28) | 100.00 (20/20) | 100.00 (43/43) |
| `src/api/mock/room-requests.ts` | 6.00 (3/50) | 0.00 (0/41) | 4.76 (1/21) | 6.12 (3/49) |
| `src/api/mock/room.ts` | 42.85 (24/56) | 45.83 (11/24) | 30.76 (12/39) | 43.47 (20/46) |
| `src/api/mock/row-four-copies.ts` | 100.00 (6/6) | 100.00 (4/4) | 100.00 (4/4) | 100.00 (5/5) |
| `src/api/mock/seat-stays.ts` | 20.00 (2/10) | 0.00 (0/2) | 0.00 (0/4) | 25.00 (2/8) |
| `src/api/mock/timetable.ts` | 92.98 (53/57) | 81.48 (22/27) | 100.00 (29/29) | 91.11 (41/45) |
| `src/api/mock/tutorial.ts` | 100.00 (59/59) | 94.87 (37/39) | 100.00 (25/25) | 100.00 (55/55) |
| `src/api/mock/walking-route.ts` | 100.00 (21/21) | 100.00 (4/4) | 100.00 (4/4) | 100.00 (21/21) |
| `src/api/party-types.ts` | — (0/0) | — (0/0) | — (0/0) | — (0/0) |
| `src/api/plan-asks.ts` | 100.00 (8/8) | 100.00 (2/2) | 100.00 (3/3) | 100.00 (8/8) |
| `src/api/plan-part-types.ts` | — (0/0) | — (0/0) | — (0/0) | — (0/0) |
| `src/api/plan-quest-types.ts` | — (0/0) | — (0/0) | — (0/0) | — (0/0) |
| `src/api/private-zone-outline.ts` | 100.00 (44/44) | 85.00 (17/20) | 100.00 (12/12) | 100.00 (40/40) |
| `src/api/private-zone-types.ts` | — (0/0) | — (0/0) | — (0/0) | — (0/0) |
| `src/api/queries.ts` | 100.00 (106/106) | 100.00 (4/4) | 100.00 (47/47) | 100.00 (89/89) |
| `src/api/query-client.ts` | 100.00 (3/3) | 100.00 (5/5) | 100.00 (2/2) | 100.00 (3/3) |
| `src/api/quest-parts-types.ts` | — (0/0) | — (0/0) | — (0/0) | — (0/0) |
| `src/api/quest-parts/build.ts` | — (0/0) | — (0/0) | — (0/0) | — (0/0) |
| `src/api/quest-parts/faces.ts` | 100.00 (15/15) | 90.00 (9/10) | 100.00 (8/8) | 100.00 (13/13) |
| `src/api/quest-parts/hidden-posts.ts` | 100.00 (3/3) | — (0/0) | 100.00 (2/2) | 100.00 (3/3) |
| `src/api/quest-parts/invitation-places.ts` | 100.00 (3/3) | 75.00 (3/4) | 100.00 (1/1) | 100.00 (3/3) |
| `src/api/quest-parts/invitation-times.ts` | 100.00 (4/4) | 75.00 (3/4) | 100.00 (1/1) | 100.00 (4/4) |
| `src/api/quest-parts/notes.ts` | 100.00 (1/1) | 100.00 (2/2) | 100.00 (1/1) | 100.00 (1/1) |
| `src/api/quest-parts/official.ts` | 100.00 (7/7) | 100.00 (2/2) | 100.00 (3/3) | 100.00 (6/6) |
| `src/api/quest-parts/past-quests.ts` | 100.00 (5/5) | 80.00 (4/5) | 100.00 (3/3) | 100.00 (4/4) |
| `src/api/quest-parts/photos.ts` | 100.00 (6/6) | 100.00 (6/6) | 100.00 (1/1) | 100.00 (6/6) |
| `src/api/quest-parts/seekers.ts` | 100.00 (7/7) | 100.00 (2/2) | 100.00 (3/3) | 100.00 (6/6) |
| `src/api/quest-parts/stable-pick.ts` | 87.50 (7/8) | 50.00 (2/4) | 100.00 (2/2) | 87.50 (7/8) |
| `src/api/quest-parts/tags.ts` | 100.00 (6/6) | 100.00 (10/10) | 100.00 (2/2) | 100.00 (6/6) |
| `src/api/quest-parts/with-parts.ts` | 100.00 (49/49) | 93.33 (14/15) | 100.00 (31/31) | 100.00 (43/43) |
| `src/api/recruiting-plan-types.ts` | — (0/0) | — (0/0) | — (0/0) | — (0/0) |
| `src/api/refusal-types.ts` | 100.00 (2/2) | — (0/0) | — (0/0) | 100.00 (2/2) |
| `src/api/relax-types.ts` | — (0/0) | — (0/0) | — (0/0) | — (0/0) |
| `src/api/room-requests.ts` | 100.00 (48/48) | 97.43 (38/39) | 100.00 (35/35) | 100.00 (48/48) |
| `src/api/room-types.ts` | — (0/0) | — (0/0) | — (0/0) | — (0/0) |
| `src/api/scene-roles.ts` | — (0/0) | — (0/0) | — (0/0) | — (0/0) |
| `src/api/screen-data.ts` | 100.00 (9/9) | 100.00 (2/2) | 100.00 (7/7) | 100.00 (6/6) |
| `src/api/seat-stay-types.ts` | — (0/0) | — (0/0) | — (0/0) | — (0/0) |
| `src/api/server/answers.ts` | 100.00 (63/63) | 100.00 (102/102) | 100.00 (42/42) | 100.00 (60/60) |
| `src/api/server/assistant-client.ts` | 100.00 (39/39) | 100.00 (70/70) | 100.00 (16/16) | 100.00 (38/38) |
| `src/api/server/chip-answers.ts` | 100.00 (7/7) | 100.00 (5/5) | 100.00 (3/3) | 100.00 (7/7) |
| `src/api/server/client.ts` | 98.07 (51/52) | 83.33 (5/6) | 97.67 (42/43) | 98.07 (51/52) |
| `src/api/server/event-client.ts` | 46.15 (6/13) | 64.70 (11/17) | 40.00 (4/10) | 46.15 (6/13) |
| `src/api/server/http.ts` | 96.10 (74/77) | 93.65 (59/63) | 100.00 (15/15) | 96.10 (74/77) |
| `src/api/server/interest-client.ts` | 93.33 (14/15) | 90.00 (9/10) | 100.00 (10/10) | 92.30 (12/13) |
| `src/api/server/invitation-card-client.ts` | 100.00 (16/16) | 100.00 (34/34) | 100.00 (10/10) | 100.00 (16/16) |
| `src/api/server/late-client.ts` | 100.00 (4/4) | 100.00 (2/2) | 100.00 (2/2) | 100.00 (4/4) |
| `src/api/server/library-card-answers.ts` | 100.00 (21/21) | 94.52 (69/73) | 100.00 (13/13) | 100.00 (20/20) |
| `src/api/server/lookup-answers.ts` | 100.00 (16/16) | 100.00 (32/32) | 100.00 (5/5) | 100.00 (16/16) |
| `src/api/server/menu-answers.ts` | 100.00 (8/8) | 100.00 (16/16) | 100.00 (3/3) | 100.00 (8/8) |
| `src/api/server/missing-input-answers.ts` | 100.00 (6/6) | 100.00 (8/8) | 100.00 (4/4) | 100.00 (6/6) |
| `src/api/server/party-client.ts` | 100.00 (17/17) | 100.00 (13/13) | 100.00 (16/16) | 100.00 (16/16) |
| `src/api/server/plan-answers.ts` | 100.00 (43/43) | 100.00 (98/98) | 100.00 (30/30) | 100.00 (41/41) |
| `src/api/server/plan-inputs.ts` | 100.00 (24/24) | 100.00 (35/35) | 100.00 (14/14) | 100.00 (21/21) |
| `src/api/server/plan-quest-client.ts` | 100.00 (14/14) | 100.00 (19/19) | 100.00 (9/9) | 100.00 (14/14) |
| `src/api/server/position-answers.ts` | 100.00 (5/5) | 100.00 (11/11) | 100.00 (2/2) | 100.00 (4/4) |
| `src/api/server/private-zone-client.ts` | 100.00 (7/7) | 100.00 (2/2) | 100.00 (6/6) | 100.00 (7/7) |
| `src/api/server/quest-answers.ts` | 100.00 (6/6) | 100.00 (23/23) | 100.00 (2/2) | 100.00 (6/6) |
| `src/api/server/refusal-answers.ts` | 100.00 (6/6) | 100.00 (11/11) | 100.00 (2/2) | 100.00 (6/6) |
| `src/api/server/relax-answers.ts` | 87.50 (7/8) | 90.00 (9/10) | 100.00 (3/3) | 87.50 (7/8) |
| `src/api/server/room-client.ts` | 100.00 (28/28) | 100.00 (9/9) | 100.00 (25/25) | 100.00 (28/28) |
| `src/api/server/seat-stay-client.ts` | 100.00 (4/4) | 66.66 (2/3) | 100.00 (2/2) | 100.00 (4/4) |
| `src/api/server/shuttle-answers.ts` | 100.00 (4/4) | 100.00 (8/8) | 100.00 (3/3) | 100.00 (4/4) |
| `src/api/server/study-answers.ts` | 100.00 (9/9) | 100.00 (16/16) | 100.00 (6/6) | 100.00 (8/8) |
| `src/api/server/timetable-reading-client.ts` | 100.00 (24/24) | 96.87 (31/32) | 100.00 (13/13) | 100.00 (23/23) |
| `src/api/server/tutorial-client.ts` | 100.00 (30/30) | 100.00 (34/34) | 100.00 (19/19) | 100.00 (30/30) |
| `src/api/server/tutorial-guide-answers.ts` | 100.00 (23/23) | 100.00 (43/43) | 100.00 (16/16) | 100.00 (22/22) |
| `src/api/server/waiting-answers.ts` | 100.00 (16/16) | 100.00 (25/25) | 100.00 (9/9) | 100.00 (16/16) |
| `src/api/servers.ts` | 100.00 (4/4) | 100.00 (5/5) | 100.00 (4/4) | 100.00 (4/4) |
| `src/api/shuttle-types.ts` | — (0/0) | — (0/0) | — (0/0) | — (0/0) |
| `src/api/study-types.ts` | — (0/0) | — (0/0) | — (0/0) | — (0/0) |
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
| `src/app/(signed-in)/_layout.tsx` | 100.00 (34/34) | 95.83 (23/24) | 100.00 (10/10) | 100.00 (34/34) |
| `src/app/(signed-in)/boards/[board].tsx` | 100.00 (2/2) | 50.00 (1/2) | 100.00 (1/1) | 100.00 (2/2) |
| `src/app/(signed-in)/boards/index.tsx` | 100.00 (2/2) | 100.00 (2/2) | 100.00 (1/1) | 100.00 (2/2) |
| `src/app/(signed-in)/invite/[token].tsx` | 100.00 (2/2) | — (0/0) | 100.00 (1/1) | 100.00 (2/2) |
| `src/app/(signed-in)/map-sources.tsx` | 100.00 (1/1) | — (0/0) | 100.00 (1/1) | 100.00 (1/1) |
| `src/app/(signed-in)/me/friends/add.tsx` | 100.00 (1/1) | — (0/0) | 100.00 (1/1) | 100.00 (1/1) |
| `src/app/(signed-in)/me/friends/index.tsx` | 100.00 (1/1) | — (0/0) | 100.00 (1/1) | 100.00 (1/1) |
| `src/app/(signed-in)/me/friends/requests.tsx` | 100.00 (1/1) | — (0/0) | 100.00 (1/1) | 100.00 (1/1) |
| `src/app/(signed-in)/me/interests.tsx` | 100.00 (1/1) | — (0/0) | 100.00 (1/1) | 100.00 (1/1) |
| `src/app/(signed-in)/me/location-sharing.tsx` | 100.00 (1/1) | — (0/0) | 100.00 (1/1) | 100.00 (1/1) |
| `src/app/(signed-in)/me/parties.tsx` | 100.00 (1/1) | — (0/0) | 100.00 (1/1) | 100.00 (1/1) |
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
| `src/app/_layout.tsx` | 0.00 (0/9) | 0.00 (0/6) | 0.00 (0/2) | 0.00 (0/9) |
| `src/app/catalogue.tsx` | 75.00 (3/4) | 50.00 (1/2) | 100.00 (1/1) | 75.00 (3/4) |
| `src/app/consent.tsx` | 100.00 (1/1) | 100.00 (2/2) | 100.00 (1/1) | 100.00 (1/1) |
| `src/app/index.tsx` | 100.00 (2/2) | — (0/0) | 100.00 (1/1) | 100.00 (2/2) |
| `src/app/legal/[document].tsx` | 100.00 (2/2) | 100.00 (2/2) | 100.00 (1/1) | 100.00 (2/2) |
| `src/app/map-check.tsx` | 66.66 (2/3) | 50.00 (1/2) | 100.00 (1/1) | 66.66 (2/3) |
| `src/app/ocr-check.tsx` | 0.00 (0/4) | 0.00 (0/2) | 0.00 (0/1) | 0.00 (0/4) |
| `src/app/onboarding.tsx` | 100.00 (1/1) | 100.00 (2/2) | 100.00 (1/1) | 100.00 (1/1) |
| `src/app/push-check.tsx` | 0.00 (0/3) | 0.00 (0/2) | 0.00 (0/1) | 0.00 (0/3) |
| `src/app/sign-in.tsx` | 100.00 (1/1) | 100.00 (2/2) | 100.00 (1/1) | 100.00 (1/1) |
| `src/auth/google.ts` | 96.15 (25/26) | 94.28 (33/35) | 100.00 (7/7) | 96.15 (25/26) |
| `src/auth/google.web.ts` | 0.00 (0/3) | — (0/0) | 0.00 (0/3) | 0.00 (0/3) |
| `src/auth/id-token.ts` | 96.96 (32/33) | 94.11 (16/17) | 100.00 (7/7) | 96.87 (31/32) |
| `src/auth/sign-in.ts` | 98.14 (53/54) | 90.24 (37/41) | 100.00 (10/10) | 98.14 (53/54) |
| `src/auth/tokens.ts` | 93.75 (15/16) | 100.00 (8/8) | 100.00 (5/5) | 93.75 (15/16) |
| `src/catalogue/basics.tsx` | 73.68 (14/19) | — (0/0) | 66.66 (10/15) | 82.35 (14/17) |
| `src/catalogue/composites.tsx` | 85.18 (23/27) | 0.00 (0/2) | 84.61 (11/13) | 85.18 (23/27) |
| `src/catalogue/layout.tsx` | 100.00 (3/3) | 100.00 (2/2) | 100.00 (2/2) | 100.00 (3/3) |
| `src/catalogue/screens.tsx` | 92.30 (24/26) | — (0/0) | 83.33 (10/12) | 92.30 (24/26) |
| `src/clock.ts` | 100.00 (2/2) | 100.00 (2/2) | 100.00 (2/2) | 100.00 (2/2) |
| `src/design-system/app-bar.tsx` | 100.00 (6/6) | 100.00 (13/13) | 100.00 (3/3) | 100.00 (6/6) |
| `src/design-system/avatar.tsx` | 92.85 (13/14) | 92.30 (12/13) | 100.00 (3/3) | 92.85 (13/14) |
| `src/design-system/badge.tsx` | 100.00 (5/5) | 100.00 (11/11) | 100.00 (1/1) | 100.00 (5/5) |
| `src/design-system/bottom-nav.tsx` | 100.00 (13/13) | 100.00 (21/21) | 100.00 (7/7) | 100.00 (13/13) |
| `src/design-system/bottom-sheet.tsx` | 100.00 (18/18) | 100.00 (8/8) | 100.00 (4/4) | 100.00 (18/18) |
| `src/design-system/button.tsx` | 100.00 (8/8) | 100.00 (35/35) | 100.00 (2/2) | 100.00 (8/8) |
| `src/design-system/card.ts` | 100.00 (1/1) | — (0/0) | — (0/0) | 100.00 (1/1) |
| `src/design-system/chat-input.tsx` | 100.00 (22/22) | 100.00 (19/19) | 100.00 (10/10) | 100.00 (22/22) |
| `src/design-system/chip-row.tsx` | 100.00 (6/6) | 100.00 (5/5) | 100.00 (4/4) | 100.00 (5/5) |
| `src/design-system/chip.tsx` | 100.00 (12/12) | 100.00 (22/22) | 100.00 (3/3) | 100.00 (12/12) |
| `src/design-system/choice-grid.tsx` | 100.00 (42/42) | 97.05 (33/34) | 100.00 (21/21) | 100.00 (41/41) |
| `src/design-system/day-tile.tsx` | 100.00 (5/5) | 100.00 (8/8) | 100.00 (1/1) | 100.00 (5/5) |
| `src/design-system/dialog.tsx` | 100.00 (4/4) | 100.00 (15/15) | 100.00 (1/1) | 100.00 (4/4) |
| `src/design-system/event-card.tsx` | 100.00 (7/7) | 100.00 (17/17) | 100.00 (5/5) | 100.00 (7/7) |
| `src/design-system/full-screen-panel.tsx` | 93.75 (15/16) | 95.00 (19/20) | 100.00 (3/3) | 93.75 (15/16) |
| `src/design-system/icon.tsx` | 95.00 (19/20) | 84.21 (16/19) | 100.00 (7/7) | 94.73 (18/19) |
| `src/design-system/index.ts` | — (0/0) | — (0/0) | — (0/0) | — (0/0) |
| `src/design-system/insets.ts` | 100.00 (2/2) | 100.00 (2/2) | 100.00 (1/1) | 100.00 (2/2) |
| `src/design-system/list-row.tsx` | 100.00 (12/12) | 100.00 (18/18) | 100.00 (6/6) | 100.00 (12/12) |
| `src/design-system/map-answer.tsx` | 100.00 (50/50) | 100.00 (85/85) | 100.00 (8/8) | 100.00 (50/50) |
| `src/design-system/map-group-pin.tsx` | 100.00 (16/16) | 75.00 (9/12) | 100.00 (7/7) | 100.00 (15/15) |
| `src/design-system/map-mark-badge.tsx` | 100.00 (5/5) | 100.00 (10/10) | 100.00 (1/1) | 100.00 (5/5) |
| `src/design-system/map-person.tsx` | 100.00 (16/16) | 100.00 (29/29) | 100.00 (2/2) | 100.00 (16/16) |
| `src/design-system/map-pin.tsx` | 100.00 (32/32) | 100.00 (44/44) | 100.00 (6/6) | 100.00 (32/32) |
| `src/design-system/map-study-cluster.tsx` | 100.00 (5/5) | 33.33 (1/3) | 100.00 (1/1) | 100.00 (5/5) |
| `src/design-system/map-tutorial-pin.tsx` | 100.00 (13/13) | 100.00 (19/19) | 100.00 (2/2) | 100.00 (13/13) |
| `src/design-system/overlay.tsx` | 100.00 (19/19) | 100.00 (4/4) | 100.00 (8/8) | 100.00 (19/19) |
| `src/design-system/search-field.tsx` | 100.00 (3/3) | 100.00 (3/3) | 100.00 (2/2) | 100.00 (3/3) |
| `src/design-system/segmented-tabs.tsx` | 100.00 (7/7) | 100.00 (13/13) | 100.00 (3/3) | 100.00 (7/7) |
| `src/design-system/side-panel.tsx` | 100.00 (7/7) | 100.00 (2/2) | 100.00 (1/1) | 100.00 (7/7) |
| `src/design-system/states.tsx` | 100.00 (4/4) | 100.00 (4/4) | 100.00 (3/3) | 100.00 (4/4) |
| `src/design-system/switch.tsx` | 100.00 (3/3) | 100.00 (3/3) | 100.00 (2/2) | 100.00 (3/3) |
| `src/design-system/text-field.tsx` | 100.00 (8/8) | 100.00 (18/18) | 100.00 (3/3) | 100.00 (8/8) |
| `src/design-system/toast.tsx` | 98.11 (52/53) | 93.75 (30/32) | 100.00 (24/24) | 97.87 (46/47) |
| `src/design-system/tokens.ts` | 100.00 (21/21) | — (0/0) | — (0/0) | 100.00 (21/21) |
| `src/design-system/use-slide.ts` | 100.00 (19/19) | 100.00 (20/20) | 100.00 (5/5) | 100.00 (18/18) |
| `src/design-system/waiting-dots.tsx` | 100.00 (9/9) | 100.00 (4/4) | 100.00 (2/2) | 100.00 (9/9) |
| `src/dev-settings.ts` | 100.00 (20/20) | 100.00 (20/20) | 100.00 (10/10) | 100.00 (19/19) |
| `src/features/assistant/answer-camera.ts` | 100.00 (57/57) | 97.56 (40/41) | 100.00 (17/17) | 100.00 (50/50) |
| `src/features/assistant/answer-drawing.ts` | 100.00 (6/6) | — (0/0) | 100.00 (2/2) | 100.00 (6/6) |
| `src/features/assistant/answer-groups.ts` | 100.00 (15/15) | 91.66 (11/12) | 100.00 (5/5) | 100.00 (13/13) |
| `src/features/assistant/answer-labels.ts` | 98.87 (88/89) | 95.12 (78/82) | 100.00 (33/33) | 98.68 (75/76) |
| `src/features/assistant/answer-marks.ts` | 100.00 (105/105) | 98.78 (81/82) | 100.00 (47/47) | 100.00 (86/86) |
| `src/features/assistant/answer-walks.ts` | 100.00 (23/23) | 100.00 (21/21) | 100.00 (14/14) | 100.00 (18/18) |
| `src/features/assistant/app-turn.ts` | 95.45 (21/22) | 55.55 (5/9) | 100.00 (6/6) | 94.73 (18/19) |
| `src/features/assistant/band-move.ts` | 100.00 (35/35) | 96.42 (27/28) | 100.00 (16/16) | 100.00 (31/31) |
| `src/features/assistant/follow-ups.ts` | 98.36 (60/61) | 91.78 (67/73) | 100.00 (16/16) | 98.18 (54/55) |
| `src/features/assistant/how-about.ts` | 100.00 (36/36) | 78.37 (29/37) | 100.00 (16/16) | 100.00 (31/31) |
| `src/features/assistant/invited-friends.ts` | 100.00 (16/16) | 93.33 (14/15) | 100.00 (5/5) | 100.00 (14/14) |
| `src/features/assistant/let-go.ts` | 100.00 (28/28) | 91.66 (11/12) | 100.00 (9/9) | 100.00 (26/26) |
| `src/features/assistant/made-quest-ids.ts` | 95.83 (23/24) | 100.00 (4/4) | 92.85 (13/14) | 95.00 (19/20) |
| `src/features/assistant/made-quests.ts` | 97.82 (45/46) | 83.33 (45/54) | 95.83 (23/24) | 97.50 (39/40) |
| `src/features/assistant/meet-input.ts` | 100.00 (4/4) | 83.33 (5/6) | 100.00 (2/2) | 100.00 (4/4) |
| `src/features/assistant/plan-input.ts` | 92.00 (23/25) | 90.90 (30/33) | 100.00 (11/11) | 91.30 (21/23) |
| `src/features/assistant/relaxed-plan.ts` | 100.00 (13/13) | 100.00 (21/21) | 100.00 (8/8) | 100.00 (10/10) |
| `src/features/assistant/restore.ts` | 100.00 (3/3) | 100.00 (4/4) | 100.00 (1/1) | 100.00 (3/3) |
| `src/features/assistant/row-four-inputs.ts` | 100.00 (13/13) | 100.00 (11/11) | 100.00 (4/4) | 100.00 (12/12) |
| `src/features/assistant/study-area.ts` | 100.00 (34/34) | 96.87 (31/32) | 100.00 (10/10) | 100.00 (33/33) |
| `src/features/assistant/time-band.ts` | 100.00 (32/32) | 100.00 (22/22) | 100.00 (14/14) | 100.00 (32/32) |
| `src/features/assistant/turn.ts` | 100.00 (16/16) | 100.00 (8/8) | 100.00 (3/3) | 100.00 (15/15) |
| `src/features/assistant/use-chat.ts` | 97.95 (96/98) | 94.73 (36/38) | 100.00 (31/31) | 97.87 (92/94) |
| `src/features/assistant/use-how-about.ts` | 90.24 (37/41) | 79.48 (31/39) | 92.30 (12/13) | 89.47 (34/38) |
| `src/features/assistant/use-made-quests.ts` | 100.00 (31/31) | 91.66 (11/12) | 100.00 (12/12) | 100.00 (29/29) |
| `src/features/assistant/use-plan-invitation.ts` | 97.67 (126/129) | 90.58 (77/85) | 100.00 (44/44) | 97.50 (117/120) |
| `src/features/assistant/use-shown-answer.ts` | 100.00 (78/78) | 89.23 (58/65) | 97.43 (38/39) | 100.00 (67/67) |
| `src/features/assistant/use-shown-lookup.ts` | 100.00 (13/13) | 100.00 (18/18) | 100.00 (8/8) | 100.00 (11/11) |
| `src/features/assistant/use-tap-answer.ts` | 100.00 (16/16) | 92.85 (26/28) | 100.00 (7/7) | 100.00 (16/16) |
| `src/features/dining/adapter.ts` | 98.14 (53/54) | 92.85 (39/42) | 100.00 (24/24) | 97.72 (43/44) |
| `src/features/dining/use-dining.ts` | 100.00 (16/16) | 100.00 (12/12) | 100.00 (5/5) | 100.00 (15/15) |
| `src/features/events/adapter.ts` | 98.11 (52/53) | 93.84 (61/65) | 100.00 (24/24) | 98.00 (49/50) |
| `src/features/events/use-events.ts` | 100.00 (5/5) | 50.00 (7/14) | 100.00 (4/4) | 100.00 (5/5) |
| `src/features/events/use-favorite.ts` | 100.00 (18/18) | 100.00 (2/2) | 100.00 (8/8) | 100.00 (16/16) |
| `src/features/first-run/rules.ts` | 100.00 (18/18) | 100.00 (21/21) | 100.00 (5/5) | 100.00 (18/18) |
| `src/features/first-run/use-first-run.ts` | 96.55 (28/29) | 92.30 (12/13) | 91.66 (11/12) | 100.00 (26/26) |
| `src/features/friends/adapter.ts` | 100.00 (29/29) | 100.00 (38/38) | 100.00 (15/15) | 100.00 (26/26) |
| `src/features/friends/profile.ts` | 100.00 (19/19) | 100.00 (20/20) | 100.00 (6/6) | 100.00 (19/19) |
| `src/features/friends/seen-of-me.ts` | 100.00 (13/13) | 100.00 (11/11) | 100.00 (6/6) | 100.00 (12/12) |
| `src/features/friends/use-friend-changes.ts` | 100.00 (8/8) | — (0/0) | 100.00 (4/4) | 100.00 (7/7) |
| `src/features/friends/use-friend-profile.ts` | 100.00 (3/3) | 100.00 (2/2) | 100.00 (2/2) | 100.00 (2/2) |
| `src/features/friends/use-friend-requests.ts` | 66.66 (2/3) | — (0/0) | 50.00 (1/2) | 66.66 (2/3) |
| `src/features/friends/use-friends.ts` | 100.00 (9/9) | 80.00 (8/10) | 100.00 (3/3) | 100.00 (8/8) |
| `src/features/friends/use-invite-link.ts` | 75.00 (6/8) | 50.00 (1/2) | 66.66 (2/3) | 75.00 (6/8) |
| `src/features/friends/use-my-friend-id.ts` | 100.00 (2/2) | — (0/0) | 100.00 (2/2) | 100.00 (1/1) |
| `src/features/friends/use-my-switches.ts` | 100.00 (3/3) | 100.00 (4/4) | 100.00 (1/1) | 100.00 (3/3) |
| `src/features/friends/use-send-invite-link.ts` | 88.88 (8/9) | — (0/0) | 80.00 (4/5) | 100.00 (8/8) |
| `src/features/interests/adapter.ts` | 100.00 (6/6) | 100.00 (2/2) | 100.00 (5/5) | 100.00 (4/4) |
| `src/features/interests/use-interests.ts` | 100.00 (12/12) | 100.00 (2/2) | 100.00 (4/4) | 100.00 (11/11) |
| `src/features/map/adapter.ts` | 100.00 (57/57) | 97.26 (71/73) | 100.00 (28/28) | 100.00 (54/54) |
| `src/features/map/event-cards.ts` | 100.00 (7/7) | 100.00 (12/12) | 100.00 (3/3) | 100.00 (6/6) |
| `src/features/map/event-merges.ts` | 97.05 (33/34) | 90.62 (29/32) | 100.00 (17/17) | 96.42 (27/28) |
| `src/features/map/event-pins.ts` | 100.00 (4/4) | 100.00 (5/5) | 100.00 (2/2) | 100.00 (4/4) |
| `src/features/map/interest-marks.ts` | 99.05 (105/106) | 88.23 (75/85) | 100.00 (49/49) | 98.88 (89/90) |
| `src/features/map/invitation-cards.ts` | 100.00 (3/3) | — (0/0) | 100.00 (2/2) | 100.00 (2/2) |
| `src/features/map/made-quest-cards.ts` | 100.00 (10/10) | 100.00 (4/4) | 100.00 (6/6) | 100.00 (8/8) |
| `src/features/map/overlap.ts` | 100.00 (43/43) | 100.00 (20/20) | 100.00 (13/13) | 100.00 (39/39) |
| `src/features/map/place-groups.ts` | 100.00 (41/41) | 92.10 (35/38) | 100.00 (19/19) | 100.00 (32/32) |
| `src/features/map/short-name.ts` | 100.00 (31/31) | 90.00 (36/40) | 100.00 (7/7) | 100.00 (31/31) |
| `src/features/map/use-interest-marks.ts` | 98.48 (65/66) | 90.38 (47/52) | 94.73 (18/19) | 100.00 (60/60) |
| `src/features/map/use-layer-failure.ts` | 100.00 (6/6) | 100.00 (4/4) | 100.00 (2/2) | 100.00 (6/6) |
| `src/features/map/use-map-cards.ts` | 100.00 (13/13) | 88.46 (23/26) | 100.00 (6/6) | 100.00 (12/12) |
| `src/features/map/use-walking-route.ts` | 100.00 (11/11) | 100.00 (12/12) | 100.00 (4/4) | 100.00 (11/11) |
| `src/features/notifications/adapter.ts` | 100.00 (30/30) | 97.14 (34/35) | 100.00 (22/22) | 100.00 (26/26) |
| `src/features/notifications/address.ts` | 80.00 (4/5) | 50.00 (1/2) | 100.00 (2/2) | 80.00 (4/5) |
| `src/features/notifications/use-notices.ts` | 100.00 (17/17) | 100.00 (14/14) | 100.00 (8/8) | 100.00 (13/13) |
| `src/features/parties/adapter.ts` | 100.00 (5/5) | 100.00 (8/8) | 100.00 (2/2) | 100.00 (4/4) |
| `src/features/parties/declined.ts` | 88.88 (8/9) | 0.00 (0/1) | 83.33 (5/6) | 87.50 (7/8) |
| `src/features/parties/use-active-party.ts` | 100.00 (2/2) | 100.00 (2/2) | 100.00 (2/2) | 100.00 (2/2) |
| `src/features/party/boards.ts` | 100.00 (5/5) | 50.00 (1/2) | 100.00 (4/4) | 100.00 (3/3) |
| `src/features/party/event-kinds.ts` | 100.00 (17/17) | 100.00 (8/8) | 100.00 (5/5) | 100.00 (15/15) |
| `src/features/party/finding.ts` | 100.00 (44/44) | 88.46 (23/26) | 100.00 (21/21) | 100.00 (42/42) |
| `src/features/party/held-proposal.ts` | 100.00 (3/3) | — (0/0) | 100.00 (2/2) | 100.00 (3/3) |
| `src/features/party/making.ts` | 95.31 (61/64) | 84.00 (84/100) | 100.00 (23/23) | 95.16 (59/62) |
| `src/features/party/mine.ts` | 100.00 (70/70) | 93.58 (73/78) | 100.00 (27/27) | 100.00 (63/63) |
| `src/features/party/posts.ts` | 95.00 (38/40) | 88.88 (40/45) | 95.65 (22/23) | 96.87 (31/32) |
| `src/features/party/use-party.ts` | 98.48 (65/66) | 67.05 (57/85) | 100.00 (32/32) | 98.24 (56/57) |
| `src/features/places/picked-place.ts` | 100.00 (4/4) | — (0/0) | 100.00 (2/2) | 100.00 (4/4) |
| `src/features/places/typed-place.ts` | 95.45 (21/22) | 90.00 (18/20) | 88.88 (8/9) | 100.00 (19/19) |
| `src/features/places/use-place-at.ts` | 92.00 (23/25) | 77.77 (14/18) | 100.00 (10/10) | 92.00 (23/25) |
| `src/features/private-zones/thinning.ts` | 97.14 (34/35) | 85.71 (12/14) | 100.00 (9/9) | 96.66 (29/30) |
| `src/features/private-zones/use-private-zones.ts` | 83.33 (10/12) | 0.00 (0/2) | 100.00 (4/4) | 81.81 (9/11) |
| `src/features/private-zones/zone-lines.ts` | 100.00 (38/38) | 83.33 (10/12) | 100.00 (11/11) | 100.00 (33/33) |
| `src/features/quests/adapter.ts` | 98.05 (101/103) | 92.10 (105/114) | 100.00 (39/39) | 97.82 (90/92) |
| `src/features/quests/gone-watch.tsx` | 100.00 (23/23) | 100.00 (13/13) | 100.00 (6/6) | 100.00 (20/20) |
| `src/features/quests/leaving.ts` | 100.00 (7/7) | 100.00 (2/2) | 100.00 (2/2) | 100.00 (7/7) |
| `src/features/quests/refusals.ts` | 100.00 (6/6) | 90.00 (9/10) | 100.00 (1/1) | 100.00 (6/6) |
| `src/features/quests/room-adapter.ts` | 100.00 (67/67) | 100.00 (82/82) | 100.00 (25/25) | 100.00 (57/57) |
| `src/features/quests/rules.ts` | 100.00 (3/3) | — (0/0) | 100.00 (3/3) | 100.00 (2/2) |
| `src/features/quests/use-next-quest.ts` | 100.00 (2/2) | 100.00 (2/2) | 100.00 (2/2) | 100.00 (2/2) |
| `src/features/quests/use-quest-rows.ts` | 100.00 (6/6) | 80.00 (8/10) | 100.00 (2/2) | 100.00 (6/6) |
| `src/features/quests/use-room.ts` | 100.00 (8/8) | 76.92 (10/13) | 100.00 (4/4) | 100.00 (7/7) |
| `src/features/quests/use-walking-times.ts` | 98.52 (67/68) | 94.11 (48/51) | 100.00 (18/18) | 98.46 (64/65) |
| `src/features/quests/walking-times.ts` | 95.23 (20/21) | 94.73 (18/19) | 100.00 (6/6) | 95.23 (20/21) |
| `src/features/sharing/use-master-switch.ts` | 96.29 (26/27) | 100.00 (6/6) | 90.90 (10/11) | 100.00 (24/24) |
| `src/features/shuttle/adapter.ts` | 100.00 (48/48) | 82.14 (23/28) | 100.00 (18/18) | 100.00 (45/45) |
| `src/features/shuttle/line.ts` | 97.36 (37/38) | 61.53 (16/26) | 100.00 (6/6) | 97.29 (36/37) |
| `src/features/shuttle/use-shuttle.ts` | 100.00 (54/54) | 100.00 (21/21) | 100.00 (21/21) | 100.00 (48/48) |
| `src/features/study/adapter.ts` | 96.42 (27/28) | 79.16 (19/24) | 100.00 (18/18) | 95.65 (22/23) |
| `src/features/study/use-study.ts` | 80.64 (25/31) | 61.90 (13/21) | 80.00 (8/10) | 80.00 (24/30) |
| `src/features/tab-tour/rules.ts` | 100.00 (5/5) | 100.00 (6/6) | 100.00 (2/2) | 100.00 (4/4) |
| `src/features/tab-tour/use-tab-tour.tsx` | 94.28 (33/35) | 90.47 (19/21) | 88.88 (8/9) | 97.05 (33/34) |
| `src/features/timetable-ocr/block-text.ts` | 100.00 (70/70) | 90.47 (76/84) | 100.00 (25/25) | 100.00 (63/63) |
| `src/features/timetable-ocr/blocks.ts` | 99.19 (123/124) | 84.54 (93/110) | 100.00 (34/34) | 99.06 (106/107) |
| `src/features/timetable-ocr/building.ts` | 100.00 (17/17) | 100.00 (14/14) | 100.00 (3/3) | 100.00 (16/16) |
| `src/features/timetable-ocr/classes.ts` | 92.10 (35/38) | 93.75 (30/32) | 100.00 (14/14) | 90.90 (30/33) |
| `src/features/timetable-ocr/grid-geometry.ts` | 93.75 (15/16) | 80.00 (8/10) | 100.00 (3/3) | 93.33 (14/15) |
| `src/features/timetable-ocr/grid.ts` | 98.50 (132/134) | 87.77 (79/90) | 100.00 (35/35) | 98.26 (113/115) |
| `src/features/timetable-ocr/hours.ts` | 100.00 (93/93) | 88.11 (89/101) | 100.00 (28/28) | 100.00 (80/80) |
| `src/features/timetable-ocr/import-plan.ts` | 89.47 (17/19) | 85.71 (12/14) | 100.00 (2/2) | 89.47 (17/19) |
| `src/features/timetable-ocr/mask.ts` | 100.00 (46/46) | 87.80 (36/41) | 100.00 (6/6) | 100.00 (41/41) |
| `src/features/timetable-ocr/native-ocr.ts` | 100.00 (9/9) | 75.00 (3/4) | 100.00 (3/3) | 100.00 (9/9) |
| `src/features/timetable-ocr/parts.ts` | 100.00 (82/82) | 83.01 (44/53) | 100.00 (15/15) | 100.00 (71/71) |
| `src/features/timetable-ocr/pixels.ts` | 98.91 (91/92) | 68.80 (86/125) | 100.00 (7/7) | 98.83 (85/86) |
| `src/features/timetable-ocr/read-timetable.ts` | 96.00 (72/75) | 85.00 (68/80) | 100.00 (10/10) | 95.83 (69/72) |
| `src/features/timetable-ocr/server-reading.ts` | 100.00 (17/17) | 96.00 (24/25) | 100.00 (7/7) | 100.00 (16/16) |
| `src/features/timetable-ocr/title.ts` | 100.00 (13/13) | 92.85 (13/14) | 100.00 (2/2) | 100.00 (13/13) |
| `src/features/timetable-ocr/use-import-from-image.ts` | 76.53 (75/98) | 63.15 (36/57) | 71.42 (15/21) | 76.84 (73/95) |
| `src/features/timetable-ocr/words.ts` | 100.00 (29/29) | 87.50 (14/16) | 100.00 (12/12) | 100.00 (26/26) |
| `src/features/timetable/adapter.ts` | 100.00 (41/41) | 91.66 (22/24) | 100.00 (16/16) | 100.00 (35/35) |
| `src/features/timetable/class-form.ts` | 97.61 (41/42) | 80.95 (51/63) | 100.00 (22/22) | 97.43 (38/39) |
| `src/features/timetable/use-timetable.ts` | 95.45 (21/22) | 80.00 (8/10) | 85.71 (6/7) | 100.00 (21/21) |
| `src/features/timetable/use-versions.ts` | 93.54 (58/62) | 80.00 (16/20) | 100.00 (19/19) | 93.44 (57/61) |
| `src/features/timetable/use-week.ts` | 100.00 (5/5) | 75.00 (6/8) | 100.00 (2/2) | 100.00 (5/5) |
| `src/features/timetable/version-checks.ts` | 100.00 (26/26) | 100.00 (26/26) | 100.00 (6/6) | 100.00 (26/26) |
| `src/features/timetable/version-parts.ts` | 100.00 (17/17) | 100.00 (10/10) | 100.00 (8/8) | 100.00 (16/16) |
| `src/features/timetable/versions.ts` | 97.67 (126/129) | 83.33 (40/48) | 100.00 (47/47) | 97.39 (112/115) |
| `src/features/tutorial/guide.ts` | 97.50 (39/40) | 90.19 (46/51) | 100.00 (13/13) | 97.36 (37/38) |
| `src/features/tutorial/kwanjeong-check.ts` | 96.55 (28/29) | 100.00 (15/15) | 100.00 (8/8) | 96.42 (27/28) |
| `src/features/tutorial/rules.ts` | 100.00 (35/35) | 96.66 (29/30) | 100.00 (19/19) | 100.00 (27/27) |
| `src/features/tutorial/use-tutorial.ts` | 92.30 (24/26) | — (0/0) | 100.00 (14/14) | 90.47 (19/21) |
| `src/hooks/use-back-to-close.ts` | 100.00 (22/22) | 100.00 (14/14) | 100.00 (9/9) | 100.00 (22/22) |
| `src/hooks/use-keyboard-height.ts` | 100.00 (15/15) | 66.66 (6/9) | 100.00 (6/6) | 100.00 (15/15) |
| `src/hooks/use-loop.ts` | 100.00 (9/9) | 100.00 (2/2) | 100.00 (3/3) | 100.00 (9/9) |
| `src/hooks/use-now.ts` | 100.00 (10/10) | 100.00 (2/2) | 100.00 (5/5) | 100.00 (9/9) |
| `src/hooks/use-reduce-motion.ts` | 100.00 (13/13) | 50.00 (1/2) | 100.00 (6/6) | 100.00 (13/13) |
| `src/hooks/use-reveal-focused.ts` | 96.42 (27/28) | 90.00 (9/10) | 100.00 (13/13) | 96.42 (27/28) |
| `src/korea-time.ts` | 100.00 (33/33) | 83.33 (5/6) | 100.00 (18/18) | 100.00 (33/33) |
| `src/library/call-script.ts` | 100.00 (15/15) | 100.00 (15/15) | 100.00 (4/4) | 100.00 (15/15) |
| `src/library/cards/bookings.ts` | 100.00 (16/16) | 100.00 (20/20) | 100.00 (9/9) | 100.00 (16/16) |
| `src/library/cards/done.ts` | 100.00 (5/5) | 100.00 (2/2) | 100.00 (1/1) | 100.00 (5/5) |
| `src/library/cards/made.ts` | 100.00 (13/13) | 100.00 (6/6) | 100.00 (5/5) | 100.00 (13/13) |
| `src/library/cards/payloads.ts` | 100.00 (3/3) | 57.14 (4/7) | 100.00 (3/3) | 100.00 (3/3) |
| `src/library/cards/room-companions.ts` | 100.00 (32/32) | 90.62 (29/32) | 100.00 (17/17) | 100.00 (27/27) |
| `src/library/cards/room-window.ts` | 100.00 (13/13) | 68.42 (13/19) | 100.00 (4/4) | 100.00 (13/13) |
| `src/library/cards/rooms.ts` | 100.00 (37/37) | 100.00 (11/11) | 100.00 (20/20) | 100.00 (30/30) |
| `src/library/cards/seat-rooms.ts` | 100.00 (61/61) | 92.30 (60/65) | 100.00 (32/32) | 100.00 (49/49) |
| `src/library/cards/seats.ts` | 100.00 (16/16) | 85.71 (12/14) | 100.00 (10/10) | 100.00 (12/12) |
| `src/library/cards/slot-band.ts` | 97.56 (40/41) | 88.23 (30/34) | 93.75 (15/16) | 97.56 (40/41) |
| `src/library/cards/times.ts` | 100.00 (22/22) | 62.50 (5/8) | 100.00 (12/12) | 100.00 (22/22) |
| `src/library/client.ts` | 94.23 (49/52) | 86.48 (32/37) | 100.00 (25/25) | 94.11 (48/51) |
| `src/library/end-session.ts` | 100.00 (11/11) | 100.00 (6/6) | 100.00 (3/3) | 100.00 (11/11) |
| `src/library/errors.ts` | 100.00 (6/6) | 100.00 (2/2) | 100.00 (2/2) | 100.00 (6/6) |
| `src/library/flag.ts` | 100.00 (17/17) | 100.00 (1/1) | 100.00 (9/9) | 100.00 (17/17) |
| `src/library/hidden-transport.ts` | 99.13 (115/116) | 89.13 (41/46) | 100.00 (26/26) | 99.13 (115/116) |
| `src/library/hidden-view.tsx` | 85.71 (12/14) | — (0/0) | 77.77 (7/9) | 84.61 (11/13) |
| `src/library/library-session.tsx` | 98.94 (94/95) | 84.21 (16/19) | 100.00 (36/36) | 98.92 (92/93) |
| `src/library/library.ts` | 100.00 (2/2) | — (0/0) | — (0/0) | 100.00 (2/2) |
| `src/library/login-checks.ts` | 91.52 (54/59) | 91.66 (33/36) | 84.61 (11/13) | 94.64 (53/56) |
| `src/library/login-view.tsx` | 95.83 (23/24) | 90.00 (9/10) | 88.88 (8/9) | 95.83 (23/24) |
| `src/library/press.ts` | 100.00 (2/2) | — (0/0) | 100.00 (1/1) | 100.00 (2/2) |
| `src/library/replies.ts` | — (0/0) | — (0/0) | — (0/0) | — (0/0) |
| `src/library/room-bookings.ts` | 90.00 (63/70) | 89.18 (33/37) | 95.23 (20/21) | 91.04 (61/67) |
| `src/library/seat-stays.ts` | 81.81 (18/22) | 58.33 (7/12) | 100.00 (4/4) | 81.81 (18/22) |
| `src/library/site.ts` | 95.00 (19/20) | 92.30 (12/13) | 100.00 (8/8) | 95.00 (19/20) |
| `src/library/transport.ts` | — (0/0) | — (0/0) | — (0/0) | — (0/0) |
| `src/library/web-cookies.ts` | 100.00 (5/5) | 100.00 (2/2) | 100.00 (1/1) | 100.00 (5/5) |
| `src/live/connection.ts` | 87.69 (57/65) | 74.46 (35/47) | 94.73 (18/19) | 87.69 (57/65) |
| `src/live/invitation-answers.ts` | 100.00 (9/9) | 100.00 (5/5) | 100.00 (1/1) | 100.00 (9/9) |
| `src/live/late-reports.ts` | 100.00 (9/9) | 100.00 (8/8) | 100.00 (1/1) | 100.00 (9/9) |
| `src/live/listeners.ts` | 100.00 (10/10) | 100.00 (6/6) | 100.00 (6/6) | 100.00 (10/10) |
| `src/live/live-updates.tsx` | 97.95 (48/49) | 88.23 (30/34) | 100.00 (22/22) | 97.77 (44/45) |
| `src/map/campus.ts` | 100.00 (18/18) | 100.00 (8/8) | 100.00 (5/5) | 100.00 (18/18) |
| `src/map/capture.ts` | 100.00 (4/4) | 75.00 (3/4) | 100.00 (1/1) | 100.00 (4/4) |
| `src/map/index.ts` | — (0/0) | — (0/0) | — (0/0) | — (0/0) |
| `src/map/map.tsx` | 100.00 (14/14) | 93.75 (15/16) | 100.00 (3/3) | 100.00 (14/14) |
| `src/map/marker-images.tsx` | 92.13 (82/89) | 96.42 (27/28) | 88.57 (31/35) | 92.77 (77/83) |
| `src/map/marker-looks.tsx` | 100.00 (65/65) | 100.00 (113/113) | 100.00 (12/12) | 100.00 (64/64) |
| `src/map/native-map.tsx` | 100.00 (82/82) | 92.42 (61/66) | 100.00 (31/31) | 100.00 (75/75) |
| `src/map/native-module.ts` | 100.00 (2/2) | — (0/0) | 100.00 (1/1) | 100.00 (2/2) |
| `src/map/plain-map.tsx` | 100.00 (43/43) | 100.00 (18/18) | 100.00 (21/21) | 100.00 (38/38) |
| `src/map/plain-route.tsx` | 95.45 (21/22) | 60.00 (6/10) | 100.00 (6/6) | 95.45 (21/22) |
| `src/map/plain-things.tsx` | 100.00 (36/36) | 100.00 (22/22) | 100.00 (10/10) | 100.00 (35/35) |
| `src/map/projection.ts` | 100.00 (47/47) | 92.30 (24/26) | 100.00 (15/15) | 100.00 (44/44) |
| `src/map/types.ts` | — (0/0) | — (0/0) | — (0/0) | — (0/0) |
| `src/navigation/edge-back.tsx` | 88.46 (23/26) | 75.00 (9/12) | 100.00 (9/9) | 88.00 (22/25) |
| `src/navigation/swipe-rule.ts` | 100.00 (14/14) | 100.00 (8/8) | 100.00 (5/5) | 100.00 (14/14) |
| `src/polyfills.ts` | 0.00 (0/19) | 0.00 (0/8) | 0.00 (0/5) | 0.00 (0/15) |
| `src/position/background-rules.ts` | 100.00 (17/17) | 100.00 (23/23) | 100.00 (4/4) | 100.00 (17/17) |
| `src/position/background-sharing.tsx` | 82.35 (42/51) | 70.83 (17/24) | 65.00 (13/20) | 83.33 (40/48) |
| `src/position/background-task.ts` | 0.00 (0/8) | 0.00 (0/4) | 0.00 (0/3) | 0.00 (0/8) |
| `src/position/background-upload.ts` | 100.00 (17/17) | 100.00 (10/10) | 100.00 (1/1) | 100.00 (17/17) |
| `src/position/background.ts` | 60.00 (15/25) | 63.63 (7/11) | 66.66 (4/6) | 60.00 (15/25) |
| `src/position/index.ts` | — (0/0) | — (0/0) | — (0/0) | — (0/0) |
| `src/position/phone.ts` | 95.12 (39/41) | 77.77 (14/18) | 100.00 (11/11) | 95.12 (39/41) |
| `src/position/sending.tsx` | 98.75 (79/80) | 94.44 (34/36) | 100.00 (24/24) | 98.71 (77/78) |
| `src/position/use-phone.ts` | 100.00 (58/58) | 93.33 (28/30) | 100.00 (23/23) | 100.00 (54/54) |
| `src/position/use-position.tsx` | 92.00 (23/25) | 93.75 (15/16) | 81.81 (9/11) | 95.45 (21/22) |
| `src/position/walk.ts` | 100.00 (3/3) | 50.00 (1/2) | 100.00 (1/1) | 100.00 (3/3) |
| `src/push/card-address.ts` | 100.00 (14/14) | 100.00 (12/12) | 100.00 (3/3) | 100.00 (14/14) |
| `src/push/device.ts` | 97.89 (93/95) | 97.72 (43/44) | 100.00 (26/26) | 97.89 (93/95) |
| `src/push/push-arrivals.tsx` | 100.00 (7/7) | — (0/0) | 100.00 (3/3) | 100.00 (7/7) |
| `src/push/push-ask-host.tsx` | 93.93 (31/33) | 100.00 (14/14) | 84.61 (11/13) | 93.93 (31/33) |
| `src/push/push-registration.tsx` | 100.00 (45/45) | 96.15 (25/26) | 100.00 (13/13) | 100.00 (45/45) |
| `src/push/use-notification-links.ts` | 100.00 (19/19) | 100.00 (10/10) | 100.00 (3/3) | 100.00 (19/19) |
| `src/screens/consent-screen.tsx` | 90.47 (19/21) | 100.00 (2/2) | 80.00 (8/10) | 90.47 (19/21) |
| `src/screens/date-time-sheet.tsx` | 100.00 (55/55) | 100.00 (23/23) | 100.00 (21/21) | 100.00 (53/53) |
| `src/screens/events/event-detail-sheet.tsx` | 100.00 (13/13) | 88.88 (16/18) | 100.00 (6/6) | 100.00 (13/13) |
| `src/screens/events/event-item.tsx` | 77.77 (7/9) | 68.75 (11/16) | 60.00 (3/5) | 77.77 (7/9) |
| `src/screens/events/event-row.tsx` | 94.44 (17/18) | 94.44 (17/18) | 80.00 (4/5) | 94.44 (17/18) |
| `src/screens/events/event-sheets.tsx` | 91.66 (11/12) | 100.00 (2/2) | 80.00 (4/5) | 91.66 (11/12) |
| `src/screens/events/events-bar.tsx` | 100.00 (12/12) | 100.00 (4/4) | 100.00 (4/4) | 100.00 (12/12) |
| `src/screens/events/events-screen.tsx` | 93.10 (27/29) | 70.00 (14/20) | 81.81 (9/11) | 93.10 (27/29) |
| `src/screens/events/favorite-toggle.tsx` | 100.00 (10/10) | 100.00 (4/4) | 100.00 (2/2) | 100.00 (10/10) |
| `src/screens/events/recruiting-sheet.tsx` | 87.50 (14/16) | 85.71 (12/14) | 88.88 (8/9) | 93.33 (14/15) |
| `src/screens/events/use-focus.ts` | 83.33 (20/24) | 75.00 (9/12) | 83.33 (5/6) | 83.33 (20/24) |
| `src/screens/events/use-party-create.ts` | 100.00 (8/8) | 100.00 (4/4) | 100.00 (2/2) | 100.00 (8/8) |
| `src/screens/friends/add-screen.tsx` | 96.61 (57/59) | 79.41 (27/34) | 96.00 (24/25) | 96.36 (53/55) |
| `src/screens/friends/end-friendship.tsx` | 100.00 (13/13) | 85.71 (12/14) | 100.00 (5/5) | 100.00 (13/13) |
| `src/screens/friends/friends-screen.tsx` | 89.65 (26/29) | 83.33 (25/30) | 88.88 (16/18) | 89.28 (25/28) |
| `src/screens/friends/invite-screen.tsx` | 97.05 (33/34) | 88.23 (30/34) | 100.00 (14/14) | 97.05 (33/34) |
| `src/screens/friends/level-track.tsx` | 100.00 (7/7) | 100.00 (7/7) | 100.00 (3/3) | 100.00 (7/7) |
| `src/screens/friends/off-question.tsx` | 85.71 (6/7) | 100.00 (4/4) | 75.00 (3/4) | 85.71 (6/7) |
| `src/screens/friends/plan-levels-question.tsx` | 93.44 (57/61) | 84.61 (22/26) | 92.59 (25/27) | 92.45 (49/53) |
| `src/screens/friends/requests-screen.tsx` | 95.83 (23/24) | 61.11 (11/18) | 92.85 (13/14) | 95.83 (23/24) |
| `src/screens/friends/use-levels.ts` | 92.30 (36/39) | 87.50 (14/16) | 91.66 (11/12) | 94.11 (32/34) |
| `src/screens/friends/words.ts` | 100.00 (3/3) | — (0/0) | 100.00 (2/2) | 100.00 (3/3) |
| `src/screens/legal-documents.ts` | 100.00 (3/3) | — (0/0) | 100.00 (1/1) | 100.00 (3/3) |
| `src/screens/legal-screen.tsx` | 100.00 (11/11) | 100.00 (4/4) | 100.00 (5/5) | 100.00 (11/11) |
| `src/screens/loading-screen.tsx` | 100.00 (22/22) | 90.00 (9/10) | 100.00 (6/6) | 100.00 (22/22) |
| `src/screens/main/ai-input.tsx` | 97.14 (34/35) | 88.57 (31/35) | 100.00 (7/7) | 97.14 (34/35) |
| `src/screens/main/answer/answer-frame.tsx` | 100.00 (52/52) | 92.94 (79/85) | 100.00 (8/8) | 100.00 (52/52) |
| `src/screens/main/answer/answer-lines.tsx` | 100.00 (11/11) | 100.00 (7/7) | 100.00 (3/3) | 100.00 (11/11) |
| `src/screens/main/answer/answer-pill.tsx` | 100.00 (7/7) | 100.00 (4/4) | 100.00 (5/5) | 100.00 (7/7) |
| `src/screens/main/answer/asked-examples.tsx` | 100.00 (8/8) | 100.00 (2/2) | 100.00 (4/4) | 100.00 (8/8) |
| `src/screens/main/answer/band-body.tsx` | 100.00 (21/21) | 95.45 (21/22) | 100.00 (14/14) | 100.00 (20/20) |
| `src/screens/main/answer/card-note.tsx` | 100.00 (2/2) | 100.00 (2/2) | 100.00 (1/1) | 100.00 (2/2) |
| `src/screens/main/answer/close-button.tsx` | 100.00 (4/4) | 100.00 (1/1) | 100.00 (2/2) | 100.00 (4/4) |
| `src/screens/main/answer/condition-chips.tsx` | 100.00 (24/24) | 100.00 (43/43) | 100.00 (14/14) | 100.00 (23/23) |
| `src/screens/main/answer/earlier-turns.tsx` | 91.17 (31/34) | 67.56 (25/37) | 100.00 (15/15) | 90.62 (29/32) |
| `src/screens/main/answer/failed-and-waiting.tsx` | 100.00 (4/4) | — (0/0) | 100.00 (3/3) | 100.00 (3/3) |
| `src/screens/main/answer/follow-up-chips.tsx` | 100.00 (14/14) | 83.33 (5/6) | 100.00 (6/6) | 100.00 (12/12) |
| `src/screens/main/answer/forget-with-undo.ts` | 100.00 (8/8) | — (0/0) | 100.00 (2/2) | 100.00 (8/8) |
| `src/screens/main/answer/frame-card.tsx` | 100.00 (19/19) | 88.88 (24/27) | 83.33 (5/6) | 100.00 (19/19) |
| `src/screens/main/answer/friend-choices.tsx` | 100.00 (33/33) | 100.00 (30/30) | 100.00 (13/13) | 100.00 (32/32) |
| `src/screens/main/answer/held-height.ts` | 100.00 (8/8) | 100.00 (8/8) | 100.00 (3/3) | 100.00 (8/8) |
| `src/screens/main/answer/how-about-card.tsx` | 92.30 (12/13) | 93.75 (15/16) | 100.00 (6/6) | 91.66 (11/12) |
| `src/screens/main/answer/invited-card.tsx` | 100.00 (8/8) | 100.00 (9/9) | 100.00 (4/4) | 100.00 (8/8) |
| `src/screens/main/answer/keyboard-headline.tsx` | 95.83 (23/24) | 82.50 (33/40) | 100.00 (5/5) | 95.83 (23/24) |
| `src/screens/main/answer/location-offer.ts` | 100.00 (7/7) | — (0/0) | 100.00 (4/4) | 100.00 (7/7) |
| `src/screens/main/answer/lookup-card.tsx` | 100.00 (36/36) | 92.68 (38/41) | 94.11 (16/17) | 100.00 (34/34) |
| `src/screens/main/answer/made-card.tsx` | 100.00 (3/3) | 100.00 (2/2) | 100.00 (1/1) | 100.00 (3/3) |
| `src/screens/main/answer/made-quest-frame.tsx` | 100.00 (2/2) | 100.00 (2/2) | 100.00 (1/1) | 100.00 (2/2) |
| `src/screens/main/answer/main-buttons.tsx` | 100.00 (5/5) | 87.50 (14/16) | 100.00 (3/3) | 100.00 (5/5) |
| `src/screens/main/answer/offered-words.tsx` | 100.00 (4/4) | 100.00 (2/2) | 100.00 (2/2) | 100.00 (4/4) |
| `src/screens/main/answer/pill-icon.ts` | 100.00 (5/5) | 100.00 (4/4) | 100.00 (2/2) | 100.00 (4/4) |
| `src/screens/main/answer/plan-card.tsx` | 100.00 (48/48) | 98.85 (86/87) | 100.00 (13/13) | 100.00 (48/48) |
| `src/screens/main/answer/quest-steps.tsx` | 100.00 (6/6) | 100.00 (2/2) | 100.00 (2/2) | 100.00 (6/6) |
| `src/screens/main/answer/raise-handle.tsx` | 94.59 (35/37) | 50.00 (8/16) | 100.00 (12/12) | 94.59 (35/37) |
| `src/screens/main/answer/received-invitation-card.tsx` | 100.00 (25/25) | 96.00 (24/25) | 100.00 (9/9) | 100.00 (24/24) |
| `src/screens/main/answer/refusal-reply.tsx` | 100.00 (35/35) | 93.75 (30/32) | 100.00 (22/22) | 100.00 (31/31) |
| `src/screens/main/answer/relax-buttons.tsx` | 100.00 (6/6) | 100.00 (2/2) | 100.00 (3/3) | 100.00 (6/6) |
| `src/screens/main/answer/row-four-actions.tsx` | 100.00 (4/4) | — (0/0) | 66.66 (2/3) | 100.00 (4/4) |
| `src/screens/main/answer/row-four-buttons.tsx` | 100.00 (37/37) | 90.00 (27/30) | 100.00 (13/13) | 100.00 (35/35) |
| `src/screens/main/answer/taken-card.tsx` | 90.00 (9/10) | 60.00 (3/5) | 100.00 (4/4) | 88.88 (8/9) |
| `src/screens/main/answer/time-band.tsx` | 100.00 (56/56) | 95.83 (46/48) | 100.00 (20/20) | 100.00 (55/55) |
| `src/screens/main/answer/use-corrections.ts` | 100.00 (52/52) | 95.65 (22/23) | 100.00 (27/27) | 100.00 (45/45) |
| `src/screens/main/answer/who-words.ts` | 100.00 (4/4) | — (0/0) | 100.00 (2/2) | 100.00 (4/4) |
| `src/screens/main/bottom-controls.tsx` | 100.00 (9/9) | 100.00 (6/6) | 100.00 (3/3) | 100.00 (9/9) |
| `src/screens/main/card-choices.tsx` | 100.00 (23/23) | 100.00 (13/13) | 100.00 (12/12) | 100.00 (19/19) |
| `src/screens/main/card-facts.tsx` | 100.00 (10/10) | 100.00 (8/8) | 100.00 (5/5) | 100.00 (10/10) |
| `src/screens/main/card.tsx` | 100.00 (33/33) | 98.03 (50/51) | 100.00 (12/12) | 100.00 (33/33) |
| `src/screens/main/chat-bubbles.tsx` | 92.30 (12/13) | 100.00 (15/15) | 87.50 (7/8) | 92.30 (12/13) |
| `src/screens/main/chat-card-actions.tsx` | 100.00 (25/25) | 80.00 (8/10) | 100.00 (12/12) | 100.00 (22/22) |
| `src/screens/main/chat-cards.tsx` | 100.00 (26/26) | 81.81 (9/11) | 100.00 (9/9) | 100.00 (22/22) |
| `src/screens/main/chat-event-cards.tsx` | 100.00 (9/9) | 50.00 (1/2) | 85.71 (6/7) | 100.00 (7/7) |
| `src/screens/main/chat-markdown.tsx` | 91.80 (112/122) | 88.99 (97/109) | 95.83 (23/24) | 92.37 (109/118) |
| `src/screens/main/chat-proposal-card.tsx` | 94.44 (17/18) | 92.85 (26/28) | 87.50 (7/8) | 100.00 (16/16) |
| `src/screens/main/chat-quest-cards.tsx` | 100.00 (7/7) | 83.33 (5/6) | 100.00 (3/3) | 100.00 (7/7) |
| `src/screens/main/chat-restaurant-cards.tsx` | 100.00 (19/19) | 94.44 (17/18) | 100.00 (10/10) | 100.00 (19/19) |
| `src/screens/main/chat-sheet.tsx` | 100.00 (19/19) | — (0/0) | 100.00 (9/9) | 100.00 (19/19) |
| `src/screens/main/chat-travel-box.tsx` | 100.00 (11/11) | 100.00 (23/23) | 100.00 (4/4) | 100.00 (11/11) |
| `src/screens/main/first-run/first-run-ask.tsx` | 95.45 (42/44) | 91.66 (11/12) | 91.66 (22/24) | 97.56 (40/41) |
| `src/screens/main/first-run/interests-hint.tsx` | 100.00 (4/4) | 100.00 (2/2) | 100.00 (2/2) | 100.00 (4/4) |
| `src/screens/main/friend-list.tsx` | 100.00 (29/29) | 100.00 (15/15) | 100.00 (13/13) | 100.00 (29/29) |
| `src/screens/main/friend-panel.tsx` | 100.00 (35/35) | 96.00 (24/25) | 100.00 (17/17) | 100.00 (33/33) |
| `src/screens/main/friend-profile.tsx` | 95.23 (20/21) | 85.71 (12/14) | 91.66 (11/12) | 95.00 (19/20) |
| `src/screens/main/keyboard-scrim.tsx` | 100.00 (3/3) | — (0/0) | 100.00 (2/2) | 100.00 (3/3) |
| `src/screens/main/layers.tsx` | 100.00 (31/31) | 100.00 (20/20) | 100.00 (18/18) | 100.00 (26/26) |
| `src/screens/main/layout.ts` | 100.00 (52/52) | 100.00 (24/24) | 100.00 (20/20) | 100.00 (52/52) |
| `src/screens/main/library/book-room-card.tsx` | 86.66 (65/75) | 81.08 (60/74) | 80.76 (21/26) | 90.90 (60/66) |
| `src/screens/main/library/book-seat-card.tsx` | 100.00 (55/55) | 93.54 (58/62) | 100.00 (20/20) | 100.00 (55/55) |
| `src/screens/main/library/bookings-cards.tsx` | 98.00 (49/50) | 91.02 (71/78) | 95.23 (20/21) | 97.87 (46/47) |
| `src/screens/main/library/cell-grid.tsx` | 100.00 (5/5) | 50.00 (1/2) | 100.00 (4/4) | 100.00 (5/5) |
| `src/screens/main/library/chat-library-cards.tsx` | 88.88 (16/18) | 81.25 (13/16) | 100.00 (4/4) | 88.88 (16/18) |
| `src/screens/main/library/library-done.tsx` | 100.00 (3/3) | 100.00 (4/4) | 100.00 (2/2) | 100.00 (3/3) |
| `src/screens/main/library/library-parts.tsx` | 100.00 (17/17) | 90.00 (36/40) | 100.00 (9/9) | 100.00 (17/17) |
| `src/screens/main/library/own-bubbles.ts` | 100.00 (3/3) | 50.00 (1/2) | 100.00 (2/2) | 100.00 (3/3) |
| `src/screens/main/library/room-ask-more.tsx` | 100.00 (27/27) | 83.33 (10/12) | 100.00 (7/7) | 100.00 (27/27) |
| `src/screens/main/library/room-list.tsx` | 100.00 (28/28) | 83.78 (31/37) | 100.00 (12/12) | 100.00 (28/28) |
| `src/screens/main/library/room-parts.tsx` | 100.00 (6/6) | 100.00 (5/5) | 100.00 (4/4) | 100.00 (6/6) |
| `src/screens/main/library/room-party.tsx` | 95.38 (62/65) | 87.03 (47/54) | 94.44 (17/18) | 95.23 (60/63) |
| `src/screens/main/library/room-times.ts` | 100.00 (4/4) | 50.00 (2/4) | 100.00 (2/2) | 100.00 (3/3) |
| `src/screens/main/library/seat-booking.ts` | 100.00 (32/32) | 88.88 (16/18) | 100.00 (2/2) | 100.00 (31/31) |
| `src/screens/main/library/seat-map.tsx` | 100.00 (25/25) | 100.00 (16/16) | 100.00 (7/7) | 100.00 (25/25) |
| `src/screens/main/library/seat-picker.tsx` | 94.73 (36/38) | 84.21 (16/19) | 89.47 (17/19) | 94.44 (34/36) |
| `src/screens/main/library/seat-room.tsx` | 98.50 (66/67) | 90.00 (72/80) | 100.00 (22/22) | 98.48 (65/66) |
| `src/screens/main/library/seats-card.tsx` | 90.47 (38/42) | 79.41 (27/34) | 83.33 (15/18) | 89.74 (35/39) |
| `src/screens/main/library/slot-band.tsx` | 84.90 (45/53) | 74.07 (20/27) | 70.58 (12/17) | 84.31 (43/51) |
| `src/screens/main/library/use-away-seats.ts` | 100.00 (19/19) | 90.00 (18/20) | 100.00 (8/8) | 100.00 (15/15) |
| `src/screens/main/library/use-confirming.ts` | 90.47 (19/21) | 66.66 (8/12) | 80.00 (4/5) | 90.47 (19/21) |
| `src/screens/main/library/use-library-call.ts` | 97.61 (82/84) | 78.43 (40/51) | 96.66 (29/30) | 97.59 (81/83) |
| `src/screens/main/library/use-room-counts.ts` | 100.00 (32/32) | 100.00 (12/12) | 100.00 (13/13) | 100.00 (25/25) |
| `src/screens/main/library/use-seat-stay.ts` | 100.00 (4/4) | 50.00 (1/2) | 100.00 (4/4) | 100.00 (4/4) |
| `src/screens/main/library/waiting-room-card.tsx` | 75.00 (9/12) | 58.82 (10/17) | 50.00 (2/4) | 81.81 (9/11) |
| `src/screens/main/library/waiting-room.ts` | 85.71 (6/7) | 100.00 (2/2) | 50.00 (1/2) | 100.00 (6/6) |
| `src/screens/main/list-parts.tsx` | 100.00 (24/24) | 100.00 (16/16) | 100.00 (11/11) | 100.00 (23/23) |
| `src/screens/main/location-explanation.tsx` | 100.00 (1/1) | 100.00 (4/4) | 100.00 (1/1) | 100.00 (1/1) |
| `src/screens/main/made-quest-line.tsx` | 100.00 (3/3) | 100.00 (2/2) | 100.00 (2/2) | 100.00 (3/3) |
| `src/screens/main/main-map-view.tsx` | 100.00 (6/6) | — (0/0) | 100.00 (2/2) | 100.00 (6/6) |
| `src/screens/main/main-screen.tsx` | 97.61 (82/84) | 95.71 (67/70) | 100.00 (18/18) | 97.61 (82/84) |
| `src/screens/main/map-bottom.tsx` | 100.00 (38/38) | 98.36 (60/61) | 100.00 (13/13) | 100.00 (38/38) |
| `src/screens/main/meet-button.tsx` | 100.00 (10/10) | 100.00 (2/2) | 100.00 (5/5) | 100.00 (10/10) |
| `src/screens/main/my-card.tsx` | 94.44 (17/18) | 91.66 (11/12) | 100.00 (6/6) | 94.44 (17/18) |
| `src/screens/main/place-card.tsx` | 100.00 (25/25) | 82.35 (28/34) | 100.00 (16/16) | 100.00 (22/22) |
| `src/screens/main/quest-list-rows.ts` | 100.00 (3/3) | — (0/0) | 100.00 (3/3) | 100.00 (2/2) |
| `src/screens/main/quest-list.tsx` | 95.45 (42/44) | 88.23 (30/34) | 100.00 (14/14) | 95.34 (41/43) |
| `src/screens/main/room-consent.tsx` | 88.23 (60/68) | 75.55 (34/45) | 88.23 (15/17) | 87.87 (58/66) |
| `src/screens/main/room-consented.tsx` | 100.00 (19/19) | 0.00 (0/4) | 100.00 (5/5) | 100.00 (19/19) |
| `src/screens/main/seen-card.tsx` | 100.00 (12/12) | 100.00 (12/12) | 100.00 (3/3) | 100.00 (12/12) |
| `src/screens/main/study-rows.tsx` | 76.19 (16/21) | 50.00 (10/20) | 62.50 (5/8) | 80.00 (16/20) |
| `src/screens/main/tutorial/guide-bubble.tsx` | 100.00 (22/22) | 87.71 (50/57) | 100.00 (8/8) | 100.00 (22/22) |
| `src/screens/main/tutorial/guide-panel.tsx` | 95.83 (23/24) | 93.18 (41/44) | 100.00 (6/6) | 95.83 (23/24) |
| `src/screens/main/tutorial/guide-parts.tsx` | 86.66 (26/30) | 84.37 (27/32) | 76.47 (13/17) | 86.66 (26/30) |
| `src/screens/main/tutorial/guide-places.ts` | 100.00 (7/7) | 100.00 (4/4) | 100.00 (3/3) | 100.00 (6/6) |
| `src/screens/main/tutorial/tone.ts` | 100.00 (3/3) | 50.00 (1/2) | 100.00 (2/2) | 100.00 (3/3) |
| `src/screens/main/tutorial/tutorial-guide.tsx` | 100.00 (26/26) | 86.95 (20/23) | 100.00 (7/7) | 100.00 (25/25) |
| `src/screens/main/tutorial/tutorial-list-rows.tsx` | 100.00 (12/12) | 100.00 (24/24) | 100.00 (4/4) | 100.00 (12/12) |
| `src/screens/main/tutorial/tutorial-list.tsx` | 100.00 (33/33) | 92.85 (13/14) | 100.00 (15/15) | 100.00 (28/28) |
| `src/screens/main/tutorial/tutorial-places.tsx` | 100.00 (14/14) | 100.00 (14/14) | 100.00 (7/7) | 100.00 (13/13) |
| `src/screens/main/tutorial/tutorial-said.tsx` | 100.00 (18/18) | 100.00 (14/14) | 100.00 (3/3) | 100.00 (18/18) |
| `src/screens/main/tutorial/tutorial-sheet.tsx` | 96.87 (31/32) | 100.00 (29/29) | 90.90 (10/11) | 100.00 (30/30) |
| `src/screens/main/tutorial/tutorial-start-button.tsx` | 100.00 (3/3) | 100.00 (2/2) | 100.00 (2/2) | 100.00 (3/3) |
| `src/screens/main/tutorial/use-guide-flow.ts` | 96.77 (30/31) | 72.72 (16/22) | 100.00 (15/15) | 96.29 (26/27) |
| `src/screens/main/tutorial/use-guide-map.ts` | 92.00 (92/100) | 87.30 (110/126) | 92.30 (24/26) | 92.63 (88/95) |
| `src/screens/main/tutorial/use-map-tap.ts` | 100.00 (45/45) | 100.00 (17/17) | 100.00 (19/19) | 100.00 (44/44) |
| `src/screens/main/tutorial/use-tutorial-flow.ts` | 96.15 (75/78) | 66.66 (34/51) | 100.00 (38/38) | 95.58 (65/68) |
| `src/screens/main/tutorial/use-tutorial-pin.ts` | 93.02 (40/43) | 96.55 (28/29) | 92.30 (12/13) | 93.02 (40/43) |
| `src/screens/main/tutorial/web-links.tsx` | 93.33 (14/15) | 87.50 (7/8) | 85.71 (6/7) | 100.00 (13/13) |
| `src/screens/main/use-active-party-room.tsx` | 90.90 (10/11) | 83.33 (5/6) | 100.00 (4/4) | 90.00 (9/10) |
| `src/screens/main/use-answer-faces.ts` | 95.23 (20/21) | 88.00 (22/25) | 100.00 (6/6) | 95.00 (19/20) |
| `src/screens/main/use-answer-map.ts` | 100.00 (121/121) | 96.66 (87/90) | 100.00 (38/38) | 100.00 (112/112) |
| `src/screens/main/use-answer-walks.ts` | 100.00 (18/18) | 100.00 (2/2) | 100.00 (11/11) | 100.00 (14/14) |
| `src/screens/main/use-asked-card.ts` | 100.00 (33/33) | 95.83 (23/24) | 100.00 (5/5) | 100.00 (32/32) |
| `src/screens/main/use-asked-person.ts` | 100.00 (11/11) | 100.00 (8/8) | 100.00 (3/3) | 100.00 (10/10) |
| `src/screens/main/use-camera-back.ts` | 100.00 (18/18) | 100.00 (8/8) | 100.00 (6/6) | 100.00 (18/18) |
| `src/screens/main/use-camera-moves.ts` | 100.00 (41/41) | 91.66 (11/12) | 100.00 (16/16) | 100.00 (41/41) |
| `src/screens/main/use-context-chat.ts` | 100.00 (12/12) | 100.00 (4/4) | 100.00 (5/5) | 100.00 (11/11) |
| `src/screens/main/use-kept-conversation.ts` | 100.00 (33/33) | 100.00 (13/13) | 100.00 (13/13) | 100.00 (33/33) |
| `src/screens/main/use-location-explanation.ts` | 92.30 (24/26) | 85.71 (6/7) | 83.33 (10/12) | 95.83 (23/24) |
| `src/screens/main/use-lookup-map.ts` | 100.00 (25/25) | 90.00 (18/20) | 100.00 (8/8) | 100.00 (23/23) |
| `src/screens/main/use-made-quest-card.ts` | 100.00 (20/20) | 100.00 (21/21) | 100.00 (5/5) | 100.00 (19/19) |
| `src/screens/main/use-main-layers.ts` | 97.43 (38/39) | 91.66 (11/12) | 100.00 (15/15) | 97.05 (33/34) |
| `src/screens/main/use-main-map.ts` | 100.00 (27/27) | 100.00 (7/7) | 100.00 (11/11) | 100.00 (25/25) |
| `src/screens/main/use-map-view.ts` | 100.00 (45/45) | 97.95 (48/49) | 100.00 (11/11) | 100.00 (43/43) |
| `src/screens/main/use-me.ts` | 97.14 (34/35) | 97.05 (33/34) | 100.00 (7/7) | 97.05 (33/34) |
| `src/screens/main/use-plan-ask.ts` | 95.45 (21/22) | 50.00 (3/6) | 100.00 (6/6) | 95.45 (21/22) |
| `src/screens/main/use-pressed-place.ts` | 91.48 (43/47) | 89.47 (17/19) | 83.33 (15/18) | 91.48 (43/47) |
| `src/screens/main/use-proposal-making.ts` | 100.00 (42/42) | 100.00 (16/16) | 100.00 (11/11) | 100.00 (39/39) |
| `src/screens/main/use-received-invitation.ts` | 98.46 (64/65) | 95.34 (41/43) | 100.00 (18/18) | 98.36 (60/61) |
| `src/screens/main/use-room.ts` | 100.00 (29/29) | 94.59 (35/37) | 100.00 (4/4) | 100.00 (29/29) |
| `src/screens/main/use-route.ts` | 97.82 (45/46) | 95.00 (19/20) | 100.00 (11/11) | 97.82 (45/46) |
| `src/screens/main/use-selection.ts` | 98.21 (55/56) | 96.00 (48/50) | 100.00 (16/16) | 98.14 (53/54) |
| `src/screens/main/use-things.ts` | 98.14 (53/54) | 91.80 (56/61) | 100.00 (10/10) | 97.91 (47/48) |
| `src/screens/main/use-viewport.ts` | 100.00 (7/7) | 100.00 (4/4) | 100.00 (3/3) | 100.00 (7/7) |
| `src/screens/main/zoom-control.tsx` | 100.00 (6/6) | 100.00 (2/2) | 100.00 (3/3) | 100.00 (6/6) |
| `src/screens/map-check-screen.tsx` | 100.00 (40/40) | 80.00 (8/10) | 100.00 (14/14) | 100.00 (39/39) |
| `src/screens/map-sources-screen.tsx` | 100.00 (5/5) | — (0/0) | 100.00 (3/3) | 100.00 (5/5) |
| `src/screens/master-off-line.tsx` | 100.00 (5/5) | 100.00 (2/2) | 100.00 (2/2) | 100.00 (5/5) |
| `src/screens/me/activity-card.tsx` | 100.00 (14/14) | 85.71 (12/14) | 100.00 (10/10) | 100.00 (13/13) |
| `src/screens/me/background-row.tsx` | 40.90 (9/22) | 28.57 (4/14) | 33.33 (2/6) | 40.90 (9/22) |
| `src/screens/me/build-line.tsx` | 100.00 (2/2) | — (0/0) | 100.00 (1/1) | 100.00 (2/2) |
| `src/screens/me/interests-screen.tsx` | 96.77 (30/31) | 65.00 (13/20) | 94.11 (16/17) | 96.29 (26/27) |
| `src/screens/me/library-card.tsx` | 87.50 (7/8) | 83.33 (5/6) | 75.00 (3/4) | 87.50 (7/8) |
| `src/screens/me/library-section.tsx` | 100.00 (9/9) | 100.00 (11/11) | 100.00 (5/5) | 100.00 (9/9) |
| `src/screens/me/location-sharing-screen.tsx` | 95.00 (19/20) | 68.75 (11/16) | 88.88 (8/9) | 95.00 (19/20) |
| `src/screens/me/me-screen.tsx` | 92.50 (37/40) | 87.50 (21/24) | 89.47 (17/19) | 92.50 (37/40) |
| `src/screens/me/menu-lift.ts` | 100.00 (15/15) | 100.00 (4/4) | 100.00 (3/3) | 100.00 (14/14) |
| `src/screens/me/my-parties-screen.tsx` | 100.00 (2/2) | — (0/0) | 100.00 (1/1) | 100.00 (2/2) |
| `src/screens/me/notifications-screen.tsx` | 95.00 (19/20) | 96.66 (29/30) | 100.00 (7/7) | 95.00 (19/20) |
| `src/screens/me/party-on-button.tsx` | 100.00 (17/17) | 100.00 (8/8) | 100.00 (5/5) | 100.00 (16/16) |
| `src/screens/me/private-zone-row.tsx` | 100.00 (7/7) | 100.00 (6/6) | 100.00 (3/3) | 100.00 (7/7) |
| `src/screens/me/private-zones/private-zones-screen.tsx` | 100.00 (9/9) | 100.00 (6/6) | 100.00 (2/2) | 100.00 (9/9) |
| `src/screens/me/private-zones/use-zone-drawing.ts` | 96.82 (61/63) | 73.68 (14/19) | 100.00 (17/17) | 96.72 (59/61) |
| `src/screens/me/private-zones/zone-layer.tsx` | 75.00 (9/12) | 0.00 (0/2) | 75.00 (6/8) | 81.81 (9/11) |
| `src/screens/me/private-zones/zone-map.tsx` | 100.00 (19/19) | 88.46 (23/26) | 100.00 (5/5) | 100.00 (18/18) |
| `src/screens/me/private-zones/zone-panel.tsx` | 90.00 (27/30) | 91.66 (11/12) | 84.61 (11/13) | 88.88 (24/27) |
| `src/screens/me/profile-edit-screen.tsx` | 91.04 (61/67) | 84.78 (39/46) | 95.23 (20/21) | 90.47 (57/63) |
| `src/screens/me/sharing-card.tsx` | 85.18 (23/27) | 80.76 (21/26) | 88.88 (8/9) | 84.61 (22/26) |
| `src/screens/me/tab-tour-row.tsx` | 100.00 (3/3) | — (0/0) | 100.00 (1/1) | 100.00 (3/3) |
| `src/screens/me/tutorial-row.tsx` | 100.00 (16/16) | 100.00 (10/10) | 100.00 (6/6) | 100.00 (16/16) |
| `src/screens/me/unfinished-switch.tsx` | 100.00 (4/4) | 100.00 (2/2) | 100.00 (1/1) | 100.00 (4/4) |
| `src/screens/me/use-sharing-switch.ts` | 97.29 (36/37) | 100.00 (16/16) | 90.00 (9/10) | 97.29 (36/37) |
| `src/screens/me/version-line.ts` | 100.00 (6/6) | 100.00 (12/12) | 100.00 (2/2) | 100.00 (6/6) |
| `src/screens/me/version-menu.tsx` | 93.87 (46/49) | 90.00 (27/30) | 90.47 (19/21) | 93.61 (44/47) |
| `src/screens/me/version-rename.tsx` | 87.50 (7/8) | 50.00 (1/2) | 100.00 (4/4) | 87.50 (7/8) |
| `src/screens/me/week-card.tsx` | 84.61 (11/13) | 100.00 (12/12) | 66.66 (6/9) | 84.61 (11/13) |
| `src/screens/me/week-grid.tsx` | 95.45 (63/66) | 84.00 (21/25) | 96.15 (25/26) | 95.31 (61/64) |
| `src/screens/menus/menus-screen.tsx` | 100.00 (34/34) | 97.05 (33/34) | 100.00 (18/18) | 100.00 (30/30) |
| `src/screens/ocr-check-screen.tsx` | 0.00 (0/35) | 0.00 (0/22) | 0.00 (0/10) | 0.00 (0/34) |
| `src/screens/onboarding/choice-fields.tsx` | 100.00 (15/15) | 100.00 (10/10) | 100.00 (8/8) | 100.00 (15/15) |
| `src/screens/onboarding/field-label.tsx` | 100.00 (3/3) | — (0/0) | 100.00 (1/1) | 100.00 (3/3) |
| `src/screens/onboarding/fixed-field.tsx` | 100.00 (3/3) | — (0/0) | 100.00 (2/2) | 100.00 (3/3) |
| `src/screens/onboarding/foot.tsx` | 90.00 (9/10) | 66.66 (4/6) | 100.00 (3/3) | 90.00 (9/10) |
| `src/screens/onboarding/form.ts` | 100.00 (18/18) | 92.85 (13/14) | 100.00 (10/10) | 100.00 (15/15) |
| `src/screens/onboarding/input.tsx` | 100.00 (9/9) | 87.50 (7/8) | 100.00 (4/4) | 100.00 (9/9) |
| `src/screens/onboarding/interests-section.tsx` | 100.00 (26/26) | 93.75 (15/16) | 100.00 (15/15) | 100.00 (25/25) |
| `src/screens/onboarding/interests.ts` | 100.00 (31/31) | 100.00 (12/12) | 100.00 (10/10) | 100.00 (27/27) |
| `src/screens/onboarding/length.ts` | 100.00 (3/3) | 100.00 (2/2) | 100.00 (2/2) | 100.00 (3/3) |
| `src/screens/onboarding/onboarding-screen.tsx` | 100.00 (14/14) | — (0/0) | 100.00 (7/7) | 100.00 (14/14) |
| `src/screens/onboarding/option-list.tsx` | 71.42 (5/7) | 100.00 (5/5) | 60.00 (3/5) | 71.42 (5/7) |
| `src/screens/onboarding/pill.tsx` | 100.00 (7/7) | 100.00 (19/19) | 100.00 (2/2) | 100.00 (7/7) |
| `src/screens/onboarding/reveal.tsx` | 78.78 (26/33) | 50.00 (4/8) | 66.66 (8/12) | 78.78 (26/33) |
| `src/screens/onboarding/use-onboarding.ts` | 86.20 (25/29) | 83.33 (5/6) | 66.66 (6/9) | 92.59 (25/27) |
| `src/screens/onboarding/year-field.tsx` | 100.00 (15/15) | 100.00 (8/8) | 100.00 (6/6) | 100.00 (15/15) |
| `src/screens/party/board-screen.tsx` | 100.00 (8/8) | 95.45 (21/22) | 100.00 (5/5) | 100.00 (8/8) |
| `src/screens/party/boards-screen.tsx` | 77.27 (17/22) | 57.57 (19/33) | 66.66 (8/12) | 77.27 (17/22) |
| `src/screens/party/find-tab.tsx` | 100.00 (31/31) | 96.87 (31/32) | 100.00 (18/18) | 100.00 (30/30) |
| `src/screens/party/form/board-sheet.tsx` | 100.00 (14/14) | 75.00 (9/12) | 100.00 (6/6) | 100.00 (12/12) |
| `src/screens/party/form/event-field.tsx` | 89.65 (26/29) | 68.57 (24/35) | 100.00 (12/12) | 88.88 (24/27) |
| `src/screens/party/form/field-head.tsx` | 100.00 (2/2) | 100.00 (4/4) | 100.00 (1/1) | 100.00 (2/2) |
| `src/screens/party/form/friend-picker.tsx` | 82.35 (14/17) | 80.00 (12/15) | 72.72 (8/11) | 93.33 (14/15) |
| `src/screens/party/form/party-form-fields.tsx` | 95.83 (23/24) | 100.00 (18/18) | 93.33 (14/15) | 95.83 (23/24) |
| `src/screens/party/form/party-form-screen.tsx` | 97.91 (47/48) | 84.61 (33/39) | 93.75 (15/16) | 97.91 (47/48) |
| `src/screens/party/form/photo-field.tsx` | 100.00 (33/33) | 83.33 (20/24) | 100.00 (11/11) | 100.00 (33/33) |
| `src/screens/party/form/proposal-start.ts` | 100.00 (15/15) | 90.00 (9/10) | 100.00 (7/7) | 100.00 (11/11) |
| `src/screens/party/form/tag-field.tsx` | 95.65 (22/23) | 81.25 (13/16) | 88.88 (8/9) | 100.00 (22/22) |
| `src/screens/party/form/use-form-state.ts` | 95.40 (83/87) | 74.64 (53/71) | 96.42 (27/28) | 96.05 (73/76) |
| `src/screens/party/form/use-send.ts` | 100.00 (54/54) | 100.00 (28/28) | 100.00 (11/11) | 100.00 (52/52) |
| `src/screens/party/invites-tab.tsx` | 96.42 (27/28) | 86.11 (31/36) | 93.33 (14/15) | 100.00 (27/27) |
| `src/screens/party/join-sheet.tsx` | 100.00 (6/6) | 100.00 (2/2) | 100.00 (4/4) | 100.00 (6/6) |
| `src/screens/party/mine-card.tsx` | 100.00 (20/20) | 96.66 (29/30) | 100.00 (9/9) | 100.00 (20/20) |
| `src/screens/party/mine-tab.tsx` | 85.71 (24/28) | 86.36 (19/22) | 81.81 (9/11) | 88.00 (22/25) |
| `src/screens/party/official-banner.tsx` | 97.95 (48/49) | 85.71 (18/21) | 100.00 (23/23) | 97.82 (45/46) |
| `src/screens/party/party-screen.tsx` | 100.00 (13/13) | 100.00 (12/12) | 100.00 (5/5) | 100.00 (13/13) |
| `src/screens/party/post-card.tsx` | 93.75 (15/16) | 82.35 (14/17) | 100.00 (12/12) | 93.75 (15/16) |
| `src/screens/party/post-reasons.tsx` | 100.00 (4/4) | 100.00 (4/4) | 100.00 (3/3) | 100.00 (4/4) |
| `src/screens/party/post-screen.tsx` | 92.00 (46/50) | 83.92 (47/56) | 95.45 (21/22) | 93.75 (45/48) |
| `src/screens/party/quest-photo.tsx` | 86.66 (13/15) | 75.00 (12/16) | 100.00 (5/5) | 86.66 (13/15) |
| `src/screens/party/use-party-actions.ts` | 94.73 (72/76) | 91.66 (22/24) | 100.00 (33/33) | 94.11 (64/68) |
| `src/screens/place-map/place-map-screen.tsx` | 96.29 (26/27) | 83.33 (15/18) | 83.33 (5/6) | 96.29 (26/27) |
| `src/screens/places/place-picker.tsx` | 96.66 (29/30) | 90.00 (18/20) | 90.90 (10/11) | 96.66 (29/30) |
| `src/screens/push-check-screen.tsx` | 0.00 (0/14) | 0.00 (0/8) | 0.00 (0/6) | 0.00 (0/14) |
| `src/screens/quests/quests-screen.tsx` | 100.00 (23/23) | 92.85 (26/28) | 100.00 (11/11) | 100.00 (20/20) |
| `src/screens/room/activation-box.tsx` | 100.00 (54/54) | 84.21 (32/38) | 100.00 (21/21) | 100.00 (52/52) |
| `src/screens/room/confirm-sheet.tsx` | 100.00 (4/4) | 100.00 (4/4) | 100.00 (2/2) | 100.00 (4/4) |
| `src/screens/room/member-friend-button.tsx` | 91.17 (31/34) | 66.66 (16/24) | 84.61 (11/13) | 90.32 (28/31) |
| `src/screens/room/people-sections.tsx` | 97.56 (40/41) | 98.03 (50/51) | 94.73 (18/19) | 97.50 (39/40) |
| `src/screens/room/person-row.tsx` | 100.00 (4/4) | 100.00 (20/20) | 100.00 (1/1) | 100.00 (4/4) |
| `src/screens/room/plan-form.tsx` | 97.05 (33/34) | 93.10 (27/29) | 100.00 (13/13) | 96.96 (32/33) |
| `src/screens/room/plan-section.tsx` | 100.00 (25/25) | 91.89 (34/37) | 100.00 (15/15) | 100.00 (25/25) |
| `src/screens/room/room-event.tsx` | 100.00 (7/7) | 100.00 (6/6) | 100.00 (4/4) | 100.00 (5/5) |
| `src/screens/room/room-screen.tsx` | 94.11 (48/51) | 98.36 (60/61) | 90.90 (20/22) | 94.11 (48/51) |
| `src/screens/room/use-room-actions.ts` | 100.00 (102/102) | 87.80 (36/41) | 100.00 (50/50) | 100.00 (91/91) |
| `src/screens/shell/layout.ts` | 100.00 (4/4) | — (0/0) | 100.00 (3/3) | 100.00 (4/4) |
| `src/screens/shell/main-tab-bar.ts` | 100.00 (16/16) | 100.00 (4/4) | 100.00 (9/9) | 100.00 (16/16) |
| `src/screens/shell/tab-bar.tsx` | 100.00 (16/16) | 100.00 (12/12) | 100.00 (5/5) | 100.00 (16/16) |
| `src/screens/shell/tab-screen.tsx` | 100.00 (4/4) | 100.00 (2/2) | 100.00 (1/1) | 100.00 (4/4) |
| `src/screens/shell/tab-tour.tsx` | 88.23 (30/34) | 95.00 (19/20) | 66.66 (6/9) | 88.23 (30/34) |
| `src/screens/sign-in-button.tsx` | 88.88 (16/18) | 77.77 (7/9) | 100.00 (4/4) | 88.88 (16/18) |
| `src/screens/sign-in-screen.tsx` | 100.00 (22/22) | 100.00 (10/10) | 100.00 (5/5) | 100.00 (22/22) |
| `src/screens/timetable/class-fields.tsx` | 100.00 (42/42) | 96.87 (31/32) | 100.00 (23/23) | 100.00 (38/38) |
| `src/screens/timetable/class-form-screen.tsx` | 91.30 (63/69) | 83.72 (36/43) | 93.54 (29/31) | 90.90 (60/66) |
| `src/screens/timetable/timetable-screen.tsx` | 100.00 (15/15) | 100.00 (14/14) | 100.00 (8/8) | 100.00 (15/15) |
| `src/screens/use-loading.ts` | 100.00 (42/42) | 86.66 (13/15) | 100.00 (10/10) | 100.00 (41/41) |
| `src/screens/use-sign-in.ts` | 100.00 (19/19) | 100.00 (6/6) | 100.00 (4/4) | 100.00 (19/19) |
| `src/session/session-events.ts` | 93.33 (14/15) | 50.00 (1/2) | 100.00 (5/5) | 93.33 (14/15) |
| `src/session/session.tsx` | 97.91 (47/48) | 89.28 (25/28) | 100.00 (19/19) | 97.82 (45/46) |
| `src/session/start.ts` | 94.11 (16/17) | 88.00 (22/25) | 100.00 (1/1) | 94.11 (16/17) |
| `src/storage/first-run.ts` | 90.00 (27/30) | 57.14 (8/14) | 92.30 (12/13) | 92.00 (23/25) |
| `src/storage/kept-ids.ts` | 90.90 (20/22) | 83.33 (10/12) | 85.71 (6/7) | 95.00 (19/20) |
| `src/storage/kept-photo.ts` | 0.00 (0/8) | 0.00 (0/2) | 0.00 (0/1) | 0.00 (0/8) |
| `src/storage/kept.ts` | 96.55 (28/29) | 100.00 (40/40) | 90.00 (9/10) | 100.00 (28/28) |
| `src/storage/opened-marks.ts` | 73.07 (19/26) | 41.66 (5/12) | 75.00 (6/8) | 78.26 (18/23) |
| `src/storage/quest-entries.ts` | 80.00 (24/30) | 70.58 (24/34) | 87.50 (7/8) | 82.75 (24/29) |
| `src/storage/reading-notice.ts` | 87.50 (7/8) | — (0/0) | 100.00 (3/3) | 87.50 (7/8) |
| `src/storage/tab-tour.ts` | 100.00 (11/11) | 70.00 (7/10) | 100.00 (5/5) | 100.00 (11/11) |
| `src/storage/timetable-versions.ts` | 90.90 (10/11) | 94.11 (16/17) | 100.00 (4/4) | 90.90 (10/11) |
| `src/update/app-version.ts` | 100.00 (39/39) | 100.00 (47/47) | 100.00 (5/5) | 100.00 (38/38) |
| `src/update/update-check.tsx` | 97.43 (38/39) | 90.00 (18/20) | 90.90 (10/11) | 100.00 (38/38) |

## 4. Unit-only coverage

`pnpm test:cov:unit` runs only a package's unit-level tests (Testing Documentation, 2.1, Test levels), with the same coverage settings as `pnpm test:cov`. It ran exactly the unit-level tests of the whole suite in every package. No target is set on these figures. They are low in the servers and admin by design: the servers' rules are tested at the integration level against real databases, and admin's pages through its integration tests.

Beside the file sets of the coverage goals, the unit-only tables print these sets, which have no target: each server's logic (`src/**/*.ts` without controllers, services, gateways, modules, collectors, guards, interceptors, filters, entry points, `**/*.seed.ts`, `src/demo/**` and `src/generated/**`; match-server's logic also includes `src/matching/{round,placement}.service.ts`, which hold pure functions); admin's modules (`src/**` without `**/page.tsx`, `**/layout.tsx` and `**/route.ts`); mobile's state and rules (`src/features`, `src/auth`, `src/session`, `src/storage`, `src/hooks`; printed as "logic" in the unit-only file-set tables, and not the targeted logic set); mobile's API client (`src/api` without `src/api/mock`); mobile's design-system and map (`src/design-system`, `src/map`). These unit-only sets were last worded in commit `3cc027d4`, before the Iteration 2 run; `scripts/coverage-by-file-set.ts` is unchanged at `dc4336b4`.

The commands, in the order of the Iteration 4 run; the whole-suite runs are those of Testing Documentation, 2.1, Reproducible commands:

```
for p in main-server match-server socket-server worker-server admin mobile; do
  (cd "$p" && pnpm test:cov && node ../scripts/coverage-by-file-set.ts coverage/coverage-summary.json)
done
for p in main-server match-server socket-server worker-server admin mobile; do
  (cd "$p" && pnpm test:cov:unit && node ../scripts/coverage-by-file-set.ts coverage/coverage-summary.json)
done
```

Results of the unit-only runs, each with exit 0: main-server 2169 tests in 150 files, of which 372 (27) are the AI evaluations' tooling tests, 15 s; match-server 40 (4), 2 s; socket-server 32 (2), 1 s; worker-server 151 (11), 4 s; admin 66 (3), 1 s; mobile 2701 (188), 22 s, with 2696 passed, 4 skipped and 1 todo. The times are each command's own, from start to exit, coverage report included; the commands ran back to back, and each time runs from the previous log's last write to its own, to the second. No test failed.

### 4.1 main-server

Unit tests only, `pnpm test:cov:unit`:

```
 Test Files  150 passed (150)
      Tests  2169 passed (2169)
   Start at  20:14:07
   Duration  14.73s (transform 6.86s, setup 0ms, import 49.64s, tests 18.10s, environment 27ms)

 % Coverage report from v8

=============================== Coverage summary ===============================
Statements   : 45.41% ( 5230/11515 )
Branches     : 50.31% ( 3951/7853 )
Functions    : 41.87% ( 1522/3635 )
Lines        : 45.03% ( 4821/10705 )
================================================================================
```

File sets after the unit-only run, `node ../scripts/coverage-by-file-set.ts coverage/coverage-summary.json`:

| File set | Files | Statements | Branches | Functions | Lines |
|---|---|---|---|---|---|
| main-server | 457 | 45.41 % (5230/11515) | 50.31 % (3951/7853) | 41.87 % (1522/3635) | 45.03 % (4821/10705) |
| services, controllers, gateways, collectors and guards | 126 | 4.37 % (179/4091) | 2.92 % (55/1878) | 1.86 % (25/1343) | 4.54 % (176/3873) |
| services, gateways, collectors and guards | 80 | 4.79 % (179/3731) | 3.09 % (55/1777) | 2.23 % (25/1120) | 5.00 % (176/3514) |
| entry points, seeds and command-line scripts | 5 | 0.00 % (0/77) | 0.00 % (0/23) | 0.00 % (0/12) | 0.00 % (0/76) |
| logic | 280 | 70.16 % (4956/7063) | 65.76 % (3877/5895) | 66.56 % (1461/2195) | 70.30 % (4561/6487) |

### 4.2 match-server

Unit tests only, `pnpm test:cov:unit`:

```
 Test Files  4 passed (4)
      Tests  40 passed (40)
   Start at  20:14:23
   Duration  566ms (transform 169ms, setup 0ms, import 933ms, tests 17ms, environment 0ms)

 % Coverage report from v8

=============================== Coverage summary ===============================
Statements   : 25.59% ( 65/254 )
Branches     : 12.5% ( 9/72 )
Functions    : 22.97% ( 17/74 )
Lines        : 23.94% ( 57/238 )
================================================================================
```

File sets after the unit-only run, `node ../scripts/coverage-by-file-set.ts coverage/coverage-summary.json`:

| File set | Files | Statements | Branches | Functions | Lines |
|---|---|---|---|---|---|
| match-server | 19 | 25.59 % (65/254) | 12.50 % (9/72) | 22.97 % (17/74) | 23.94 % (57/238) |
| services, controllers, gateways, collectors and guards | 7 | 20.63 % (39/189) | 12.72 % (7/55) | 19.67 % (12/61) | 19.55 % (35/179) |
| services, gateways, collectors and guards | 5 | 22.28 % (39/175) | 13.20 % (7/53) | 23.07 % (12/52) | 21.08 % (35/166) |
| entry points, seeds and command-line scripts | 1 | 0.00 % (0/5) | – (0/0) | 0.00 % (0/1) | 0.00 % (0/5) |
| logic | 9 | 33.68 % (63/187) | 17.02 % (8/47) | 34.00 % (17/50) | 31.79 % (55/173) |

### 4.3 socket-server

Unit tests only, `pnpm test:cov:unit`:

```
 Test Files  2 passed (2)
      Tests  32 passed (32)
   Start at  20:14:24
   Duration  331ms (transform 45ms, setup 0ms, import 306ms, tests 17ms, environment 0ms)

 % Coverage report from v8

=============================== Coverage summary ===============================
Statements   : 17.77% ( 16/90 )
Branches     : 31.03% ( 9/29 )
Functions    : 10% ( 3/30 )
Lines        : 18.18% ( 16/88 )
================================================================================
```

File sets after the unit-only run, `node ../scripts/coverage-by-file-set.ts coverage/coverage-summary.json`:

| File set | Files | Statements | Branches | Functions | Lines |
|---|---|---|---|---|---|
| socket-server | 20 | 17.77 % (16/90) | 31.03 % (9/29) | 10.00 % (3/30) | 18.18 % (16/88) |
| services, controllers, gateways, collectors and guards | 7 | 0.00 % (0/52) | 0.00 % (0/20) | 0.00 % (0/23) | 0.00 % (0/50) |
| services, gateways, collectors and guards | 3 | 0.00 % (0/32) | 0.00 % (0/14) | 0.00 % (0/13) | 0.00 % (0/31) |
| entry points, seeds and command-line scripts | 1 | 0.00 % (0/8) | – (0/0) | 0.00 % (0/1) | 0.00 % (0/8) |
| logic | 7 | 84.21 % (16/19) | 100.00 % (9/9) | 60.00 % (3/5) | 84.21 % (16/19) |

### 4.4 worker-server

Unit tests only, `pnpm test:cov:unit`:

```
 Test Files  11 passed (11)
      Tests  151 passed (151)
   Start at  20:14:24
   Duration  3.45s (transform 514ms, setup 0ms, import 2.80s, tests 9.26s, environment 1ms)

 % Coverage report from v8

=============================== Coverage summary ===============================
Statements   : 49.07% ( 343/699 )
Branches     : 69.02% ( 263/381 )
Functions    : 47.31% ( 88/186 )
Lines        : 49.62% ( 335/675 )
================================================================================
```

File sets after the unit-only run, `node ../scripts/coverage-by-file-set.ts coverage/coverage-summary.json`:

| File set | Files | Statements | Branches | Functions | Lines |
|---|---|---|---|---|---|
| worker-server | 43 | 49.07 % (343/699) | 69.02 % (263/381) | 47.31 % (88/186) | 49.62 % (335/675) |
| services, controllers, gateways, collectors and guards | 5 | 2.52 % (5/198) | 3.33 % (2/60) | 3.22 % (2/62) | 2.13 % (4/187) |
| services, gateways, collectors and guards | 4 | 2.64 % (5/189) | 3.44 % (2/58) | 3.44 % (2/58) | 2.24 % (4/178) |
| entry points, seeds and command-line scripts | 4 | 0.00 % (0/43) | 0.00 % (0/18) | 0.00 % (0/8) | 0.00 % (0/41) |
| logic | 26 | 76.47 % (338/442) | 86.13 % (261/303) | 74.13 % (86/116) | 76.79 % (331/431) |

### 4.5 admin

Unit tests only, `pnpm test:cov:unit`:

```
 Test Files  3 passed (3)
      Tests  66 passed (66)
   Start at  20:14:29
   Duration  295ms (transform 72ms, setup 0ms, import 94ms, tests 41ms, environment 0ms)

 % Coverage report from v8

=============================== Coverage summary ===============================
Statements   : 5.61% ( 46/819 )
Branches     : 4.82% ( 29/601 )
Functions    : 6.01% ( 19/316 )
Lines        : 5.54% ( 43/776 )
================================================================================
```

File sets after the unit-only run, `node ../scripts/coverage-by-file-set.ts coverage/coverage-summary.json`:

| File set | Files | Statements | Branches | Functions | Lines |
|---|---|---|---|---|---|
| admin | 51 | 5.61 % (46/819) | 4.82 % (29/601) | 6.01 % (19/316) | 5.54 % (43/776) |
| modules | 36 | 6.42 % (46/716) | 5.83 % (29/497) | 7.22 % (19/263) | 6.32 % (43/680) |

### 4.6 mobile (Jest)

Unit tests only, `pnpm test:cov:unit`:

```
=============================== Coverage summary ===============================
Statements   : 39.71% ( 6661/16770 )
Branches     : 36.24% ( 4650/12828 )
Functions    : 31.39% ( 2034/6479 )
Lines        : 39.74% ( 6245/15712 )
================================================================================

Test Suites: 188 passed, 188 total
Tests:       4 skipped, 1 todo, 2696 passed, 2701 total
Snapshots:   0 total
Time:        20.208 s, estimated 23 s
Ran all test suites.
```

File sets after the unit-only run, `node ../scripts/coverage-by-file-set.ts coverage/coverage-summary.json`:

| File set | Files | Statements | Branches | Functions | Lines |
|---|---|---|---|---|---|
| mobile | 723 | 39.71 % (6661/16770) | 36.24 % (4650/12828) | 31.39 % (2034/6479) | 39.74 % (6245/15712) |
| logic (src/api, src/features) | 277 | 55.68 % (3695/6636) | 55.52 % (2910/5241) | 45.31 % (1233/2721) | 56.08 % (3371/6010) |
| UI (src/screens, src/design-system) | 308 | 23.21 % (1711/7371) | 16.06 % (948/5902) | 14.01 % (390/2782) | 23.74 % (1672/7042) |
| I/O wrappers (src/position, src/live) | 16 | 18.84 % (88/467) | 16.05 % (44/274) | 13.07 % (20/153) | 19.29 % (87/451) |
| in-app mock (src/api/mock) | 66 | 29.61 % (340/1148) | 18.35 % (105/572) | 14.02 % (69/492) | 32.84 % (334/1017) |
| route files (src/app) | 38 | 11.01 % (13/118) | 15.58 % (12/77) | 3.57 % (2/56) | 11.01 % (13/118) |
| catalogue (src/catalogue) | 4 | 0.00 % (0/75) | 0.00 % (0/4) | 0.00 % (0/42) | 0.00 % (0/73) |
| logic (src/features, src/auth, src/session, src/storage, src/hooks) | 154 | 62.03 % (3028/4881) | 58.44 % (2342/4007) | 58.47 % (1018/1741) | 61.60 % (2726/4425) |
| API client (src/api without src/api/mock) | 80 | 46.28 % (505/1091) | 57.51 % (574/998) | 30.80 % (199/646) | 47.10 % (488/1036) |
| design-system and map (src/design-system, src/map) | 50 | 93.08 % (861/925) | 82.58 % (740/896) | 91.72 % (277/302) | 93.04 % (829/891) |

## 5. Every test file

Every test file of each run, from the runners' reports: the JSON reports of Vitest and Jest, the JUnit reports of flow-tests and Maestro, and bats's TAP output.

- **Level** is the file's suffix (`.unit.test`, `.integration.test`, `.e2e.test`; 2.1, Test levels). **Kind** is product, or tooling: tests of the project's own test tools, which 2.2, Test counts, counts apart from the product.
- **Result** counts the file's tests. **Time** is the report's own time for the file, in seconds.
- In 5.1–5.6 the files run in parallel, so their times do not add up to the command's. flow-tests runs one file at a time and Maestro one flow at a time, so in 5.7 the times add up to the report's total (27.83 s for `pnpm test`, 4.96 s for `pnpm test:admin-ui`), and in 5.8 they come to 154.00 s of the report's 154.02 s for the device suite. The rest of the time of `pnpm test` and `pnpm test:admin-ui` (54 s, 22 s), from Vitest's start to the log's last write, is the global setup, which builds the images and starts the stack, and the teardown.
- The rows are the whole-suite run. The unit-only run ran the same unit-level files with the same counts; its time for each file is the last column, and `—` marks a file it does not run.

### 5.1 main-server

`pnpm test:cov`: 5102 tests in 412 files, of which 1 failed (section 6.1).

| File | Level | Kind | Tests | Result | Time (s) | Unit-only (s) |
|---|---|---|---:|---|---:|---:|
| `test/admin-changing-refusals.integration.test.ts` | integration | product | 10 | 10 passed | 0.302 | — |
| `test/admin-friends-refusals.integration.test.ts` | integration | product | 12 | 12 passed | 0.650 | — |
| `test/admin-friendship-ending.integration.test.ts` | integration | product | 6 | 6 passed | 1.423 | — |
| `test/admin-friendships.integration.test.ts` | integration | product | 10 | 10 passed | 1.984 | — |
| `test/admin-global-event-creation.integration.test.ts` | integration | product | 4 | 4 passed | 0.262 | — |
| `test/admin-global-event-edits.integration.test.ts` | integration | product | 9 | 9 passed | 0.527 | — |
| `test/admin-global-event-fields.integration.test.ts` | integration | product | 31 | 31 passed | 1.369 | — |
| `test/admin-global-event-quests.integration.test.ts` | integration | product | 3 | 3 passed | 1.562 | — |
| `test/admin-global-event-signals.integration.test.ts` | integration | product | 10 | 10 passed | 1.829 | — |
| `test/admin-global-event-states.integration.test.ts` | integration | product | 29 | 29 passed | 1.439 | — |
| `test/admin-global-event.integration.test.ts` | integration | product | 7 | 7 passed | 0.274 | — |
| `test/admin-global-events.integration.test.ts` | integration | product | 10 | 10 passed | 0.329 | — |
| `test/admin-places.integration.test.ts` | integration | product | 3 | 3 passed | 0.254 | — |
| `test/admin-reading-refusals.integration.test.ts` | integration | product | 15 | 15 passed | 0.605 | — |
| `test/admin-settings.integration.test.ts` | integration | product | 8 | 8 passed | 0.743 | — |
| `test/admin-users.integration.test.ts` | integration | product | 7 | 7 passed | 1.577 | — |
| `test/administrator-auth.integration.test.ts` | integration | product | 21 | 21 passed | 1.039 | — |
| `test/administrators.integration.test.ts` | integration | product | 13 | 13 passed | 1.388 | — |
| `test/alone-plan.unit.test.ts` | unit | product | 20 | 20 passed | 0.006 | 0.011 |
| `test/anthropic-requests.integration.test.ts` | integration | product | 8 | 8 passed | 2.087 | — |
| `test/asset-links.integration.test.ts` | integration | product | 1 | 1 passed | 0.018 | — |
| `test/assistant-answer-reply.unit.test.ts` | unit | product | 7 | 7 passed | 0.089 | 0.091 |
| `test/assistant-answers.integration.test.ts` | integration | product | 20 | 20 passed | 4.783 | — |
| `test/assistant-approval-line.integration.test.ts` | integration | product | 9 | 9 passed | 1.743 | — |
| `test/assistant-cached-prefix.unit.test.ts` | unit | product | 5 | 5 passed | 0.345 | 0.358 |
| `test/assistant-campus-terms.unit.test.ts` | unit | product | 14 | 14 passed | 0.009 | 0.011 |
| `test/assistant-closed-proposals.integration.test.ts` | integration | product | 9 | 9 passed | 1.038 | — |
| `test/assistant-contested-ids.unit.test.ts` | unit | product | 5 | 5 passed | 0.005 | 0.011 |
| `test/assistant-context-lines.unit.test.ts` | unit | product | 10 | 10 passed | 0.087 | 0.076 |
| `test/assistant-day.integration.test.ts` | integration | product | 2 | 2 passed | 0.958 | — |
| `test/assistant-event-parties.integration.test.ts` | integration | product | 2 | 2 passed | 1.399 | — |
| `test/assistant-events.integration.test.ts` | integration | product | 9 | 9 passed | 2.082 | — |
| `test/assistant-free-time-cards.integration.test.ts` | integration | product | 4 | 4 passed | 1.898 | — |
| `test/assistant-free-time-friends.integration.test.ts` | integration | product | 1 | 1 passed | 0.736 | — |
| `test/assistant-free-time-meals.integration.test.ts` | integration | product | 9 | 9 passed | 3.153 | — |
| `test/assistant-free-time-shuttle.integration.test.ts` | integration | product | 4 | 4 passed | 2.063 | — |
| `test/assistant-free-time.integration.test.ts` | integration | product | 9 | 9 passed | 3.132 | — |
| `test/assistant-friend-lookup.integration.test.ts` | integration | product | 9 | 9 passed | 3.109 | — |
| `test/assistant-friend-question.unit.test.ts` | unit | product | 9 | 9 passed | 0.004 | 0.007 |
| `test/assistant-friend-reads.unit.test.ts` | unit | product | 3 | 3 passed | 0.015 | 0.024 |
| `test/assistant-global-events.integration.test.ts` | integration | product | 9 | 9 passed | 0.625 | — |
| `test/assistant-interests.integration.test.ts` | integration | product | 6 | 6 passed | 1.253 | — |
| `test/assistant-join-or-recruit.integration.test.ts` | integration | product | 21 | 21 passed | 1.030 | — |
| `test/assistant-library-booking.integration.test.ts` | integration | product | 8 | 8 passed | 0.605 | — |
| `test/assistant-library-cards.integration.test.ts` | integration | product | 5 | 5 passed | 0.218 | — |
| `test/assistant-library-chat.integration.test.ts` | integration | product | 5 | 5 passed | 0.341 | — |
| `test/assistant-library-companions.integration.test.ts` | integration | product | 6 | 6 passed | 0.949 | — |
| `test/assistant-library-labels.integration.test.ts` | integration | product | 4 | 4 passed | 0.357 | — |
| `test/assistant-library-off.integration.test.ts` | integration | product | 3 | 3 passed | 0.191 | — |
| `test/assistant-library-privacy.integration.test.ts` | integration | product | 1 | 1 passed | 0.294 | — |
| `test/assistant-library-seat-arrival.integration.test.ts` | integration | product | 9 | 9 passed | 2.054 | — |
| `test/assistant-library-spaces.integration.test.ts` | integration | product | 12 | 12 passed | 0.671 | — |
| `test/assistant-limits.integration.test.ts` | integration | product | 13 | 13 passed | 1.358 | — |
| `test/assistant-meal-after-hours.integration.test.ts` | integration | product | 2 | 2 passed | 0.590 | — |
| `test/assistant-meal-by-clock.integration.test.ts` | integration | product | 3 | 3 passed | 1.763 | — |
| `test/assistant-meal-menu.integration.test.ts` | integration | product | 4 | 4 passed | 1.529 | — |
| `test/assistant-meal-plan-buttons.integration.test.ts` | integration | product | 3 | 3 passed | 0.641 | — |
| `test/assistant-meal-plan.integration.test.ts` | integration | product | 12 | 12 passed | 3.791 | — |
| `test/assistant-meet.integration.test.ts` | integration | product | 6 | 6 passed | 0.903 | — |
| `test/assistant-menu.integration.test.ts` | integration | product | 9 | 9 passed | 1.591 | — |
| `test/assistant-missing-inputs.integration.test.ts` | integration | product | 9 | 9 passed | 2.684 | — |
| `test/assistant-new-quest.integration.test.ts` | integration | product | 9 | 9 passed | 5.012 | — |
| `test/assistant-plan-changes-guards.integration.test.ts` | integration | product | 7 | 7 passed | 5.546 | — |
| `test/assistant-plan-changes.integration.test.ts` | integration | product | 11 | 11 passed | 4.785 | — |
| `test/assistant-proposal-booking.integration.test.ts` | integration | product | 5 | 5 passed | 0.452 | — |
| `test/assistant-proposals.integration.test.ts` | integration | product | 23 | 23 passed | 0.769 | — |
| `test/assistant-quest-way.integration.test.ts` | integration | product | 6 | 6 passed | 1.194 | — |
| `test/assistant-recruiting-quests.integration.test.ts` | integration | product | 7 | 7 passed | 1.441 | — |
| `test/assistant-recruiting.integration.test.ts` | integration | product | 10 | 10 passed | 6.549 | — |
| `test/assistant-refusal-friend-now.unit.test.ts` | unit | product | 9 | 9 passed | 0.006 | 0.009 |
| `test/assistant-refusal-over-shown.integration.test.ts` | integration | product | 9 | 9 passed | 2.542 | — |
| `test/assistant-refusals.integration.test.ts` | integration | product | 21 | 21 passed | 2.203 | — |
| `test/assistant-reply-text.integration.test.ts` | integration | product | 8 | 8 passed | 0.282 | — |
| `test/assistant-request-context.integration.test.ts` | integration | product | 9 | 9 passed | 1.319 | — |
| `test/assistant-resolvers.integration.test.ts` | integration | product | 12 | 12 passed | 0.573 | — |
| `test/assistant-same-name-friends.integration.test.ts` | integration | product | 6 | 6 passed | 4.254 | — |
| `test/assistant-search-candidate-fields.integration.test.ts` | integration | product | 9 | 9 passed | 1.762 | — |
| `test/assistant-search-nearby.integration.test.ts` | integration | product | 16 | 16 passed | 1.807 | — |
| `test/assistant-search-ranking.integration.test.ts` | integration | product | 18 | 18 passed | 3.058 | — |
| `test/assistant-search-room.integration.test.ts` | integration | product | 16 | 16 passed | 3.760 | — |
| `test/assistant-search-window.integration.test.ts` | integration | product | 17 | 17 passed | 2.468 | — |
| `test/assistant-search-window.unit.test.ts` | unit | product | 13 | 13 passed | 0.005 | 0.008 |
| `test/assistant-study-area.integration.test.ts` | integration | product | 6 | 6 passed | 1.497 | — |
| `test/assistant-study-room.integration.test.ts` | integration | product | 6 | 6 passed | 1.014 | — |
| `test/assistant-taps.integration.test.ts` | integration | product | 12 | 12 passed | 3.550 | — |
| `test/assistant-tutorial-order.integration.test.ts` | integration | product | 3 | 3 passed | 1.480 | — |
| `test/assistant-tutorial.integration.test.ts` | integration | product | 4 | 4 passed | 0.322 | — |
| `test/assistant-unmet-plans.integration.test.ts` | integration | product | 7 | 7 passed | 4.792 | — |
| `test/assistant-way-shuttle.integration.test.ts` | integration | product | 4 | 4 passed | 0.969 | — |
| `test/assistant-way-time.integration.test.ts` | integration | product | 7 | 7 passed | 1.687 | — |
| `test/assistant-way.integration.test.ts` | integration | product | 13 | 13 passed | 2.984 | — |
| `test/assistant-which-friend.integration.test.ts` | integration | product | 7 | 7 passed | 4.581 | — |
| `test/assistant.integration.test.ts` | integration | product | 16 | 16 passed | 0.339 | — |
| `test/auth.integration.test.ts` | integration | product | 18 | 18 passed | 0.862 | — |
| `test/better-plan.integration.test.ts` | integration | product | 13 | 13 passed | 7.624 | — |
| `test/campus-boundary.integration.test.ts` | integration | product | 2 | 2 passed | 0.004 | — |
| `test/candidate-fit.unit.test.ts` | unit | product | 5 | 5 passed | 0.006 | 0.009 |
| `test/class-quest-refusals.integration.test.ts` | integration | product | 56 | 56 passed | 13.321 | — |
| `test/class-quests.integration.test.ts` | integration | product | 14 | 14 passed | 2.793 | — |
| `test/collection-statuses.integration.test.ts` | integration | product | 1 | 1 passed | 0.285 | — |
| `test/collection.integration.test.ts` | integration | product | 13 | 13 passed | 0.933 | — |
| `test/database.integration.test.ts` | integration | product | 2 | 2 passed | 0.259 | — |
| `test/day-lookup.unit.test.ts` | unit | product | 11 | 11 passed | 0.011 | 0.037 |
| `test/demo-seed.integration.test.ts` | integration | product | 3 | 3 passed | 2.334 | — |
| `test/demo-walk.unit.test.ts` | unit | product | 4 | 4 passed | 0.211 | 0.178 |
| `test/ended-global-events.integration.test.ts` | integration | product | 8 | 8 passed | 0.502 | — |
| `test/eval-actions.unit.test.ts` | unit | tooling (AI evaluation) | 23 | 23 passed | 0.050 | 0.030 |
| `test/eval-approval-line.integration.test.ts` | integration | tooling (AI evaluation) | 2 | 2 passed | 1.126 | — |
| `test/eval-case-fields.integration.test.ts` | integration | tooling (AI evaluation) | 4 | 4 passed | 1.600 | — |
| `test/eval-cases.integration.test.ts` | integration | tooling (AI evaluation) | 28 | 28 passed | 7.447 | — |
| `test/eval-checks.unit.test.ts` | unit | tooling (AI evaluation) | 33 | 33 passed | 0.023 | 0.045 |
| `test/eval-collection-agreement.unit.test.ts` | unit | tooling (AI evaluation) | 7 | 7 passed | 0.007 | 0.007 |
| `test/eval-collection-run-options.unit.test.ts` | unit | tooling (AI evaluation) | 8 | 8 passed | 0.008 | 0.013 |
| `test/eval-collection-run-unpublished.unit.test.ts` | unit | tooling (AI evaluation) | 3 | 3 passed | 0.244 | 0.137 |
| `test/eval-collection-run.unit.test.ts` | unit | tooling (AI evaluation) | 11 | 11 passed | 0.197 | 0.292 |
| `test/eval-collection-score-a.unit.test.ts` | unit | tooling (AI evaluation) | 15 | 15 passed | 0.054 | 0.056 |
| `test/eval-collection-score-b-ai.unit.test.ts` | unit | tooling (AI evaluation) | 13 | 13 passed | 0.041 | 0.015 |
| `test/eval-collection-score-b.unit.test.ts` | unit | tooling (AI evaluation) | 15 | 15 passed | 0.045 | 0.061 |
| `test/eval-collection-set.unit.test.ts` | unit | tooling (AI evaluation) | 26 | 26 passed | 0.011 | 0.021 |
| `test/eval-cost.unit.test.ts` | unit | tooling (AI evaluation) | 4 | 4 passed | 0.027 | 0.043 |
| `test/eval-cut-steps.integration.test.ts` | integration | tooling (AI evaluation) | 3 | 3 passed | 1.227 | — |
| `test/eval-free-time-checks.unit.test.ts` | unit | tooling (AI evaluation) | 6 | 6 passed | 0.010 | 0.017 |
| `test/eval-free-time-normalise.unit.test.ts` | unit | tooling (AI evaluation) | 11 | 11 passed | 0.006 | 0.013 |
| `test/eval-large-world-answers.unit.test.ts` | unit | tooling (AI evaluation) | 17 | 17 passed | 0.011 | 0.022 |
| `test/eval-large-world-report.unit.test.ts` | unit | tooling (AI evaluation) | 6 | 6 passed | 0.031 | 0.058 |
| `test/eval-large-world.integration.test.ts` | integration | tooling (AI evaluation) | 84 | 84 passed | 6.077 | — |
| `test/eval-large-world.unit.test.ts` | unit | tooling (AI evaluation) | 30 | 30 passed | 0.764 | 1.021 |
| `test/eval-library-normalise.unit.test.ts` | unit | tooling (AI evaluation) | 18 | 18 passed | 0.023 | 0.032 |
| `test/eval-library-refusals.unit.test.ts` | unit | tooling (AI evaluation) | 4 | 4 passed | 0.029 | 0.026 |
| `test/eval-normalise.unit.test.ts` | unit | tooling (AI evaluation) | 23 | 23 passed | 0.010 | 0.017 |
| `test/eval-observed.unit.test.ts` | unit | tooling (AI evaluation) | 15 | 15 passed | 0.023 | 0.018 |
| `test/eval-options.integration.test.ts` | integration | tooling (AI evaluation) | 33 | 33 passed | 0.515 | — |
| `test/eval-p4-cases.integration.test.ts` | integration | tooling (AI evaluation) | 14 | 14 passed | 13.826 | — |
| `test/eval-p4-histories.integration.test.ts` | integration | tooling (AI evaluation) | 4 | 4 passed | 0.080 | — |
| `test/eval-p4-holdout.integration.test.ts` | integration | tooling (AI evaluation) | 12 | 12 passed | 0.186 | — |
| `test/eval-p4-holdout.unit.test.ts` | unit | tooling (AI evaluation) | 13 | 13 passed | 1.210 | 1.052 |
| `test/eval-p4-report.unit.test.ts` | unit | tooling (AI evaluation) | 14 | 14 passed | 0.072 | 0.150 |
| `test/eval-p5-cases.integration.test.ts` | integration | tooling (AI evaluation) | 21 | 21 passed | 10.439 | — |
| `test/eval-p5-report.unit.test.ts` | unit | tooling (AI evaluation) | 9 | 9 passed | 0.024 | 0.038 |
| `test/eval-p6-suite.unit.test.ts` | unit | tooling (AI evaluation) | 21 | 21 passed | 0.049 | 0.071 |
| `test/eval-p6-world.integration.test.ts` | integration | tooling (AI evaluation) | 4 | 4 passed | 0.116 | — |
| `test/eval-provider-flags.unit.test.ts` | unit | tooling (AI evaluation) | 10 | 10 passed | 0.014 | 0.019 |
| `test/eval-request-fields.unit.test.ts` | unit | tooling (AI evaluation) | 6 | 6 passed | 0.008 | 0.007 |
| `test/eval-run-score.unit.test.ts` | unit | tooling (AI evaluation) | 11 | 11 passed | 0.010 | 0.026 |
| `test/eval-runner.integration.test.ts` | integration | tooling (AI evaluation) | 12 | 12 passed | 3.254 | — |
| `test/eval-scorecard.integration.test.ts` | integration | tooling (AI evaluation) | 11 | 11 passed | 0.005 | — |
| `test/eval-tool-errors.integration.test.ts` | integration | tooling (AI evaluation) | 1 | 1 passed | 0.386 | — |
| `test/event-answer.unit.test.ts` | unit | product | 11 | 11 passed | 0.031 | 0.022 |
| `test/event-fit.unit.test.ts` | unit | product | 18 | 18 passed | 0.009 | 0.037 |
| `test/facility-booking-file.unit.test.ts` | unit | product | 4 | 4 passed | 0.003 | 0.008 |
| `test/free-time-judgement.integration.test.ts` | integration | product | 34 | 34 passed | 3.266 | — |
| `test/friend-answers.integration.test.ts` | integration | product | 9 | 9 passed | 1.976 | — |
| `test/friend-asks.integration.test.ts` | integration | product | 13 | 13 passed | 3.942 | — |
| `test/friend-card.unit.test.ts` | unit | product | 11 | 11 passed | 0.011 | 0.011 |
| `test/friend-concurrency.integration.test.ts` | integration | product | 4 | 4 passed | 1.297 | — |
| `test/friend-id.integration.test.ts` | integration | product | 9 | 9 passed | 1.324 | — |
| `test/friend-level-signals.integration.test.ts` | integration | product | 10 | 10 passed | 5.281 | — |
| `test/friend-level.unit.test.ts` | unit | product | 29 | 29 passed | 0.004 | 0.005 |
| `test/friend-levels-lq4.integration.test.ts` | integration | product | 9 | 9 passed | 5.480 | — |
| `test/friend-levels.integration.test.ts` | integration | product | 34 | 34 passed | 10.283 | — |
| `test/friend-lookup.unit.test.ts` | unit | product | 19 | 19 passed | 0.007 | 0.016 |
| `test/friend-requests.integration.test.ts` | integration | product | 16 | 16 passed | 3.241 | — |
| `test/friend-sharing.integration.test.ts` | integration | product | 8 | 8 passed | 2.768 | — |
| `test/friend-signals.integration.test.ts` | integration | product | 7 | 7 passed | 1.932 | — |
| `test/friend-view.integration.test.ts` | integration | product | 9 | 9 passed | 2.698 | — |
| `test/friends.integration.test.ts` | integration | product | 9 | 9 passed | 1.870 | — |
| `test/gathering-conditions.unit.test.ts` | unit | product | 12 | 12 passed | 0.009 | 0.009 |
| `test/gathering-sides.unit.test.ts` | unit | product | 5 | 5 passed | 0.025 | 0.007 |
| `test/gathering-worked-conditions.unit.test.ts` | unit | product | 8 | 8 passed | 0.025 | 0.019 |
| `test/gathering-worked-example.unit.test.ts` | unit | product | 12 | 12 passed | 0.013 | 0.014 |
| `test/gathering.unit.test.ts` | unit | product | 28 | 28 passed | 0.008 | 0.013 |
| `test/geometry.unit.test.ts` | unit | product | 16 | 16 passed | 0.006 | 0.006 |
| `test/global-event-favorites.integration.test.ts` | integration | product | 14 | 14 passed | 1.537 | — |
| `test/global-event-published-at.integration.test.ts` | integration | product | 6 | 6 passed | 2.039 | — |
| `test/global-events.integration.test.ts` | integration | product | 65 | 65 passed | 5.945 | — |
| `test/global-settings-registry.unit.test.ts` | unit | product | 7 | 7 passed | 0.004 | 0.006 |
| `test/global-settings.integration.test.ts` | integration | product | 12 | 12 passed | 2.329 | — |
| `test/health.integration.test.ts` | integration | product | 6 | 6 passed | 1.213 | — |
| `test/idempotency.integration.test.ts` | integration | product | 11 | 11 passed | 0.924 | — |
| `test/interest-news.integration.test.ts` | integration | product | 6 | 6 passed | 3.555 | — |
| `test/interest-topics.integration.test.ts` | integration | product | 7 | 7 passed | 9.928 | — |
| `test/interest-topics.unit.test.ts` | unit | product | 18 | 18 passed | 0.126 | 0.129 |
| `test/interests.integration.test.ts` | integration | product | 8 | 8 passed | 1.750 | — |
| `test/invitation-answer-signals.integration.test.ts` | integration | product | 3 | 3 passed | 1.969 | — |
| `test/invitation-answers-notified.integration.test.ts` | integration | product | 6 | 6 passed | 2.451 | — |
| `test/invitation-card.integration.test.ts` | integration | product | 11 | 11 passed | 4.165 | — |
| `test/invitation-push.integration.test.ts` | integration | product | 10 | 10 passed | 8.600 | — |
| `test/invite-link-refusals.integration.test.ts` | integration | product | 7 | 7 passed | 1.398 | — |
| `test/invite-links.integration.test.ts` | integration | product | 9 | 9 passed | 2.550 | — |
| `test/invite-page.integration.test.ts` | integration | product | 5 | 5 passed | 0.455 | — |
| `test/invite-page.unit.test.ts` | unit | product | 9 | 9 passed | 0.006 | 0.009 |
| `test/invitee-time-to-leave.integration.test.ts` | integration | product | 7 | 7 passed | 5.930 | — |
| `test/judgement-campus-and-times.integration.test.ts` | integration | product | 2 | 2 passed | 1.463 | — |
| `test/judgement-checks-time-reading.unit.test.ts` | unit | product | 13 | 13 passed | 0.047 | 0.027 |
| `test/judgement-checks.unit.test.ts` | unit | product | 44 | 44 passed | 0.030 | 0.051 |
| `test/judgement-draft-values.unit.test.ts` | unit | product | 3 | 3 passed | 0.005 | 0.005 |
| `test/judgement-failures.integration.test.ts` | integration | product | 11 | 11 passed | 3.052 | — |
| `test/judgement-period.integration.test.ts` | integration | product | 5 | 5 passed | 2.377 | — |
| `test/judgement-period.unit.test.ts` | unit | product | 25 | 25 passed | 0.028 | 0.039 |
| `test/judgement-placement.unit.test.ts` | unit | product | 13 | 13 passed | 0.006 | 0.006 |
| `test/judgement-post.unit.test.ts` | unit | product | 27 | 27 passed | 0.010 | 0.015 |
| `test/judgement-publication.integration.test.ts` | integration | product | 7 | 7 passed | 2.678 | — |
| `test/judgement-sessions.integration.test.ts` | integration | product | 8 | 8 passed | 2.536 | — |
| `test/judgement-settings.integration.test.ts` | integration | product | 10 | 10 passed | 3.687 | — |
| `test/judgement-time-reading.integration.test.ts` | integration | product | 11 | 11 passed | 2.687 | — |
| `test/judgement-time.unit.test.ts` | unit | product | 106 | 106 passed | 0.017 | 0.022 |
| `test/library-booking-rules.unit.test.ts` | unit | product | 35 | 35 passed | 0.015 | 0.033 |
| `test/library-card-key.unit.test.ts` | unit | product | 21 | 21 passed | 0.005 | 0.020 |
| `test/library-catalogue.unit.test.ts` | unit | product | 26 | 26 passed | 0.062 | 0.101 |
| `test/library-rules.unit.test.ts` | unit | product | 2 | 2 passed | 0.002 | 0.002 |
| `test/llm-key-per-answer.integration.test.ts` | integration | product | 6 | 6 passed | 6.359 | — |
| `test/lobby.integration.test.ts` | integration | product | 4 | 4 passed | 0.349 | — |
| `test/master-switch.integration.test.ts` | integration | product | 4 | 4 passed | 0.374 | — |
| `test/matching-placements.integration.test.ts` | integration | product | 18 | 18 passed | 2.985 | — |
| `test/matching-quests.integration.test.ts` | integration | product | 13 | 13 passed | 2.383 | — |
| `test/matching-requests.integration.test.ts` | integration | product | 15 | 15 passed | 1.630 | — |
| `test/matching-standing.integration.test.ts` | integration | product | 6 | 6 passed | 0.873 | — |
| `test/matching-states.integration.test.ts` | integration | product | 10 | 10 passed | 0.185 | — |
| `test/matching-unanswered.integration.test.ts` | integration | product | 6 | 6 passed | 0.875 | — |
| `test/meal-answer-cases.unit.test.ts` | unit | product | 18 | 18 passed | 0.017 | 0.041 |
| `test/meal-answer-conditions.unit.test.ts` | unit | product | 22 | 22 passed | 0.030 | 0.038 |
| `test/meal-answer-fixed-place.unit.test.ts` | unit | product | 11 | 11 passed | 0.013 | 0.027 |
| `test/meal-answer-missing-inputs.unit.test.ts` | unit | product | 17 | 17 passed | 0.020 | 0.055 |
| `test/meal-answer-unmet-reasons.unit.test.ts` | unit | product | 6 | 6 passed | 0.053 | 0.019 |
| `test/meal-answer-unmet.unit.test.ts` | unit | product | 25 | 25 passed | 0.032 | 0.056 |
| `test/meal-answer.unit.test.ts` | unit | product | 15 | 15 passed | 0.024 | 0.064 |
| `test/meal-by-clock.unit.test.ts` | unit | product | 16 | 16 passed | 0.008 | 0.024 |
| `test/meal-menu.unit.test.ts` | unit | product | 15 | 15 passed | 0.046 | 0.067 |
| `test/meal-open-rule.unit.test.ts` | unit | product | 4 | 4 passed | 0.003 | 0.004 |
| `test/meet-answer.unit.test.ts` | unit | product | 16 | 16 passed | 0.053 | 0.033 |
| `test/menu-lookup.unit.test.ts` | unit | product | 12 | 12 passed | 0.040 | 0.020 |
| `test/menus.integration.test.ts` | integration | product | 18 | 18 passed | 0.480 | — |
| `test/model-port-keys.unit.test.ts` | unit | product | 11 | 11 passed | 0.064 | 0.081 |
| `test/model-port.unit.test.ts` | unit | product | 21 | 21 passed | 0.124 | 0.090 |
| `test/named-place.unit.test.ts` | unit | product | 63 | 63 passed | 0.538 | 0.627 |
| `test/new-quest-answer.unit.test.ts` | unit | product | 6 | 6 passed | 0.011 | 0.031 |
| `test/new-quest-fit.unit.test.ts` | unit | product | 13 | 13 passed | 0.008 | 0.016 |
| `test/notification-sender.integration.test.ts` | integration | product | 7 | 7 passed | 1.354 | — |
| `test/notification-ticker.unit.test.ts` | unit | product | 3 | 3 passed | 0.161 | 0.216 |
| `test/notification-words.unit.test.ts` | unit | product | 21 | 21 passed | 0.006 | 0.011 |
| `test/notifications.integration.test.ts` | integration | product | 11 | 11 passed | 2.226 | — |
| `test/onboarding-guard.integration.test.ts` | integration | product | 13 | 13 passed | 0.982 | — |
| `test/onboarding.integration.test.ts` | integration | product | 14 | 14 passed | 0.804 | — |
| `test/own-quests.integration.test.ts` | integration | product | 14 | 14 passed | 2.185 | — |
| `test/own-way-late.unit.test.ts` | unit | product | 5 | 5 passed | 0.008 | 0.012 |
| `test/own-way-origin.unit.test.ts` | unit | product | 12 | 12 passed | 0.012 | 0.016 |
| `test/own-way-worked-example.unit.test.ts` | unit | product | 8 | 8 passed | 0.007 | 0.011 |
| `test/own-way.unit.test.ts` | unit | product | 9 | 9 passed | 0.022 | 0.012 |
| `test/parties.integration.test.ts` | integration | product | 20 | 20 passed | 4.126 | — |
| `test/party-concurrency.integration.test.ts` | integration | product | 6 | 6 passed | 2.534 | — |
| `test/party-end.integration.test.ts` | integration | product | 5 | 5 passed | 3.457 | — |
| `test/party-entry.integration.test.ts` | integration | product | 20 | 20 passed | 7.195 | — |
| `test/party-invitations.integration.test.ts` | integration | product | 16 | 16 passed | 3.881 | — |
| `test/party-join-request-answers.integration.test.ts` | integration | product | 12 | 12 passed | 4.561 | — |
| `test/party-join-requests.integration.test.ts` | integration | product | 11 | 11 passed | 3.365 | — |
| `test/party-leader.integration.test.ts` | integration | product | 15 | 15 passed | 6.139 | — |
| `test/party-leaving.integration.test.ts` | integration | product | 10 | 10 passed | 5.545 | — |
| `test/party-list.integration.test.ts` | integration | product | 8 | 8 passed | 4.036 | — |
| `test/party-member-notices.integration.test.ts` | integration | product | 6 | 6 passed | 5.953 | — |
| `test/party-sharing.integration.test.ts` | integration | product | 8 | 8 passed | 4.944 | — |
| `test/party-waiting-ends.integration.test.ts` | integration | product | 6 | 6 passed | 4.624 | — |
| `test/place-at-position.integration.test.ts` | integration | product | 10 | 10 passed | 0.090 | — |
| `test/place-card-facts.unit.test.ts` | unit | product | 9 | 9 passed | 0.016 | 0.027 |
| `test/place-card-friends.unit.test.ts` | unit | product | 6 | 6 passed | 0.015 | 0.020 |
| `test/place-card-here.unit.test.ts` | unit | product | 4 | 4 passed | 0.016 | 0.012 |
| `test/place-card-shuttle.unit.test.ts` | unit | product | 7 | 7 passed | 0.007 | 0.014 |
| `test/place-card.unit.test.ts` | unit | product | 9 | 9 passed | 0.019 | 0.016 |
| `test/place-lookup.integration.test.ts` | integration | product | 11 | 11 passed | 0.025 | — |
| `test/places.integration.test.ts` | integration | product | 8 | 8 passed | 0.206 | — |
| `test/plan-ask-levels.integration.test.ts` | integration | product | 3 | 3 passed | 2.846 | — |
| `test/plan-quest-kinds.unit.test.ts` | unit | product | 5 | 5 passed | 0.002 | 0.004 |
| `test/plans-alone-events.integration.test.ts` | integration | product | 6 | 6 passed | 2.676 | — |
| `test/plans-alone-guards.integration.test.ts` | integration | product | 6 | 6 passed | 2.138 | — |
| `test/plans-alone-meal.integration.test.ts` | integration | product | 4 | 4 passed | 1.623 | — |
| `test/plans-meet.integration.test.ts` | integration | product | 7 | 7 passed | 1.525 | — |
| `test/plans-new-quest.integration.test.ts` | integration | product | 7 | 7 passed | 4.794 | — |
| `test/plans.integration.test.ts` | integration | product | 7 | 7 passed | 3.311 | — |
| `test/position-session-end.integration.test.ts` | integration | product | 4 | 4 passed | 2.140 | — |
| `test/position-signals.integration.test.ts` | integration | product | 10 | 10 passed | 4.297 | — |
| `test/position-walks.integration.test.ts` | integration | product | 5 | 5 passed | 2.409 | — |
| `test/positions.integration.test.ts` | integration | product | 14 | 14 passed | 4.121 | — |
| `test/post-sources.unit.test.ts` | unit | product | 7 | 7 passed | 0.003 | 0.007 |
| `test/private-zone-outline.unit.test.ts` | unit | product | 29 | 29 passed | 0.016 | 0.029 |
| `test/private-zone-upload.integration.test.ts` | integration | product | 5 | 5 passed | 2.177 | — |
| `test/private-zones.integration.test.ts` | integration | product | 11 | 11 passed | 1.538 | — |
| `test/profile-privacy.integration.test.ts` | integration | product | 4 | 4 passed | 1.904 | — |
| `test/profile-validation.integration.test.ts` | integration | product | 25 | 25 passed | 2.371 | — |
| `test/profile.integration.test.ts` | integration | product | 17 | 17 passed | 1.755 | — |
| `test/publication-step.integration.test.ts` | integration | product | 16 | 16 passed | 3.734 | — |
| `test/published-global-events.integration.test.ts` | integration | product | 7 | 7 passed | 0.359 | — |
| `test/push-tokens.integration.test.ts` | integration | product | 16 | 16 passed | 2.303 | — |
| `test/push.unit.test.ts` | unit | product | 11 | 11 passed | 0.007 | 0.015 |
| `test/quest-boards.integration.test.ts` | integration | product | 28 | 28 passed | 4.885 | — |
| `test/quest-declines.integration.test.ts` | integration | product | 3 | 3 passed | 0.365 | — |
| `test/quest-drop.integration.test.ts` | integration | product | 7 | 6 passed, **1 failed** | 2.983 | — |
| `test/quest-end.integration.test.ts` | integration | product | 6 | 6 passed | 2.125 | — |
| `test/quest-entry-by-answer.integration.test.ts` | integration | product | 10 | 10 passed | 4.621 | — |
| `test/quest-invitation-cancels.integration.test.ts` | integration | product | 9 | 9 passed | 3.853 | — |
| `test/quest-invitations.integration.test.ts` | integration | product | 14 | 14 passed | 4.522 | — |
| `test/quest-join-concurrency.integration.test.ts` | integration | product | 3 | 3 passed | 2.039 | — |
| `test/quest-join-requests.integration.test.ts` | integration | product | 19 | 19 passed | 4.214 | — |
| `test/quest-joining.integration.test.ts` | integration | product | 11 | 11 passed | 3.155 | — |
| `test/quest-late.integration.test.ts` | integration | product | 10 | 10 passed | 3.103 | — |
| `test/quest-leader.integration.test.ts` | integration | product | 9 | 9 passed | 3.704 | — |
| `test/quest-members.integration.test.ts` | integration | product | 3 | 3 passed | 1.335 | — |
| `test/quest-progress.integration.test.ts` | integration | product | 13 | 13 passed | 3.303 | — |
| `test/quest-removals.integration.test.ts` | integration | product | 8 | 8 passed | 3.850 | — |
| `test/quest-settings.integration.test.ts` | integration | product | 12 | 12 passed | 2.706 | — |
| `test/quest-waiting-requests.integration.test.ts` | integration | product | 4 | 4 passed | 2.037 | — |
| `test/quest-way.unit.test.ts` | unit | product | 13 | 13 passed | 0.027 | 0.027 |
| `test/quests.integration.test.ts` | integration | product | 14 | 14 passed | 3.070 | — |
| `test/recruiting-answer.unit.test.ts` | unit | product | 5 | 5 passed | 0.009 | 0.015 |
| `test/recruiting-fit.unit.test.ts` | unit | product | 13 | 13 passed | 0.011 | 0.014 |
| `test/recruiting-quests.integration.test.ts` | integration | product | 6 | 6 passed | 1.948 | — |
| `test/redis-idempotency-store.integration.test.ts` | integration | product | 19 | 19 passed | 11.257 | — |
| `test/redis-module.integration.test.ts` | integration | product | 1 | 1 passed | 0.308 | — |
| `test/refresh.integration.test.ts` | integration | product | 13 | 13 passed | 2.038 | — |
| `test/resolve-friend-tool.unit.test.ts` | unit | product | 6 | 6 passed | 0.008 | 0.013 |
| `test/resolve-friend-words.unit.test.ts` | unit | product | 7 | 7 passed | 0.003 | 0.004 |
| `test/resolve-place-words.unit.test.ts` | unit | product | 5 | 5 passed | 0.002 | 0.003 |
| `test/restaurant-hours.integration.test.ts` | integration | product | 7 | 7 passed | 0.474 | — |
| `test/restaurant-places.integration.test.ts` | integration | product | 2 | 2 passed | 0.152 | — |
| `test/room-answer-deadline.unit.test.ts` | unit | product | 6 | 6 passed | 0.005 | 0.011 |
| `test/room-notification-words.unit.test.ts` | unit | product | 9 | 9 passed | 0.070 | 0.010 |
| `test/room-request-companions.integration.test.ts` | integration | product | 7 | 7 passed | 7.390 | — |
| `test/room-request-deadline.integration.test.ts` | integration | product | 6 | 6 passed | 5.680 | — |
| `test/room-request-declines.integration.test.ts` | integration | product | 10 | 10 passed | 11.927 | — |
| `test/room-request-privacy.integration.test.ts` | integration | product | 4 | 4 passed | 6.309 | — |
| `test/room-request-stays.integration.test.ts` | integration | product | 6 | 6 passed | 7.703 | — |
| `test/room-requests.integration.test.ts` | integration | product | 14 | 14 passed | 12.980 | — |
| `test/route-case.integration.test.ts` | integration | product | 1 | 1 passed | 0.092 | — |
| `test/same-event-choice.integration.test.ts` | integration | product | 16 | 16 passed | 8.535 | — |
| `test/same-event-choice.unit.test.ts` | unit | product | 22 | 22 passed | 0.094 | 0.116 |
| `test/same-event-detach.integration.test.ts` | integration | product | 10 | 10 passed | 4.189 | — |
| `test/same-event-judged.integration.test.ts` | integration | product | 10 | 10 passed | 3.717 | — |
| `test/same-event-links.integration.test.ts` | integration | product | 18 | 18 passed | 4.631 | — |
| `test/same-event-queue.integration.test.ts` | integration | product | 12 | 12 passed | 5.856 | — |
| `test/same-event-races.integration.test.ts` | integration | product | 8 | 8 passed | 3.698 | — |
| `test/same-event-titles.integration.test.ts` | integration | product | 16 | 16 passed | 4.934 | — |
| `test/same-event-unplaced.integration.test.ts` | integration | product | 12 | 12 passed | 4.234 | — |
| `test/same-event.unit.test.ts` | unit | product | 30 | 30 passed | 0.007 | 0.011 |
| `test/seat-arrival.unit.test.ts` | unit | product | 18 | 18 passed | 0.010 | 0.014 |
| `test/seat-leave-by.unit.test.ts` | unit | product | 7 | 7 passed | 0.002 | 0.004 |
| `test/seat-stay-free-time.integration.test.ts` | integration | product | 3 | 3 passed | 1.295 | — |
| `test/seat-stays.integration.test.ts` | integration | product | 3 | 3 passed | 0.527 | — |
| `test/seed-outlines.integration.test.ts` | integration | product | 12 | 12 passed | 5.159 | — |
| `test/seed-place-outlines.integration.test.ts` | integration | product | 12 | 12 passed | 12.039 | — |
| `test/seed.integration.test.ts` | integration | product | 5 | 5 passed | 7.084 | — |
| `test/session-verdict.unit.test.ts` | unit | product | 16 | 16 passed | 0.004 | 0.006 |
| `test/session.integration.test.ts` | integration | product | 11 | 11 passed | 2.831 | — |
| `test/settings-llm-keys.unit.test.ts` | unit | product | 12 | 12 passed | 0.012 | 0.023 |
| `test/settings-model.unit.test.ts` | unit | product | 15 | 15 passed | 0.048 | 0.025 |
| `test/settings-notifications.unit.test.ts` | unit | product | 9 | 9 passed | 0.022 | 0.018 |
| `test/settings.integration.test.ts` | integration | product | 1 | 1 passed | 0.844 | — |
| `test/settings.unit.test.ts` | unit | product | 71 | 71 passed | 0.041 | 0.062 |
| `test/shuttle-departures.unit.test.ts` | unit | product | 21 | 21 passed | 0.032 | 0.039 |
| `test/shuttle-fault-free-day.unit.test.ts` | unit | product | 4 | 4 passed | 0.044 | 0.017 |
| `test/shuttle-score.unit.test.ts` | unit | product | 9 | 9 passed | 0.045 | 0.052 |
| `test/shuttle-seed.integration.test.ts` | integration | product | 9 | 9 passed | 13.643 | — |
| `test/shuttle-sets-and-moves.unit.test.ts` | unit | product | 22 | 22 passed | 0.008 | 0.010 |
| `test/shuttle.integration.test.ts` | integration | product | 26 | 26 passed | 0.856 | — |
| `test/sign-out.integration.test.ts` | integration | product | 6 | 6 passed | 0.876 | — |
| `test/signals.integration.test.ts` | integration | product | 3 | 3 passed | 0.168 | — |
| `test/source-posts-migration.integration.test.ts` | integration | product | 28 | 28 passed | 0.625 | — |
| `test/source-posts.integration.test.ts` | integration | product | 13 | 13 passed | 1.447 | — |
| `test/startup.integration.test.ts` | integration | product | 3 | 3 passed | 7.832 | — |
| `test/stored-event-posts.integration.test.ts` | integration | product | 4 | 4 passed | 0.222 | — |
| `test/student-number.unit.test.ts` | unit | product | 24 | 24 passed | 0.004 | 0.008 |
| `test/study-lookup.unit.test.ts` | unit | product | 16 | 16 passed | 0.011 | 0.034 |
| `test/study-near.unit.test.ts` | unit | product | 24 | 24 passed | 0.015 | 0.014 |
| `test/study-pick.unit.test.ts` | unit | product | 14 | 14 passed | 0.018 | 0.024 |
| `test/study-room-window.integration.test.ts` | integration | product | 3 | 3 passed | 1.441 | — |
| `test/study-room.unit.test.ts` | unit | product | 18 | 18 passed | 0.009 | 0.030 |
| `test/study-spaces-file.unit.test.ts` | unit | product | 12 | 12 passed | 0.043 | 0.060 |
| `test/study-spaces.integration.test.ts` | integration | product | 9 | 9 passed | 1.237 | — |
| `test/sub-quests.integration.test.ts` | integration | product | 24 | 24 passed | 4.295 | — |
| `test/time-to-leave.integration.test.ts` | integration | product | 6 | 6 passed | 4.041 | — |
| `test/times-consistent.unit.test.ts` | unit | product | 26 | 26 passed | 0.044 | 0.049 |
| `test/timetable-classes.integration.test.ts` | integration | product | 18 | 18 passed | 1.728 | — |
| `test/timetable-limit.integration.test.ts` | integration | product | 3 | 3 passed | 0.888 | — |
| `test/timetable-overlaps.integration.test.ts` | integration | product | 6 | 6 passed | 0.977 | — |
| `test/timetable-reading-answers.unit.test.ts` | unit | product | 10 | 10 passed | 0.078 | 0.131 |
| `test/timetable-reading-call-bounds.unit.test.ts` | unit | product | 5 | 5 passed | 0.139 | 0.144 |
| `test/timetable-reading-call-failures.unit.test.ts` | unit | product | 3 | 3 passed | 0.145 | 0.109 |
| `test/timetable-reading-checks.unit.test.ts` | unit | product | 18 | 18 passed | 0.024 | 0.029 |
| `test/timetable-reading-grid-calls.unit.test.ts` | unit | product | 4 | 4 passed | 0.046 | 0.111 |
| `test/timetable-reading-grid.unit.test.ts` | unit | product | 10 | 10 passed | 0.009 | 0.019 |
| `test/timetable-reading-second-look.unit.test.ts` | unit | product | 8 | 8 passed | 0.008 | 0.015 |
| `test/timetable-reading.integration.test.ts` | integration | product | 9 | 9 passed | 0.977 | — |
| `test/timetable.integration.test.ts` | integration | product | 12 | 12 passed | 2.253 | — |
| `test/tutorial-content.integration.test.ts` | integration | product | 9 | 9 passed | 2.062 | — |
| `test/tutorial-content.unit.test.ts` | unit | product | 24 | 24 passed | 0.074 | 0.195 |
| `test/tutorial-eligibility.integration.test.ts` | integration | product | 17 | 17 passed | 1.543 | — |
| `test/tutorial-lookup-times.unit.test.ts` | unit | product | 7 | 7 passed | 0.010 | 0.016 |
| `test/tutorial-lookup.unit.test.ts` | unit | product | 11 | 11 passed | 0.021 | 0.032 |
| `test/tutorial-mock-copy.unit.test.ts` | unit | product | 1 | 1 passed | 0.004 | 0.006 |
| `test/tutorial-order.unit.test.ts` | unit | product | 11 | 11 passed | 0.009 | 0.018 |
| `test/tutorial-progress.integration.test.ts` | integration | product | 29 | 29 passed | 6.903 | — |
| `test/tutorial-state.unit.test.ts` | unit | product | 25 | 25 passed | 0.020 | 0.027 |
| `test/visibility.integration.test.ts` | integration | product | 201 | 201 passed | 116.416 | — |
| `test/walking-fit.unit.test.ts` | unit | product | 4 | 4 passed | 0.002 | 0.003 |
| `test/walking-graph.unit.test.ts` | unit | product | 27 | 27 passed | 0.006 | 0.009 |
| `test/walking-route.integration.test.ts` | integration | product | 23 | 23 passed | 0.276 | — |
| `test/walking-score.unit.test.ts` | unit | product | 12 | 12 passed | 0.008 | 0.007 |
| `test/walking-table.unit.test.ts` | unit | product | 1 | 1 passed | 0.084 | 0.161 |
| `test/way-already-there.unit.test.ts` | unit | product | 6 | 6 passed | 0.008 | 0.009 |
| `test/way-deadline.unit.test.ts` | unit | product | 17 | 17 passed | 0.012 | 0.036 |
| `test/way-lookup.unit.test.ts` | unit | product | 5 | 5 passed | 0.013 | 0.011 |
| `test/way-shuttle-estimate.unit.test.ts` | unit | product | 20 | 20 passed | 0.012 | 0.029 |
| `test/way-shuttle.unit.test.ts` | unit | product | 10 | 10 passed | 0.016 | 0.020 |
| `test/way-start.unit.test.ts` | unit | product | 6 | 6 passed | 0.038 | 0.012 |
| `test/way-time.unit.test.ts` | unit | product | 25 | 25 passed | 0.022 | 0.024 |

### 5.2 match-server

`pnpm test:cov`: 100 tests in 14 files.

| File | Level | Tests | Result | Time (s) | Unit-only (s) |
|---|---|---:|---|---:|---:|
| `test/database.integration.test.ts` | integration | 1 | 1 passed | 0.135 | — |
| `test/grouping.unit.test.ts` | unit | 6 | 6 passed | 0.004 | 0.002 |
| `test/health.integration.test.ts` | integration | 4 | 4 passed | 0.061 | — |
| `test/main-server-token.integration.test.ts` | integration | 5 | 5 passed | 0.299 | — |
| `test/match-quests.integration.test.ts` | integration | 6 | 6 passed | 0.791 | — |
| `test/matching-requests.integration.test.ts` | integration | 11 | 11 passed | 0.607 | — |
| `test/matching-withdrawal.integration.test.ts` | integration | 10 | 10 passed | 0.493 | — |
| `test/placements.integration.test.ts` | integration | 13 | 13 passed | 0.951 | — |
| `test/placements.unit.test.ts` | unit | 11 | 11 passed | 0.006 | 0.003 |
| `test/rounds.integration.test.ts` | integration | 7 | 7 passed | 1.789 | — |
| `test/rounds.unit.test.ts` | unit | 6 | 6 passed | 0.004 | 0.002 |
| `test/settings.integration.test.ts` | integration | 1 | 1 passed | 0.101 | — |
| `test/settings.unit.test.ts` | unit | 17 | 17 passed | 0.008 | 0.007 |
| `test/startup.integration.test.ts` | integration | 2 | 2 passed | 5.782 | — |

### 5.3 socket-server

`pnpm test:cov`: 56 tests in 8 files.

| File | Level | Tests | Result | Time (s) | Unit-only (s) |
|---|---|---:|---|---:|---:|
| `test/access-token.unit.test.ts` | unit | 12 | 12 passed | 0.017 | 0.009 |
| `test/health.integration.test.ts` | integration | 4 | 4 passed | 0.038 | — |
| `test/settings.integration.test.ts` | integration | 1 | 1 passed | 0.189 | — |
| `test/settings.unit.test.ts` | unit | 20 | 20 passed | 0.007 | 0.006 |
| `test/shuttle.integration.test.ts` | integration | 1 | 1 passed | 0.026 | — |
| `test/signals.integration.test.ts` | integration | 6 | 6 passed | 0.225 | — |
| `test/startup.integration.test.ts` | integration | 1 | 1 passed | 0.349 | — |
| `test/users.integration.test.ts` | integration | 11 | 11 passed | 1.305 | — |

### 5.4 worker-server

`pnpm test:cov`: 221 tests in 18 files.

| File | Level | Tests | Result | Time (s) | Unit-only (s) |
|---|---|---:|---|---:|---:|
| `test/demo-menus.unit.test.ts` | unit | 2 | 2 passed | 1.575 | 2.360 |
| `test/event-collector.integration.test.ts` | integration | 17 | 17 passed | 4.720 | — |
| `test/event-list-page-parser.unit.test.ts` | unit | 6 | 6 passed | 0.187 | 0.421 |
| `test/event-page-parser.unit.test.ts` | unit | 49 | 49 passed | 1.769 | 2.366 |
| `test/extra-snu-collection-problems.integration.test.ts` | integration | 10 | 10 passed | 2.009 | — |
| `test/extra-snu-collector.integration.test.ts` | integration | 12 | 12 passed | 2.304 | — |
| `test/extra-snu-list-page-parser.unit.test.ts` | unit | 4 | 4 passed | 0.113 | 0.329 |
| `test/extra-snu-page-parser.unit.test.ts` | unit | 18 | 18 passed | 0.446 | 0.897 |
| `test/health.integration.test.ts` | integration | 4 | 4 passed | 0.089 | — |
| `test/menu-collector.integration.test.ts` | integration | 14 | 14 passed | 6.688 | — |
| `test/menu-hours.unit.test.ts` | unit | 23 | 23 passed | 0.005 | 0.006 |
| `test/menu-page-parser.unit.test.ts` | unit | 16 | 16 passed | 1.701 | 2.121 |
| `test/settings.integration.test.ts` | integration | 1 | 1 passed | 0.281 | — |
| `test/settings.unit.test.ts` | unit | 15 | 15 passed | 0.005 | 0.009 |
| `test/shuttle-collector.integration.test.ts` | integration | 12 | 12 passed | 0.895 | — |
| `test/shuttle-route-page-parser.unit.test.ts` | unit | 5 | 5 passed | 0.035 | 0.055 |
| `test/shuttle-vehicle-positions-parser.unit.test.ts` | unit | 6 | 6 passed | 0.004 | 0.006 |
| `test/veterinary-menu-page-parser.unit.test.ts` | unit | 7 | 7 passed | 0.341 | 0.671 |

### 5.5 admin

`pnpm test:cov`: 198 tests in 21 files.

| File | Level | Tests | Result | Time (s) | Unit-only (s) |
|---|---|---:|---|---:|---:|
| `__tests__/administrators.integration.test.tsx` | integration | 8 | 8 passed | 0.895 | — |
| `__tests__/collection.integration.test.tsx` | integration | 4 | 4 passed | 0.368 | — |
| `__tests__/event-changes.integration.test.tsx` | integration | 6 | 6 passed | 0.696 | — |
| `__tests__/event-form.integration.test.tsx` | integration | 11 | 11 passed | 0.801 | — |
| `__tests__/event-map.integration.test.tsx` | integration | 4 | 4 passed | 0.289 | — |
| `__tests__/event-page.integration.test.tsx` | integration | 5 | 5 passed | 0.319 | — |
| `__tests__/event-refusals.integration.test.tsx` | integration | 4 | 4 passed | 0.687 | — |
| `__tests__/events.integration.test.tsx` | integration | 12 | 12 passed | 0.779 | — |
| `__tests__/health-answer.unit.test.ts` | unit | 7 | 7 passed | 0.019 | 0.015 |
| `__tests__/judgement-panel.integration.test.tsx` | integration | 19 | 19 passed | 1.048 | — |
| `__tests__/main-server.unit.test.ts` | unit | 21 | 21 passed | 0.038 | 0.020 |
| `__tests__/new-event.integration.test.tsx` | integration | 3 | 3 passed | 0.712 | — |
| `__tests__/places.integration.test.tsx` | integration | 8 | 8 passed | 0.535 | — |
| `__tests__/same-event-queue.integration.test.tsx` | integration | 10 | 10 passed | 0.671 | — |
| `__tests__/session.integration.test.tsx` | integration | 4 | 4 passed | 0.232 | — |
| `__tests__/settings.integration.test.tsx` | integration | 8 | 8 passed | 1.114 | — |
| `__tests__/sign-in.integration.test.tsx` | integration | 8 | 8 passed | 0.512 | — |
| `__tests__/site-path.unit.test.ts` | unit | 38 | 38 passed | 0.003 | 0.002 |
| `__tests__/site/health.integration.test.ts` | integration | 2 | 2 passed | 0.039 | — |
| `__tests__/site/session.integration.test.ts` | integration | 4 | 4 passed | 0.117 | — |
| `__tests__/users.integration.test.tsx` | integration | 12 | 12 passed | 0.888 | — |

### 5.6 mobile

`pnpm test:cov`: 4806 tests in 446 files, of which 1 failed (section 6.2).

| File | Level | Tests | Result | Time (s) | Unit-only (s) |
|---|---|---:|---|---:|---:|
| `__tests__/android-stack.integration.test.tsx` | integration | 3 | 3 passed | 31.706 | — |
| `__tests__/answer-ask-while-waiting.integration.test.tsx` | integration | 5 | 5 passed | 83.269 | — |
| `__tests__/answer-band-a6.integration.test.tsx` | integration | 3 | 3 passed | 44.350 | — |
| `__tests__/answer-band-let-go.integration.test.tsx` | integration | 9 | 9 passed | 143.479 | — |
| `__tests__/answer-band-move.integration.test.tsx` | integration | 8 | 8 passed | 101.790 | — |
| `__tests__/answer-camera-kept.integration.test.tsx` | integration | 3 | 3 passed | 33.119 | — |
| `__tests__/answer-conversation-kept.integration.test.tsx` | integration | 10 | 10 passed | 171.646 | — |
| `__tests__/answer-correct-band.integration.test.tsx` | integration | 9 | 9 passed | 120.417 | — |
| `__tests__/answer-correct-list.integration.test.tsx` | integration | 3 | 3 passed | 31.123 | — |
| `__tests__/answer-correct-origin.integration.test.tsx` | integration | 2 | 2 passed | 49.993 | — |
| `__tests__/answer-correct-people.integration.test.tsx` | integration | 6 | 6 passed | 79.712 | — |
| `__tests__/answer-correct-waiting.integration.test.tsx` | integration | 5 | 5 passed | 77.408 | — |
| `__tests__/answer-correct-words.integration.test.tsx` | integration | 5 | 5 passed | 72.862 | — |
| `__tests__/answer-earlier-and-headline.integration.test.tsx` | integration | 9 | 9 passed | 128.303 | — |
| `__tests__/answer-events.integration.test.tsx` | integration | 7 | 7 passed | 107.718 | — |
| `__tests__/answer-examples.integration.test.tsx` | integration | 4 | 4 passed | 31.188 | — |
| `__tests__/answer-failure-and-waiting.integration.test.tsx` | integration | 12 | 12 passed | 135.482 | — |
| `__tests__/answer-follow-ups.integration.test.tsx` | integration | 2 | 2 passed | 32.619 | — |
| `__tests__/answer-frame-cards.integration.test.tsx` | integration | 8 | 8 passed | 108.783 | — |
| `__tests__/answer-frame-closed-proposal.integration.test.tsx` | integration | 8 | 8 passed | 101.371 | — |
| `__tests__/answer-frame-event-cards.integration.test.tsx` | integration | 5 | 5 passed | 62.444 | — |
| `__tests__/answer-frame-giving-way.integration.test.tsx` | integration | 4 | 4 passed | 58.013 | — |
| `__tests__/answer-frame-library-band-kept.integration.test.tsx` | integration | 3 | 3 passed | 27.621 | — |
| `__tests__/answer-frame-library-book-across-start.integration.test.tsx` | integration | 1 | 1 passed | 20.173 | — |
| `__tests__/answer-frame-library-book.integration.test.tsx` | integration | 14 | 14 passed | 109.403 | — |
| `__tests__/answer-frame-library-bookings.integration.test.tsx` | integration | 9 | 9 passed | 78.372 | — |
| `__tests__/answer-frame-library-finished.integration.test.tsx` | integration | 6 | 6 passed | 50.100 | — |
| `__tests__/answer-frame-library-login-closed.integration.test.tsx` | integration | 5 | 5 passed | 51.396 | — |
| `__tests__/answer-frame-library-login-reopened.integration.test.tsx` | integration | 1 | 1 passed | 9.996 | — |
| `__tests__/answer-frame-library-login.integration.test.tsx` | integration | 3 | 3 passed | 24.724 | — |
| `__tests__/answer-frame-library-room-chip.integration.test.tsx` | integration | 9 | 9 passed | 71.299 | — |
| `__tests__/answer-frame-library-room-companions.integration.test.tsx` | integration | 4 | 4 passed | 33.067 | — |
| `__tests__/answer-frame-library-room-reports.integration.test.tsx` | integration | 2 | 2 passed | 20.819 | — |
| `__tests__/answer-frame-library-room-requests.integration.test.tsx` | integration | 6 | 6 passed | 66.433 | — |
| `__tests__/answer-frame-library-room-window.integration.test.tsx` | integration | 2 | 2 passed | 20.656 | — |
| `__tests__/answer-frame-library-rooms-seats.integration.test.tsx` | integration | 9 | 9 passed | 68.123 | — |
| `__tests__/answer-frame-library-seat-numbers.integration.test.tsx` | integration | 4 | 4 passed | 29.938 | — |
| `__tests__/answer-frame-library-seat-picker.integration.test.tsx` | integration | 3 | 3 passed | 23.616 | — |
| `__tests__/answer-frame-library-seat-stay.integration.test.tsx` | integration | 4 | 4 passed | 42.865 | — |
| `__tests__/answer-frame-library-seat-unread.integration.test.tsx` | integration | 5 | 5 passed | 37.105 | — |
| `__tests__/answer-frame-library-slot-band.integration.test.tsx` | integration | 2 | 2 passed | 25.765 | — |
| `__tests__/answer-frame-library.integration.test.tsx` | integration | 2 | 2 passed | 39.084 | — |
| `__tests__/answer-frame-map-buttons.integration.test.tsx` | integration | 5 | 5 passed | 53.616 | — |
| `__tests__/answer-frame-markdown.integration.test.tsx` | integration | 3 | 3 passed | 40.676 | — |
| `__tests__/answer-frame-proposal-card.integration.test.tsx` | integration | 9 | 9 passed | 110.963 | — |
| `__tests__/answer-frame-proposal-edit.integration.test.tsx` | integration | 6 | 6 passed | 76.174 | — |
| `__tests__/answer-frame-quest-cards.integration.test.tsx` | integration | 7 | 7 passed | 76.655 | — |
| `__tests__/answer-frame-restaurant-card.integration.test.tsx` | integration | 7 | 7 passed | 75.738 | — |
| `__tests__/answer-frame-travel-box.integration.test.tsx` | integration | 10 | 10 passed | 76.788 | — |
| `__tests__/answer-frame-tutorial.integration.test.tsx` | integration | 2 | 2 passed | 36.085 | — |
| `__tests__/answer-frame.integration.test.tsx` | integration | 16 | 16 passed | 137.605 | — |
| `__tests__/answer-friend-chosen.integration.test.tsx` | integration | 8 | 8 passed | 121.278 | — |
| `__tests__/answer-friend-faces.integration.test.tsx` | integration | 6 | 6 passed | 95.968 | — |
| `__tests__/answer-friend-profile.integration.test.tsx` | integration | 8 | 8 passed | 90.892 | — |
| `__tests__/answer-here-alone.integration.test.tsx` | integration | 6 | 6 passed | 89.016 | — |
| `__tests__/answer-how-about.integration.test.tsx` | integration | 9 | 9 passed | 133.079 | — |
| `__tests__/answer-invite-after.integration.test.tsx` | integration | 8 | 8 passed | 134.967 | — |
| `__tests__/answer-invite.integration.test.tsx` | integration | 8 | 8 passed | 119.107 | — |
| `__tests__/answer-lookup-replies.integration.test.tsx` | integration | 2 | 2 passed | 46.007 | — |
| `__tests__/answer-lookup-server.integration.test.tsx` | integration | 4 | 4 passed | 37.992 | — |
| `__tests__/answer-lookup.integration.test.tsx` | integration | 11 | 11 passed | 131.836 | — |
| `__tests__/answer-made-quest-card.integration.test.tsx` | integration | 11 | 11 passed | 98.693 | — |
| `__tests__/answer-made-quest-flag.integration.test.tsx` | integration | 8 | 8 passed | 78.453 | — |
| `__tests__/answer-made-quest-line.integration.test.tsx` | integration | 4 | 4 passed | 41.104 | — |
| `__tests__/answer-map-closing.unit.test.tsx` | unit | 4 | 4 passed | 0.638 | 0.396 |
| `__tests__/answer-map-hook.unit.test.tsx` | unit | 13 | 13 passed | 1.839 | 0.913 |
| `__tests__/answer-map-level.integration.test.tsx` | integration | 2 | 2 passed | 1.920 | — |
| `__tests__/answer-map-mock.integration.test.tsx` | integration | 3 | 3 passed | 52.916 | — |
| `__tests__/answer-map.integration.test.tsx` | integration | 13 | 13 passed | 138.555 | — |
| `__tests__/answer-meet-chips.integration.test.tsx` | integration | 6 | 6 passed | 93.271 | — |
| `__tests__/answer-meet-lookup.integration.test.tsx` | integration | 4 | 4 passed | 45.546 | — |
| `__tests__/answer-meet.integration.test.tsx` | integration | 9 | 9 passed | 106.826 | — |
| `__tests__/answer-missing-inputs.integration.test.tsx` | integration | 7 | 7 passed | 62.790 | — |
| `__tests__/answer-new-party.integration.test.tsx` | integration | 6 | 6 passed | 91.213 | — |
| `__tests__/answer-offered-words.integration.test.tsx` | integration | 3 | 3 passed | 46.051 | — |
| `__tests__/answer-padding.unit.test.ts` | unit | 5 | 5 passed | 0.482 | 0.291 |
| `__tests__/answer-parties.integration.test.tsx` | integration | 6 | 6 passed | 82.322 | — |
| `__tests__/answer-plan-card.integration.test.tsx` | integration | 18 | 18 passed | 189.215 | — |
| `__tests__/answer-plan-retry.integration.test.tsx` | integration | 4 | 4 passed | 59.922 | — |
| `__tests__/answer-raise.integration.test.tsx` | integration | 8 | 8 passed | 64.764 | — |
| `__tests__/answer-refusal-over-shown.integration.test.tsx` | integration | 5 | 5 passed | 64.218 | — |
| `__tests__/answer-refusal.integration.test.tsx` | integration | 7 | 7 passed | 96.206 | — |
| `__tests__/answer-study-area.integration.test.tsx` | integration | 8 | 8 passed | 100.560 | — |
| `__tests__/answer-taken-alone.integration.test.tsx` | integration | 11 | 11 passed | 190.253 | — |
| `__tests__/answer-unmet-plans.integration.test.tsx` | integration | 9 | 9 passed | 94.781 | — |
| `__tests__/answer-unseen-and-undo.integration.test.tsx` | integration | 5 | 5 passed | 68.058 | — |
| `__tests__/answer-walks.integration.test.tsx` | integration | 7 | 7 passed | 72.637 | — |
| `__tests__/api/answers-events.unit.test.ts` | unit | 9 | 9 passed | 0.184 | 0.151 |
| `__tests__/api/answers-fixed-place.unit.test.ts` | unit | 9 | 9 passed | 0.178 | 0.142 |
| `__tests__/api/answers-interests.unit.test.ts` | unit | 35 | 35 passed | 0.204 | 0.130 |
| `__tests__/api/answers-invitation-card.unit.test.ts` | unit | 71 | 71 passed | 0.363 | 0.113 |
| `__tests__/api/answers-late.unit.test.ts` | unit | 4 | 4 passed | 0.132 | 0.134 |
| `__tests__/api/answers-meet.unit.test.ts` | unit | 9 | 9 passed | 0.416 | 0.144 |
| `__tests__/api/answers-new-quest.unit.test.ts` | unit | 12 | 12 passed | 0.199 | 0.138 |
| `__tests__/api/answers-notifications.unit.test.ts` | unit | 24 | 24 passed | 0.064 | 0.052 |
| `__tests__/api/answers-parties-and-places.unit.test.ts` | unit | 157 | 157 passed | 0.098 | 0.070 |
| `__tests__/api/answers-plan-quest.unit.test.ts` | unit | 14 | 14 passed | 0.169 | 0.126 |
| `__tests__/api/answers-plan.unit.test.ts` | unit | 260 | 260 passed | 0.243 | 0.194 |
| `__tests__/api/answers-quests.unit.test.ts` | unit | 131 | 131 passed | 0.056 | 0.077 |
| `__tests__/api/answers-recruiting.unit.test.ts` | unit | 9 | 9 passed | 0.245 | 0.126 |
| `__tests__/api/answers-users.unit.test.ts` | unit | 164 | 164 passed | 0.075 | 0.075 |
| `__tests__/api/client.integration.test.ts` | integration | 15 | 15 passed | 0.215 | — |
| `__tests__/api/day-lookup.unit.test.ts` | unit | 7 | 7 passed | 0.162 | 0.141 |
| `__tests__/api/errors.unit.test.ts` | unit | 2 | 2 passed | 0.050 | 0.046 |
| `__tests__/api/http-renewal.unit.test.ts` | unit | 8 | 8 passed | 0.186 | 0.091 |
| `__tests__/api/http-timeout.unit.test.ts` | unit | 1 | 1 passed | 0.096 | 0.076 |
| `__tests__/api/meal-answers.unit.test.ts` | unit | 4 | 4 passed | 0.153 | 0.147 |
| `__tests__/api/missing-input-replies.integration.test.ts` | integration | 6 | 6 passed | 0.415 | — |
| `__tests__/api/missing-inputs.unit.test.ts` | unit | 12 | 12 passed | 0.595 | 0.150 |
| `__tests__/api/mock-assistant.integration.test.ts` | integration | 28 | 28 passed | 0.258 | — |
| `__tests__/api/mock-interests.integration.test.ts` | integration | 6 | 6 passed | 0.369 | — |
| `__tests__/api/mock-invitation-card.integration.test.ts` | integration | 2 | 2 passed | 0.265 | — |
| `__tests__/api/mock-late.integration.test.ts` | integration | 1 | 1 passed | 0.349 | — |
| `__tests__/api/mock-me.integration.test.ts` | integration | 6 | 6 passed | 0.490 | — |
| `__tests__/api/mock-plan-quest-alone.integration.test.ts` | integration | 2 | 2 passed | 0.343 | — |
| `__tests__/api/mock-plan-quest.integration.test.ts` | integration | 4 | 4 passed | 0.308 | — |
| `__tests__/api/mock-private-zones.integration.test.ts` | integration | 10 | 10 passed | 0.266 | — |
| `__tests__/api/mock-recalculation-meet.unit.test.ts` | unit | 4 | 4 passed | 0.186 | 0.189 |
| `__tests__/api/mock-recalculation.unit.test.ts` | unit | 12 | 12 passed | 0.158 | 0.196 |
| `__tests__/api/mock-row-four.unit.test.ts` | unit | 5 | 5 passed | 0.263 | 0.151 |
| `__tests__/api/private-zone-outline.unit.test.ts` | unit | 8 | 8 passed | 0.067 | 0.047 |
| `__tests__/api/quest-parts.integration.test.ts` | integration | 12 | 12 passed | 0.236 | — |
| `__tests__/api/refusal-replies.integration.test.ts` | integration | 20 | 20 passed | 0.328 | — |
| `__tests__/api/refusals.unit.test.ts` | unit | 31 | 31 passed | 0.211 | 0.144 |
| `__tests__/api/reply-offers.integration.test.ts` | integration | 4 | 4 passed | 0.321 | — |
| `__tests__/api/room-parts.integration.test.ts` | integration | 2 | 2 passed | 0.302 | — |
| `__tests__/api/server-assistant.integration.test.ts` | integration | 12 | 12 passed | 0.323 | — |
| `__tests__/api/server-features.integration.test.ts` | integration | 14 | 14 passed | 0.293 | — |
| `__tests__/api/server-friends.integration.test.ts` | integration | 21 | 21 passed | 0.322 | — |
| `__tests__/api/server-invitation-card.integration.test.ts` | integration | 3 | 3 passed | 0.359 | — |
| `__tests__/api/server-late.integration.test.ts` | integration | 3 | 3 passed | 0.372 | — |
| `__tests__/api/server-me.integration.test.ts` | integration | 13 | 13 passed | 0.246 | — |
| `__tests__/api/server-plan-quest.integration.test.ts` | integration | 7 | 7 passed | 0.310 | — |
| `__tests__/api/server-session.integration.test.ts` | integration | 13 | 13 passed | 0.341 | — |
| `__tests__/api/server-tutorial.integration.test.ts` | integration | 19 | 19 passed | 0.335 | — |
| `__tests__/api/sign-in.integration.test.ts` | integration | 15 | 15 passed | 0.376 | — |
| `__tests__/api/study-lookups.unit.test.ts` | unit | 6 | 6 passed | 0.189 | 0.147 |
| `__tests__/api/tap-lookups.unit.test.ts` | unit | 26 | 26 passed | 0.231 | 0.136 |
| `__tests__/api/tutorial-guide-answers.unit.test.ts` | unit | 3 | 3 passed | 0.207 | 0.130 |
| `__tests__/api/tutorial-lookup.unit.test.ts` | unit | 1 | 1 passed | 0.176 | 0.139 |
| `__tests__/api/unmet-plan-replies.integration.test.ts` | integration | 6 | 6 passed | 0.484 | — |
| `__tests__/api/way-lookups.unit.test.ts` | unit | 15 | 15 passed | 0.171 | 0.151 |
| `__tests__/app-version.unit.test.ts` | unit | 30 | 30 passed | 0.113 | 0.054 |
| `__tests__/auth/google-sign-in.integration.test.ts` | integration | 23 | 23 passed | 0.267 | — |
| `__tests__/auth/google.unit.test.ts` | unit | 10 | 10 passed | 0.058 | 0.079 |
| `__tests__/auth/id-token.unit.test.ts` | unit | 18 | 18 passed | 0.083 | 0.078 |
| `__tests__/auth/server-sign-in.integration.test.ts` | integration | 13 | 13 passed | 0.336 | — |
| `__tests__/background-sharing.integration.test.ts` | integration | 16 | 16 passed | 0.340 | — |
| `__tests__/band-move.unit.test.ts` | unit | 30 | 30 passed | 0.221 | 0.133 |
| `__tests__/building-card-buttons.integration.test.tsx` | integration | 9 | 9 passed | 113.684 | — |
| `__tests__/building-card.integration.test.tsx` | integration | 6 | 6 passed | 42.434 | — |
| `__tests__/building-press.integration.test.tsx` | integration | 14 | 14 passed | 106.859 | — |
| `__tests__/catalogue.integration.test.tsx` | integration | 3 | 3 passed | 2.947 | — |
| `__tests__/chat-markdown.unit.test.ts` | unit | 10 | 10 passed | 0.406 | 0.150 |
| `__tests__/condition-chips.unit.test.tsx` | unit | 19 | 19 passed | 2.319 | 2.645 |
| `__tests__/consent.integration.test.tsx` | integration | 15 | 15 passed | 7.921 | — |
| `__tests__/design-system/app-bar.unit.test.tsx` | unit | 4 | 4 passed | 0.419 | 0.357 |
| `__tests__/design-system/avatar.unit.test.tsx` | unit | 3 | 3 passed | 0.095 | 0.087 |
| `__tests__/design-system/badge.unit.test.tsx` | unit | 1 | 1 passed | 0.964 | 0.090 |
| `__tests__/design-system/bottom-nav.unit.test.tsx` | unit | 6 | 6 passed | 0.508 | 0.404 |
| `__tests__/design-system/bottom-sheet.unit.test.tsx` | unit | 5 | 5 passed | 0.706 | 0.299 |
| `__tests__/design-system/button.unit.test.tsx` | unit | 3 | 3 passed | 0.288 | 0.289 |
| `__tests__/design-system/chat-input.unit.test.tsx` | unit | 4 | 4 passed | 0.483 | 0.419 |
| `__tests__/design-system/chip-row.unit.test.tsx` | unit | 3 | 3 passed | 0.298 | 0.261 |
| `__tests__/design-system/chip.unit.test.tsx` | unit | 4 | 4 passed | 0.529 | 0.515 |
| `__tests__/design-system/choice-grid-person.unit.test.tsx` | unit | 6 | 6 passed | 1.031 | 1.058 |
| `__tests__/design-system/choice-grid.unit.test.tsx` | unit | 17 | 17 passed | 0.933 | 0.333 |
| `__tests__/design-system/dialog.unit.test.tsx` | unit | 7 | 7 passed | 0.940 | 0.413 |
| `__tests__/design-system/event-card.unit.test.tsx` | unit | 2 | 2 passed | 0.125 | 0.127 |
| `__tests__/design-system/full-screen-panel.unit.test.tsx` | unit | 3 | 3 passed | 0.378 | 0.264 |
| `__tests__/design-system/icon.unit.test.tsx` | unit | 2 | 2 passed | 0.192 | 0.105 |
| `__tests__/design-system/list-row.unit.test.tsx` | unit | 3 | 3 passed | 0.260 | 0.237 |
| `__tests__/design-system/map-answer-box.unit.test.ts` | unit | 6 | 6 passed | 0.250 | 0.125 |
| `__tests__/design-system/map-answer-lookup.unit.test.tsx` | unit | 5 | 5 passed | 0.314 | 0.150 |
| `__tests__/design-system/map-answer.unit.test.tsx` | unit | 25 | 25 passed | 0.421 | 0.153 |
| `__tests__/design-system/map-person.unit.test.tsx` | unit | 17 | 17 passed | 0.188 | 0.297 |
| `__tests__/design-system/map-pin.unit.test.tsx` | unit | 5 | 5 passed | 0.135 | 0.115 |
| `__tests__/design-system/search-field.unit.test.tsx` | unit | 2 | 2 passed | 0.278 | 0.245 |
| `__tests__/design-system/segmented-tabs.unit.test.tsx` | unit | 3 | 3 passed | 0.224 | 0.216 |
| `__tests__/design-system/side-panel.unit.test.tsx` | unit | 3 | 3 passed | 0.316 | 0.264 |
| `__tests__/design-system/states.unit.test.tsx` | unit | 5 | 5 passed | 0.429 | 0.366 |
| `__tests__/design-system/switch.unit.test.tsx` | unit | 2 | 2 passed | 0.107 | 0.082 |
| `__tests__/design-system/text-field.unit.test.tsx` | unit | 3 | 3 passed | 0.134 | 0.115 |
| `__tests__/design-system/toast.unit.test.tsx` | unit | 11 | 11 passed | 0.211 | 0.165 |
| `__tests__/design-system/waiting-dots.unit.test.tsx` | unit | 3 | 3 passed | 0.133 | 0.113 |
| `__tests__/dining-layer.integration.test.tsx` | integration | 10 | 10 passed | 105.604 | — |
| `__tests__/empty-states-and-links.integration.test.tsx` | integration | 4 | 4 passed | 57.222 | — |
| `__tests__/event-favorites.integration.test.tsx` | integration | 7 | 7 passed | 82.741 | — |
| `__tests__/events-party-form.integration.test.tsx` | integration | 10 | 10 passed | 101.706 | — |
| `__tests__/events-recruiting.integration.test.tsx` | integration | 13 | 13 passed | 144.856 | — |
| `__tests__/events-tab.integration.test.tsx` | integration | 17 | 17 passed | 124.933 | — |
| `__tests__/features/answer-camera.unit.test.ts` | unit | 16 | 16 passed | 0.170 | 0.209 |
| `__tests__/features/answer-label-edges.unit.test.ts` | unit | 12 | 12 passed | 0.209 | 0.211 |
| `__tests__/features/answer-labels.unit.test.ts` | unit | 15 | 15 passed | 0.169 | 0.266 |
| `__tests__/features/answer-marks-boundaries.unit.test.ts` | unit | 23 | 23 passed | 0.663 | 0.223 |
| `__tests__/features/answer-marks-faces.unit.test.ts` | unit | 10 | 10 passed | 0.387 | 0.235 |
| `__tests__/features/answer-marks-invited.unit.test.ts` | unit | 7 | 7 passed | 0.189 | 0.223 |
| `__tests__/features/answer-marks-lookup.unit.test.ts` | unit | 17 | 17 passed | 0.240 | 0.228 |
| `__tests__/features/answer-marks-scene.unit.test.ts` | unit | 4 | 4 passed | 0.337 | 0.189 |
| `__tests__/features/answer-marks.unit.test.ts` | unit | 16 | 16 passed | 0.152 | 0.251 |
| `__tests__/features/answer-rooms.unit.test.ts` | unit | 5 | 5 passed | 0.288 | 0.171 |
| `__tests__/features/answer-walks.unit.test.ts` | unit | 7 | 7 passed | 0.046 | 0.050 |
| `__tests__/features/dining-adapter.unit.test.ts` | unit | 19 | 19 passed | 0.719 | 0.342 |
| `__tests__/features/event-date.unit.test.ts` | unit | 15 | 15 passed | 0.068 | 0.049 |
| `__tests__/features/event-merges.unit.test.ts` | unit | 11 | 11 passed | 0.040 | 0.051 |
| `__tests__/features/events-adapter.unit.test.ts` | unit | 45 | 45 passed | 0.039 | 0.054 |
| `__tests__/features/first-run-rules.unit.test.ts` | unit | 11 | 11 passed | 0.100 | 0.051 |
| `__tests__/features/follow-ups.unit.test.ts` | unit | 19 | 19 passed | 0.383 | 0.134 |
| `__tests__/features/friend-profile.unit.test.ts` | unit | 11 | 11 passed | 0.469 | 0.273 |
| `__tests__/features/friends-adapter.unit.test.ts` | unit | 28 | 28 passed | 0.615 | 0.350 |
| `__tests__/features/held-alone.unit.test.ts` | unit | 4 | 4 passed | 0.659 | 0.364 |
| `__tests__/features/how-about.unit.test.ts` | unit | 7 | 7 passed | 0.214 | 0.133 |
| `__tests__/features/interest-mark-cards.unit.test.ts` | unit | 19 | 19 passed | 0.550 | 0.371 |
| `__tests__/features/interest-marks.unit.test.ts` | unit | 13 | 13 passed | 0.414 | 0.303 |
| `__tests__/features/interests-adapter.unit.test.ts` | unit | 6 | 6 passed | 0.054 | 0.049 |
| `__tests__/features/invited-friends.unit.test.ts` | unit | 12 | 12 passed | 0.049 | 0.050 |
| `__tests__/features/kwanjeong-check.unit.test.ts` | unit | 21 | 21 passed | 0.048 | 0.058 |
| `__tests__/features/made-quests.unit.test.ts` | unit | 13 | 13 passed | 0.110 | 0.057 |
| `__tests__/features/main-controls-data.integration.test.tsx` | integration | 3 | 3 passed | 0.292 | — |
| `__tests__/features/map-adapter-people.unit.test.ts` | unit | 17 | 17 passed | 0.845 | 0.302 |
| `__tests__/features/map-adapter-places.unit.test.ts` | unit | 11 | 11 passed | 0.681 | 0.393 |
| `__tests__/features/map-event-pins.unit.test.ts` | unit | 4 | 4 passed | 0.068 | 0.046 |
| `__tests__/features/next-quest.unit.test.ts` | unit | 3 | 3 passed | 0.083 | 0.050 |
| `__tests__/features/notifications-adapter.unit.test.ts` | unit | 30 | 30 passed | 0.937 | 0.243 |
| `__tests__/features/notifications-interest.unit.test.ts` | unit | 2 | 2 passed | 0.308 | 0.254 |
| `__tests__/features/notifications-members.unit.test.ts` | unit | 3 | 3 passed | 0.287 | 0.222 |
| `__tests__/features/parties-adapter.unit.test.ts` | unit | 8 | 8 passed | 0.081 | 0.049 |
| `__tests__/features/party-finding.unit.test.ts` | unit | 6 | 6 passed | 0.148 | 0.056 |
| `__tests__/features/place-groups.unit.test.ts` | unit | 10 | 10 passed | 0.069 | 0.053 |
| `__tests__/features/plan-input-meet.unit.test.ts` | unit | 11 | 11 passed | 0.303 | 0.132 |
| `__tests__/features/plan-input-start.unit.test.ts` | unit | 4 | 4 passed | 0.168 | 0.138 |
| `__tests__/features/plan-input.unit.test.ts` | unit | 13 | 13 passed | 0.038 | 0.045 |
| `__tests__/features/plan-invitation-left.unit.test.tsx` | unit | 4 | 4 passed | 0.950 | 0.404 |
| `__tests__/features/plan-invitation-standings.unit.test.tsx` | unit | 5 | 5 passed | 0.817 | 0.370 |
| `__tests__/features/plan-invitation.unit.test.tsx` | unit | 12 | 12 passed | 0.943 | 0.830 |
| `__tests__/features/private-zone-lines.unit.test.ts` | unit | 5 | 5 passed | 0.402 | 0.161 |
| `__tests__/features/private-zone-thinning.unit.test.ts` | unit | 4 | 4 passed | 0.070 | 0.064 |
| `__tests__/features/quest-rows.unit.test.ts` | unit | 8 | 8 passed | 0.059 | 0.049 |
| `__tests__/features/relaxed-plan.unit.test.ts` | unit | 10 | 10 passed | 0.174 | 0.145 |
| `__tests__/features/room-adapter.unit.test.ts` | unit | 34 | 34 passed | 0.067 | 0.067 |
| `__tests__/features/row-four-inputs.unit.test.ts` | unit | 10 | 10 passed | 0.204 | 0.141 |
| `__tests__/features/screen-data-failure.integration.test.tsx` | integration | 9 | 9 passed | 0.387 | — |
| `__tests__/features/screen-data.integration.test.tsx` | integration | 10 | 10 passed | 0.326 | — |
| `__tests__/features/seen-of-me.unit.test.ts` | unit | 7 | 7 passed | 0.076 | 0.047 |
| `__tests__/features/short-name.unit.test.ts` | unit | 4 | 4 passed | 0.052 | 0.048 |
| `__tests__/features/shown-answer-ghost.unit.test.ts` | unit | 8 | 8 passed | 0.273 | 0.157 |
| `__tests__/features/shown-answer-move.unit.test.ts` | unit | 8 | 8 passed | 0.172 | 0.174 |
| `__tests__/features/shown-answer-recalculation.unit.test.ts` | unit | 11 | 11 passed | 0.369 | 0.154 |
| `__tests__/features/shown-answer-replies.unit.test.ts` | unit | 6 | 6 passed | 0.154 | 0.195 |
| `__tests__/features/shown-answer.unit.test.ts` | unit | 14 | 14 passed | 1.223 | 0.621 |
| `__tests__/features/shuttle-adapter.unit.test.ts` | unit | 23 | 23 passed | 0.342 | 0.322 |
| `__tests__/features/study-area.unit.test.ts` | unit | 12 | 12 passed | 0.230 | 0.217 |
| `__tests__/features/time-band.unit.test.ts` | unit | 37 | 37 passed | 0.040 | 0.052 |
| `__tests__/features/turn.unit.test.ts` | unit | 9 | 9 passed | 0.213 | 0.044 |
| `__tests__/features/tutorial-guide.unit.test.ts` | unit | 7 | 7 passed | 0.210 | 0.051 |
| `__tests__/features/tutorial-rules.unit.test.ts` | unit | 24 | 24 passed | 0.068 | 0.050 |
| `__tests__/features/walking-route.integration.test.tsx` | integration | 7 | 7 passed | 0.331 | — |
| `__tests__/friend-card-from-list.integration.test.tsx` | integration | 9 | 9 passed | 81.982 | — |
| `__tests__/friend-card-tap-mock.integration.test.tsx` | integration | 1 | 1 passed | 10.372 | — |
| `__tests__/friend-card-tap.integration.test.tsx` | integration | 2 | 2 passed | 21.044 | — |
| `__tests__/friend-choices.unit.test.tsx` | unit | 17 | 17 passed | 0.988 | 0.769 |
| `__tests__/friend-panel-card.integration.test.tsx` | integration | 3 | 3 passed | 33.175 | — |
| `__tests__/friend-panel.integration.test.tsx` | integration | 11 | 11 passed | 71.920 | — |
| `__tests__/friend-profile.integration.test.tsx` | integration | 3 | 3 passed | 34.961 | — |
| `__tests__/friend-requests.integration.test.tsx` | integration | 5 | 5 passed | 49.859 | — |
| `__tests__/friend-seen-card-party.integration.test.tsx` | integration | 4 | 4 passed | 34.144 | — |
| `__tests__/friend-seen-card.integration.test.tsx` | integration | 16 | 16 passed | 150.872 | — |
| `__tests__/friends-add.integration.test.tsx` | integration | 13 | 13 passed | 81.266 | — |
| `__tests__/friends-list.integration.test.tsx` | integration | 7 | 7 passed | 46.352 | — |
| `__tests__/friends-server.integration.test.tsx` | integration | 19 | 19 passed | 119.823 | — |
| `__tests__/guide-camera-back.unit.test.tsx` | unit | 2 | 2 passed | 0.602 | 0.379 |
| `__tests__/guide-gives-way.unit.test.tsx` | unit | 2 | 2 passed | 0.089 | 0.067 |
| `__tests__/guide-map-limits.unit.test.tsx` | unit | 2 | 2 passed | 2.973 | 2.909 |
| `__tests__/hooks/use-reveal-focused.unit.test.tsx` | unit | 5 | 5 passed | 0.066 | 0.091 |
| `__tests__/interest-marks.integration.test.tsx` | integration | 7 | 7 passed | 46.125 | — |
| `__tests__/invitation-card-answers.integration.test.tsx` | integration | 8 | 8 passed | 106.375 | — |
| `__tests__/invitation-card-ended.integration.test.tsx` | integration | 4 | 4 passed | 71.804 | — |
| `__tests__/invitation-card.integration.test.tsx` | integration | 12 | 12 passed | 129.113 | — |
| `__tests__/invitation-cards-known.unit.test.tsx` | unit | 1 | 1 passed | 0.742 | 0.488 |
| `__tests__/invite-link-cold-start.integration.test.tsx` | integration | 8 | 8 passed | 35.823 | — |
| `__tests__/layers.integration.test.tsx` | integration | 13 | 13 passed | 91.841 | — |
| `__tests__/library-call-script.unit.test.ts` | unit | 14 | 14 passed | 0.160 | 0.135 |
| `__tests__/library-cards.unit.test.ts` | unit | 16 | 16 passed | 0.075 | 0.055 |
| `__tests__/library-client.integration.test.ts` | integration | 17 | 17 passed | 0.076 | — |
| `__tests__/library-hidden-transport.unit.test.ts` | unit | 18 | 18 passed | 0.055 | 0.063 |
| `__tests__/library-login-check.unit.test.ts` | unit | 4 | 4 passed | 0.096 | 0.055 |
| `__tests__/library-room-companions.unit.test.ts` | unit | 12 | 12 passed | 0.080 | 0.054 |
| `__tests__/library-room-window.unit.test.ts` | unit | 19 | 19 passed | 0.084 | 0.052 |
| `__tests__/library-seat-rooms.unit.test.ts` | unit | 26 | 26 passed | 0.103 | 0.057 |
| `__tests__/library-session.integration.test.tsx` | integration | 7 | 7 passed | 0.511 | — |
| `__tests__/library-sign-out.integration.test.tsx` | integration | 11 | 11 passed | 0.303 | — |
| `__tests__/library-slot-band.unit.test.ts` | unit | 12 | 12 passed | 0.042 | 0.055 |
| `__tests__/live.integration.test.tsx` | integration | 19 | 19 passed | 98.464 | — |
| `__tests__/live/connection.unit.test.ts` | unit | 7 | 7 passed | 0.151 | 0.054 |
| `__tests__/live/invitation-answers.unit.test.ts` | unit | 8 | 8 passed | 0.056 | 0.047 |
| `__tests__/live/late-reports.unit.test.ts` | unit | 9 | 9 passed | 0.061 | 0.052 |
| `__tests__/loading.integration.test.tsx` | integration | 9 | 9 passed | 10.486 | — |
| `__tests__/location-off-question.integration.test.tsx` | integration | 10 | 10 passed | 104.910 | — |
| `__tests__/location-sharing-levels.integration.test.tsx` | integration | 2 | 2 passed | 28.541 | — |
| `__tests__/location-sharing-screen.integration.test.tsx` | integration | 6 | 6 passed | 60.351 | — |
| `__tests__/lookup-map-hook.unit.test.tsx` | unit | 6 | 6 passed | 0.745 | 0.577 |
| `__tests__/main-card.integration.test.tsx` | integration | 15 | 15 passed | 114.481 | — |
| `__tests__/main-chat.integration.test.tsx` | integration | 4 | 4 passed | 58.496 | — |
| `__tests__/main-controls.integration.test.tsx` | integration | 0 | **the file failed** | 0.000 | — |
| `__tests__/main-credit.integration.test.tsx` | integration | 2 | 2 passed | 24.291 | — |
| `__tests__/main-event-point.integration.test.tsx` | integration | 4 | 4 passed | 36.180 | — |
| `__tests__/main-first-run-answers.integration.test.tsx` | integration | 6 | 6 passed | 77.878 | — |
| `__tests__/main-first-run.integration.test.tsx` | integration | 8 | 8 passed | 75.516 | — |
| `__tests__/main-friend-levels.integration.test.tsx` | integration | 5 | 5 passed | 36.669 | — |
| `__tests__/main-keyboard-down.integration.test.tsx` | integration | 15 | 15 passed | 124.552 | — |
| `__tests__/main-layout.unit.test.ts` | unit | 28 | 28 passed | 0.362 | 0.176 |
| `__tests__/main-lists.integration.test.tsx` | integration | 17 | 17 passed | 90.702 | — |
| `__tests__/main-location.integration.test.tsx` | integration | 10 | 10 passed | 60.370 | — |
| `__tests__/main-looks.integration.test.tsx` | integration | 1 | 1 passed | 1.552 | — |
| `__tests__/main-map-moves.unit.test.tsx` | unit | 10 | 10 passed | 0.516 | 0.200 |
| `__tests__/main-markers.integration.test.tsx` | integration | 10 | 10 passed | 60.526 | — |
| `__tests__/main-place-group.integration.test.tsx` | integration | 5 | 5 passed | 67.523 | — |
| `__tests__/main-position.integration.test.tsx` | integration | 9 | 9 passed | 46.423 | — |
| `__tests__/main-room-consent.integration.test.tsx` | integration | 3 | 3 passed | 22.782 | — |
| `__tests__/main-room.integration.test.tsx` | integration | 16 | 16 passed | 94.740 | — |
| `__tests__/main-route-clear.integration.test.tsx` | integration | 7 | 7 passed | 47.974 | — |
| `__tests__/main-route.integration.test.tsx` | integration | 14 | 14 passed | 96.835 | — |
| `__tests__/main-selection.unit.test.tsx` | unit | 8 | 8 passed | 0.459 | 0.309 |
| `__tests__/main-walk.integration.test.tsx` | integration | 5 | 5 passed | 24.547 | — |
| `__tests__/main.integration.test.tsx` | integration | 10 | 10 passed | 39.486 | — |
| `__tests__/map-ageing.integration.test.tsx` | integration | 3 | 3 passed | 27.908 | — |
| `__tests__/map-answer-look.unit.test.tsx` | unit | 4 | 4 passed | 0.589 | 0.329 |
| `__tests__/map-camera-area.integration.test.tsx` | integration | 4 | 4 passed | 2.044 | — |
| `__tests__/map-camera.unit.test.tsx` | unit | 14 | 14 passed | 0.612 | 0.452 |
| `__tests__/map-check.integration.test.tsx` | integration | 6 | 6 passed | 2.334 | — |
| `__tests__/map-glide.unit.test.tsx` | unit | 5 | 5 passed | 0.497 | 0.258 |
| `__tests__/map-native-scale.unit.test.tsx` | unit | 10 | 10 passed | 0.267 | 0.390 |
| `__tests__/map-native-view.unit.test.tsx` | unit | 10 | 10 passed | 0.541 | 0.237 |
| `__tests__/map-native.unit.test.tsx` | unit | 2 | 2 passed | 0.189 | 0.177 |
| `__tests__/map-point.unit.test.ts` | unit | 4 | 4 passed | 0.080 | 0.058 |
| `__tests__/map-sources.integration.test.tsx` | integration | 5 | 5 passed | 40.439 | — |
| `__tests__/map-tap.unit.test.ts` | unit | 11 | 11 passed | 0.062 | 0.077 |
| `__tests__/map.unit.test.tsx` | unit | 13 | 13 passed | 1.236 | 0.914 |
| `__tests__/marker-images-answer.unit.test.tsx` | unit | 3 | 3 passed | 0.239 | 0.162 |
| `__tests__/marker-images.unit.test.tsx` | unit | 4 | 4 passed | 0.257 | 0.242 |
| `__tests__/marker-looks-answer.unit.test.ts` | unit | 12 | 12 passed | 0.218 | 0.129 |
| `__tests__/marker-looks.unit.test.tsx` | unit | 8 | 8 passed | 0.184 | 0.182 |
| `__tests__/master-off-line.integration.test.tsx` | integration | 3 | 3 passed | 42.521 | — |
| `__tests__/master-switch.integration.test.tsx` | integration | 7 | 7 passed | 55.729 | — |
| `__tests__/me-interests.integration.test.tsx` | integration | 8 | 8 passed | 75.639 | — |
| `__tests__/me-version-line.unit.test.ts` | unit | 5 | 5 passed | 0.073 | 0.062 |
| `__tests__/me-versions.integration.test.tsx` | integration | 11 | 11 passed | 101.812 | — |
| `__tests__/me-week-card.integration.test.tsx` | integration | 3 | 3 passed | 33.752 | — |
| `__tests__/me.integration.test.tsx` | integration | 20 | 20 passed | 160.651 | — |
| `__tests__/menu-lift.unit.test.ts` | unit | 4 | 4 passed | 0.165 | 0.144 |
| `__tests__/menus-screen.integration.test.tsx` | integration | 17 | 17 passed | 134.448 | — |
| `__tests__/my-own-dot-card.integration.test.tsx` | integration | 6 | 6 passed | 52.039 | — |
| `__tests__/my-own-dot.integration.test.tsx` | integration | 13 | 13 passed | 89.022 | — |
| `__tests__/native-intent.unit.test.ts` | unit | 7 | 7 passed | 0.108 | 0.051 |
| `__tests__/native-ocr.unit.test.ts` | unit | 3 | 3 passed | 0.090 | 0.048 |
| `__tests__/notifications-kept.integration.test.tsx` | integration | 5 | 5 passed | 50.542 | — |
| `__tests__/notifications-party-on.integration.test.tsx` | integration | 6 | 6 passed | 79.798 | — |
| `__tests__/notifications.integration.test.tsx` | integration | 11 | 11 passed | 131.633 | — |
| `__tests__/onboarding-fields.integration.test.tsx` | integration | 4 | 4 passed | 15.948 | — |
| `__tests__/onboarding-interests.integration.test.tsx` | integration | 9 | 9 passed | 19.231 | — |
| `__tests__/onboarding-rules.integration.test.tsx` | integration | 9 | 9 passed | 0.954 | — |
| `__tests__/onboarding.integration.test.tsx` | integration | 9 | 9 passed | 8.870 | — |
| `__tests__/party-boards.integration.test.tsx` | integration | 11 | 11 passed | 107.895 | — |
| `__tests__/party-find-mock.integration.test.tsx` | integration | 15 | 15 passed | 124.679 | — |
| `__tests__/party-find.integration.test.tsx` | integration | 20 | 20 passed | 166.654 | — |
| `__tests__/party-form-edit.integration.test.tsx` | integration | 8 | 8 passed | 92.710 | — |
| `__tests__/party-form-parts.integration.test.tsx` | integration | 8 | 8 passed | 83.947 | — |
| `__tests__/party-form.integration.test.tsx` | integration | 14 | 14 passed | 138.894 | — |
| `__tests__/party-gone.integration.test.tsx` | integration | 10 | 10 passed | 103.172 | — |
| `__tests__/party-invites.integration.test.tsx` | integration | 8 | 8 passed | 67.844 | — |
| `__tests__/party-mine-activation.integration.test.tsx` | integration | 4 | 4 passed | 31.333 | — |
| `__tests__/party-mine-mock.integration.test.tsx` | integration | 2 | 2 passed | 26.321 | — |
| `__tests__/party-mine.integration.test.tsx` | integration | 14 | 14 passed | 118.849 | — |
| `__tests__/party-removed.integration.test.tsx` | integration | 4 | 4 passed | 47.836 | — |
| `__tests__/party-sent-requests.integration.test.tsx` | integration | 7 | 7 passed | 75.635 | — |
| `__tests__/plan-levels-question.integration.test.tsx` | integration | 5 | 5 passed | 26.133 | — |
| `__tests__/position-sending.integration.test.tsx` | integration | 12 | 12 passed | 143.300 | — |
| `__tests__/private-party.integration.test.tsx` | integration | 6 | 6 passed | 49.274 | — |
| `__tests__/private-zone-projection.unit.test.ts` | unit | 8 | 8 passed | 0.076 | 0.048 |
| `__tests__/private-zones-drawing.integration.test.tsx` | integration | 8 | 8 passed | 48.934 | — |
| `__tests__/private-zones-list.integration.test.tsx` | integration | 5 | 5 passed | 31.120 | — |
| `__tests__/profile-edit-library.integration.test.tsx` | integration | 7 | 7 passed | 64.089 | — |
| `__tests__/profile-edit.integration.test.tsx` | integration | 4 | 4 passed | 31.951 | — |
| `__tests__/push/ask-for-push-plans.integration.test.tsx` | integration | 5 | 5 passed | 61.007 | — |
| `__tests__/push/ask-for-push-unavailable.integration.test.tsx` | integration | 3 | 3 passed | 50.863 | — |
| `__tests__/push/ask-for-push.integration.test.tsx` | integration | 17 | 17 passed | 223.267 | — |
| `__tests__/push/card-address.unit.test.ts` | unit | 23 | 23 passed | 0.058 | 0.046 |
| `__tests__/push/device.unit.test.ts` | unit | 18 | 18 passed | 0.046 | 0.082 |
| `__tests__/push/notification-links.integration.test.tsx` | integration | 14 | 14 passed | 110.867 | — |
| `__tests__/push/push-registration.integration.test.tsx` | integration | 15 | 15 passed | 99.691 | — |
| `__tests__/push/push-unregister-owed.integration.test.tsx` | integration | 7 | 7 passed | 81.153 | — |
| `__tests__/quest-groups.integration.test.tsx` | integration | 1 | 1 passed | 9.767 | — |
| `__tests__/quest-steps.unit.test.tsx` | unit | 4 | 4 passed | 0.229 | 0.153 |
| `__tests__/quests-screen.integration.test.tsx` | integration | 9 | 9 passed | 70.232 | — |
| `__tests__/received-invitation-card.unit.test.tsx` | unit | 18 | 18 passed | 0.951 | 0.864 |
| `__tests__/refusal-reply.unit.test.tsx` | unit | 17 | 17 passed | 0.804 | 0.378 |
| `__tests__/room-activation.integration.test.tsx` | integration | 11 | 11 passed | 112.739 | — |
| `__tests__/room-done.integration.test.tsx` | integration | 2 | 2 passed | 23.062 | — |
| `__tests__/room-joining.integration.test.tsx` | integration | 11 | 11 passed | 120.503 | — |
| `__tests__/room-keyboard.integration.test.tsx` | integration | 1 | **1 failed** | 15.979 | — |
| `__tests__/room-member-requests.integration.test.tsx` | integration | 5 | 5 passed | 37.470 | — |
| `__tests__/room-people.integration.test.tsx` | integration | 17 | 17 passed | 143.013 | — |
| `__tests__/room-plan.integration.test.tsx` | integration | 13 | 13 passed | 111.832 | — |
| `__tests__/room-typed-place.integration.test.tsx` | integration | 12 | 12 passed | 119.121 | — |
| `__tests__/room-walking.integration.test.tsx` | integration | 10 | 10 passed | 110.108 | — |
| `__tests__/room-wireframe.integration.test.tsx` | integration | 16 | 16 passed | 123.691 | — |
| `__tests__/server-app.integration.test.tsx` | integration | 8 | 8 passed | 33.790 | — |
| `__tests__/shell.integration.test.tsx` | integration | 18 | 18 passed | 95.641 | — |
| `__tests__/shuttle-layer.integration.test.tsx` | integration | 18 | 18 passed | 238.240 | — |
| `__tests__/shuttle-vehicles.integration.test.tsx` | integration | 9 | 9 passed | 117.675 | — |
| `__tests__/sign-in.integration.test.tsx` | integration | 17 | 17 passed | 3.733 | — |
| `__tests__/storage/kept-answer-switch.integration.test.ts` | integration | 2 | 2 passed | 0.054 | — |
| `__tests__/storage/kept-ids.integration.test.ts` | integration | 3 | 3 passed | 0.065 | — |
| `__tests__/study-layer.integration.test.tsx` | integration | 0 | **the file failed** | 0.000 | — |
| `__tests__/swipe.integration.test.tsx` | integration | 20 | 20 passed | 177.678 | — |
| `__tests__/tab-tour.integration.test.tsx` | integration | 7 | 7 passed | 65.055 | — |
| `__tests__/taken-alone-counts.integration.test.tsx` | integration | 7 | 7 passed | 53.872 | — |
| `__tests__/time-band.unit.test.tsx` | unit | 18 | 18 passed | 0.661 | 0.362 |
| `__tests__/timetable-import-pipeline.integration.test.tsx` | integration | 1 | 1 passed | 14.607 | — |
| `__tests__/timetable-import-plan.unit.test.ts` | unit | 3 | 3 passed | 13.910 | 3.866 |
| `__tests__/timetable-import.integration.test.tsx` | integration | 14 | 14 passed | 131.835 | — |
| `__tests__/timetable-ocr-cases.unit.test.ts` | unit | 17 | 17 passed | 2.086 | 1.940 |
| `__tests__/timetable-ocr-edges.unit.test.ts` | unit | 6 | 6 passed | 1.529 | 1.967 |
| `__tests__/timetable-ocr-grid-geometry.unit.test.ts` | unit | 10 | 10 passed | 2.653 | 2.434 |
| `__tests__/timetable-ocr-grid.unit.test.ts` | unit | 12 | 12 passed | 1.808 | 1.946 |
| `__tests__/timetable-ocr-new-screenshots.unit.test.ts` | unit | 5 | 5 passed | 1.595 | 1.139 |
| `__tests__/timetable-ocr-pixels.unit.test.ts` | unit | 6 | 6 passed | 1.951 | 1.882 |
| `__tests__/timetable-ocr-screenshots.unit.test.ts` | unit | 18 | 13 passed, 4 skipped, 1 todo | 4.703 | 5.215 |
| `__tests__/timetable-ocr-text.unit.test.ts` | unit | 18 | 18 passed | 1.167 | 1.870 |
| `__tests__/timetable-server-reading.unit.test.ts` | unit | 10 | 10 passed | 0.122 | 0.166 |
| `__tests__/timetable-server.integration.test.tsx` | integration | 5 | 5 passed | 11.645 | — |
| `__tests__/timetable-versions-refused.integration.test.ts` | integration | 11 | 11 passed | 0.373 | — |
| `__tests__/timetable-versions-sync.integration.test.ts` | integration | 17 | 17 passed | 0.282 | — |
| `__tests__/timetable-versions.integration.test.ts` | integration | 14 | 14 passed | 0.371 | — |
| `__tests__/timetable-week.unit.test.ts` | unit | 12 | 12 passed | 0.049 | 0.053 |
| `__tests__/timetable.integration.test.tsx` | integration | 13 | 13 passed | 102.707 | — |
| `__tests__/tutorial-guide.integration.test.tsx` | integration | 9 | 9 passed | 139.997 | — |
| `__tests__/tutorial-kwanjeong-check.integration.test.tsx` | integration | 13 | 13 passed | 109.950 | — |
| `__tests__/tutorial-list.integration.test.tsx` | integration | 10 | 10 passed | 80.362 | — |
| `__tests__/tutorial-map-tap.integration.test.tsx` | integration | 2 | 2 passed | 31.417 | — |
| `__tests__/tutorial-me.integration.test.tsx` | integration | 8 | 8 passed | 66.394 | — |
| `__tests__/tutorial-place-pin.integration.test.tsx` | integration | 9 | 9 passed | 97.756 | — |
| `__tests__/tutorial-sheet.integration.test.tsx` | integration | 10 | 10 passed | 101.155 | — |
| `__tests__/update-check.integration.test.tsx` | integration | 12 | 12 passed | 0.479 | — |
| `__tests__/web-cookies.unit.test.ts` | unit | 3 | 3 passed | 0.073 | 0.050 |
| `__tests__/with-position.unit.test.ts` | unit | 5 | 5 passed | 0.740 | 0.488 |

### 5.7 flow-tests

`pnpm test` and `pnpm test:admin-ui`, both in `flow-tests/`.

| Command | File | Level | Kind | Tests | Result | Time (s) |
|---|---|---|---|---:|---|---:|
| `pnpm test:admin-ui` | `test/admin-ui/global-events.e2e.test.ts` | end-to-end | product | 2 | 2 passed | 4.964 |
| `pnpm test` | `test/campus-services.e2e.test.ts` | end-to-end | product | 1 | 1 passed | 0.895 |
| `pnpm test` | `test/deploy-stack.e2e.test.ts` | end-to-end | product | 6 | 6 passed | 15.644 |
| `pnpm test` | `test/event.e2e.test.ts` | end-to-end | product | 1 | 1 passed | 2.784 |
| `pnpm test` | `test/friend.e2e.test.ts` | end-to-end | product | 1 | 1 passed | 4.816 |
| `pnpm test` | `test/plan-invitation.e2e.test.ts` | end-to-end | product | 1 | 1 passed | 1.157 |
| `pnpm test` | `test/quest-group.e2e.test.ts` | end-to-end | product | 1 | 1 passed | 0.308 |
| `pnpm test` | `test/session.e2e.test.ts` | end-to-end | product | 1 | 1 passed | 1.766 |
| `pnpm test` | `test/stack.integration.test.ts` | integration | tooling (harness self-test) | 2 | 2 passed | 0.462 |

Each test, with its result and time, as the JUnit reports give them:

| Command | File | Test | Result | Time (s) |
|---|---|---|---|---:|
| `pnpm test:admin-ui` | `test/admin-ui/global-events.e2e.test.ts` | W1: an Administrator publishes a Draft on the admin site, and a connected User is told and sees it | passed | 2.518 |
| `pnpm test:admin-ui` | `test/admin-ui/global-events.e2e.test.ts` | W2: a Draft without a start or a position cannot be published, the site names what is missing, and no User is told | passed | 2.445 |
| `pnpm test` | `test/campus-services.e2e.test.ts` | a student finds today's menus and a shuttle at its stop, collected by the worker | passed | 0.895 |
| `pnpm test` | `test/deploy-stack.e2e.test.ts` | Through the proxy, `/deploy-status` serves a JSON file placed in the status folder, and `/apk/` lists a file placed in the APK folder. | passed | 0.134 |
| `pnpm test` | `test/deploy-stack.e2e.test.ts` | Through the proxy, `/health/ready` answers 200 from the main server. | passed | 0.153 |
| `pnpm test` | `test/deploy-stack.e2e.test.ts` | Through the proxy, `/socket.io/?EIO=4&transport=polling` answers an engine.io handshake, and a socket.io client connecting over the WebSocket transport with a bad token receives the socket server's connection error, which shows the upgrade reached it. | passed | 0.141 |
| `pnpm test` | `test/deploy-stack.e2e.test.ts` | Through the proxy, an unknown path gets the main server's 404 body, not Caddy's. | passed | 0.133 |
| `pnpm test` | `test/deploy-stack.e2e.test.ts` | `docker compose config` shows the proxy as the only service with a published port, every service with `restart: unless-stopped`, and the json-file log limits on every service. | passed | 0.185 |
| `pnpm test` | `test/deploy-stack.e2e.test.ts` | `docker compose config` with the demo profile lists `demo-seed` and `demo-walker` and not `demo-menus`; without the profile it lists none of the three. | passed | 0.238 |
| `pnpm test` | `test/event.e2e.test.ts` | two students matched for an event meet in its Party and see each other on the way there | passed | 2.783 |
| `pnpm test` | `test/friend.e2e.test.ts` | two Friends from an Invite Link see each other, and stop seeing each other when they part | passed | 4.815 |
| `pnpm test` | `test/plan-invitation.e2e.test.ts` | a Plan becomes a Quest, and the invited Friend reads their own way and accepts | passed | 1.156 |
| `pnpm test` | `test/quest-group.e2e.test.ts` | a Leader accepts two Users into an Approval Quest and ends it with its Party, and the others are told each time | passed | 0.307 |
| `pnpm test` | `test/session.e2e.test.ts` | a sign-in on a second phone ends the first phone's Session, and only the second phone's positions reach a Friend | passed | 1.765 |
| `pnpm test` | `test/stack.integration.test.ts` | a stack of its own project, Compose files and settings file gets the generated values and the caller's | passed | 0.277 |
| `pnpm test` | `test/stack.integration.test.ts` | docker compose runs on the flow stack when no stack is named | passed | 0.185 |

### 5.8 mobile: device runs

`pnpm test:device` in `mobile/`: the Maestro flows on the Android emulator.

| File | Flow | Result | Time (s) | Failure |
|---|---|---|---:|---|
| `maestro/integration/m1-first-run.yaml` | M1 first run, then a relaunch to the map | **failed** | 50.675 | `Element not found: Text matching regex: 경제학부` |
| `maestro/integration/m2-invite-link-cold-start.yaml` | M2 an Invite Link opened on a cold start | **failed** | 51.083 | `Element not found: Text matching regex: 경제학부` |
| `maestro/integration/m2-invite-link-warm-start.yaml` | M2 an Invite Link opened on a warm start | **failed** | 52.239 | `Element not found: Text matching regex: 경제학부` |

### 5.9 infra: bats

`bats --recursive infra/deploy .github/release .github/ci` on the Mac. The 12 tests marked **not ok** fail only on macOS and pass in CI (section 6.8). The 47 manifest checks of `targets.sh` are in section 6.9.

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
| 45 | the gate goes on once every CI job of the commit has passed, and only reads CI's runs and their jobs | `.github/release` | **not ok** |
| 46 | a job that failed in every run of the commit stops the gate | `.github/release` | **not ok** |
| 47 | the runs of the merge queue and of a working branch's push are not read, since their jobs may skip work | `.github/release` | **not ok** |
| 48 | the runs of pushes to a Main, to main and to development are read, since they do every job | `.github/release` | **not ok** |
| 49 | a job that failed in a Main's run but still runs on the tag's is waited for, and one success of each job is enough | `.github/release` | **not ok** |
| 50 | a run that has not listed its jobs yet keeps a job that failed elsewhere waiting | `.github/release` | **not ok** |
| 51 | a job that failed in a Main's run is waited for until GitHub lists the tag's run | `.github/release` | **not ok** |
| 52 | the gate waits while the commit has no CI run, and fails once its limit passes | `.github/release` | ok |
| 53 | a run cancelled by a newer push to its branch is waited for, not failed | `.github/release` | **not ok** |
| 54 | GitHub not answering is waited for | `.github/release` | **not ok** |
| 55 | the secrets files hold every parameter, the database addresses with their passwords encoded, and the key pair with its line breaks, and no value is printed | `.github/release` | ok |
| 56 | a missing parameter, a key without line breaks, a value over two lines, or no database endpoint fails, naming the parameter and printing no value | `.github/release` | ok |
| 57 | every llm-key-<name> parameter is one LLM_KEYS line, a JSON object of name to key sorted by name, beside OPENROUTER_API_KEY, and no key is printed | `.github/release` | ok |
| 58 | a key's name outside lowercase letters, digits and dashes, the name default, or a value with whitespace, a quote or a backslash fails, naming the parameter and printing no value | `.github/release` | ok |
| 59 | after a rollout, only the generated ConfigMaps and Secrets that no Deployment and no pod names, and that are not new, are chosen for deletion | `.github/release` | **not ok** |
| 60 | CI's own files reach every job, as does a path that no rule names | `.github/ci` | ok |
| 61 | .nvmrc reaches every job that sets up Node | `.github/ci` | ok |
| 62 | scripts/ reaches the seven packages' checks, whose lint runs its test-level check | `.github/ci` | ok |
| 63 | main-server's seed also reaches the app's check and tests, which read its JSON | `.github/ci` | ok |
| 64 | main-server's .env.example also reaches deploy-scripts, whose bootstrap tests read it | `.github/ci` | ok |
| 65 | a server's folder, Markdown in it too, reaches that server and flow-tests | `.github/ci` | ok |
| 66 | admin/ reaches admin, and mobile/ the app's check, tests and fingerprint, Markdown in them too | `.github/ci` | ok |
| 67 | flow-tests/, the compose files and infra/proxy/ reach flow-tests | `.github/ci` | ok |
| 68 | infra/postgres/ reaches the servers' tests that build the database's image, and flow-tests | `.github/ci` | ok |
| 69 | the Dev Server's scripts, Production's Terraform and Production's manifests each reach their own job | `.github/ci` | ok |
| 70 | the Release script reaches release-script and app-fingerprint, and the Release workflow release-script | `.github/ci` | ok |
| 71 | notes, documents, agent settings and Markdown outside the packages reach no job | `.github/ci` | ok |
| 72 | a working branch's push gives unit tests only, also when CI's own files change | `.github/ci` | ok |
| 73 | a push to a Main, main or development, a tag and any other event give every test | `.github/ci` | ok |
| 74 | the level comes from the event and the ref alone, so GITHUB_REF_NAME and GITHUB_SHA cannot raise it | `.github/ci` | ok |
| 75 | a skip appends exactly one run=false and tests= after what GITHUB_OUTPUT held, prints one notice and exits 0 | `.github/ci` | ok |
| 76 | a run appends exactly one run=true and tests= and prints one plain line that says why | `.github/ci` | ok |
| 77 | without GITHUB_OUTPUT, the decision is printed as run= and tests= after the line that says why | `.github/ci` | ok |
| 78 | an unwritable GITHUB_OUTPUT still exits 0, and the line says that the job does its work | `.github/ci` | ok |
| 79 | a failure after the decision was recorded adds no second run= or tests= line, and the script still exits 0 | `.github/ci` | ok |
| 80 | a % or a line break in a branch or a path is escaped, so that the decision stays one line | `.github/ci` | ok |
| 81 | Main's changes after a branch left it do not count for the branch | `.github/ci` | ok |
| 82 | a branch that took Main in by a merge counts only its own changes | `.github/ci` | ok |
| 83 | a branch stacked on another counts both branches' changes | `.github/ci` | ok |
| 84 | with two merge bases, a path changed from either one counts | `.github/ci` | ok |
| 85 | a file moved out of a folder still reaches that folder's jobs | `.github/ci` | ok |
| 86 | a path with a space or a Korean name is matched by its real folder | `.github/ci` | ok |
| 87 | the .agents symlink to the shared skills reaches no job | `.github/ci` | ok |
| 88 | a blobless clone made like CI's gives the same decisions as a full clone | `.github/ci` | ok |
| 89 | a branch of any line is compared with that line's Main, so ci-trial/<name> with ci-trial/Main | `.github/ci` | ok |
| 90 | the merge queue runs the jobs its merge group's paths reach, with unit tests only, as on a pull request's push | `.github/ci` | ok |
| 91 | a merge group that changes only documents skips every job, with a notice that names its base | `.github/ci` | ok |
| 92 | a merge group counts the paths changed since its base, its own only when the base is the group ahead of it | `.github/ci` | ok |
| 93 | a merge group that changes CI's own files runs every job with unit tests only | `.github/ci` | ok |
| 94 | a merge group whose base is missing, malformed or unreadable runs every job with unit tests only | `.github/ci` | ok |
| 95 | in the merge queue, a shallow checkout or a failing git runs every job with unit tests only | `.github/ci` | ok |
| 96 | a run that neither a push nor the merge queue started runs every job | `.github/ci` | ok |
| 97 | a ref that is not a branch, such as a Release tag, runs every job | `.github/ci` | ok |
| 98 | a GITHUB_REF_NAME that does not name GITHUB_REF runs every job | `.github/ci` | ok |
| 99 | a push to main or development runs every job with every test, and another branch without a slash with unit tests | `.github/ci` | ok |
| 100 | a push to a Main runs every job with every test, whatever its line, and a deeper .../Main gives unit tests | `.github/ci` | ok |
| 101 | no run asks GitHub anything: a working branch's push, a Main's push or the merge queue | `.github/ci` | ok |
| 102 | a branch whose Main is missing runs every job | `.github/ci` | ok |
| 103 | a branch whose Main is not a commit runs every job | `.github/ci` | ok |
| 104 | a commit already on Main runs every job, even pushed on a working branch | `.github/ci` | ok |
| 105 | a commit already on another line's Main, on development or on main runs every job | `.github/ci` | ok |
| 106 | a branch that shares no history with Main runs every job | `.github/ci` | ok |
| 107 | a change to ci.yml runs every job | `.github/ci` | ok |
| 108 | a change under .github/ci/ runs every job | `.github/ci` | ok |
| 109 | a changed path that no rule names runs every job | `.github/ci` | ok |
| 110 | an unknown job key, or none, runs the job | `.github/ci` | ok |
| 111 | git failing for for-each-ref --contains, for merge-base --all or for diff runs every job | `.github/ci` | ok |
| 112 | git missing from PATH, or a pushed commit that git cannot read, runs every job | `.github/ci` | ok |
| 113 | a shallow checkout runs every job | `.github/ci` | ok |
| 114 | a failure inside the script runs the job, and the script still exits 0 | `.github/ci` | ok |

## 6. Other outputs of the run

The outputs that 2.2 refers to beside the coverage reports, copied as described in 1.1.

### 6.1 main-server: the failing test

Vitest's summary of `pnpm test:cov` in main-server: `Tests 1 failed | 5101 passed (5102)`, in `Test Files 1 failed | 411 passed (412)`. The failing test, by file, describe block and name: `test/quest-drop.integration.test.ts` > quests-changed > "goes to every Holder when a Sub Quest is added, edited or cancelled, and when a Holder drops the Quest". It is an integration test, so the unit-only run does not run it.

Vitest's failure block, from its "Failed Tests" heading to the rule that closes it, whole:

```
⎯⎯⎯⎯⎯⎯⎯ Failed Tests 1 ⎯⎯⎯⎯⎯⎯⎯

 FAIL  |integration| test/quest-drop.integration.test.ts > quests-changed > goes to every Holder when a Sub Quest is added, edited or cancelled, and when a Holder drops the Quest
AssertionError: expected [ 'quests-changed', …(6) ] to have a length of 5 but got 7

- Expected
+ Received

- 5
+ 7

 ❯ test/quest-drop.integration.test.ts:158:31
    156|     // Attending, adding, editing, cancelling and dropping for the Use…
    157|     await vi.waitFor(() => {
    158|       expect(signalsTo(user)).toHaveLength(5);
       |                               ^
    159|       expect(signalsTo(other)).toHaveLength(4);
    160|     });

⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯[1/1]⎯
```

### 6.2 mobile (Jest): the failing tests

Jest's summary of `pnpm test:cov` in mobile: `Test Suites: 3 failed, 443 passed, 446 total`, `Tests: 1 failed, 4 skipped, 1 todo, 4800 passed, 4806 total`. The failing test, by file, describe block and name: `__tests__/room-keyboard.integration.test.tsx` > 파티 채팅 with the keyboard up > "stands right above the keyboard, the footer giving way, and comes back down with it".
`__tests__/study-layer.integration.test.tsx` failed before its tests ran.
`__tests__/main-controls.integration.test.tsx` failed before its tests ran.

The first lines of Jest's block for `__tests__/room-keyboard.integration.test.tsx`: the test's name and the error message. The rest of the block, 1290 lines, is left out.

```
  ● 파티 채팅 with the keyboard up › stands right above the keyboard, the footer giving way, and comes back down with it

    Unable to find an element with accessibility label: 파티 채팅
```

The first lines of Jest's message for `__tests__/study-layer.integration.test.tsx`:

```
  ● Test suite failed to run
    A jest worker process (pid=83006) was terminated by another process: signal=SIGSEGV, exitCode=null. Operating system logs may contain more information on why this occurred.
      at ChildProcessWorker._onExit (node_modules/.pnpm/jest-worker@29.7.0/node_modules/jest-worker/build/workers/ChildProcessWorker.js:370:23)
```

The first lines of Jest's message for `__tests__/main-controls.integration.test.tsx`:

```
  ● Test suite failed to run
    A jest worker process (pid=83005) was terminated by another process: signal=SIGSEGV, exitCode=null. Operating system logs may contain more information on why this occurred.
      at ChildProcessWorker._onExit (node_modules/.pnpm/jest-worker@29.7.0/node_modules/jest-worker/build/workers/ChildProcessWorker.js:370:23)
```

Both crashes came while the machine was short of memory. Run alone right after the measurement, not part of it, both files passed:

`(cd mobile && ./node_modules/.bin/jest __tests__/study-layer.integration.test.tsx __tests__/main-controls.integration.test.tsx)   # exits 0`

```
PASS integration __tests__/main-controls.integration.test.tsx (67.179 s)
PASS integration __tests__/study-layer.integration.test.tsx (99.622 s)
Test Suites: 2 passed, 2 total
Tests:       29 passed, 29 total
```

### 6.3 mobile (Jest): warnings in the log

The log holds 36 warnings that tests printed through `console.error`, all React's "An update to … inside a test was not wrapped in act(...)" (MainScreen 8, ToastProvider 6, WeekCard 4, OverlayHost 3, QuestList 3, AboveTabs 2, EdgeClose 2, TabTourProvider 2, WeekGrid 2, BottomSheet 1, HiddenLibraryView 1, LibrarySessionProvider 1, SidePanel 1), and 9 through `console.warn`, React Native's "InteractionManager has been deprecated and will be removed in a future release." They fail no test, and the unit-only log has none.

### 6.4 mobile: device runs, the JUnit report

The text every failing step waits for, "경제학부", is the 학과 that the sign-in subflow picks from the department list on the 프로필 만들기 screen (`mobile/maestro/subflows/sign-in.yaml`: `tapOn: '학과'`, then short swipes until "경제학부" is visible, then `tapOn: '경제학부'`). Since [PR #372](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/372) (2026-11-19) the screen takes the name and the department from the SNU account and shows both as fixed fields with a lock (`mobile/src/screens/onboarding/fixed-field.tsx`), so there is no list; the screenshot Maestro took at the failing step shows the empty, locked 학과 field. Section 6.5 runs the same flows without that step.

The JUnit report Maestro wrote, `report.xml`, whole: the suite's totals, and each flow's name, file, time in seconds, status (`SUCCESS` or `ERROR`) and failure message:

```
<?xml version='1.0' encoding='UTF-8'?>
<testsuites>
  <testsuite name="Test Suite" device="Medium_Phone" tests="3" failures="3" time="154.019" timestamp="2026-11-20T20:24:22">
    <testcase id="M2 an Invite Link opened on a warm start" name="M2 an Invite Link opened on a warm start" classname="M2 an Invite Link opened on a warm start" file="maestro/integration/m2-invite-link-warm-start.yaml" time="52.239" timestamp="2026-11-20T20:24:22" status="ERROR">
      <failure>Element not found: Text matching regex: 경제학부</failure>
    </testcase>
    <testcase id="M2 an Invite Link opened on a cold start" name="M2 an Invite Link opened on a cold start" classname="M2 an Invite Link opened on a cold start" file="maestro/integration/m2-invite-link-cold-start.yaml" time="51.083" timestamp="2026-11-20T20:25:14" status="ERROR">
      <failure>Element not found: Text matching regex: 경제학부</failure>
    </testcase>
    <testcase id="M1 first run, then a relaunch to the map" name="M1 first run, then a relaunch to the map" classname="M1 first run, then a relaunch to the map" file="maestro/integration/m1-first-run.yaml" time="50.675" timestamp="2026-11-20T20:26:05" status="ERROR">
      <failure>Element not found: Text matching regex: 경제학부</failure>
    </testcase>
  </testsuite>
</testsuites>
```

### 6.5 mobile: device runs without the 학과 step

Run once right after the measurement, on the same emulator and the same installed APK, with the 학과 step taken out of `mobile/maestro/subflows/sign-in.yaml` in a working copy only: the lines from `- tapOn: '학과'` up to, not including, `- tapOn: '저장하고 시작하기'` (the tap on 학과, the swipes to 경제학부, the tap on it and its screenshot). The file was restored afterwards, and `git diff` printed nothing. The command is the one `mobile/scripts/test-device.sh` runs after it installs the APK; this run is not part of the measurement, and 2.2 reports the measured run.

`(cd mobile && JAVA_HOME=$(brew --prefix openjdk@17)/libexec/openjdk.jdk/Contents/Home PATH=$HOME/.maestro/bin:$PATH maestro test --format junit --output device-results/diag-no-department/report.xml --test-output-dir device-results/diag-no-department maestro/integration)   # exits 0`

Maestro's console output:

```
Waiting for flows to complete...
[Passed] M2 an Invite Link opened on a warm start (30s)
[Passed] M2 an Invite Link opened on a cold start (29s)
[Passed] M1 first run, then a relaunch to the map (19s)

3/3 Flows Passed in 1m 17s

exit 0
```

Its JUnit report, `report.xml`, whole:

```
<?xml version='1.0' encoding='UTF-8'?>
<testsuites>
  <testsuite name="Test Suite" device="Medium_Phone" tests="3" failures="0" time="77.277" timestamp="2026-11-20T20:27:39">
    <testcase id="M2 an Invite Link opened on a warm start" name="M2 an Invite Link opened on a warm start" classname="M2 an Invite Link opened on a warm start" file="maestro/integration/m2-invite-link-warm-start.yaml" time="29.682" timestamp="2026-11-20T20:27:39" status="SUCCESS"/>
    <testcase id="M2 an Invite Link opened on a cold start" name="M2 an Invite Link opened on a cold start" classname="M2 an Invite Link opened on a cold start" file="maestro/integration/m2-invite-link-cold-start.yaml" time="29.047" timestamp="2026-11-20T20:28:08" status="SUCCESS"/>
    <testcase id="M1 first run, then a relaunch to the map" name="M1 first run, then a relaunch to the map" classname="M1 first run, then a relaunch to the map" file="maestro/integration/m1-first-run.yaml" time="18.528" timestamp="2026-11-20T20:28:37" status="SUCCESS"/>
  </testsuite>
</testsuites>
```

The measured run's console output, then a screenshot from each run: the measured run at its failing step, where 학과 is a locked field (M1; both M2 flows stop at the same screen), and the run without the step, where an Invite Link that starts the stopped app opens the accept screen, "유지안님의 친구 초대", and a relaunch after the first run opens the map.

![pnpm test:device at dc4336b4: 3 of 3 flows failed at the 학과 step](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-4/testing/results-device.png)

![The locked 학과 field at the failing step; M2 on a cold start and M1 passing without the step](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-4/testing/device-m1-m2.png)

### 6.6 flow-tests: JUnit totals

The JUnit report's totals, its `<testsuites>` line:

```
<testsuites name="vitest tests" tests="14" failures="0" errors="0" time="27.830991749">
```

Vitest's Duration, 81.45s, counts from Vitest's start, so it includes the global setup (`test/global-setup.ts`), which builds the images and starts the stack with `docker compose up --build --wait` before the first test. `tests`, 27.83 s, the same as the JUnit report's time, is the time the test files ran. The 14 tests in 8 files include the harness self-test (`test/stack.integration.test.ts`, 2 tests in 1 file), tooling that 2.2, Test counts, counts apart from the 12 end-to-end tests in 7 files.

### 6.7 flow-tests: admin UI, JUnit totals

The JUnit report's totals, its `<testsuites>` line:

```
<testsuites name="vitest tests" tests="2" failures="0" errors="0" time="4.963997209">
```

Vitest's Duration, 26.40s, counts from Vitest's start, so it includes the global setup (`test/admin-ui/global-setup.ts`), which builds the images and starts the stack with `docker compose up --build --wait` before the first test. `tests`, 4.96 s, the same as the JUnit report's time, is the time the test files ran.

### 6.8 infra: bats, the failing tests' output

bats prints TAP: a plan line, then one `ok` or `not ok` line per test; TAP has no totals line. Below are the plan line and each failing test's `not ok` line, with at most three lines bats printed under it: the file and line, the command that failed, and the first line of the test's error output, where there is one. 3 further lines, `date`'s usage text under `not ok 59`, are left out. Where bats printed the absolute path of the file on the measuring machine, it is shortened here to the repository-relative path, `.github/release/test/release.bats`, and nothing else in those lines is changed. bats exited with status 1.

```
1..114
not ok 29 the name check accepts a server's tag, an app tag and an all tag, and gives the servers, the app and the image tag
# (in test file .github/release/test/release.bats, line 95)
#   `[ "$output" = $'servers=[]\napp=true\nimage-tag=app-26.11.13-2' ]' failed
not ok 39 the published updates fail when a runtime version is not its fingerprint, or a platform is missing
# (in test file .github/release/test/release.bats, line 251)
#   `[ "$status" -eq 1 ]' failed
not ok 45 the gate goes on once every CI job of the commit has passed, and only reads CI's runs and their jobs
# (in test file .github/release/test/release.bats, line 365)
#   `mapfile -t jobs < <(ci_jobs completed success)' failed with status 127
# .github/release/test/release.bats: line 365: mapfile: command not found
not ok 46 a job that failed in every run of the commit stops the gate
# (in test file .github/release/test/release.bats, line 380)
#   `mapfile -t jobs < <(ci_jobs completed success mobile; echo 'mobile completed failure')' failed with status 127
# .github/release/test/release.bats: line 380: mapfile: command not found
not ok 47 the runs of the merge queue and of a working branch's push are not read, since their jobs may skip work
# (in test file .github/release/test/release.bats, line 393)
#   `mapfile -t failed < <(ci_jobs completed success mobile; echo 'mobile completed failure')' failed with status 127
# .github/release/test/release.bats: line 393: mapfile: command not found
not ok 48 the runs of pushes to a Main, to main and to development are read, since they do every job
# (in test file .github/release/test/release.bats, line 411)
#   `mapfile -t failed < <(ci_jobs completed success mobile; echo 'mobile completed failure')' failed with status 127
# .github/release/test/release.bats: line 411: mapfile: command not found
not ok 49 a job that failed in a Main's run but still runs on the tag's is waited for, and one success of each job is enough
# (in test file .github/release/test/release.bats, line 433)
#   `mapfile -t branch_jobs < <(ci_jobs completed success mobile; echo 'mobile completed failure')' failed with status 127
# .github/release/test/release.bats: line 433: mapfile: command not found
not ok 50 a run that has not listed its jobs yet keeps a job that failed elsewhere waiting
# (in test file .github/release/test/release.bats, line 448)
#   `mapfile -t branch_jobs < <(ci_jobs completed success mobile; echo 'mobile completed failure')' failed with status 127
# .github/release/test/release.bats: line 448: mapfile: command not found
not ok 51 a job that failed in a Main's run is waited for until GitHub lists the tag's run
# (in test file .github/release/test/release.bats, line 463)
#   `mapfile -t branch_jobs < <(ci_jobs completed success mobile; echo 'mobile completed failure')' failed with status 127
# .github/release/test/release.bats: line 463: mapfile: command not found
not ok 53 a run cancelled by a newer push to its branch is waited for, not failed
# (in test file .github/release/test/release.bats, line 488)
#   `mapfile -t jobs < <(ci_jobs completed success flow-tests; echo 'flow-tests completed cancelled')' failed with status 127
# .github/release/test/release.bats: line 488: mapfile: command not found
not ok 54 GitHub not answering is waited for
# (in test file .github/release/test/release.bats, line 500)
#   `mapfile -t jobs < <(ci_jobs completed success)' failed with status 127
# .github/release/test/release.bats: line 500: mapfile: command not found
not ok 59 after a rollout, only the generated ConfigMaps and Secrets that no Deployment and no pod names, and that are not new, are chosen for deletion
# (in test file .github/release/test/release.bats, line 626)
#   `now=$(date -u -d 2026-11-13T03:00:00Z +%s)' failed
# date: illegal option -- d
```

Counted from its lines: 102 `ok` and 12 `not ok` of 114. Tests 1–28 are `infra/deploy`'s, all `ok`; 29–59 are `.github/release`'s, 19 `ok` and 12 `not ok`; 60–114 are `.github/ci`'s, all `ok`. The 12 `not ok` are all in `.github/release/test/release.bats`.

The causes, from the lines above: 9 tests call `mapfile`, which macOS's `/bin/bash` 3.2 lacks (it exists from bash 4); 1 calls GNU `date -d`, which BSD `date` lacks. `not ok 29` and `not ok 39` fail at the same assertions as `not ok 28` and `not ok 38` in the Iteration 3 run, where running `release.sh` with macOS's `/bin/bash` 3.2.57 showed the causes ([Iteration 3 Coverage Details](https://github.com/snuhcs-course/swpp-2026-project-team-09/wiki/Testing-Documentation-%E2%80%93-Iteration-3-Coverage-Details#66-infra-bats-the-failing-tests-output), 6.6): for `not ok 29`, bash before 4.4 treats an empty array as unset under `set -u`; for `not ok 39`, bash 3.2 has no associative arrays (`local -A`). They were not rerun outside bats at `dc4336b4`.

In CI run [44485169564](https://github.com/snuhcs-course/swpp-2026-project-team-09/actions/runs/44485169564) at the same commit, on Ubuntu 26.04 with bats 1.13.0, the job `release-script` printed `ok` for all 86 tests of `bats --recursive .github/release .github/ci`, and `deploy-scripts` for all 28 of `bats --recursive infra/deploy`.

### 6.9 infra: manifest checks

targets.sh prints one `ok:` or `not ok:` line per check, and a line `<n> failed` only when a check fails. Its whole output, 47 lines, all `ok:`, with no failure line; exit 0:

```
ok: main-server renders
ok: socket-server renders
ok: worker-server renders
ok: match-server renders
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
ok: match-server holds the shared objects and its servers' Deployments and Services
ok: match-server sets its servers' images and leaves redis:8
ok: match-server refers only to its ConfigMap and its Secret
ok: match-server holds only objects in snunow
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
ok: match-server names its ConfigMap and Secret as all does
ok: match-server holds the same policies as all
ok: admin names its ConfigMap and Secret as all does
ok: admin holds the same policies as all
ok: all's policies allow exactly the listed connections
ok: every Service's port is its pods' container port
ok: main-server passes the main server OPENROUTER_API_KEY and LLM_KEYS from the Secret
ok: all passes the main server OPENROUTER_API_KEY and LLM_KEYS from the Secret
ok: git ignores secrets.env
ok: git ignores access-token-private-key.pem
ok: git ignores access-token-public-key.pem
```

### 6.10 match-server: one line that varies between runs

**match-server varies by one line between runs.** `src/matching/round.service.ts` line 72, the round timer's error handler, runs only when a round the timer started fails during the tests. It did not run in this run, which gives 95.66 / 84.72 / 95.94 / 95.79 %. It ran in the Iteration 3 run, which gave 96.06 / 84.72 / 97.29 / 96.21 %; match-server's totals of statements, branches, functions and lines, 254, 72, 74, 238, are the same in both runs. Every target is met either way.
