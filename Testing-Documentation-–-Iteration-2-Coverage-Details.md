# Testing Documentation – Iteration 2 Coverage Details

The details behind [Testing Documentation](https://github.com/snuhcs-course/swpp-2026-project-team-09/wiki/Testing-Documentation), 2.2 Results, Iteration 2: coverage per folder and per file, the unit-only runs, every test file, and the outputs that 2.2 points to. All figures are from one run at [`3cc027d4`](https://github.com/snuhcs-course/swpp-2026-project-team-09/commit/3cc027d4709b24f1ddb63e4d80c777c5931a00cf) on `2.0/Main`, 2026-10-23, 17:11–17:42 KST, on a MacBook Air (Apple M2, 24 GB, macOS 26.6.2) with Node 24.14.0 and pnpm 12.6.0. The commands are in [Testing Documentation](https://github.com/snuhcs-course/swpp-2026-project-team-09/wiki/Testing-Documentation), 2.1, Reproducible commands.

**Outcome:** every coverage target is met on the whole suite, and flow-tests and the end-to-end journeys pass. One goal is not met: device run M2 on a cold start, a product defect. Infra's bats tests pass 40 of 40 in CI at the same commit and 32 of 40 on the Mac, where macOS's bash and date lack features they use.

## Contents

1. [How to read this page](#1-how-to-read-this-page)
2. [Coverage per folder](#2-coverage-per-folder): [main-server](#21-main-server) · [match-server](#22-match-server) · [socket-server](#23-socket-server) · [worker-server](#24-worker-server) · [admin](#25-admin) · [mobile](#26-mobile)
3. [Coverage per file](#3-coverage-per-file): [main-server](#31-main-server) · [match-server](#32-match-server) · [socket-server](#33-socket-server) · [worker-server](#34-worker-server) · [admin](#35-admin) · [mobile](#36-mobile)
4. [Unit-only coverage](#4-unit-only-coverage)
5. [Every test file](#5-every-test-file): [main-server](#51-main-server) · [match-server](#52-match-server) · [socket-server](#53-socket-server) · [worker-server](#54-worker-server) · [admin](#55-admin) · [mobile](#56-mobile) · [flow-tests](#57-flow-tests) · [mobile: device runs](#58-mobile-device-runs) · [infra: bats](#59-infra-bats)
6. [Other outputs of the run](#6-other-outputs-of-the-run): [mobile (Jest): warnings in the log](#61-mobile-jest-warnings-in-the-log) · [mobile: device runs, the JUnit report](#62-mobile-device-runs-the-junit-report) · [M2 on a cold start: rerun and adb check](#63-m2-on-a-cold-start-rerun-and-adb-check) · [flow-tests: JUnit totals](#64-flow-tests-junit-totals) · [flow-tests: admin UI, JUnit totals](#65-flow-tests-admin-ui-junit-totals) · [infra: bats, the failing tests' output](#66-infra-bats-the-failing-tests-output) · [infra: manifest checks](#67-infra-manifest-checks) · [match-server: one line that varies between runs](#68-match-server-one-line-that-varies-between-runs)

## 1. How to read this page

- **Whole suite** is `pnpm test:cov` in each package: its unit and integration tests together. Every target in 2.1 is judged on it, and its package totals are the Actual column of 2.2's summary table. **Unit-only** is `pnpm test:cov:unit`: only the package's unit-level tests, with the same coverage settings and no target.
- **Coverage cells** read `% (covered/total)`, floored to two decimals as the coverage tools print them. `—` means there is nothing to count (0 of 0), which the HTML reports show as 100 %. The four columns are the tools' four measures: statements, branches, functions and lines.
- **Files measured:** every `.ts` and `.tsx` file under each package's `src/`, except `src/generated/**` (main-server's and match-server's Prisma Client, which `pnpm install` generates and git does not track) and `.d.ts` declarations. Files that no test loads are listed too, at 0 %.
- Sections 2 and 3 give the whole suite only. The unit-only figures are per package and per file set, in section 4.

### 1.1 How the outputs were copied

Each block below is the tool's own text output, copied verbatim from the run at [`3cc027d4`](https://github.com/snuhcs-course/swpp-2026-project-team-09/commit/3cc027d4709b24f1ddb63e4d80c777c5931a00cf). Terminal colour codes are stripped and nothing else is changed; where a line is left out, the text says which. In the run, the Vitest and Jest commands also had reporter flags that save a JSON or JUnit copy of the results (for example `pnpm test:cov --reporter=default --reporter=json --outputFile.json=…`); those flags change no figure.

Vitest (the four servers, admin and flow-tests) prints its test summary (Test Files, Tests, Start at, Duration) and then the coverage summary; Jest (mobile) prints the coverage summary first and then its test summary (Test Suites, Tests, Snapshots, Time); the one line in each that names the run's JSON report file is left out. The coverage tools floor each percentage to two decimals and drop trailing zeros, with covered/total beside it; Duration and Time are the runners' own timings. After each coverage block comes the table that `node ../scripts/coverage-by-file-set.ts coverage/coverage-summary.json` printed in the same package after that run, before the next one: each file set of the coverage goals, and the sets reported for the unit-only runs, with its file count and the same floored figures, written with two decimals, a space before %, and `– (0/0)` where a set has nothing to count.

## 2. Coverage per folder

Each package's folders, as its HTML coverage report lists them. A folder's figures sum the files directly in it, not those of its subfolders. The last row is the package total, the coverage tool's own. Whole suite, `pnpm test:cov`.

### 2.1 main-server

200 files in 42 folders.

| Folder | Files | Statements % | Branches % | Functions % | Lines % |
|---|---:|---:|---:|---:|---:|
| `src` | 6 | 5.00 (4/80) | 12.00 (3/25) | 15.38 (2/13) | 5.06 (4/79) |
| `src/administrators` | 3 | 100.00 (33/33) | 90.00 (9/10) | 100.00 (16/16) | 100.00 (31/31) |
| `src/administrators/dto` | 2 | 100.00 (2/2) | — (0/0) | 100.00 (1/1) | 100.00 (2/2) |
| `src/assistant` | 9 | 95.96 (119/124) | 92.30 (48/52) | 95.12 (39/41) | 95.68 (111/116) |
| `src/assistant/chat` | 1 | 100.00 (2/2) | — (0/0) | 100.00 (2/2) | 100.00 (2/2) |
| `src/assistant/dto` | 1 | 100.00 (13/13) | 100.00 (6/6) | 100.00 (6/6) | 100.00 (11/11) |
| `src/assistant/tools` | 13 | 97.14 (238/245) | 86.91 (166/191) | 96.34 (79/82) | 97.80 (223/228) |
| `src/auth` | 12 | 95.33 (184/193) | 91.95 (80/87) | 95.45 (42/44) | 95.31 (183/192) |
| `src/auth/dto` | 6 | 100.00 (2/2) | — (0/0) | — (0/0) | 100.00 (2/2) |
| `src/collection` | 4 | 100.00 (19/19) | 81.81 (9/11) | 100.00 (10/10) | 100.00 (19/19) |
| `src/collection/dto` | 2 | 100.00 (1/1) | — (0/0) | — (0/0) | 100.00 (1/1) |
| `src/common` | 24 | 98.41 (124/126) | 93.33 (28/30) | 98.00 (49/50) | 98.30 (116/118) |
| `src/demo` | 4 | 97.36 (111/114) | 74.46 (35/47) | 100.00 (38/38) | 97.19 (104/107) |
| `src/friends` | 5 | 100.00 (156/156) | 93.84 (61/65) | 100.00 (61/61) | 100.00 (152/152) |
| `src/friends/dto` | 1 | 100.00 (6/6) | 50.00 (1/2) | 100.00 (3/3) | 100.00 (6/6) |
| `src/global-events` | 5 | 99.46 (185/186) | 97.14 (102/105) | 100.00 (79/79) | 99.38 (162/163) |
| `src/global-events/dto` | 4 | 100.00 (24/24) | 95.65 (22/23) | 100.00 (11/11) | 100.00 (23/23) |
| `src/health` | 2 | 100.00 (12/12) | — (0/0) | 100.00 (5/5) | 100.00 (12/12) |
| `src/invite-links` | 4 | 100.00 (48/48) | 94.44 (17/18) | 100.00 (17/17) | 100.00 (48/48) |
| `src/invite-links/dto` | 1 | — (0/0) | — (0/0) | — (0/0) | — (0/0) |
| `src/lobby` | 3 | 100.00 (11/11) | 50.00 (2/4) | 100.00 (4/4) | 100.00 (11/11) |
| `src/lobby/dto` | 1 | — (0/0) | — (0/0) | — (0/0) | — (0/0) |
| `src/location-sharing` | 5 | 100.00 (109/109) | 97.05 (33/34) | 100.00 (35/35) | 100.00 (101/101) |
| `src/location-sharing/dto` | 2 | 100.00 (2/2) | — (0/0) | — (0/0) | 100.00 (2/2) |
| `src/matching` | 5 | 100.00 (112/112) | 95.65 (44/46) | 100.00 (30/30) | 100.00 (110/110) |
| `src/matching/dto` | 2 | 100.00 (9/9) | — (0/0) | 100.00 (1/1) | 100.00 (9/9) |
| `src/menus` | 3 | 100.00 (30/30) | 50.00 (2/4) | 100.00 (16/16) | 100.00 (28/28) |
| `src/menus/dto` | 2 | 100.00 (14/14) | 100.00 (2/2) | 100.00 (8/8) | 100.00 (12/12) |
| `src/parties` | 9 | 98.62 (286/290) | 92.30 (84/91) | 100.00 (92/92) | 98.58 (278/282) |
| `src/parties/dto` | 4 | 100.00 (21/21) | 100.00 (8/8) | 100.00 (12/12) | 100.00 (21/21) |
| `src/places` | 7 | 100.00 (168/168) | 96.00 (72/75) | 100.00 (59/59) | 100.00 (150/150) |
| `src/places/dto` | 3 | 100.00 (4/4) | — (0/0) | 100.00 (2/2) | 100.00 (4/4) |
| `src/quests` | 14 | 98.68 (452/458) | 93.65 (192/205) | 100.00 (171/171) | 98.60 (423/429) |
| `src/quests/dto` | 3 | 100.00 (48/48) | 90.24 (37/41) | 100.00 (16/16) | 100.00 (46/46) |
| `src/shuttle` | 4 | 96.25 (77/80) | 77.77 (14/18) | 97.05 (33/34) | 95.77 (68/71) |
| `src/shuttle/dto` | 4 | 100.00 (9/9) | — (0/0) | 100.00 (3/3) | 100.00 (8/8) |
| `src/timetable` | 3 | 97.95 (48/49) | 83.33 (15/18) | 100.00 (22/22) | 97.77 (44/45) |
| `src/timetable/dto` | 2 | 100.00 (25/25) | 92.30 (12/13) | 100.00 (16/16) | 100.00 (21/21) |
| `src/users` | 4 | 97.61 (41/42) | 86.36 (19/22) | 100.00 (18/18) | 97.56 (40/41) |
| `src/users/dto` | 5 | 100.00 (10/10) | — (0/0) | 100.00 (6/6) | 100.00 (9/9) |
| `src/walking-route` | 3 | 100.00 (28/28) | 87.50 (7/8) | 100.00 (7/7) | 100.00 (27/27) |
| `src/walking-route/dto` | 3 | 100.00 (13/13) | 100.00 (3/3) | 100.00 (5/5) | 100.00 (11/11) |
| **total** | 200 | 95.95 (2800/2918) | 89.63 (1133/1264) | 98.06 (1016/1036) | 95.81 (2635/2750) |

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

35 files in 9 folders.

| Folder | Files | Statements % | Branches % | Functions % | Lines % |
|---|---:|---:|---:|---:|---:|
| `src` | 5 | 46.66 (21/45) | 38.88 (7/18) | 62.50 (5/8) | 44.18 (19/43) |
| `src/common` | 7 | 97.33 (73/75) | 68.75 (11/16) | 94.44 (17/18) | 98.61 (71/72) |
| `src/event` | 6 | 98.37 (182/185) | 92.71 (140/151) | 100.00 (35/35) | 98.34 (178/181) |
| `src/event/dto` | 2 | 100.00 (2/2) | — (0/0) | — (0/0) | 100.00 (2/2) |
| `src/health` | 2 | 100.00 (11/11) | 100.00 (2/2) | 100.00 (4/4) | 100.00 (11/11) |
| `src/menu` | 6 | 100.00 (98/98) | 88.88 (40/45) | 100.00 (43/43) | 100.00 (91/91) |
| `src/menu/dto` | 1 | 100.00 (2/2) | — (0/0) | — (0/0) | 100.00 (2/2) |
| `src/shuttle` | 4 | 100.00 (53/53) | 100.00 (22/22) | 100.00 (17/17) | 100.00 (53/53) |
| `src/shuttle/dto` | 2 | — (0/0) | — (0/0) | — (0/0) | — (0/0) |
| **total** | 35 | 93.84 (442/471) | 87.40 (222/254) | 96.80 (121/125) | 93.84 (427/455) |

### 2.5 admin

40 files in 15 folders.

| Folder | Files | Statements % | Branches % | Functions % | Lines % |
|---|---:|---:|---:|---:|---:|
| `src` | 4 | 64.00 (64/100) | 75.67 (28/37) | 60.97 (25/41) | 63.63 (63/99) |
| `src/app` | 1 | 0.00 (0/2) | — (0/0) | 0.00 (0/1) | 0.00 (0/2) |
| `src/app/(signed-in)` | 5 | 90.00 (27/30) | 86.66 (26/30) | 86.66 (13/15) | 90.00 (27/30) |
| `src/app/(signed-in)/administrators` | 4 | 90.69 (39/43) | 78.12 (25/32) | 100.00 (12/12) | 90.00 (36/40) |
| `src/app/(signed-in)/collection` | 1 | 100.00 (12/12) | 83.33 (15/18) | 100.00 (5/5) | 100.00 (11/11) |
| `src/app/(signed-in)/events` | 3 | 69.13 (56/81) | 81.57 (62/76) | 85.71 (24/28) | 69.13 (56/81) |
| `src/app/(signed-in)/events/[id]` | 3 | 95.06 (77/81) | 81.70 (67/82) | 100.00 (29/29) | 94.66 (71/75) |
| `src/app/(signed-in)/events/new` | 3 | 86.48 (32/37) | 65.38 (17/26) | 100.00 (10/10) | 85.71 (30/35) |
| `src/app/(signed-in)/places` | 3 | 32.32 (32/99) | 35.13 (13/37) | 57.57 (19/33) | 29.78 (28/94) |
| `src/app/(signed-in)/users` | 3 | 100.00 (14/14) | 83.33 (5/6) | 100.00 (9/9) | 100.00 (12/12) |
| `src/app/(signed-in)/users/[id]` | 3 | 90.16 (55/61) | 70.96 (22/31) | 96.15 (25/26) | 89.09 (49/55) |
| `src/app/health` | 1 | 100.00 (7/7) | 100.00 (4/4) | 100.00 (3/3) | 100.00 (5/5) |
| `src/app/health/live` | 1 | 0.00 (0/1) | — (0/0) | 0.00 (0/1) | 0.00 (0/1) |
| `src/app/health/ready` | 1 | 0.00 (0/6) | 0.00 (0/2) | 0.00 (0/2) | 0.00 (0/6) |
| `src/app/sign-in` | 4 | 81.63 (40/49) | 77.77 (35/45) | 90.90 (10/11) | 81.63 (40/49) |
| **total** | 40 | 73.03 (455/623) | 74.88 (319/426) | 81.41 (184/226) | 71.93 (428/595) |

### 2.6 mobile

383 files in 55 folders.

| Folder | Files | Statements % | Branches % | Functions % | Lines % |
|---|---:|---:|---:|---:|---:|
| `src` | 5 | 75.00 (57/76) | 75.00 (27/36) | 86.11 (31/36) | 78.87 (56/71) |
| `src/api` | 17 | 99.09 (218/220) | 94.59 (35/37) | 98.66 (148/150) | 99.49 (197/198) |
| `src/api/mock` | 9 | 67.37 (316/469) | 49.23 (97/197) | 71.16 (190/267) | 66.14 (256/387) |
| `src/api/mock/data` | 14 | 98.94 (94/95) | 84.00 (21/25) | 100.00 (25/25) | 98.92 (92/93) |
| `src/api/quest-parts` | 14 | 99.18 (122/123) | 89.70 (61/68) | 100.00 (63/63) | 99.09 (110/111) |
| `src/api/server` | 10 | 98.46 (257/261) | 98.06 (253/258) | 99.35 (155/156) | 98.43 (252/256) |
| `src/app` | 8 | 40.00 (10/25) | 44.44 (8/18) | 66.66 (6/9) | 40.00 (10/25) |
| `src/app/(signed-in)` | 9 | 100.00 (31/31) | 100.00 (24/24) | 100.00 (14/14) | 100.00 (31/31) |
| `src/app/(signed-in)/(tabs)` | 5 | 100.00 (14/14) | 100.00 (5/5) | 100.00 (10/10) | 100.00 (14/14) |
| `src/app/(signed-in)/boards` | 2 | 100.00 (4/4) | 75.00 (3/4) | 100.00 (2/2) | 100.00 (4/4) |
| `src/app/(signed-in)/invite` | 1 | 100.00 (2/2) | — (0/0) | 100.00 (1/1) | 100.00 (2/2) |
| `src/app/(signed-in)/me/friends` | 3 | 100.00 (3/3) | — (0/0) | 100.00 (3/3) | 100.00 (3/3) |
| `src/app/(signed-in)/me/timetable` | 2 | 100.00 (3/3) | 100.00 (2/2) | 100.00 (2/2) | 100.00 (3/3) |
| `src/app/(signed-in)/post` | 1 | 100.00 (2/2) | — (0/0) | 100.00 (1/1) | 100.00 (2/2) |
| `src/app/(signed-in)/room` | 1 | 100.00 (2/2) | — (0/0) | 100.00 (1/1) | 100.00 (2/2) |
| `src/app/legal` | 1 | 100.00 (2/2) | 100.00 (2/2) | 100.00 (1/1) | 100.00 (2/2) |
| `src/auth` | 5 | 94.53 (121/128) | 93.93 (93/99) | 90.62 (29/32) | 94.48 (120/127) |
| `src/catalogue` | 4 | 84.50 (60/71) | 50.00 (2/4) | 76.92 (30/39) | 86.95 (60/69) |
| `src/design-system` | 30 | 99.07 (322/325) | 98.27 (342/348) | 100.00 (110/110) | 99.05 (313/316) |
| `src/features/assistant` | 1 | 96.55 (56/58) | 93.75 (15/16) | 100.00 (17/17) | 96.29 (52/54) |
| `src/features/dining` | 3 | 98.48 (65/66) | 94.00 (47/50) | 100.00 (27/27) | 98.24 (56/57) |
| `src/features/events` | 3 | 97.43 (76/78) | 79.76 (67/84) | 100.00 (35/35) | 97.18 (69/71) |
| `src/features/footprints` | 2 | 100.00 (8/8) | 100.00 (8/8) | 100.00 (3/3) | 100.00 (8/8) |
| `src/features/friends` | 6 | 94.23 (49/52) | 92.50 (37/40) | 92.59 (25/27) | 93.47 (43/46) |
| `src/features/map` | 6 | 100.00 (134/134) | 92.21 (154/167) | 100.00 (50/50) | 100.00 (128/128) |
| `src/features/notifications` | 2 | 100.00 (29/29) | 96.55 (28/29) | 100.00 (20/20) | 100.00 (23/23) |
| `src/features/parties` | 3 | 93.75 (15/16) | 90.90 (10/11) | 90.00 (9/10) | 92.85 (13/14) |
| `src/features/party` | 8 | 98.01 (296/302) | 83.53 (274/328) | 99.24 (132/133) | 98.13 (263/268) |
| `src/features/places` | 3 | 92.30 (36/39) | 80.00 (24/30) | 93.33 (14/15) | 94.44 (34/36) |
| `src/features/quests` | 9 | 98.51 (265/269) | 93.42 (270/289) | 100.00 (96/96) | 98.36 (240/244) |
| `src/features/sharing` | 1 | 100.00 (16/16) | 100.00 (2/2) | 100.00 (7/7) | 100.00 (15/15) |
| `src/features/shuttle` | 3 | 99.23 (130/131) | 78.87 (56/71) | 100.00 (43/43) | 99.17 (120/121) |
| `src/features/timetable` | 8 | 97.38 (335/344) | 85.16 (178/209) | 99.21 (126/127) | 97.48 (310/318) |
| `src/features/timetable-ocr` | 15 | 98.13 (895/912) | 84.50 (687/813) | 99.52 (208/209) | 98.04 (803/819) |
| `src/hooks` | 5 | 98.11 (52/53) | 70.58 (12/17) | 100.00 (24/24) | 98.07 (51/52) |
| `src/live` | 2 | 91.42 (96/105) | 74.62 (50/67) | 97.50 (39/40) | 91.08 (92/101) |
| `src/map` | 13 | 97.10 (335/345) | 93.15 (204/219) | 95.12 (117/123) | 97.23 (317/326) |
| `src/position` | 11 | 86.99 (281/323) | 79.41 (135/170) | 85.43 (88/103) | 87.50 (273/312) |
| `src/screens` | 12 | 86.68 (254/293) | 73.50 (86/117) | 86.81 (79/91) | 86.80 (250/288) |
| `src/screens/events` | 10 | 91.51 (151/165) | 80.00 (100/125) | 88.23 (60/68) | 92.07 (151/164) |
| `src/screens/friends` | 6 | 95.58 (173/181) | 80.76 (105/130) | 94.38 (84/89) | 95.90 (164/171) |
| `src/screens/main` | 28 | 98.16 (748/762) | 94.79 (455/480) | 97.70 (255/261) | 98.22 (720/733) |
| `src/screens/me` | 11 | 88.00 (286/325) | 79.38 (154/194) | 88.97 (113/127) | 87.61 (276/315) |
| `src/screens/menus` | 1 | 100.00 (34/34) | 91.17 (31/34) | 100.00 (18/18) | 100.00 (30/30) |
| `src/screens/onboarding` | 19 | 96.53 (279/289) | 92.08 (128/139) | 95.83 (115/120) | 96.41 (269/279) |
| `src/screens/party` | 13 | 93.46 (286/306) | 84.34 (237/281) | 94.66 (142/150) | 94.09 (271/288) |
| `src/screens/party/form` | 11 | 96.19 (329/342) | 81.85 (221/270) | 94.48 (120/127) | 97.16 (309/318) |
| `src/screens/place-map` | 1 | 96.29 (26/27) | 83.33 (15/18) | 83.33 (5/6) | 96.29 (26/27) |
| `src/screens/places` | 1 | 96.66 (29/30) | 90.00 (18/20) | 90.90 (10/11) | 96.66 (29/30) |
| `src/screens/quests` | 1 | 100.00 (23/23) | 92.30 (24/26) | 100.00 (11/11) | 100.00 (20/20) |
| `src/screens/room` | 9 | 97.87 (323/330) | 92.27 (251/272) | 97.29 (144/148) | 97.77 (307/314) |
| `src/screens/shell` | 3 | 100.00 (22/22) | 100.00 (10/10) | 100.00 (9/9) | 100.00 (22/22) |
| `src/screens/timetable` | 3 | 94.44 (119/126) | 87.64 (78/89) | 96.77 (60/62) | 94.11 (112/119) |
| `src/session` | 3 | 97.36 (74/76) | 88.67 (47/53) | 100.00 (25/25) | 97.29 (72/74) |
| `src/storage` | 6 | 83.06 (103/124) | 85.95 (104/121) | 86.84 (33/38) | 85.71 (102/119) |
| **total** | 383 | 93.91 (8068/8591) | 86.46 (5297/6126) | 93.89 (3185/3392) | 94.14 (7569/8040) |

## 3. Coverage per file

Every measured file (section 1), by path. The file sets of 2.1's coverage goals sum these files; the sets' figures are in 2.2, File-set goals. Whole suite, `pnpm test:cov`.

### 3.1 main-server

200 files.

| File | Statements % | Branches % | Functions % | Lines % |
|---|---:|---:|---:|---:|
| `src/administrators/administrators.controller.ts` | 100.00 (6/6) | — (0/0) | 100.00 (5/5) | 100.00 (5/5) |
| `src/administrators/administrators.module.ts` | 100.00 (2/2) | — (0/0) | — (0/0) | 100.00 (2/2) |
| `src/administrators/administrators.service.ts` | 100.00 (25/25) | 90.00 (9/10) | 100.00 (11/11) | 100.00 (24/24) |
| `src/administrators/dto/administrator.dto.ts` | 100.00 (1/1) | — (0/0) | 100.00 (1/1) | 100.00 (1/1) |
| `src/administrators/dto/register-administrator.dto.ts` | 100.00 (1/1) | — (0/0) | — (0/0) | 100.00 (1/1) |
| `src/app.module.ts` | 100.00 (3/3) | 100.00 (2/2) | 100.00 (1/1) | 100.00 (3/3) |
| `src/assistant/adapter.ts` | 93.75 (45/48) | 94.44 (34/36) | 93.75 (15/16) | 93.18 (41/44) |
| `src/assistant/assistant.controller.ts` | 100.00 (4/4) | 50.00 (1/2) | 100.00 (2/2) | 100.00 (4/4) |
| `src/assistant/assistant.module.ts` | 66.66 (2/3) | — (0/0) | 0.00 (0/1) | 66.66 (2/3) |
| `src/assistant/assistant.service.ts` | 100.00 (31/31) | 100.00 (4/4) | 100.00 (4/4) | 100.00 (31/31) |
| `src/assistant/chat/chat-assistant.ts` | 100.00 (2/2) | — (0/0) | 100.00 (2/2) | 100.00 (2/2) |
| `src/assistant/dto/assistant-messages.dto.ts` | 100.00 (13/13) | 100.00 (6/6) | 100.00 (6/6) | 100.00 (11/11) |
| `src/assistant/feature.ts` | 100.00 (6/6) | — (0/0) | 100.00 (3/3) | 100.00 (5/5) |
| `src/assistant/found-ids.ts` | 100.00 (8/8) | 100.00 (2/2) | 100.00 (4/4) | 100.00 (7/7) |
| `src/assistant/korea-time.ts` | 100.00 (8/8) | — (0/0) | 100.00 (4/4) | 100.00 (8/8) |
| `src/assistant/others-text.ts` | 83.33 (5/6) | 50.00 (1/2) | 100.00 (1/1) | 83.33 (5/6) |
| `src/assistant/proposal.ts` | 100.00 (10/10) | 100.00 (6/6) | 100.00 (6/6) | 100.00 (8/8) |
| `src/assistant/tools/fresh-ids.ts` | 55.55 (5/9) | 25.00 (1/4) | 40.00 (2/5) | 66.66 (4/6) |
| `src/assistant/tools/get-menus.ts` | 100.00 (17/17) | 91.66 (11/12) | 100.00 (10/10) | 100.00 (16/16) |
| `src/assistant/tools/get-shuttle.ts` | 100.00 (9/9) | 100.00 (4/4) | 100.00 (3/3) | 100.00 (9/9) |
| `src/assistant/tools/propose-quest.ts` | 97.89 (93/95) | 91.00 (91/100) | 100.00 (21/21) | 97.72 (86/88) |
| `src/assistant/tools/resolve-friend.ts` | 100.00 (10/10) | — (0/0) | 100.00 (5/5) | 100.00 (9/9) |
| `src/assistant/tools/resolve-global-event.ts` | 100.00 (12/12) | 84.61 (11/13) | 100.00 (5/5) | 100.00 (12/12) |
| `src/assistant/tools/resolve-place.ts` | 100.00 (7/7) | — (0/0) | 100.00 (3/3) | 100.00 (7/7) |
| `src/assistant/tools/resolved.ts` | 100.00 (11/11) | 100.00 (8/8) | 100.00 (3/3) | 100.00 (10/10) |
| `src/assistant/tools/search-global-events.ts` | 100.00 (21/21) | 81.25 (13/16) | 100.00 (6/6) | 100.00 (21/21) |
| `src/assistant/tools/search-recruiting-quests.ts` | 96.77 (30/31) | 78.12 (25/32) | 100.00 (11/11) | 96.77 (30/31) |
| `src/assistant/tools/show-global-events.ts` | 100.00 (9/9) | — (0/0) | 100.00 (4/4) | 100.00 (7/7) |
| `src/assistant/tools/show-on-map.ts` | 100.00 (5/5) | 100.00 (2/2) | 100.00 (2/2) | 100.00 (5/5) |
| `src/assistant/tools/show-quests.ts` | 100.00 (9/9) | — (0/0) | 100.00 (4/4) | 100.00 (7/7) |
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
| `src/auth/sessions.service.ts` | 95.00 (19/20) | 100.00 (2/2) | 85.71 (6/7) | 94.73 (18/19) |
| `src/auth/worker.guard.ts` | 100.00 (10/10) | 83.33 (5/6) | 100.00 (3/3) | 100.00 (10/10) |
| `src/collection/admin-collection.controller.ts` | 100.00 (3/3) | — (0/0) | 100.00 (2/2) | 100.00 (3/3) |
| `src/collection/collection.controller.ts` | 100.00 (4/4) | 50.00 (1/2) | 100.00 (2/2) | 100.00 (4/4) |
| `src/collection/collection.module.ts` | 100.00 (2/2) | — (0/0) | — (0/0) | 100.00 (2/2) |
| `src/collection/collection.service.ts` | 100.00 (10/10) | 88.88 (8/9) | 100.00 (6/6) | 100.00 (10/10) |
| `src/collection/dto/collection-failed.dto.ts` | 100.00 (1/1) | — (0/0) | — (0/0) | 100.00 (1/1) |
| `src/collection/dto/collection-status.dto.ts` | — (0/0) | — (0/0) | — (0/0) | — (0/0) |
| `src/common/administrator-only.decorator.ts` | 100.00 (2/2) | — (0/0) | 100.00 (1/1) | 100.00 (1/1) |
| `src/common/allow-before-onboarding.decorator.ts` | 100.00 (4/4) | — (0/0) | 100.00 (2/2) | 100.00 (3/3) |
| `src/common/campus-boundary.module.ts` | 100.00 (3/3) | — (0/0) | 100.00 (1/1) | 100.00 (3/3) |
| `src/common/campus-boundary.ts` | 100.00 (7/7) | 100.00 (2/2) | 100.00 (4/4) | 100.00 (6/6) |
| `src/common/current-administrator.decorator.ts` | 100.00 (2/2) | — (0/0) | 100.00 (1/1) | 100.00 (2/2) |
| `src/common/current-user.decorator.ts` | 100.00 (2/2) | — (0/0) | 100.00 (1/1) | 100.00 (2/2) |
| `src/common/degrees-query.ts` | 100.00 (3/3) | — (0/0) | — (0/0) | 100.00 (3/3) |
| `src/common/geometry.ts` | 100.00 (25/25) | 90.00 (9/10) | 100.00 (5/5) | 100.00 (25/25) |
| `src/common/http-adapter.ts` | 100.00 (1/1) | — (0/0) | 100.00 (1/1) | 100.00 (1/1) |
| `src/common/json-body-limit.ts` | 100.00 (1/1) | — (0/0) | — (0/0) | 100.00 (1/1) |
| `src/common/match-server-only.decorator.ts` | 100.00 (2/2) | — (0/0) | 100.00 (1/1) | 100.00 (1/1) |
| `src/common/messaging.module.ts` | 100.00 (4/4) | — (0/0) | 100.00 (2/2) | 100.00 (4/4) |
| `src/common/messaging.ts` | 100.00 (1/1) | — (0/0) | 100.00 (1/1) | 100.00 (1/1) |
| `src/common/prisma.module.ts` | 100.00 (2/2) | — (0/0) | — (0/0) | 100.00 (2/2) |
| `src/common/prisma.service.ts` | 100.00 (5/5) | 50.00 (1/2) | 100.00 (3/3) | 100.00 (5/5) |
| `src/common/public.decorator.ts` | 100.00 (2/2) | — (0/0) | 100.00 (1/1) | 100.00 (1/1) |
| `src/common/redis-idempotency.store.ts` | 100.00 (19/19) | 100.00 (4/4) | 100.00 (6/6) | 100.00 (19/19) |
| `src/common/redis.module.ts` | 100.00 (5/5) | — (0/0) | 100.00 (3/3) | 100.00 (5/5) |
| `src/common/route-access.ts` | 100.00 (2/2) | 100.00 (2/2) | 100.00 (1/1) | 100.00 (2/2) |
| `src/common/seed-directory.ts` | 100.00 (2/2) | — (0/0) | 100.00 (1/1) | 100.00 (2/2) |
| `src/common/settings.ts` | 95.00 (19/20) | 100.00 (4/4) | 100.00 (11/11) | 94.44 (17/18) |
| `src/common/signals.module.ts` | 100.00 (2/2) | — (0/0) | — (0/0) | 100.00 (2/2) |
| `src/common/signals.service.ts` | 87.50 (7/8) | 100.00 (6/6) | 66.66 (2/3) | 87.50 (7/8) |
| `src/common/worker-only.decorator.ts` | 100.00 (2/2) | — (0/0) | 100.00 (1/1) | 100.00 (1/1) |
| `src/demo-seed.ts` | 0.00 (0/29) | 0.00 (0/6) | 0.00 (0/4) | 0.00 (0/29) |
| `src/demo-walk.ts` | 0.00 (0/31) | 0.00 (0/14) | 0.00 (0/5) | 0.00 (0/30) |
| `src/demo/demo-data.ts` | 100.00 (7/7) | — (0/0) | 100.00 (1/1) | 100.00 (7/7) |
| `src/demo/demo-quests.ts` | 100.00 (1/1) | — (0/0) | — (0/0) | 100.00 (1/1) |
| `src/demo/demo.seed.ts` | 97.26 (71/73) | 76.92 (20/26) | 100.00 (26/26) | 97.14 (68/70) |
| `src/demo/walk.ts` | 96.96 (32/33) | 71.42 (15/21) | 100.00 (11/11) | 96.55 (28/29) |
| `src/friends/admin-friends.controller.ts` | 100.00 (7/7) | — (0/0) | 100.00 (5/5) | 100.00 (7/7) |
| `src/friends/admin-friends.service.ts` | 100.00 (27/27) | 84.21 (16/19) | 100.00 (10/10) | 100.00 (25/25) |
| `src/friends/dto/friends.dto.ts` | 100.00 (6/6) | 50.00 (1/2) | 100.00 (3/3) | 100.00 (6/6) |
| `src/friends/friends.controller.ts` | 100.00 (12/12) | 50.00 (1/2) | 100.00 (10/10) | 100.00 (12/12) |
| `src/friends/friends.module.ts` | 100.00 (2/2) | — (0/0) | — (0/0) | 100.00 (2/2) |
| `src/friends/friends.service.ts` | 100.00 (108/108) | 100.00 (44/44) | 100.00 (36/36) | 100.00 (106/106) |
| `src/global-events/admin-global-events.controller.ts` | 100.00 (9/9) | — (0/0) | 100.00 (8/8) | 100.00 (9/9) |
| `src/global-events/dto/change-global-event.dto.ts` | 100.00 (11/11) | 100.00 (7/7) | 100.00 (3/3) | 100.00 (11/11) |
| `src/global-events/dto/events-collected.dto.ts` | 100.00 (7/7) | — (0/0) | 100.00 (4/4) | 100.00 (6/6) |
| `src/global-events/dto/global-event.dto.ts` | 100.00 (5/5) | 93.75 (15/16) | 100.00 (4/4) | 100.00 (5/5) |
| `src/global-events/dto/stored-event-posts.dto.ts` | 100.00 (1/1) | — (0/0) | — (0/0) | 100.00 (1/1) |
| `src/global-events/global-events.controller.ts` | 100.00 (6/6) | 50.00 (1/2) | 100.00 (4/4) | 100.00 (6/6) |
| `src/global-events/global-events.module.ts` | 100.00 (2/2) | — (0/0) | — (0/0) | 100.00 (2/2) |
| `src/global-events/global-events.service.ts` | 98.82 (84/85) | 96.87 (62/64) | 100.00 (35/35) | 98.70 (76/77) |
| `src/global-events/named-place.ts` | 100.00 (84/84) | 100.00 (39/39) | 100.00 (32/32) | 100.00 (69/69) |
| `src/health/health.controller.ts` | 100.00 (10/10) | — (0/0) | 100.00 (5/5) | 100.00 (10/10) |
| `src/health/health.module.ts` | 100.00 (2/2) | — (0/0) | — (0/0) | 100.00 (2/2) |
| `src/invite-links/asset-links.controller.ts` | 100.00 (4/4) | — (0/0) | 100.00 (2/2) | 100.00 (4/4) |
| `src/invite-links/dto/invite-links.dto.ts` | — (0/0) | — (0/0) | — (0/0) | — (0/0) |
| `src/invite-links/invite-links.controller.ts` | 100.00 (6/6) | 50.00 (1/2) | 100.00 (4/4) | 100.00 (6/6) |
| `src/invite-links/invite-links.module.ts` | 100.00 (2/2) | — (0/0) | — (0/0) | 100.00 (2/2) |
| `src/invite-links/invite-links.service.ts` | 100.00 (36/36) | 100.00 (16/16) | 100.00 (11/11) | 100.00 (36/36) |
| `src/load-seed.ts` | 100.00 (1/1) | 100.00 (1/1) | 100.00 (1/1) | 100.00 (1/1) |
| `src/lobby/dto/lobby.dto.ts` | — (0/0) | — (0/0) | — (0/0) | — (0/0) |
| `src/lobby/lobby.controller.ts` | 100.00 (4/4) | 50.00 (1/2) | 100.00 (2/2) | 100.00 (4/4) |
| `src/lobby/lobby.module.ts` | 100.00 (2/2) | — (0/0) | — (0/0) | 100.00 (2/2) |
| `src/lobby/lobby.service.ts` | 100.00 (5/5) | 50.00 (1/2) | 100.00 (2/2) | 100.00 (5/5) |
| `src/location-sharing/dto/position.dto.ts` | 100.00 (1/1) | — (0/0) | — (0/0) | 100.00 (1/1) |
| `src/location-sharing/dto/switch.dto.ts` | 100.00 (1/1) | — (0/0) | — (0/0) | 100.00 (1/1) |
| `src/location-sharing/location-sharing.controller.ts` | 100.00 (6/6) | 50.00 (1/2) | 100.00 (4/4) | 100.00 (6/6) |
| `src/location-sharing/location-sharing.module.ts` | 100.00 (2/2) | — (0/0) | — (0/0) | 100.00 (2/2) |
| `src/location-sharing/location-sharing.service.ts` | 100.00 (39/39) | 100.00 (12/12) | 100.00 (9/9) | 100.00 (37/37) |
| `src/location-sharing/position-store.ts` | 100.00 (17/17) | 100.00 (6/6) | 100.00 (6/6) | 100.00 (16/16) |
| `src/location-sharing/visibility.service.ts` | 100.00 (45/45) | 100.00 (14/14) | 100.00 (16/16) | 100.00 (40/40) |
| `src/main.ts` | 0.00 (0/6) | — (0/0) | 0.00 (0/1) | 0.00 (0/6) |
| `src/matching/dto/match-server-calls.dto.ts` | 100.00 (7/7) | — (0/0) | 100.00 (1/1) | 100.00 (7/7) |
| `src/matching/dto/matching-request.dto.ts` | 100.00 (2/2) | — (0/0) | — (0/0) | 100.00 (2/2) |
| `src/matching/match-server.ts` | 100.00 (27/27) | 100.00 (16/16) | 100.00 (3/3) | 100.00 (27/27) |
| `src/matching/matches.controller.ts` | 100.00 (4/4) | 50.00 (1/2) | 100.00 (2/2) | 100.00 (4/4) |
| `src/matching/matching.controller.ts` | 100.00 (10/10) | 50.00 (1/2) | 100.00 (8/8) | 100.00 (10/10) |
| `src/matching/matching.module.ts` | 100.00 (2/2) | — (0/0) | — (0/0) | 100.00 (2/2) |
| `src/matching/matching.service.ts` | 100.00 (69/69) | 100.00 (26/26) | 100.00 (17/17) | 100.00 (67/67) |
| `src/menus/dto/menus-collected.dto.ts` | 100.00 (8/8) | — (0/0) | 100.00 (4/4) | 100.00 (6/6) |
| `src/menus/dto/restaurant-menus.dto.ts` | 100.00 (6/6) | 100.00 (2/2) | 100.00 (4/4) | 100.00 (6/6) |
| `src/menus/menus.controller.ts` | 100.00 (5/5) | 50.00 (1/2) | 100.00 (3/3) | 100.00 (5/5) |
| `src/menus/menus.module.ts` | 100.00 (2/2) | — (0/0) | — (0/0) | 100.00 (2/2) |
| `src/menus/menus.service.ts` | 100.00 (23/23) | 50.00 (1/2) | 100.00 (13/13) | 100.00 (21/21) |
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
| `src/parties/parties.service.ts` | 100.00 (91/91) | 100.00 (36/36) | 100.00 (25/25) | 100.00 (89/89) |
| `src/parties/refusals.ts` | 100.00 (12/12) | 100.00 (1/1) | 100.00 (6/6) | 100.00 (10/10) |
| `src/places/admin-places.controller.ts` | 100.00 (3/3) | — (0/0) | 100.00 (2/2) | 100.00 (3/3) |
| `src/places/dto/admin-place.dto.ts` | 100.00 (2/2) | — (0/0) | 100.00 (1/1) | 100.00 (2/2) |
| `src/places/dto/place-at.dto.ts` | 100.00 (1/1) | — (0/0) | — (0/0) | 100.00 (1/1) |
| `src/places/dto/place.dto.ts` | 100.00 (1/1) | — (0/0) | 100.00 (1/1) | 100.00 (1/1) |
| `src/places/place-lookup.ts` | 100.00 (34/34) | 96.00 (24/25) | 100.00 (7/7) | 100.00 (33/33) |
| `src/places/place-outlines.ts` | 100.00 (57/57) | 100.00 (26/26) | 100.00 (20/20) | 100.00 (48/48) |
| `src/places/places.controller.ts` | 100.00 (7/7) | 75.00 (3/4) | 100.00 (4/4) | 100.00 (7/7) |
| `src/places/places.module.ts` | 100.00 (2/2) | — (0/0) | — (0/0) | 100.00 (2/2) |
| `src/places/places.seed.ts` | 100.00 (46/46) | 100.00 (6/6) | 100.00 (18/18) | 100.00 (41/41) |
| `src/places/places.service.ts` | 100.00 (19/19) | 92.85 (13/14) | 100.00 (8/8) | 100.00 (16/16) |
| `src/quests/class-quests.service.ts` | 100.00 (26/26) | 80.95 (17/21) | 100.00 (12/12) | 100.00 (23/23) |
| `src/quests/clock.ts` | 100.00 (3/3) | — (0/0) | 100.00 (1/1) | 100.00 (2/2) |
| `src/quests/dto/quest-requests.dto.ts` | 100.00 (13/13) | 100.00 (4/4) | 100.00 (2/2) | 100.00 (13/13) |
| `src/quests/dto/quest.dto.ts` | 100.00 (30/30) | 89.18 (33/37) | 100.00 (12/12) | 100.00 (28/28) |
| `src/quests/dto/waiting.dto.ts` | 100.00 (5/5) | — (0/0) | 100.00 (2/2) | 100.00 (5/5) |
| `src/quests/invitations.controller.ts` | 100.00 (9/9) | 50.00 (1/2) | 100.00 (7/7) | 100.00 (9/9) |
| `src/quests/invitations.service.ts` | 97.95 (48/49) | 94.44 (17/18) | 100.00 (15/15) | 97.82 (45/46) |
| `src/quests/join-requests.controller.ts` | 100.00 (9/9) | 50.00 (1/2) | 100.00 (7/7) | 100.00 (9/9) |
| `src/quests/join-requests.service.ts` | 95.45 (63/66) | 88.46 (23/26) | 100.00 (17/17) | 95.23 (60/63) |
| `src/quests/leader.service.ts` | 100.00 (50/50) | 100.00 (29/29) | 100.00 (15/15) | 100.00 (48/48) |
| `src/quests/matching-quests.service.ts` | 97.05 (33/34) | 94.44 (17/18) | 100.00 (13/13) | 96.87 (31/32) |
| `src/quests/quests.controller.ts` | 100.00 (22/22) | — (0/0) | 100.00 (17/17) | 100.00 (22/22) |
| `src/quests/quests.module.ts` | 100.00 (2/2) | — (0/0) | — (0/0) | 100.00 (2/2) |
| `src/quests/quests.service.ts` | 98.93 (93/94) | 98.14 (53/54) | 100.00 (33/33) | 98.86 (87/88) |
| `src/quests/recruiting.service.ts` | 100.00 (49/49) | 96.42 (27/28) | 100.00 (13/13) | 100.00 (44/44) |
| `src/quests/refusals.ts` | 100.00 (14/14) | 100.00 (1/1) | 100.00 (7/7) | 100.00 (11/11) |
| `src/quests/sub-quests.service.ts` | 100.00 (31/31) | 100.00 (6/6) | 100.00 (14/14) | 100.00 (30/30) |
| `src/seed.ts` | 0.00 (0/10) | 0.00 (0/2) | 0.00 (0/1) | 0.00 (0/10) |
| `src/shuttle/dto/shuttle-route.dto.ts` | 100.00 (2/2) | — (0/0) | 100.00 (1/1) | 100.00 (2/2) |
| `src/shuttle/dto/shuttle-stops-collected.dto.ts` | 100.00 (2/2) | — (0/0) | — (0/0) | 100.00 (2/2) |
| `src/shuttle/dto/shuttle-vehicle.dto.ts` | 100.00 (1/1) | — (0/0) | — (0/0) | 100.00 (1/1) |
| `src/shuttle/dto/shuttle-vehicles-collected.dto.ts` | 100.00 (4/4) | — (0/0) | 100.00 (2/2) | 100.00 (3/3) |
| `src/shuttle/shuttle.controller.ts` | 100.00 (7/7) | 50.00 (1/2) | 100.00 (5/5) | 100.00 (7/7) |
| `src/shuttle/shuttle.module.ts` | 100.00 (2/2) | — (0/0) | — (0/0) | 100.00 (2/2) |
| `src/shuttle/shuttle.seed.ts` | 95.65 (22/23) | 50.00 (1/2) | 100.00 (10/10) | 94.73 (18/19) |
| `src/shuttle/shuttle.service.ts` | 95.83 (46/48) | 85.71 (12/14) | 94.73 (18/19) | 95.34 (41/43) |
| `src/timetable/dto/save-class.dto.ts` | 100.00 (11/11) | 100.00 (7/7) | 100.00 (6/6) | 100.00 (10/10) |
| `src/timetable/dto/timetable.dto.ts` | 100.00 (14/14) | 83.33 (5/6) | 100.00 (10/10) | 100.00 (11/11) |
| `src/timetable/timetable.controller.ts` | 100.00 (8/8) | 50.00 (1/2) | 100.00 (6/6) | 100.00 (8/8) |
| `src/timetable/timetable.module.ts` | 100.00 (2/2) | — (0/0) | — (0/0) | 100.00 (2/2) |
| `src/timetable/timetable.service.ts` | 97.43 (38/39) | 87.50 (14/16) | 100.00 (16/16) | 97.14 (34/35) |
| `src/users/dto/complete-onboarding.dto.ts` | 100.00 (1/1) | — (0/0) | — (0/0) | 100.00 (1/1) |
| `src/users/dto/onboarding.dto.ts` | — (0/0) | — (0/0) | — (0/0) | — (0/0) |
| `src/users/dto/profile.dto.ts` | 100.00 (1/1) | — (0/0) | 100.00 (1/1) | 100.00 (1/1) |
| `src/users/dto/update-profile.dto.ts` | 100.00 (8/8) | — (0/0) | 100.00 (5/5) | 100.00 (7/7) |
| `src/users/dto/user.dto.ts` | — (0/0) | — (0/0) | — (0/0) | — (0/0) |
| `src/users/friend-id.ts` | 100.00 (4/4) | — (0/0) | 100.00 (2/2) | 100.00 (3/3) |
| `src/users/users.controller.ts` | 100.00 (8/8) | 50.00 (1/2) | 100.00 (5/5) | 100.00 (8/8) |
| `src/users/users.module.ts` | 100.00 (2/2) | — (0/0) | — (0/0) | 100.00 (2/2) |
| `src/users/users.service.ts` | 96.42 (27/28) | 90.00 (18/20) | 100.00 (11/11) | 96.42 (27/28) |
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

35 files.

| File | Statements % | Branches % | Functions % | Lines % |
|---|---:|---:|---:|---:|
| `src/app.module.ts` | 100.00 (2/2) | — (0/0) | — (0/0) | 100.00 (2/2) |
| `src/collect-sources.ts` | 100.00 (19/19) | 87.50 (7/8) | 100.00 (5/5) | 100.00 (17/17) |
| `src/collect.ts` | 0.00 (0/7) | 0.00 (0/4) | 0.00 (0/1) | 0.00 (0/7) |
| `src/common/collector.ts` | 100.00 (11/11) | 50.00 (2/4) | 100.00 (2/2) | 100.00 (11/11) |
| `src/common/main-server.module.ts` | 100.00 (2/2) | — (0/0) | — (0/0) | 100.00 (2/2) |
| `src/common/main-server.ts` | 94.28 (33/35) | 62.50 (5/8) | 88.88 (8/9) | 97.05 (33/34) |
| `src/common/page-fetcher.module.ts` | 100.00 (2/2) | — (0/0) | — (0/0) | 100.00 (2/2) |
| `src/common/page-fetcher.ts` | 100.00 (21/21) | 100.00 (4/4) | 100.00 (6/6) | 100.00 (19/19) |
| `src/common/seoul-day.ts` | 100.00 (2/2) | — (0/0) | 100.00 (1/1) | 100.00 (2/2) |
| `src/common/settings.ts` | 100.00 (2/2) | — (0/0) | — (0/0) | 100.00 (2/2) |
| `src/demo-menus.ts` | 0.00 (0/12) | 0.00 (0/6) | 0.00 (0/1) | 0.00 (0/12) |
| `src/event/dto/events-collected.dto.ts` | 100.00 (1/1) | — (0/0) | — (0/0) | 100.00 (1/1) |
| `src/event/dto/stored-event-posts.dto.ts` | 100.00 (1/1) | — (0/0) | — (0/0) | 100.00 (1/1) |
| `src/event/event-list-page.parser.ts` | 100.00 (14/14) | 92.85 (13/14) | 100.00 (2/2) | 100.00 (14/14) |
| `src/event/event-page.parser.ts` | 97.67 (42/43) | 96.00 (24/25) | 100.00 (10/10) | 97.67 (42/43) |
| `src/event/event-time.ts` | 96.66 (58/60) | 90.90 (80/88) | 100.00 (6/6) | 96.66 (58/60) |
| `src/event/event.collector.ts` | 100.00 (62/62) | 95.83 (23/24) | 100.00 (14/14) | 100.00 (58/58) |
| `src/event/event.module.ts` | 100.00 (2/2) | — (0/0) | — (0/0) | 100.00 (2/2) |
| `src/event/events-list.ts` | 100.00 (4/4) | — (0/0) | 100.00 (3/3) | 100.00 (4/4) |
| `src/health/health.controller.ts` | 100.00 (9/9) | 100.00 (2/2) | 100.00 (4/4) | 100.00 (9/9) |
| `src/health/health.module.ts` | 100.00 (2/2) | — (0/0) | — (0/0) | 100.00 (2/2) |
| `src/main.ts` | 0.00 (0/5) | — (0/0) | 0.00 (0/1) | 0.00 (0/5) |
| `src/menu/dto/menus-collected.dto.ts` | 100.00 (2/2) | — (0/0) | — (0/0) | 100.00 (2/2) |
| `src/menu/menu-line.ts` | 100.00 (19/19) | 100.00 (20/20) | 100.00 (7/7) | 100.00 (19/19) |
| `src/menu/menu-page.parser.ts` | 100.00 (9/9) | 100.00 (4/4) | 100.00 (3/3) | 100.00 (9/9) |
| `src/menu/menu.collector.ts` | 100.00 (25/25) | 100.00 (2/2) | 100.00 (16/16) | 100.00 (20/20) |
| `src/menu/menu.module.ts` | 100.00 (2/2) | — (0/0) | — (0/0) | 100.00 (2/2) |
| `src/menu/saved-menus.ts` | 100.00 (22/22) | 50.00 (5/10) | 100.00 (9/9) | 100.00 (20/20) |
| `src/menu/veterinary-menu-page.parser.ts` | 100.00 (21/21) | 100.00 (9/9) | 100.00 (8/8) | 100.00 (21/21) |
| `src/shuttle/dto/shuttle-stops-collected.dto.ts` | — (0/0) | — (0/0) | — (0/0) | — (0/0) |
| `src/shuttle/dto/shuttle-vehicles-collected.dto.ts` | — (0/0) | — (0/0) | — (0/0) | — (0/0) |
| `src/shuttle/route-page.parser.ts` | 100.00 (19/19) | 100.00 (11/11) | 100.00 (4/4) | 100.00 (19/19) |
| `src/shuttle/shuttle.collector.ts` | 100.00 (20/20) | — (0/0) | 100.00 (8/8) | 100.00 (20/20) |
| `src/shuttle/shuttle.module.ts` | 100.00 (2/2) | — (0/0) | — (0/0) | 100.00 (2/2) |
| `src/shuttle/vehicle-positions.parser.ts` | 100.00 (12/12) | 100.00 (11/11) | 100.00 (5/5) | 100.00 (12/12) |

### 3.5 admin

40 files.

| File | Statements % | Branches % | Functions % | Lines % |
|---|---:|---:|---:|---:|
| `src/app/(signed-in)/actions.ts` | 88.88 (8/9) | 66.66 (4/6) | 100.00 (1/1) | 88.88 (8/9) |
| `src/app/(signed-in)/administrators/actions.ts` | 83.33 (20/24) | 56.25 (9/16) | 100.00 (4/4) | 81.81 (18/22) |
| `src/app/(signed-in)/administrators/administrator-list.tsx` | 100.00 (7/7) | 100.00 (9/9) | 100.00 (4/4) | 100.00 (7/7) |
| `src/app/(signed-in)/administrators/page.tsx` | 100.00 (3/3) | — (0/0) | 100.00 (2/2) | 100.00 (2/2) |
| `src/app/(signed-in)/administrators/register-form.tsx` | 100.00 (9/9) | 100.00 (7/7) | 100.00 (2/2) | 100.00 (9/9) |
| `src/app/(signed-in)/collection/page.tsx` | 100.00 (12/12) | 83.33 (15/18) | 100.00 (5/5) | 100.00 (11/11) |
| `src/app/(signed-in)/events/[id]/actions.ts` | 90.62 (29/32) | 75.00 (24/32) | 100.00 (6/6) | 90.00 (27/30) |
| `src/app/(signed-in)/events/[id]/event-form.tsx` | 100.00 (33/33) | 96.55 (28/29) | 100.00 (17/17) | 100.00 (29/29) |
| `src/app/(signed-in)/events/[id]/page.tsx` | 93.75 (15/16) | 71.42 (15/21) | 100.00 (6/6) | 93.75 (15/16) |
| `src/app/(signed-in)/events/event-fields.tsx` | 100.00 (28/28) | 94.73 (18/19) | 100.00 (16/16) | 100.00 (28/28) |
| `src/app/(signed-in)/events/fields.ts` | 100.00 (28/28) | 97.77 (44/45) | 100.00 (8/8) | 100.00 (28/28) |
| `src/app/(signed-in)/events/new/actions.ts` | 70.58 (12/17) | 52.63 (10/19) | 100.00 (3/3) | 70.58 (12/17) |
| `src/app/(signed-in)/events/new/new-event-form.tsx` | 100.00 (17/17) | 100.00 (7/7) | 100.00 (5/5) | 100.00 (16/16) |
| `src/app/(signed-in)/events/new/page.tsx` | 100.00 (3/3) | — (0/0) | 100.00 (2/2) | 100.00 (2/2) |
| `src/app/(signed-in)/events/position-map.tsx` | 0.00 (0/25) | 0.00 (0/12) | 0.00 (0/4) | 0.00 (0/25) |
| `src/app/(signed-in)/layout.tsx` | 100.00 (1/1) | — (0/0) | 100.00 (1/1) | 100.00 (1/1) |
| `src/app/(signed-in)/page.tsx` | 100.00 (8/8) | 100.00 (12/12) | 100.00 (6/6) | 100.00 (8/8) |
| `src/app/(signed-in)/places/page.tsx` | 100.00 (3/3) | — (0/0) | 100.00 (2/2) | 100.00 (2/2) |
| `src/app/(signed-in)/places/places-map.tsx` | 0.00 (0/67) | 0.00 (0/22) | 0.00 (0/14) | 0.00 (0/66) |
| `src/app/(signed-in)/places/places-view.tsx` | 100.00 (29/29) | 86.66 (13/15) | 100.00 (17/17) | 100.00 (26/26) |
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
| `src/kakao-maps.ts` | 9.37 (3/32) | 33.33 (4/12) | 9.09 (1/11) | 9.37 (3/32) |
| `src/main-server.ts` | 84.61 (33/39) | 100.00 (17/17) | 70.00 (14/20) | 84.21 (32/38) |
| `src/seoul-time.ts` | 100.00 (7/7) | — (0/0) | 100.00 (4/4) | 100.00 (7/7) |
| `src/session.ts` | 95.45 (21/22) | 87.50 (7/8) | 100.00 (6/6) | 95.45 (21/22) |

### 3.6 mobile

383 files.

| File | Statements % | Branches % | Functions % | Lines % |
|---|---:|---:|---:|---:|
| `src/api/assistant-types.ts` | 92.30 (12/13) | 91.66 (11/12) | 83.33 (5/6) | 100.00 (11/11) |
| `src/api/client.ts` | 98.86 (87/88) | 100.00 (2/2) | 98.85 (86/87) | 98.86 (87/88) |
| `src/api/errors.ts` | 100.00 (6/6) | 100.00 (7/7) | 100.00 (2/2) | 100.00 (6/6) |
| `src/api/idempotency-key.ts` | 100.00 (6/6) | 50.00 (1/2) | 100.00 (2/2) | 100.00 (5/5) |
| `src/api/matching-types.ts` | — (0/0) | — (0/0) | — (0/0) | — (0/0) |
| `src/api/menu-types.ts` | — (0/0) | — (0/0) | — (0/0) | — (0/0) |
| `src/api/mock/answer.ts` | 100.00 (11/11) | 100.00 (8/8) | 100.00 (3/3) | 100.00 (11/11) |
| `src/api/mock/assistant.ts` | 63.04 (29/46) | 30.00 (9/30) | 63.15 (12/19) | 60.52 (23/38) |
| `src/api/mock/client.ts` | 93.10 (81/87) | 87.50 (7/8) | 92.30 (72/78) | 95.31 (61/64) |
| `src/api/mock/data/boards.ts` | 100.00 (17/17) | 70.00 (7/10) | 100.00 (7/7) | 100.00 (16/16) |
| `src/api/mock/data/finding.ts` | 100.00 (2/2) | — (0/0) | — (0/0) | 100.00 (2/2) |
| `src/api/mock/data/footprints.ts` | 100.00 (1/1) | — (0/0) | — (0/0) | 100.00 (1/1) |
| `src/api/mock/data/frame.ts` | 100.00 (3/3) | — (0/0) | 100.00 (1/1) | 100.00 (3/3) |
| `src/api/mock/data/friends.ts` | 100.00 (15/15) | 100.00 (8/8) | 100.00 (4/4) | 100.00 (14/14) |
| `src/api/mock/data/menus.ts` | 100.00 (12/12) | 100.00 (5/5) | 100.00 (7/7) | 100.00 (12/12) |
| `src/api/mock/data/past-quests.ts` | 100.00 (5/5) | — (0/0) | — (0/0) | 100.00 (5/5) |
| `src/api/mock/data/places.ts` | 100.00 (2/2) | — (0/0) | 100.00 (1/1) | 100.00 (2/2) |
| `src/api/mock/data/quest-parts.ts` | 100.00 (15/15) | — (0/0) | 100.00 (3/3) | 100.00 (15/15) |
| `src/api/mock/data/quests.ts` | 100.00 (11/11) | — (0/0) | 100.00 (1/1) | 100.00 (11/11) |
| `src/api/mock/data/room-parts.ts` | 100.00 (2/2) | — (0/0) | — (0/0) | 100.00 (2/2) |
| `src/api/mock/data/shuttle.ts` | 85.71 (6/7) | 50.00 (1/2) | 100.00 (1/1) | 85.71 (6/7) |
| `src/api/mock/data/timetable.ts` | 100.00 (1/1) | — (0/0) | — (0/0) | 100.00 (1/1) |
| `src/api/mock/data/waiting.ts` | 100.00 (2/2) | — (0/0) | — (0/0) | 100.00 (2/2) |
| `src/api/mock/events.ts` | 13.15 (5/38) | 0.00 (0/21) | 20.00 (3/15) | 12.12 (4/33) |
| `src/api/mock/friendships.ts` | 76.92 (80/104) | 63.04 (29/46) | 91.66 (44/48) | 73.33 (66/90) |
| `src/api/mock/party.ts` | 24.00 (12/50) | 24.13 (7/29) | 34.37 (11/32) | 22.50 (9/40) |
| `src/api/mock/room.ts` | 43.63 (24/55) | 45.83 (11/24) | 30.76 (12/39) | 44.44 (20/45) |
| `src/api/mock/timetable.ts` | 92.98 (53/57) | 81.48 (22/27) | 100.00 (29/29) | 91.11 (41/45) |
| `src/api/mock/walking-route.ts` | 100.00 (21/21) | 100.00 (4/4) | 100.00 (4/4) | 100.00 (21/21) |
| `src/api/party-types.ts` | — (0/0) | — (0/0) | — (0/0) | — (0/0) |
| `src/api/queries.ts` | 100.00 (91/91) | 100.00 (2/2) | 100.00 (40/40) | 100.00 (75/75) |
| `src/api/query-client.ts` | 100.00 (3/3) | 100.00 (5/5) | 100.00 (2/2) | 100.00 (3/3) |
| `src/api/quest-parts-types.ts` | — (0/0) | — (0/0) | — (0/0) | — (0/0) |
| `src/api/quest-parts/build.ts` | — (0/0) | — (0/0) | — (0/0) | — (0/0) |
| `src/api/quest-parts/chat.ts` | 100.00 (7/7) | 100.00 (4/4) | 100.00 (3/3) | 100.00 (6/6) |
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
| `src/api/quest-parts/with-parts.ts` | 100.00 (51/51) | 93.33 (14/15) | 100.00 (33/33) | 100.00 (45/45) |
| `src/api/room-types.ts` | — (0/0) | — (0/0) | — (0/0) | — (0/0) |
| `src/api/screen-data.ts` | 100.00 (9/9) | 100.00 (2/2) | 100.00 (7/7) | 100.00 (6/6) |
| `src/api/server/answers.ts` | 100.00 (63/63) | 100.00 (107/107) | 100.00 (41/41) | 100.00 (60/60) |
| `src/api/server/assistant-client.ts` | 92.85 (13/14) | 94.11 (16/17) | 100.00 (7/7) | 92.30 (12/13) |
| `src/api/server/client.ts` | 97.72 (43/44) | 100.00 (4/4) | 97.14 (34/35) | 97.72 (43/44) |
| `src/api/server/event-client.ts` | 100.00 (11/11) | 100.00 (12/12) | 100.00 (8/8) | 100.00 (11/11) |
| `src/api/server/http.ts` | 96.96 (64/66) | 94.73 (54/57) | 100.00 (13/13) | 96.96 (64/66) |
| `src/api/server/menu-answers.ts` | 100.00 (7/7) | 100.00 (14/14) | 100.00 (3/3) | 100.00 (7/7) |
| `src/api/server/party-client.ts` | 100.00 (16/16) | 100.00 (13/13) | 100.00 (15/15) | 100.00 (15/15) |
| `src/api/server/room-client.ts` | 100.00 (28/28) | 88.88 (8/9) | 100.00 (25/25) | 100.00 (28/28) |
| `src/api/server/shuttle-answers.ts` | 100.00 (4/4) | 100.00 (8/8) | 100.00 (3/3) | 100.00 (4/4) |
| `src/api/server/waiting-answers.ts` | 100.00 (8/8) | 100.00 (17/17) | 100.00 (6/6) | 100.00 (8/8) |
| `src/api/servers.ts` | 100.00 (4/4) | 100.00 (5/5) | 100.00 (4/4) | 100.00 (4/4) |
| `src/api/shuttle-types.ts` | — (0/0) | — (0/0) | — (0/0) | — (0/0) |
| `src/api/types.ts` | — (0/0) | — (0/0) | — (0/0) | — (0/0) |
| `src/api/waiting-types.ts` | — (0/0) | — (0/0) | — (0/0) | — (0/0) |
| `src/api/walking-route-types.ts` | — (0/0) | — (0/0) | — (0/0) | — (0/0) |
| `src/app-providers.tsx` | 100.00 (2/2) | — (0/0) | 100.00 (1/1) | 100.00 (2/2) |
| `src/app/(signed-in)/(tabs)/_layout.tsx` | 100.00 (2/2) | — (0/0) | 100.00 (2/2) | 100.00 (2/2) |
| `src/app/(signed-in)/(tabs)/events.tsx` | 100.00 (4/4) | — (0/0) | 100.00 (2/2) | 100.00 (4/4) |
| `src/app/(signed-in)/(tabs)/main.tsx` | 100.00 (1/1) | — (0/0) | 100.00 (1/1) | 100.00 (1/1) |
| `src/app/(signed-in)/(tabs)/me.tsx` | 100.00 (3/3) | — (0/0) | 100.00 (2/2) | 100.00 (3/3) |
| `src/app/(signed-in)/(tabs)/party.tsx` | 100.00 (4/4) | 100.00 (5/5) | 100.00 (3/3) | 100.00 (4/4) |
| `src/app/(signed-in)/_layout.tsx` | 100.00 (22/22) | 100.00 (18/18) | 100.00 (6/6) | 100.00 (22/22) |
| `src/app/(signed-in)/boards/[board].tsx` | 100.00 (2/2) | 50.00 (1/2) | 100.00 (1/1) | 100.00 (2/2) |
| `src/app/(signed-in)/boards/index.tsx` | 100.00 (2/2) | 100.00 (2/2) | 100.00 (1/1) | 100.00 (2/2) |
| `src/app/(signed-in)/invite/[token].tsx` | 100.00 (2/2) | — (0/0) | 100.00 (1/1) | 100.00 (2/2) |
| `src/app/(signed-in)/map-sources.tsx` | 100.00 (1/1) | — (0/0) | 100.00 (1/1) | 100.00 (1/1) |
| `src/app/(signed-in)/matching.tsx` | 100.00 (1/1) | — (0/0) | 100.00 (1/1) | 100.00 (1/1) |
| `src/app/(signed-in)/me/friends/add.tsx` | 100.00 (1/1) | — (0/0) | 100.00 (1/1) | 100.00 (1/1) |
| `src/app/(signed-in)/me/friends/index.tsx` | 100.00 (1/1) | — (0/0) | 100.00 (1/1) | 100.00 (1/1) |
| `src/app/(signed-in)/me/friends/requests.tsx` | 100.00 (1/1) | — (0/0) | 100.00 (1/1) | 100.00 (1/1) |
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
| `src/app/_layout.tsx` | 0.00 (0/9) | 0.00 (0/6) | 0.00 (0/2) | 0.00 (0/9) |
| `src/app/catalogue.tsx` | 75.00 (3/4) | 50.00 (1/2) | 100.00 (1/1) | 75.00 (3/4) |
| `src/app/consent.tsx` | 100.00 (1/1) | 100.00 (2/2) | 100.00 (1/1) | 100.00 (1/1) |
| `src/app/index.tsx` | 100.00 (2/2) | — (0/0) | 100.00 (1/1) | 100.00 (2/2) |
| `src/app/legal/[document].tsx` | 100.00 (2/2) | 100.00 (2/2) | 100.00 (1/1) | 100.00 (2/2) |
| `src/app/map-check.tsx` | 66.66 (2/3) | 50.00 (1/2) | 100.00 (1/1) | 66.66 (2/3) |
| `src/app/ocr-check.tsx` | 0.00 (0/4) | 0.00 (0/2) | 0.00 (0/1) | 0.00 (0/4) |
| `src/app/onboarding.tsx` | 100.00 (1/1) | 100.00 (2/2) | 100.00 (1/1) | 100.00 (1/1) |
| `src/app/sign-in.tsx` | 100.00 (1/1) | 100.00 (2/2) | 100.00 (1/1) | 100.00 (1/1) |
| `src/auth/google.ts` | 96.15 (25/26) | 94.28 (33/35) | 100.00 (7/7) | 96.15 (25/26) |
| `src/auth/google.web.ts` | 0.00 (0/3) | — (0/0) | 0.00 (0/3) | 0.00 (0/3) |
| `src/auth/id-token.ts` | 96.96 (32/33) | 94.11 (16/17) | 100.00 (7/7) | 96.87 (31/32) |
| `src/auth/sign-in.ts` | 98.00 (49/50) | 92.30 (36/39) | 100.00 (10/10) | 98.00 (49/50) |
| `src/auth/tokens.ts` | 93.75 (15/16) | 100.00 (8/8) | 100.00 (5/5) | 93.75 (15/16) |
| `src/catalogue/basics.tsx` | 72.22 (13/18) | — (0/0) | 64.28 (9/14) | 81.25 (13/16) |
| `src/catalogue/composites.tsx` | 84.61 (22/26) | 0.00 (0/2) | 83.33 (10/12) | 84.61 (22/26) |
| `src/catalogue/layout.tsx` | 100.00 (3/3) | 100.00 (2/2) | 100.00 (2/2) | 100.00 (3/3) |
| `src/catalogue/screens.tsx` | 91.66 (22/24) | — (0/0) | 81.81 (9/11) | 91.66 (22/24) |
| `src/clock.ts` | 100.00 (2/2) | 100.00 (2/2) | 100.00 (2/2) | 100.00 (2/2) |
| `src/design-system/app-bar.tsx` | 100.00 (6/6) | 100.00 (13/13) | 100.00 (3/3) | 100.00 (6/6) |
| `src/design-system/avatar.tsx` | 92.85 (13/14) | 92.30 (12/13) | 100.00 (3/3) | 92.85 (13/14) |
| `src/design-system/badge.tsx` | 100.00 (5/5) | 100.00 (11/11) | 100.00 (1/1) | 100.00 (5/5) |
| `src/design-system/bottom-nav.tsx` | 100.00 (13/13) | 100.00 (21/21) | 100.00 (7/7) | 100.00 (13/13) |
| `src/design-system/bottom-sheet.tsx` | 100.00 (16/16) | 100.00 (6/6) | 100.00 (4/4) | 100.00 (16/16) |
| `src/design-system/button.tsx` | 100.00 (8/8) | 100.00 (26/26) | 100.00 (2/2) | 100.00 (8/8) |
| `src/design-system/card.ts` | 100.00 (1/1) | — (0/0) | — (0/0) | 100.00 (1/1) |
| `src/design-system/chat-input.tsx` | 100.00 (22/22) | 100.00 (19/19) | 100.00 (10/10) | 100.00 (22/22) |
| `src/design-system/chip-row.tsx` | 100.00 (6/6) | 100.00 (5/5) | 100.00 (4/4) | 100.00 (5/5) |
| `src/design-system/chip.tsx` | 100.00 (12/12) | 100.00 (22/22) | 100.00 (3/3) | 100.00 (12/12) |
| `src/design-system/day-tile.tsx` | 100.00 (5/5) | 100.00 (8/8) | 100.00 (1/1) | 100.00 (5/5) |
| `src/design-system/dialog.tsx` | 100.00 (4/4) | 100.00 (9/9) | 100.00 (1/1) | 100.00 (4/4) |
| `src/design-system/event-card.tsx` | 100.00 (7/7) | 100.00 (17/17) | 100.00 (5/5) | 100.00 (7/7) |
| `src/design-system/full-screen-panel.tsx` | 100.00 (3/3) | 100.00 (7/7) | 100.00 (1/1) | 100.00 (3/3) |
| `src/design-system/icon.tsx` | 94.73 (18/19) | 75.00 (9/12) | 100.00 (6/6) | 94.44 (17/18) |
| `src/design-system/index.ts` | — (0/0) | — (0/0) | — (0/0) | — (0/0) |
| `src/design-system/insets.ts` | 100.00 (2/2) | 100.00 (2/2) | 100.00 (1/1) | 100.00 (2/2) |
| `src/design-system/list-row.tsx` | 100.00 (12/12) | 100.00 (18/18) | 100.00 (6/6) | 100.00 (12/12) |
| `src/design-system/map-person.tsx` | 100.00 (10/10) | 100.00 (15/15) | 100.00 (2/2) | 100.00 (10/10) |
| `src/design-system/map-pin.tsx` | 100.00 (30/30) | 100.00 (38/38) | 100.00 (5/5) | 100.00 (30/30) |
| `src/design-system/overlay.tsx` | 100.00 (19/19) | 100.00 (4/4) | 100.00 (8/8) | 100.00 (19/19) |
| `src/design-system/search-field.tsx` | 100.00 (3/3) | 100.00 (3/3) | 100.00 (2/2) | 100.00 (3/3) |
| `src/design-system/segmented-tabs.tsx` | 100.00 (7/7) | 100.00 (13/13) | 100.00 (3/3) | 100.00 (7/7) |
| `src/design-system/side-panel.tsx` | 100.00 (7/7) | 100.00 (2/2) | 100.00 (1/1) | 100.00 (7/7) |
| `src/design-system/states.tsx` | 100.00 (4/4) | 100.00 (2/2) | 100.00 (3/3) | 100.00 (4/4) |
| `src/design-system/switch.tsx` | 100.00 (3/3) | 100.00 (3/3) | 100.00 (2/2) | 100.00 (3/3) |
| `src/design-system/text-field.tsx` | 100.00 (8/8) | 100.00 (18/18) | 100.00 (3/3) | 100.00 (8/8) |
| `src/design-system/toast.tsx` | 97.67 (42/43) | 90.47 (19/21) | 100.00 (18/18) | 97.29 (36/37) |
| `src/design-system/tokens.ts` | 100.00 (17/17) | — (0/0) | — (0/0) | 100.00 (17/17) |
| `src/design-system/use-slide.ts` | 100.00 (19/19) | 100.00 (20/20) | 100.00 (5/5) | 100.00 (18/18) |
| `src/dev-settings.ts` | 100.00 (20/20) | 100.00 (20/20) | 100.00 (10/10) | 100.00 (19/19) |
| `src/features/assistant/use-chat.ts` | 96.55 (56/58) | 93.75 (15/16) | 100.00 (17/17) | 96.29 (52/54) |
| `src/features/dining/adapter.ts` | 98.11 (52/53) | 92.85 (39/42) | 100.00 (23/23) | 97.72 (43/44) |
| `src/features/dining/restaurant-places.ts` | 100.00 (1/1) | — (0/0) | — (0/0) | 100.00 (1/1) |
| `src/features/dining/use-dining.ts` | 100.00 (12/12) | 100.00 (8/8) | 100.00 (4/4) | 100.00 (12/12) |
| `src/features/events/adapter.ts` | 97.91 (47/48) | 90.74 (49/54) | 100.00 (25/25) | 97.72 (43/44) |
| `src/features/events/matching-watch.tsx` | 96.00 (24/25) | 75.00 (9/12) | 100.00 (6/6) | 95.45 (21/22) |
| `src/features/events/use-events.ts` | 100.00 (5/5) | 50.00 (9/18) | 100.00 (4/4) | 100.00 (5/5) |
| `src/features/footprints/adapter.ts` | 100.00 (7/7) | 100.00 (6/6) | 100.00 (2/2) | 100.00 (7/7) |
| `src/features/footprints/use-footprints.ts` | 100.00 (1/1) | 100.00 (2/2) | 100.00 (1/1) | 100.00 (1/1) |
| `src/features/friends/adapter.ts` | 100.00 (22/22) | 100.00 (28/28) | 100.00 (13/13) | 100.00 (19/19) |
| `src/features/friends/use-friend-changes.ts` | 100.00 (8/8) | — (0/0) | 100.00 (4/4) | 100.00 (7/7) |
| `src/features/friends/use-friend-requests.ts` | 66.66 (2/3) | — (0/0) | 50.00 (1/2) | 66.66 (2/3) |
| `src/features/friends/use-friends.ts` | 100.00 (9/9) | 80.00 (8/10) | 100.00 (3/3) | 100.00 (8/8) |
| `src/features/friends/use-invite-link.ts` | 75.00 (6/8) | 50.00 (1/2) | 66.66 (2/3) | 75.00 (6/8) |
| `src/features/friends/use-my-friend-id.ts` | 100.00 (2/2) | — (0/0) | 100.00 (2/2) | 100.00 (1/1) |
| `src/features/map/adapter.ts` | 100.00 (56/56) | 97.26 (71/73) | 100.00 (25/25) | 100.00 (53/53) |
| `src/features/map/event-points.ts` | 100.00 (18/18) | 75.00 (9/12) | 100.00 (6/6) | 100.00 (17/17) |
| `src/features/map/short-name.ts` | 100.00 (31/31) | 87.50 (35/40) | 100.00 (7/7) | 100.00 (31/31) |
| `src/features/map/use-layer-failure.ts` | 100.00 (6/6) | 100.00 (4/4) | 100.00 (2/2) | 100.00 (6/6) |
| `src/features/map/use-map-cards.ts` | 100.00 (12/12) | 88.46 (23/26) | 100.00 (6/6) | 100.00 (10/10) |
| `src/features/map/use-walking-route.ts` | 100.00 (11/11) | 100.00 (12/12) | 100.00 (4/4) | 100.00 (11/11) |
| `src/features/notifications/adapter.ts` | 100.00 (12/12) | 100.00 (15/15) | 100.00 (12/12) | 100.00 (10/10) |
| `src/features/notifications/use-notices.ts` | 100.00 (17/17) | 92.85 (13/14) | 100.00 (8/8) | 100.00 (13/13) |
| `src/features/parties/adapter.ts` | 100.00 (5/5) | 100.00 (8/8) | 100.00 (2/2) | 100.00 (4/4) |
| `src/features/parties/declined.ts` | 88.88 (8/9) | 0.00 (0/1) | 83.33 (5/6) | 87.50 (7/8) |
| `src/features/parties/use-active-party.ts` | 100.00 (2/2) | 100.00 (2/2) | 100.00 (2/2) | 100.00 (2/2) |
| `src/features/party/boards.ts` | 100.00 (5/5) | 50.00 (1/2) | 100.00 (4/4) | 100.00 (3/3) |
| `src/features/party/event-kinds.ts` | 100.00 (17/17) | 100.00 (8/8) | 100.00 (5/5) | 100.00 (15/15) |
| `src/features/party/finding.ts` | 100.00 (44/44) | 88.46 (23/26) | 100.00 (21/21) | 100.00 (42/42) |
| `src/features/party/held-proposal.ts` | 100.00 (3/3) | — (0/0) | 100.00 (2/2) | 100.00 (3/3) |
| `src/features/party/making.ts` | 95.31 (61/64) | 84.00 (84/100) | 100.00 (23/23) | 95.16 (59/62) |
| `src/features/party/mine.ts` | 100.00 (68/68) | 92.30 (72/78) | 100.00 (25/25) | 100.00 (61/61) |
| `src/features/party/posts.ts` | 94.73 (36/38) | 92.30 (36/39) | 95.65 (22/23) | 96.42 (27/28) |
| `src/features/party/use-party.ts` | 98.41 (62/63) | 66.66 (50/75) | 100.00 (30/30) | 98.14 (53/54) |
| `src/features/places/picked-place.ts` | 100.00 (4/4) | — (0/0) | 100.00 (2/2) | 100.00 (4/4) |
| `src/features/places/typed-place.ts` | 95.45 (21/22) | 90.00 (18/20) | 88.88 (8/9) | 100.00 (19/19) |
| `src/features/places/use-place-at.ts` | 84.61 (11/13) | 60.00 (6/10) | 100.00 (4/4) | 84.61 (11/13) |
| `src/features/quests/adapter.ts` | 97.89 (93/95) | 91.66 (99/108) | 100.00 (37/37) | 97.61 (82/84) |
| `src/features/quests/refusals.ts` | 100.00 (5/5) | 90.00 (9/10) | 100.00 (1/1) | 100.00 (5/5) |
| `src/features/quests/room-adapter.ts` | 100.00 (61/61) | 100.00 (76/76) | 100.00 (23/23) | 100.00 (52/52) |
| `src/features/quests/rules.ts` | 100.00 (3/3) | — (0/0) | 100.00 (3/3) | 100.00 (2/2) |
| `src/features/quests/use-next-quest.ts` | 100.00 (2/2) | 100.00 (2/2) | 100.00 (2/2) | 100.00 (2/2) |
| `src/features/quests/use-quest-rows.ts` | 100.00 (6/6) | 80.00 (8/10) | 100.00 (2/2) | 100.00 (6/6) |
| `src/features/quests/use-room.ts` | 100.00 (8/8) | 76.92 (10/13) | 100.00 (4/4) | 100.00 (7/7) |
| `src/features/quests/use-walking-times.ts` | 98.52 (67/68) | 94.11 (48/51) | 100.00 (18/18) | 98.46 (64/65) |
| `src/features/quests/walking-times.ts` | 95.23 (20/21) | 94.73 (18/19) | 100.00 (6/6) | 95.23 (20/21) |
| `src/features/sharing/use-master-switch.ts` | 100.00 (16/16) | 100.00 (2/2) | 100.00 (7/7) | 100.00 (15/15) |
| `src/features/shuttle/adapter.ts` | 100.00 (47/47) | 82.14 (23/28) | 100.00 (18/18) | 100.00 (44/44) |
| `src/features/shuttle/line.ts` | 97.36 (37/38) | 61.53 (16/26) | 100.00 (6/6) | 97.29 (36/37) |
| `src/features/shuttle/use-shuttle.ts` | 100.00 (46/46) | 100.00 (17/17) | 100.00 (19/19) | 100.00 (40/40) |
| `src/features/timetable-ocr/block-text.ts` | 100.00 (70/70) | 90.47 (76/84) | 100.00 (25/25) | 100.00 (63/63) |
| `src/features/timetable-ocr/blocks.ts` | 99.19 (123/124) | 83.63 (92/110) | 100.00 (34/34) | 99.06 (106/107) |
| `src/features/timetable-ocr/building.ts` | 100.00 (19/19) | 100.00 (16/16) | 100.00 (3/3) | 100.00 (18/18) |
| `src/features/timetable-ocr/classes.ts` | 92.10 (35/38) | 93.75 (30/32) | 100.00 (14/14) | 90.90 (30/33) |
| `src/features/timetable-ocr/grid.ts` | 98.50 (132/134) | 87.77 (79/90) | 100.00 (35/35) | 98.26 (113/115) |
| `src/features/timetable-ocr/hours.ts` | 100.00 (93/93) | 88.11 (89/101) | 100.00 (28/28) | 100.00 (80/80) |
| `src/features/timetable-ocr/import-plan.ts` | 89.47 (17/19) | 85.71 (12/14) | 100.00 (2/2) | 89.47 (17/19) |
| `src/features/timetable-ocr/mask.ts` | 100.00 (46/46) | 87.80 (36/41) | 100.00 (6/6) | 100.00 (41/41) |
| `src/features/timetable-ocr/native-ocr.ts` | 100.00 (9/9) | 75.00 (3/4) | 100.00 (3/3) | 100.00 (9/9) |
| `src/features/timetable-ocr/parts.ts` | 100.00 (82/82) | 83.01 (44/53) | 100.00 (15/15) | 100.00 (71/71) |
| `src/features/timetable-ocr/pixels.ts` | 98.91 (91/92) | 68.80 (86/125) | 100.00 (7/7) | 98.83 (85/86) |
| `src/features/timetable-ocr/read-timetable.ts` | 96.00 (72/75) | 85.00 (68/80) | 100.00 (10/10) | 95.83 (69/72) |
| `src/features/timetable-ocr/title.ts` | 100.00 (13/13) | 92.85 (13/14) | 100.00 (2/2) | 100.00 (13/13) |
| `src/features/timetable-ocr/use-import-from-image.ts` | 91.66 (55/60) | 89.65 (26/29) | 91.66 (11/12) | 92.98 (53/57) |
| `src/features/timetable-ocr/words.ts` | 100.00 (38/38) | 85.00 (17/20) | 100.00 (13/13) | 100.00 (35/35) |
| `src/features/timetable/adapter.ts` | 100.00 (41/41) | 91.66 (22/24) | 100.00 (16/16) | 100.00 (35/35) |
| `src/features/timetable/class-form.ts` | 97.61 (41/42) | 80.95 (51/63) | 100.00 (22/22) | 97.43 (38/39) |
| `src/features/timetable/use-timetable.ts` | 95.45 (21/22) | 70.00 (7/10) | 85.71 (6/7) | 100.00 (21/21) |
| `src/features/timetable/use-versions.ts` | 93.54 (58/62) | 80.00 (16/20) | 100.00 (19/19) | 93.44 (57/61) |
| `src/features/timetable/use-week.ts` | 100.00 (5/5) | 75.00 (6/8) | 100.00 (2/2) | 100.00 (5/5) |
| `src/features/timetable/version-checks.ts` | 100.00 (26/26) | 100.00 (26/26) | 100.00 (6/6) | 100.00 (26/26) |
| `src/features/timetable/version-parts.ts` | 100.00 (17/17) | 100.00 (10/10) | 100.00 (8/8) | 100.00 (16/16) |
| `src/features/timetable/versions.ts` | 97.67 (126/129) | 83.33 (40/48) | 100.00 (47/47) | 97.39 (112/115) |
| `src/hooks/use-back-to-close.ts` | 100.00 (6/6) | 100.00 (2/2) | 100.00 (4/4) | 100.00 (6/6) |
| `src/hooks/use-keyboard-height.ts` | 100.00 (15/15) | 66.66 (6/9) | 100.00 (6/6) | 100.00 (15/15) |
| `src/hooks/use-loop.ts` | 88.88 (8/9) | 50.00 (1/2) | 100.00 (3/3) | 88.88 (8/9) |
| `src/hooks/use-now.ts` | 100.00 (10/10) | 100.00 (2/2) | 100.00 (5/5) | 100.00 (9/9) |
| `src/hooks/use-reduce-motion.ts` | 100.00 (13/13) | 50.00 (1/2) | 100.00 (6/6) | 100.00 (13/13) |
| `src/korea-time.ts` | 100.00 (33/33) | 83.33 (5/6) | 100.00 (18/18) | 100.00 (33/33) |
| `src/live/connection.ts` | 87.30 (55/63) | 69.04 (29/42) | 94.73 (18/19) | 87.30 (55/63) |
| `src/live/live-updates.tsx` | 97.61 (41/42) | 84.00 (21/25) | 100.00 (21/21) | 97.36 (37/38) |
| `src/map/campus.ts` | 100.00 (16/16) | 100.00 (8/8) | 100.00 (4/4) | 100.00 (16/16) |
| `src/map/capture.ts` | 100.00 (4/4) | 75.00 (3/4) | 100.00 (1/1) | 100.00 (4/4) |
| `src/map/index.ts` | — (0/0) | — (0/0) | — (0/0) | — (0/0) |
| `src/map/map.tsx` | 100.00 (14/14) | 93.75 (15/16) | 100.00 (3/3) | 100.00 (14/14) |
| `src/map/marker-images.tsx` | 91.76 (78/85) | 96.66 (29/30) | 88.23 (30/34) | 92.40 (73/79) |
| `src/map/marker-looks.tsx` | 100.00 (24/24) | 100.00 (38/38) | 100.00 (6/6) | 100.00 (23/23) |
| `src/map/native-map.tsx` | 98.24 (56/57) | 89.79 (44/49) | 95.83 (23/24) | 98.14 (53/54) |
| `src/map/native-module.ts` | 100.00 (2/2) | — (0/0) | 100.00 (1/1) | 100.00 (2/2) |
| `src/map/plain-map.tsx` | 100.00 (41/41) | 100.00 (18/18) | 100.00 (21/21) | 100.00 (36/36) |
| `src/map/plain-route.tsx` | 95.45 (21/22) | 60.00 (6/10) | 100.00 (6/6) | 95.45 (21/22) |
| `src/map/plain-things.tsx` | 97.22 (35/36) | 100.00 (24/24) | 90.00 (9/10) | 97.14 (34/35) |
| `src/map/projection.ts` | 100.00 (44/44) | 86.36 (19/22) | 100.00 (13/13) | 100.00 (41/41) |
| `src/map/types.ts` | — (0/0) | — (0/0) | — (0/0) | — (0/0) |
| `src/polyfills.ts` | 0.00 (0/19) | 0.00 (0/8) | 0.00 (0/5) | 0.00 (0/15) |
| `src/position/background-rules.ts` | 100.00 (17/17) | 100.00 (23/23) | 100.00 (4/4) | 100.00 (17/17) |
| `src/position/background-sharing.tsx` | 66.66 (34/51) | 33.33 (8/24) | 60.00 (12/20) | 68.75 (33/48) |
| `src/position/background-task.ts` | 0.00 (0/8) | 0.00 (0/4) | 0.00 (0/3) | 0.00 (0/8) |
| `src/position/background-upload.ts` | 100.00 (17/17) | 100.00 (10/10) | 100.00 (1/1) | 100.00 (17/17) |
| `src/position/background.ts` | 52.00 (13/25) | 54.54 (6/11) | 66.66 (4/6) | 52.00 (13/25) |
| `src/position/index.ts` | — (0/0) | — (0/0) | — (0/0) | — (0/0) |
| `src/position/phone.ts` | 95.12 (39/41) | 77.77 (14/18) | 100.00 (11/11) | 95.12 (39/41) |
| `src/position/sending.tsx` | 98.71 (77/78) | 93.75 (30/32) | 100.00 (23/23) | 98.70 (76/77) |
| `src/position/use-phone.ts` | 100.00 (58/58) | 93.33 (28/30) | 100.00 (23/23) | 100.00 (54/54) |
| `src/position/use-position.tsx` | 92.00 (23/25) | 93.75 (15/16) | 81.81 (9/11) | 95.45 (21/22) |
| `src/position/walk.ts` | 100.00 (3/3) | 50.00 (1/2) | 100.00 (1/1) | 100.00 (3/3) |
| `src/screens/consent-screen.tsx` | 90.47 (19/21) | 100.00 (2/2) | 80.00 (8/10) | 90.47 (19/21) |
| `src/screens/date-time-sheet.tsx` | 100.00 (55/55) | 100.00 (23/23) | 100.00 (21/21) | 100.00 (53/53) |
| `src/screens/events/event-item.tsx` | 91.66 (11/12) | 96.42 (27/28) | 85.71 (6/7) | 91.66 (11/12) |
| `src/screens/events/event-sheets.tsx` | 88.88 (16/18) | 100.00 (2/2) | 75.00 (6/8) | 88.88 (16/18) |
| `src/screens/events/events-bar.tsx` | 100.00 (10/10) | 100.00 (6/6) | 100.00 (7/7) | 100.00 (10/10) |
| `src/screens/events/events-screen.tsx` | 95.83 (23/24) | 65.00 (13/20) | 87.50 (7/8) | 95.83 (23/24) |
| `src/screens/events/matching-screen.tsx` | 76.47 (13/17) | 57.69 (15/26) | 75.00 (6/8) | 76.47 (13/17) |
| `src/screens/events/matching-sheet.tsx` | 100.00 (10/10) | 75.00 (3/4) | 100.00 (5/5) | 100.00 (10/10) |
| `src/screens/events/recruiting-sheet.tsx` | 87.50 (14/16) | 85.71 (12/14) | 88.88 (8/9) | 93.33 (14/15) |
| `src/screens/events/use-event-actions.ts` | 100.00 (26/26) | 100.00 (9/9) | 100.00 (8/8) | 100.00 (26/26) |
| `src/screens/events/use-focus.ts` | 83.33 (20/24) | 75.00 (9/12) | 83.33 (5/6) | 83.33 (20/24) |
| `src/screens/events/use-party-create.ts` | 100.00 (8/8) | 100.00 (4/4) | 100.00 (2/2) | 100.00 (8/8) |
| `src/screens/friends/add-screen.tsx` | 95.08 (58/61) | 79.41 (27/34) | 92.59 (25/27) | 96.42 (54/56) |
| `src/screens/friends/end-friendship.tsx` | 100.00 (13/13) | 85.71 (12/14) | 100.00 (5/5) | 100.00 (13/13) |
| `src/screens/friends/friends-screen.tsx` | 93.47 (43/46) | 83.33 (25/30) | 92.59 (25/27) | 92.68 (38/41) |
| `src/screens/friends/invite-screen.tsx` | 97.05 (33/34) | 88.23 (30/34) | 100.00 (14/14) | 97.05 (33/34) |
| `src/screens/friends/requests-screen.tsx` | 95.83 (23/24) | 61.11 (11/18) | 92.85 (13/14) | 95.83 (23/24) |
| `src/screens/friends/words.ts` | 100.00 (3/3) | — (0/0) | 100.00 (2/2) | 100.00 (3/3) |
| `src/screens/legal-documents.ts` | 100.00 (2/2) | — (0/0) | 100.00 (1/1) | 100.00 (2/2) |
| `src/screens/legal-screen.tsx` | 100.00 (7/7) | 100.00 (2/2) | 100.00 (2/2) | 100.00 (7/7) |
| `src/screens/loading-screen.tsx` | 100.00 (22/22) | 90.00 (9/10) | 100.00 (6/6) | 100.00 (22/22) |
| `src/screens/main/ai-input.tsx` | 76.19 (16/21) | 75.00 (9/12) | 75.00 (3/4) | 76.19 (16/21) |
| `src/screens/main/bottom-controls.tsx` | 100.00 (19/19) | 94.44 (17/18) | 100.00 (6/6) | 100.00 (19/19) |
| `src/screens/main/card.tsx` | 100.00 (21/21) | 95.00 (19/20) | 100.00 (8/8) | 100.00 (21/21) |
| `src/screens/main/chat-bubbles.tsx` | 97.29 (36/37) | 100.00 (35/35) | 93.75 (15/16) | 97.29 (36/37) |
| `src/screens/main/chat-event-cards.tsx` | 100.00 (8/8) | — (0/0) | 85.71 (6/7) | 100.00 (7/7) |
| `src/screens/main/chat-proposal-card.tsx` | 100.00 (15/15) | 91.66 (22/24) | 100.00 (5/5) | 100.00 (14/14) |
| `src/screens/main/chat-quest-cards.tsx` | 100.00 (6/6) | 75.00 (3/4) | 100.00 (3/3) | 100.00 (6/6) |
| `src/screens/main/chat-sheet.tsx` | 100.00 (97/97) | 95.83 (23/24) | 100.00 (29/29) | 100.00 (93/93) |
| `src/screens/main/friend-list.tsx` | 100.00 (29/29) | 100.00 (15/15) | 100.00 (12/12) | 100.00 (29/29) |
| `src/screens/main/friend-panel.tsx` | 100.00 (35/35) | 96.29 (26/27) | 100.00 (17/17) | 100.00 (33/33) |
| `src/screens/main/layers.tsx` | 100.00 (32/32) | 95.23 (20/21) | 100.00 (18/18) | 100.00 (28/28) |
| `src/screens/main/layout.ts` | 100.00 (40/40) | 100.00 (15/15) | 100.00 (10/10) | 100.00 (40/40) |
| `src/screens/main/list-parts.tsx` | 100.00 (24/24) | 100.00 (16/16) | 100.00 (11/11) | 100.00 (23/23) |
| `src/screens/main/location-explanation.tsx` | 100.00 (1/1) | 100.00 (4/4) | 100.00 (1/1) | 100.00 (1/1) |
| `src/screens/main/main-screen.tsx` | 97.18 (69/71) | 95.55 (43/45) | 100.00 (18/18) | 97.10 (67/69) |
| `src/screens/main/map-bottom.tsx` | 100.00 (14/14) | 95.45 (21/22) | 100.00 (5/5) | 100.00 (14/14) |
| `src/screens/main/quest-list.tsx` | 100.00 (45/45) | 91.17 (31/34) | 100.00 (15/15) | 100.00 (44/44) |
| `src/screens/main/shuttle-notice.tsx` | 75.00 (3/4) | — (0/0) | 50.00 (1/2) | 75.00 (3/4) |
| `src/screens/main/use-active-party-room.tsx` | 90.90 (10/11) | 83.33 (5/6) | 100.00 (4/4) | 90.00 (9/10) |
| `src/screens/main/use-asked-person.ts` | 100.00 (10/10) | 87.50 (7/8) | 100.00 (3/3) | 100.00 (9/9) |
| `src/screens/main/use-camera-moves.ts` | 100.00 (36/36) | 91.66 (11/12) | 100.00 (13/13) | 100.00 (36/36) |
| `src/screens/main/use-location-explanation.ts` | 92.00 (23/25) | 85.71 (6/7) | 83.33 (10/12) | 95.65 (22/23) |
| `src/screens/main/use-main-map.ts` | 100.00 (24/24) | 100.00 (7/7) | 100.00 (10/10) | 100.00 (22/22) |
| `src/screens/main/use-me.ts` | 96.66 (29/30) | 96.42 (27/28) | 100.00 (4/4) | 96.66 (29/30) |
| `src/screens/main/use-route.ts` | 97.56 (40/41) | 95.00 (19/20) | 100.00 (9/9) | 97.56 (40/41) |
| `src/screens/main/use-selection.ts` | 100.00 (26/26) | 90.00 (18/20) | 100.00 (7/7) | 100.00 (24/24) |
| `src/screens/main/use-things.ts` | 100.00 (34/34) | 100.00 (34/34) | 100.00 (9/9) | 100.00 (29/29) |
| `src/screens/main/zoom-control.tsx` | 100.00 (6/6) | 100.00 (2/2) | 100.00 (3/3) | 100.00 (6/6) |
| `src/screens/map-check-screen.tsx` | 100.00 (40/40) | 80.00 (8/10) | 100.00 (14/14) | 100.00 (39/39) |
| `src/screens/map-sources-screen.tsx` | 100.00 (5/5) | — (0/0) | 100.00 (3/3) | 100.00 (5/5) |
| `src/screens/me/background-row.tsx` | 27.27 (6/22) | 7.14 (1/14) | 16.66 (1/6) | 27.27 (6/22) |
| `src/screens/me/me-screen.tsx` | 94.00 (47/50) | 90.00 (27/30) | 92.59 (25/27) | 93.87 (46/49) |
| `src/screens/me/notifications-screen.tsx` | 94.73 (18/19) | 95.45 (21/22) | 100.00 (7/7) | 94.73 (18/19) |
| `src/screens/me/profile-edit-screen.tsx` | 84.61 (44/52) | 66.66 (18/27) | 90.00 (18/20) | 83.33 (40/48) |
| `src/screens/me/sharing-card.tsx` | 84.61 (22/26) | 72.72 (16/22) | 85.71 (6/7) | 84.00 (21/25) |
| `src/screens/me/unfinished-switch.tsx` | 100.00 (4/4) | 100.00 (2/2) | 100.00 (1/1) | 100.00 (4/4) |
| `src/screens/me/use-sharing-switch.ts` | 100.00 (20/20) | 100.00 (8/8) | 100.00 (5/5) | 100.00 (20/20) |
| `src/screens/me/version-menu.tsx` | 93.87 (46/49) | 90.00 (27/30) | 90.47 (19/21) | 93.61 (44/47) |
| `src/screens/me/version-rename.tsx` | 87.50 (7/8) | 50.00 (1/2) | 100.00 (4/4) | 87.50 (7/8) |
| `src/screens/me/week-card.tsx` | 100.00 (11/11) | 100.00 (14/14) | 80.00 (4/5) | 100.00 (11/11) |
| `src/screens/me/week-grid.tsx` | 95.31 (61/64) | 82.60 (19/23) | 95.83 (23/24) | 95.16 (59/62) |
| `src/screens/menus/menus-screen.tsx` | 100.00 (34/34) | 91.17 (31/34) | 100.00 (18/18) | 100.00 (30/30) |
| `src/screens/ocr-check-screen.tsx` | 0.00 (0/35) | 0.00 (0/22) | 0.00 (0/10) | 0.00 (0/34) |
| `src/screens/onboarding/choice-fields.tsx` | 100.00 (11/11) | 100.00 (6/6) | 100.00 (6/6) | 100.00 (11/11) |
| `src/screens/onboarding/department-field.tsx` | 100.00 (19/19) | 100.00 (8/8) | 100.00 (6/6) | 100.00 (19/19) |
| `src/screens/onboarding/department-search.ts` | 100.00 (9/9) | 100.00 (2/2) | 100.00 (7/7) | 100.00 (8/8) |
| `src/screens/onboarding/departments.ts` | 100.00 (2/2) | — (0/0) | — (0/0) | 100.00 (2/2) |
| `src/screens/onboarding/field-label.tsx` | 100.00 (3/3) | 100.00 (6/6) | 100.00 (1/1) | 100.00 (3/3) |
| `src/screens/onboarding/foot.tsx` | 90.00 (9/10) | 75.00 (6/8) | 100.00 (3/3) | 90.00 (9/10) |
| `src/screens/onboarding/form.ts` | 100.00 (22/22) | 100.00 (18/18) | 100.00 (11/11) | 100.00 (19/19) |
| `src/screens/onboarding/input.tsx` | 100.00 (9/9) | 100.00 (6/6) | 100.00 (4/4) | 100.00 (9/9) |
| `src/screens/onboarding/interests-section.tsx` | 100.00 (26/26) | 93.75 (15/16) | 100.00 (15/15) | 100.00 (25/25) |
| `src/screens/onboarding/interests.ts` | 100.00 (31/31) | 100.00 (12/12) | 100.00 (10/10) | 100.00 (27/27) |
| `src/screens/onboarding/length.ts` | 100.00 (3/3) | 100.00 (2/2) | 100.00 (2/2) | 100.00 (3/3) |
| `src/screens/onboarding/name-field.tsx` | 100.00 (2/2) | 100.00 (1/1) | 100.00 (1/1) | 100.00 (2/2) |
| `src/screens/onboarding/onboarding-screen.tsx` | 100.00 (18/18) | 50.00 (1/2) | 100.00 (10/10) | 100.00 (18/18) |
| `src/screens/onboarding/option-list.tsx` | 100.00 (7/7) | 100.00 (5/5) | 100.00 (5/5) | 100.00 (7/7) |
| `src/screens/onboarding/pill.tsx` | 100.00 (7/7) | 100.00 (19/19) | 100.00 (2/2) | 100.00 (7/7) |
| `src/screens/onboarding/reveal.tsx` | 78.78 (26/33) | 50.00 (4/8) | 66.66 (8/12) | 78.78 (26/33) |
| `src/screens/onboarding/use-department-search.ts` | 100.00 (38/38) | 66.66 (4/6) | 100.00 (13/13) | 100.00 (37/37) |
| `src/screens/onboarding/use-onboarding.ts` | 91.66 (22/24) | 83.33 (5/6) | 83.33 (5/6) | 91.66 (22/24) |
| `src/screens/onboarding/year-field.tsx` | 100.00 (15/15) | 100.00 (8/8) | 100.00 (6/6) | 100.00 (15/15) |
| `src/screens/party/board-screen.tsx` | 100.00 (8/8) | 95.45 (21/22) | 100.00 (5/5) | 100.00 (8/8) |
| `src/screens/party/boards-screen.tsx` | 77.27 (17/22) | 57.57 (19/33) | 66.66 (8/12) | 77.27 (17/22) |
| `src/screens/party/find-tab.tsx` | 100.00 (30/30) | 93.75 (30/32) | 100.00 (17/17) | 100.00 (28/28) |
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
| `src/screens/party/form/use-send.ts` | 100.00 (50/50) | 100.00 (26/26) | 100.00 (11/11) | 100.00 (48/48) |
| `src/screens/party/invites-tab.tsx` | 87.50 (14/16) | 66.66 (12/18) | 85.71 (6/7) | 93.33 (14/15) |
| `src/screens/party/join-sheet.tsx` | 100.00 (6/6) | 100.00 (2/2) | 100.00 (4/4) | 100.00 (6/6) |
| `src/screens/party/mine-tab.tsx` | 90.90 (40/44) | 92.00 (46/50) | 88.88 (16/18) | 92.68 (38/41) |
| `src/screens/party/official-banner.tsx` | 97.61 (41/42) | 89.47 (17/19) | 100.00 (21/21) | 97.43 (38/39) |
| `src/screens/party/party-screen.tsx` | 100.00 (3/3) | 100.00 (6/6) | 100.00 (2/2) | 100.00 (3/3) |
| `src/screens/party/post-card.tsx` | 100.00 (16/16) | 94.11 (16/17) | 100.00 (12/12) | 100.00 (16/16) |
| `src/screens/party/post-reasons.tsx` | 100.00 (4/4) | 100.00 (4/4) | 100.00 (3/3) | 100.00 (4/4) |
| `src/screens/party/post-screen.tsx` | 92.00 (46/50) | 80.76 (42/52) | 95.45 (21/22) | 93.75 (45/48) |
| `src/screens/party/quest-photo.tsx` | 86.66 (13/15) | 75.00 (12/16) | 100.00 (5/5) | 86.66 (13/15) |
| `src/screens/party/use-party-actions.ts` | 96.00 (48/50) | 100.00 (10/10) | 100.00 (22/22) | 95.34 (41/43) |
| `src/screens/place-map/place-map-screen.tsx` | 96.29 (26/27) | 83.33 (15/18) | 83.33 (5/6) | 96.29 (26/27) |
| `src/screens/places/place-picker.tsx` | 96.66 (29/30) | 90.00 (18/20) | 90.90 (10/11) | 96.66 (29/30) |
| `src/screens/quests/quests-screen.tsx` | 100.00 (23/23) | 92.30 (24/26) | 100.00 (11/11) | 100.00 (20/20) |
| `src/screens/room/activation-box.tsx` | 100.00 (52/52) | 86.11 (31/36) | 100.00 (20/20) | 100.00 (50/50) |
| `src/screens/room/confirm-sheet.tsx` | 100.00 (4/4) | 100.00 (4/4) | 100.00 (2/2) | 100.00 (4/4) |
| `src/screens/room/party-chat.tsx` | 89.47 (17/19) | 70.00 (7/10) | 85.71 (6/7) | 89.47 (17/19) |
| `src/screens/room/people-sections.tsx` | 97.61 (41/42) | 98.46 (64/65) | 94.73 (18/19) | 97.61 (41/42) |
| `src/screens/room/plan-form.tsx` | 97.05 (33/34) | 93.10 (27/29) | 100.00 (13/13) | 96.96 (32/33) |
| `src/screens/room/plan-section.tsx` | 100.00 (25/25) | 91.89 (34/37) | 100.00 (15/15) | 100.00 (25/25) |
| `src/screens/room/room-event.tsx` | 100.00 (7/7) | 100.00 (6/6) | 100.00 (4/4) | 100.00 (5/5) |
| `src/screens/room/room-screen.tsx` | 93.61 (44/47) | 95.74 (45/47) | 90.00 (18/20) | 93.61 (44/47) |
| `src/screens/room/use-room-actions.ts` | 100.00 (100/100) | 86.84 (33/38) | 100.00 (48/48) | 100.00 (89/89) |
| `src/screens/shell/layout.ts` | 100.00 (4/4) | — (0/0) | 100.00 (3/3) | 100.00 (4/4) |
| `src/screens/shell/tab-bar.tsx` | 100.00 (14/14) | 100.00 (8/8) | 100.00 (5/5) | 100.00 (14/14) |
| `src/screens/shell/tab-screen.tsx` | 100.00 (4/4) | 100.00 (2/2) | 100.00 (1/1) | 100.00 (4/4) |
| `src/screens/sign-in-button.tsx` | 91.66 (22/24) | 73.33 (11/15) | 100.00 (5/5) | 91.66 (22/24) |
| `src/screens/sign-in-screen.tsx` | 100.00 (21/21) | 100.00 (12/12) | 100.00 (5/5) | 100.00 (21/21) |
| `src/screens/timetable/class-fields.tsx` | 100.00 (42/42) | 96.87 (31/32) | 100.00 (23/23) | 100.00 (38/38) |
| `src/screens/timetable/class-form-screen.tsx` | 91.30 (63/69) | 83.72 (36/43) | 93.54 (29/31) | 90.90 (60/66) |
| `src/screens/timetable/timetable-screen.tsx` | 93.33 (14/15) | 78.57 (11/14) | 100.00 (8/8) | 93.33 (14/15) |
| `src/screens/use-loading.ts` | 100.00 (42/42) | 86.66 (13/15) | 100.00 (10/10) | 100.00 (41/41) |
| `src/screens/use-sign-in.ts` | 100.00 (19/19) | 100.00 (6/6) | 100.00 (4/4) | 100.00 (19/19) |
| `src/session/session-events.ts` | 100.00 (11/11) | — (0/0) | 100.00 (5/5) | 100.00 (11/11) |
| `src/session/session.tsx` | 97.91 (47/48) | 89.28 (25/28) | 100.00 (19/19) | 97.82 (45/46) |
| `src/session/start.ts` | 94.11 (16/17) | 88.00 (22/25) | 100.00 (1/1) | 94.11 (16/17) |
| `src/storage/kept-ids.ts` | 90.90 (20/22) | 83.33 (10/12) | 85.71 (6/7) | 95.00 (19/20) |
| `src/storage/kept-photo.ts` | 0.00 (0/8) | 0.00 (0/2) | 0.00 (0/1) | 0.00 (0/8) |
| `src/storage/kept.ts` | 96.42 (27/28) | 100.00 (32/32) | 88.88 (8/9) | 100.00 (27/27) |
| `src/storage/party-chat.ts` | 88.00 (22/25) | 91.66 (22/24) | 88.88 (8/9) | 91.66 (22/24) |
| `src/storage/quest-entries.ts` | 80.00 (24/30) | 70.58 (24/34) | 87.50 (7/8) | 82.75 (24/29) |
| `src/storage/timetable-versions.ts` | 90.90 (10/11) | 94.11 (16/17) | 100.00 (4/4) | 90.90 (10/11) |

## 4. Unit-only coverage

`pnpm test:cov:unit` runs only a package's unit-level tests (Testing Documentation, 2.1, Test levels), with the same coverage settings as `pnpm test:cov`. It ran exactly the unit-level tests of the whole suite in every package. No target is set on these figures. They are low in the servers and admin by design: the servers' rules are tested at the integration level against real databases, and admin's pages through its integration tests.

Beside the file sets of the coverage goals, the unit-only tables print these sets, which have no target: each server's logic (`src/**/*.ts` without controllers, services, gateways, modules, collectors, guards, interceptors, filters, entry points, `**/*.seed.ts`, `src/demo/**` and `src/generated/**`; match-server's logic also includes `src/matching/{round,placement}.service.ts`, which hold pure functions); admin's modules (`src/**` without `**/page.tsx`, `**/layout.tsx` and `**/route.ts`); mobile's state and rules (`src/features`, `src/auth`, `src/session`, `src/storage`, `src/hooks`; printed as "logic" in the unit-only file-set tables, and not the targeted logic set); mobile's API client (`src/api` without `src/api/mock`); mobile's design-system and map (`src/design-system`, `src/map`). These unit-only sets were last worded in commit `3cc027d4`, merged at 16:23 KST, also before the run.

The commands, in the order of the Iteration 2 run; the whole-suite runs are those of Testing Documentation, 2.1, Reproducible commands:

```
for p in main-server match-server socket-server worker-server admin mobile; do
  (cd "$p" && pnpm test:cov:unit && node ../scripts/coverage-by-file-set.ts coverage/coverage-summary.json)
  (cd "$p" && pnpm test:cov && node ../scripts/coverage-by-file-set.ts coverage/coverage-summary.json)
done
```

Results of the unit-only runs, each with exit 0: main-server 196 tests in 9 files, of which 94 (5) are the AI benchmark's tooling tests, 3 s; match-server 39 (4), 1 s; socket-server 32 (2), 1 s; worker-server 100 (8), 3 s; admin 65 (3), 2 s; mobile 862 (62), 19 s, with 857 passed, 4 skipped and 1 todo. No test failed.

### 4.1 main-server

Unit tests only, `pnpm test:cov:unit`:

```
 Test Files  9 passed (9)
      Tests  196 passed (196)
   Start at  17:11:48
   Duration  947ms (transform 453ms, setup 0ms, import 1.38s, tests 461ms, environment 1ms)

 % Coverage report from v8

=============================== Coverage summary ===============================
Statements   : 6.3% ( 184/2918 )
Branches     : 5.3% ( 67/1264 )
Functions    : 6.46% ( 67/1036 )
Lines        : 5.89% ( 162/2750 )
================================================================================
```

File sets after the unit-only run, `node ../scripts/coverage-by-file-set.ts coverage/coverage-summary.json`:

| File set | Files | Statements | Branches | Functions | Lines |
|---|---|---|---|---|---|
| main-server | 200 | 6.30 % (184/2918) | 5.30 % (67/1264) | 6.46 % (67/1036) | 5.89 % (162/2750) |
| services, controllers, gateways, collectors and guards | 68 | 0.00 % (0/1705) | 0.00 % (0/711) | 0.00 % (0/618) | 0.00 % (0/1635) |
| services, gateways, collectors and guards | 38 | 0.00 % (0/1486) | 0.00 % (0/665) | 0.00 % (0/464) | 0.00 % (0/1417) |
| entry points, seeds and command-line scripts | 5 | 0.00 % (0/77) | 0.00 % (0/23) | 0.00 % (0/12) | 0.00 % (0/76) |
| logic | 96 | 15.88 % (142/894) | 10.99 % (52/473) | 16.91 % (56/331) | 15.25 % (124/813) |

### 4.2 match-server

Unit tests only, `pnpm test:cov:unit`:

```
 Test Files  4 passed (4)
      Tests  39 passed (39)
   Start at  17:16:01
   Duration  520ms (transform 127ms, setup 0ms, import 854ms, tests 15ms, environment 0ms)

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
   Start at  17:16:14
   Duration  320ms (transform 39ms, setup 0ms, import 324ms, tests 16ms, environment 0ms)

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
 Test Files  8 passed (8)
      Tests  100 passed (100)
   Start at  17:16:19
   Duration  2.27s (transform 319ms, setup 0ms, import 1.75s, tests 4.14s, environment 0ms)

 % Coverage report from v8

=============================== Coverage summary ===============================
Statements   : 50.74% ( 239/471 )
Branches     : 70.86% ( 180/254 )
Functions    : 46.4% ( 58/125 )
Lines        : 51.86% ( 236/455 )
================================================================================
```

File sets after the unit-only run, `node ../scripts/coverage-by-file-set.ts coverage/coverage-summary.json`:

| File set | Files | Statements | Branches | Functions | Lines |
|---|---|---|---|---|---|
| worker-server | 35 | 50.74 % (239/471) | 70.86 % (180/254) | 46.40 % (58/125) | 51.86 % (236/455) |
| services, controllers, gateways, collectors and guards | 4 | 4.31 % (5/116) | 7.14 % (2/28) | 4.76 % (2/42) | 3.73 % (4/107) |
| services, gateways, collectors and guards | 3 | 4.67 % (5/107) | 7.69 % (2/26) | 5.26 % (2/38) | 4.08 % (4/98) |
| entry points, seeds and command-line scripts | 4 | 0.00 % (0/43) | 0.00 % (0/18) | 0.00 % (0/8) | 0.00 % (0/41) |
| logic | 20 | 78.52 % (234/298) | 85.57 % (178/208) | 74.66 % (56/75) | 79.18 % (232/293) |

### 4.5 admin

Unit tests only, `pnpm test:cov:unit`:

```
 Test Files  3 passed (3)
      Tests  65 passed (65)
   Start at  17:16:56
   Duration  255ms (transform 67ms, setup 0ms, import 88ms, tests 39ms, environment 0ms)

 % Coverage report from v8

=============================== Coverage summary ===============================
Statements   : 7.22% ( 45/623 )
Branches     : 6.8% ( 29/426 )
Functions    : 7.96% ( 18/226 )
Lines        : 7.05% ( 42/595 )
================================================================================
```

File sets after the unit-only run, `node ../scripts/coverage-by-file-set.ts coverage/coverage-summary.json`:

| File set | Files | Statements | Branches | Functions | Lines |
|---|---|---|---|---|---|
| admin | 40 | 7.22 % (45/623) | 6.80 % (29/426) | 7.96 % (18/226) | 7.05 % (42/595) |
| modules | 27 | 8.19 % (45/549) | 8.01 % (29/362) | 9.47 % (18/190) | 7.96 % (42/527) |

### 4.6 mobile (Jest)

Unit tests only, `pnpm test:cov:unit`:

```
=============================== Coverage summary ===============================
Statements   : 34.94% ( 3002/8591 )
Branches     : 31.3% ( 1918/6126 )
Functions    : 23.79% ( 807/3392 )
Lines        : 35.04% ( 2818/8040 )
================================================================================

Test Suites: 62 passed, 62 total
Tests:       4 skipped, 1 todo, 857 passed, 862 total
Snapshots:   0 total
Time:        17.011 s
Ran all test suites.
```

File sets after the unit-only run, `node ../scripts/coverage-by-file-set.ts coverage/coverage-summary.json`:

| File set | Files | Statements | Branches | Functions | Lines |
|---|---|---|---|---|---|
| mobile | 383 | 34.94 % (3002/8591) | 31.30 % (1918/6126) | 23.79 % (807/3392) | 35.04 % (2818/8040) |
| logic (src/api, src/features) | 137 | 50.16 % (1817/3622) | 49.37 % (1349/2732) | 35.13 % (520/1480) | 51.05 % (1668/3267) |
| UI (src/screens, src/design-system) | 159 | 19.86 % (711/3580) | 12.61 % (322/2553) | 9.58 % (135/1408) | 20.23 % (695/3434) |
| I/O wrappers (src/position, src/live) | 13 | 5.84 % (25/428) | 0.00 % (0/237) | 0.00 % (0/143) | 6.05 % (25/413) |
| in-app mock (src/api/mock) | 23 | 24.11 % (136/564) | 9.90 % (22/222) | 9.93 % (29/292) | 27.70 % (133/480) |
| route files (src/app) | 33 | 2.27 % (2/88) | 0.00 % (0/55) | 0.00 % (0/44) | 2.27 % (2/88) |
| catalogue (src/catalogue) | 4 | 0.00 % (0/71) | 0.00 % (0/4) | 0.00 % (0/39) | 0.00 % (0/69) |
| logic (src/features, src/auth, src/session, src/storage, src/hooks) | 92 | 55.76 % (1581/2835) | 50.34 % (1227/2437) | 48.93 % (459/938) | 55.39 % (1437/2594) |
| API client (src/api without src/api/mock) | 41 | 31.78 % (192/604) | 42.14 % (153/363) | 14.90 % (55/369) | 33.45 % (189/565) |
| design-system and map (src/design-system, src/map) | 43 | 94.47 % (633/670) | 84.65 % (480/567) | 93.99 % (219/233) | 94.39 % (606/642) |

## 5. Every test file

Every test file of each run, from the runners' reports: the JSON reports of Vitest and Jest, the JUnit reports of flow-tests and Maestro, and bats's TAP output.

- **Level** is the file's suffix (`.unit.test`, `.integration.test`, `.e2e.test`; 2.1, Test levels). **Kind** is product, or tooling: tests of the project's own test tools, which 2.2, Test counts, counts apart from the product.
- **Result** counts the file's tests. **Time** is the report's own time for the file, in seconds.
- In 5.1–5.6 the files run in parallel, so their times do not add up to the command's. flow-tests runs one file at a time and Maestro one flow at a time, so in 5.7 and 5.8 the times add up to the report's total: 26.07 s for `pnpm test`, 3.92 s for `pnpm test:admin-ui`, 176.64 s for the device suite. The rest of each command's time (85 s, 30 s, 191 s) is the global setup, which builds the images and starts the stack, and for `pnpm test:device` installing the APK and starting Maestro.
- The rows are the whole-suite run. The unit-only run ran the same unit-level files with the same counts; its time for each file is the last column, and `—` marks a file it does not run.

### 5.1 main-server

`pnpm test:cov`: 1771 tests in 130 files.

| File | Level | Kind | Tests | Result | Time (s) | Unit-only (s) |
|---|---|---|---:|---|---:|---:|
| `test/admin-changing-refusals.integration.test.ts` | integration | product | 10 | 10 passed | 0.328 | — |
| `test/admin-friends-refusals.integration.test.ts` | integration | product | 12 | 12 passed | 0.482 | — |
| `test/admin-friendship-ending.integration.test.ts` | integration | product | 6 | 6 passed | 1.092 | — |
| `test/admin-friendships.integration.test.ts` | integration | product | 10 | 10 passed | 1.744 | — |
| `test/admin-global-event-creation.integration.test.ts` | integration | product | 4 | 4 passed | 0.101 | — |
| `test/admin-global-event-edits.integration.test.ts` | integration | product | 9 | 9 passed | 0.231 | — |
| `test/admin-global-event-fields.integration.test.ts` | integration | product | 31 | 31 passed | 0.796 | — |
| `test/admin-global-event-quests.integration.test.ts` | integration | product | 3 | 3 passed | 1.179 | — |
| `test/admin-global-event-signals.integration.test.ts` | integration | product | 10 | 10 passed | 1.333 | — |
| `test/admin-global-event-states.integration.test.ts` | integration | product | 29 | 29 passed | 0.725 | — |
| `test/admin-global-event.integration.test.ts` | integration | product | 7 | 7 passed | 0.148 | — |
| `test/admin-global-events.integration.test.ts` | integration | product | 10 | 10 passed | 0.251 | — |
| `test/admin-places.integration.test.ts` | integration | product | 3 | 3 passed | 0.355 | — |
| `test/admin-reading-refusals.integration.test.ts` | integration | product | 15 | 15 passed | 0.342 | — |
| `test/admin-users.integration.test.ts` | integration | product | 7 | 7 passed | 1.260 | — |
| `test/administrator-auth.integration.test.ts` | integration | product | 21 | 21 passed | 1.562 | — |
| `test/administrators.integration.test.ts` | integration | product | 13 | 13 passed | 0.843 | — |
| `test/asset-links.integration.test.ts` | integration | product | 1 | 1 passed | 0.012 | — |
| `test/assistant-closed-proposals.integration.test.ts` | integration | product | 8 | 8 passed | 0.391 | — |
| `test/assistant-global-events.integration.test.ts` | integration | product | 9 | 9 passed | 0.316 | — |
| `test/assistant-limits.integration.test.ts` | integration | product | 13 | 13 passed | 0.969 | — |
| `test/assistant-proposals.integration.test.ts` | integration | product | 21 | 21 passed | 0.336 | — |
| `test/assistant-recruiting-quests.integration.test.ts` | integration | product | 7 | 7 passed | 0.767 | — |
| `test/assistant-resolvers.integration.test.ts` | integration | product | 10 | 10 passed | 0.234 | — |
| `test/assistant.integration.test.ts` | integration | product | 13 | 13 passed | 0.204 | — |
| `test/auth.integration.test.ts` | integration | product | 18 | 18 passed | 0.686 | — |
| `test/campus-boundary.integration.test.ts` | integration | product | 2 | 2 passed | 0.002 | — |
| `test/class-quest-refusals.integration.test.ts` | integration | product | 56 | 56 passed | 9.269 | — |
| `test/class-quests.integration.test.ts` | integration | product | 14 | 14 passed | 1.854 | — |
| `test/collection-statuses.integration.test.ts` | integration | product | 1 | 1 passed | 0.108 | — |
| `test/collection.integration.test.ts` | integration | product | 13 | 13 passed | 0.539 | — |
| `test/database.integration.test.ts` | integration | product | 2 | 2 passed | 0.219 | — |
| `test/demo-seed.integration.test.ts` | integration | product | 3 | 3 passed | 1.628 | — |
| `test/demo-walk.unit.test.ts` | unit | product | 4 | 4 passed | 0.137 | 0.060 |
| `test/ended-global-events.integration.test.ts` | integration | product | 8 | 8 passed | 0.229 | — |
| `test/eval-actions.unit.test.ts` | unit | tooling (AI benchmark) | 20 | 20 passed | 0.017 | 0.021 |
| `test/eval-cases.integration.test.ts` | integration | tooling (AI benchmark) | 28 | 28 passed | 6.943 | — |
| `test/eval-checks.unit.test.ts` | unit | tooling (AI benchmark) | 25 | 25 passed | 0.021 | 0.020 |
| `test/eval-normalise.unit.test.ts` | unit | tooling (AI benchmark) | 23 | 23 passed | 0.019 | 0.011 |
| `test/eval-observed.unit.test.ts` | unit | tooling (AI benchmark) | 15 | 15 passed | 0.010 | 0.025 |
| `test/eval-options.integration.test.ts` | integration | tooling (AI benchmark) | 27 | 27 passed | 0.080 | — |
| `test/eval-run-score.unit.test.ts` | unit | tooling (AI benchmark) | 11 | 11 passed | 0.007 | 0.006 |
| `test/eval-runner.integration.test.ts` | integration | tooling (AI benchmark) | 12 | 12 passed | 0.857 | — |
| `test/eval-scorecard.integration.test.ts` | integration | tooling (AI benchmark) | 11 | 11 passed | 0.008 | — |
| `test/eval-tool-errors.integration.test.ts` | integration | tooling (AI benchmark) | 1 | 1 passed | 0.069 | — |
| `test/friend-answers.integration.test.ts` | integration | product | 9 | 9 passed | 1.662 | — |
| `test/friend-concurrency.integration.test.ts` | integration | product | 4 | 4 passed | 0.945 | — |
| `test/friend-id.integration.test.ts` | integration | product | 9 | 9 passed | 1.399 | — |
| `test/friend-requests.integration.test.ts` | integration | product | 9 | 9 passed | 1.301 | — |
| `test/friend-sharing.integration.test.ts` | integration | product | 8 | 8 passed | 2.084 | — |
| `test/friend-signals.integration.test.ts` | integration | product | 7 | 7 passed | 1.496 | — |
| `test/friends.integration.test.ts` | integration | product | 8 | 8 passed | 1.761 | — |
| `test/geometry.unit.test.ts` | unit | product | 16 | 16 passed | 0.006 | 0.003 |
| `test/global-events.integration.test.ts` | integration | product | 62 | 62 passed | 2.731 | — |
| `test/health.integration.test.ts` | integration | product | 6 | 6 passed | 0.385 | — |
| `test/idempotency.integration.test.ts` | integration | product | 11 | 11 passed | 0.776 | — |
| `test/invite-link-refusals.integration.test.ts` | integration | product | 7 | 7 passed | 1.525 | — |
| `test/invite-links.integration.test.ts` | integration | product | 9 | 9 passed | 1.660 | — |
| `test/lobby.integration.test.ts` | integration | product | 4 | 4 passed | 0.416 | — |
| `test/master-switch.integration.test.ts` | integration | product | 4 | 4 passed | 0.804 | — |
| `test/matching-placements.integration.test.ts` | integration | product | 16 | 16 passed | 2.681 | — |
| `test/matching-quests.integration.test.ts` | integration | product | 13 | 13 passed | 2.132 | — |
| `test/matching-requests.integration.test.ts` | integration | product | 15 | 15 passed | 1.216 | — |
| `test/matching-standing.integration.test.ts` | integration | product | 6 | 6 passed | 0.544 | — |
| `test/matching-states.integration.test.ts` | integration | product | 10 | 10 passed | 0.102 | — |
| `test/matching-unanswered.integration.test.ts` | integration | product | 6 | 6 passed | 0.727 | — |
| `test/menus.integration.test.ts` | integration | product | 18 | 18 passed | 0.710 | — |
| `test/named-place.unit.test.ts` | unit | product | 22 | 22 passed | 0.431 | 0.259 |
| `test/onboarding-guard.integration.test.ts` | integration | product | 13 | 13 passed | 0.878 | — |
| `test/onboarding.integration.test.ts` | integration | product | 14 | 14 passed | 0.807 | — |
| `test/own-quests.integration.test.ts` | integration | product | 14 | 14 passed | 1.173 | — |
| `test/parties.integration.test.ts` | integration | product | 20 | 20 passed | 3.431 | — |
| `test/party-concurrency.integration.test.ts` | integration | product | 6 | 6 passed | 1.928 | — |
| `test/party-end.integration.test.ts` | integration | product | 5 | 5 passed | 2.694 | — |
| `test/party-entry.integration.test.ts` | integration | product | 20 | 20 passed | 6.479 | — |
| `test/party-invitations.integration.test.ts` | integration | product | 16 | 16 passed | 4.701 | — |
| `test/party-join-request-answers.integration.test.ts` | integration | product | 12 | 12 passed | 3.678 | — |
| `test/party-join-requests.integration.test.ts` | integration | product | 11 | 11 passed | 2.409 | — |
| `test/party-leader.integration.test.ts` | integration | product | 15 | 15 passed | 4.299 | — |
| `test/party-leaving.integration.test.ts` | integration | product | 10 | 10 passed | 3.535 | — |
| `test/party-list.integration.test.ts` | integration | product | 8 | 8 passed | 3.386 | — |
| `test/party-sharing.integration.test.ts` | integration | product | 8 | 8 passed | 2.933 | — |
| `test/party-waiting-ends.integration.test.ts` | integration | product | 6 | 6 passed | 3.879 | — |
| `test/place-at-position.integration.test.ts` | integration | product | 10 | 10 passed | 0.088 | — |
| `test/place-lookup.integration.test.ts` | integration | product | 11 | 11 passed | 0.016 | — |
| `test/places.integration.test.ts` | integration | product | 8 | 8 passed | 0.094 | — |
| `test/position-session-end.integration.test.ts` | integration | product | 4 | 4 passed | 1.673 | — |
| `test/position-signals.integration.test.ts` | integration | product | 10 | 10 passed | 2.795 | — |
| `test/positions.integration.test.ts` | integration | product | 14 | 14 passed | 2.849 | — |
| `test/profile-validation.integration.test.ts` | integration | product | 27 | 27 passed | 2.282 | — |
| `test/profile.integration.test.ts` | integration | product | 11 | 11 passed | 0.689 | — |
| `test/published-global-events.integration.test.ts` | integration | product | 7 | 7 passed | 0.183 | — |
| `test/quest-boards.integration.test.ts` | integration | product | 28 | 28 passed | 4.153 | — |
| `test/quest-drop.integration.test.ts` | integration | product | 7 | 7 passed | 1.252 | — |
| `test/quest-end.integration.test.ts` | integration | product | 6 | 6 passed | 1.563 | — |
| `test/quest-entry-by-answer.integration.test.ts` | integration | product | 10 | 10 passed | 4.301 | — |
| `test/quest-invitation-cancels.integration.test.ts` | integration | product | 9 | 9 passed | 3.516 | — |
| `test/quest-invitations.integration.test.ts` | integration | product | 14 | 14 passed | 3.688 | — |
| `test/quest-join-concurrency.integration.test.ts` | integration | product | 3 | 3 passed | 1.088 | — |
| `test/quest-join-requests.integration.test.ts` | integration | product | 19 | 19 passed | 3.744 | — |
| `test/quest-joining.integration.test.ts` | integration | product | 11 | 11 passed | 2.324 | — |
| `test/quest-leader.integration.test.ts` | integration | product | 9 | 9 passed | 1.905 | — |
| `test/quest-progress.integration.test.ts` | integration | product | 13 | 13 passed | 2.358 | — |
| `test/quest-settings.integration.test.ts` | integration | product | 12 | 12 passed | 1.973 | — |
| `test/quest-waiting-requests.integration.test.ts` | integration | product | 4 | 4 passed | 1.600 | — |
| `test/quests.integration.test.ts` | integration | product | 14 | 14 passed | 1.833 | — |
| `test/recruiting-quests.integration.test.ts` | integration | product | 6 | 6 passed | 1.178 | — |
| `test/redis-idempotency-store.integration.test.ts` | integration | product | 19 | 19 passed | 11.285 | — |
| `test/redis-module.integration.test.ts` | integration | product | 1 | 1 passed | 0.178 | — |
| `test/refresh.integration.test.ts` | integration | product | 13 | 13 passed | 1.274 | — |
| `test/route-case.integration.test.ts` | integration | product | 1 | 1 passed | 0.066 | — |
| `test/seed-outlines.integration.test.ts` | integration | product | 12 | 12 passed | 3.415 | — |
| `test/seed-place-outlines.integration.test.ts` | integration | product | 12 | 12 passed | 8.326 | — |
| `test/seed.integration.test.ts` | integration | product | 5 | 5 passed | 4.993 | — |
| `test/session.integration.test.ts` | integration | product | 11 | 11 passed | 1.500 | — |
| `test/settings.integration.test.ts` | integration | product | 1 | 1 passed | 0.433 | — |
| `test/settings.unit.test.ts` | unit | product | 60 | 60 passed | 0.025 | 0.017 |
| `test/shuttle-seed.integration.test.ts` | integration | product | 9 | 9 passed | 9.613 | — |
| `test/shuttle.integration.test.ts` | integration | product | 26 | 26 passed | 0.961 | — |
| `test/sign-out.integration.test.ts` | integration | product | 6 | 6 passed | 0.668 | — |
| `test/signals.integration.test.ts` | integration | product | 3 | 3 passed | 0.164 | — |
| `test/startup.integration.test.ts` | integration | product | 3 | 3 passed | 6.171 | — |
| `test/stored-event-posts.integration.test.ts` | integration | product | 2 | 2 passed | 0.203 | — |
| `test/sub-quests.integration.test.ts` | integration | product | 24 | 24 passed | 3.937 | — |
| `test/timetable-classes.integration.test.ts` | integration | product | 18 | 18 passed | 1.343 | — |
| `test/timetable-limit.integration.test.ts` | integration | product | 3 | 3 passed | 0.707 | — |
| `test/timetable-overlaps.integration.test.ts` | integration | product | 6 | 6 passed | 0.862 | — |
| `test/timetable.integration.test.ts` | integration | product | 12 | 12 passed | 1.717 | — |
| `test/visibility.integration.test.ts` | integration | product | 201 | 201 passed | 65.754 | — |
| `test/walking-route.integration.test.ts` | integration | product | 23 | 23 passed | 0.247 | — |

### 5.2 match-server

`pnpm test:cov`: 99 tests in 14 files.

| File | Level | Tests | Result | Time (s) | Unit-only (s) |
|---|---|---:|---|---:|---:|
| `test/database.integration.test.ts` | integration | 1 | 1 passed | 0.135 | — |
| `test/grouping.unit.test.ts` | unit | 6 | 6 passed | 0.002 | 0.002 |
| `test/health.integration.test.ts` | integration | 4 | 4 passed | 0.110 | — |
| `test/main-server-token.integration.test.ts` | integration | 5 | 5 passed | 0.143 | — |
| `test/match-quests.integration.test.ts` | integration | 6 | 6 passed | 0.689 | — |
| `test/matching-requests.integration.test.ts` | integration | 11 | 11 passed | 0.379 | — |
| `test/matching-withdrawal.integration.test.ts` | integration | 10 | 10 passed | 0.354 | — |
| `test/placements.integration.test.ts` | integration | 13 | 13 passed | 1.010 | — |
| `test/placements.unit.test.ts` | unit | 10 | 10 passed | 0.006 | 0.003 |
| `test/rounds.integration.test.ts` | integration | 7 | 7 passed | 1.804 | — |
| `test/rounds.unit.test.ts` | unit | 6 | 6 passed | 0.002 | 0.002 |
| `test/settings.integration.test.ts` | integration | 1 | 1 passed | 0.057 | — |
| `test/settings.unit.test.ts` | unit | 17 | 17 passed | 0.004 | 0.005 |
| `test/startup.integration.test.ts` | integration | 2 | 2 passed | 5.351 | — |

### 5.3 socket-server

`pnpm test:cov`: 56 tests in 8 files.

| File | Level | Tests | Result | Time (s) | Unit-only (s) |
|---|---|---:|---|---:|---:|
| `test/access-token.unit.test.ts` | unit | 12 | 12 passed | 0.029 | 0.008 |
| `test/health.integration.test.ts` | integration | 4 | 4 passed | 0.038 | — |
| `test/settings.integration.test.ts` | integration | 1 | 1 passed | 0.194 | — |
| `test/settings.unit.test.ts` | unit | 20 | 20 passed | 0.013 | 0.005 |
| `test/shuttle.integration.test.ts` | integration | 1 | 1 passed | 0.028 | — |
| `test/signals.integration.test.ts` | integration | 6 | 6 passed | 0.224 | — |
| `test/startup.integration.test.ts` | integration | 1 | 1 passed | 0.323 | — |
| `test/users.integration.test.ts` | integration | 11 | 11 passed | 1.580 | — |

### 5.4 worker-server

`pnpm test:cov`: 148 tests in 13 files.

| File | Level | Tests | Result | Time (s) | Unit-only (s) |
|---|---|---:|---|---:|---:|
| `test/demo-menus.unit.test.ts` | unit | 2 | 2 passed | 1.966 | 1.338 |
| `test/event-collector.integration.test.ts` | integration | 17 | 17 passed | 3.821 | — |
| `test/event-list-page-parser.unit.test.ts` | unit | 6 | 6 passed | 0.220 | 0.217 |
| `test/event-page-parser.unit.test.ts` | unit | 47 | 47 passed | 1.703 | 1.134 |
| `test/health.integration.test.ts` | integration | 4 | 4 passed | 0.058 | — |
| `test/menu-collector.integration.test.ts` | integration | 14 | 14 passed | 5.889 | — |
| `test/menu-page-parser.unit.test.ts` | unit | 15 | 15 passed | 1.345 | 1.036 |
| `test/settings.integration.test.ts` | integration | 1 | 1 passed | 0.260 | — |
| `test/settings.unit.test.ts` | unit | 12 | 12 passed | 0.009 | 0.008 |
| `test/shuttle-collector.integration.test.ts` | integration | 12 | 12 passed | 0.780 | — |
| `test/shuttle-route-page-parser.unit.test.ts` | unit | 5 | 5 passed | 0.036 | 0.052 |
| `test/shuttle-vehicle-positions-parser.unit.test.ts` | unit | 6 | 6 passed | 0.003 | 0.007 |
| `test/veterinary-menu-page-parser.unit.test.ts` | unit | 7 | 7 passed | 0.343 | 0.338 |

### 5.5 admin

`pnpm test:cov`: 150 tests in 18 files.

| File | Level | Tests | Result | Time (s) | Unit-only (s) |
|---|---|---:|---|---:|---:|
| `__tests__/administrators.integration.test.tsx` | integration | 8 | 8 passed | 0.766 | — |
| `__tests__/collection.integration.test.tsx` | integration | 1 | 1 passed | 0.228 | — |
| `__tests__/event-changes.integration.test.tsx` | integration | 6 | 6 passed | 0.583 | — |
| `__tests__/event-form.integration.test.tsx` | integration | 11 | 11 passed | 0.650 | — |
| `__tests__/event-map.integration.test.tsx` | integration | 4 | 4 passed | 0.399 | — |
| `__tests__/event-page.integration.test.tsx` | integration | 5 | 5 passed | 0.284 | — |
| `__tests__/event-refusals.integration.test.tsx` | integration | 4 | 4 passed | 0.481 | — |
| `__tests__/events.integration.test.tsx` | integration | 5 | 5 passed | 0.251 | — |
| `__tests__/health-answer.unit.test.ts` | unit | 7 | 7 passed | 0.020 | 0.015 |
| `__tests__/main-server.unit.test.ts` | unit | 20 | 20 passed | 0.031 | 0.018 |
| `__tests__/new-event.integration.test.tsx` | integration | 3 | 3 passed | 0.524 | — |
| `__tests__/places.integration.test.tsx` | integration | 8 | 8 passed | 0.372 | — |
| `__tests__/session.integration.test.tsx` | integration | 4 | 4 passed | 0.338 | — |
| `__tests__/sign-in.integration.test.tsx` | integration | 8 | 8 passed | 0.515 | — |
| `__tests__/site-path.unit.test.ts` | unit | 38 | 38 passed | 0.002 | 0.002 |
| `__tests__/site/health.integration.test.ts` | integration | 2 | 2 passed | 0.027 | — |
| `__tests__/site/session.integration.test.ts` | integration | 4 | 4 passed | 0.169 | — |
| `__tests__/users.integration.test.tsx` | integration | 12 | 12 passed | 0.803 | — |

### 5.6 mobile

`pnpm test:cov`: 1888 tests in 161 files.

| File | Level | Tests | Result | Time (s) | Unit-only (s) |
|---|---|---:|---|---:|---:|
| `__tests__/api/answers-parties-and-places.unit.test.ts` | unit | 157 | 157 passed | 0.116 | 0.180 |
| `__tests__/api/answers-quests.unit.test.ts` | unit | 118 | 118 passed | 0.301 | 0.077 |
| `__tests__/api/answers-users.unit.test.ts` | unit | 127 | 127 passed | 0.278 | 0.074 |
| `__tests__/api/client.integration.test.ts` | integration | 13 | 13 passed | 1.633 | — |
| `__tests__/api/errors.unit.test.ts` | unit | 2 | 2 passed | 0.094 | 0.039 |
| `__tests__/api/http-renewal.unit.test.ts` | unit | 8 | 8 passed | 0.116 | 0.221 |
| `__tests__/api/mock-me.integration.test.ts` | integration | 6 | 6 passed | 0.144 | — |
| `__tests__/api/quest-parts.integration.test.ts` | integration | 12 | 12 passed | 0.354 | — |
| `__tests__/api/room-parts.integration.test.ts` | integration | 6 | 6 passed | 0.183 | — |
| `__tests__/api/server-features.integration.test.ts` | integration | 11 | 11 passed | 0.354 | — |
| `__tests__/api/server-friends.integration.test.ts` | integration | 19 | 19 passed | 0.320 | — |
| `__tests__/api/server-me.integration.test.ts` | integration | 13 | 13 passed | 0.355 | — |
| `__tests__/api/server-session.integration.test.ts` | integration | 13 | 13 passed | 0.289 | — |
| `__tests__/api/sign-in.integration.test.ts` | integration | 15 | 15 passed | 0.214 | — |
| `__tests__/auth/google-sign-in.integration.test.ts` | integration | 23 | 23 passed | 0.271 | — |
| `__tests__/auth/google.unit.test.ts` | unit | 10 | 10 passed | 0.283 | 0.059 |
| `__tests__/auth/id-token.unit.test.ts` | unit | 18 | 18 passed | 0.241 | 0.062 |
| `__tests__/auth/server-sign-in.integration.test.ts` | integration | 13 | 13 passed | 0.682 | — |
| `__tests__/background-sharing.integration.test.ts` | integration | 16 | 16 passed | 0.550 | — |
| `__tests__/catalogue.integration.test.tsx` | integration | 3 | 3 passed | 4.195 | — |
| `__tests__/chat-closed-proposal.integration.test.tsx` | integration | 8 | 8 passed | 30.174 | — |
| `__tests__/chat-event-cards.integration.test.tsx` | integration | 5 | 5 passed | 21.287 | — |
| `__tests__/chat-map-buttons.integration.test.tsx` | integration | 5 | 5 passed | 20.028 | — |
| `__tests__/chat-proposal-card.integration.test.tsx` | integration | 6 | 6 passed | 17.626 | — |
| `__tests__/chat-proposal-edit.integration.test.tsx` | integration | 6 | 6 passed | 21.536 | — |
| `__tests__/chat-quest-cards.integration.test.tsx` | integration | 6 | 6 passed | 20.428 | — |
| `__tests__/consent.integration.test.tsx` | integration | 14 | 14 passed | 6.225 | — |
| `__tests__/design-system/app-bar.unit.test.tsx` | unit | 4 | 4 passed | 0.630 | 0.369 |
| `__tests__/design-system/avatar.unit.test.tsx` | unit | 3 | 3 passed | 0.217 | 0.076 |
| `__tests__/design-system/badge.unit.test.tsx` | unit | 1 | 1 passed | 0.440 | 0.064 |
| `__tests__/design-system/bottom-nav.unit.test.tsx` | unit | 6 | 6 passed | 0.583 | 0.728 |
| `__tests__/design-system/bottom-sheet.unit.test.tsx` | unit | 4 | 4 passed | 0.320 | 0.293 |
| `__tests__/design-system/button.unit.test.tsx` | unit | 2 | 2 passed | 0.346 | 0.227 |
| `__tests__/design-system/chat-input.unit.test.tsx` | unit | 4 | 4 passed | 0.677 | 0.750 |
| `__tests__/design-system/chip-row.unit.test.tsx` | unit | 3 | 3 passed | 0.884 | 0.320 |
| `__tests__/design-system/chip.unit.test.tsx` | unit | 4 | 4 passed | 0.670 | 0.517 |
| `__tests__/design-system/dialog.unit.test.tsx` | unit | 5 | 5 passed | 0.677 | 1.402 |
| `__tests__/design-system/event-card.unit.test.tsx` | unit | 2 | 2 passed | 0.363 | 0.102 |
| `__tests__/design-system/full-screen-panel.unit.test.tsx` | unit | 1 | 1 passed | 0.492 | 0.378 |
| `__tests__/design-system/icon.unit.test.tsx` | unit | 2 | 2 passed | 0.399 | 0.072 |
| `__tests__/design-system/list-row.unit.test.tsx` | unit | 3 | 3 passed | 0.354 | 0.250 |
| `__tests__/design-system/map-person.unit.test.tsx` | unit | 6 | 6 passed | 0.362 | 0.124 |
| `__tests__/design-system/map-pin.unit.test.tsx` | unit | 5 | 5 passed | 0.663 | 0.070 |
| `__tests__/design-system/search-field.unit.test.tsx` | unit | 2 | 2 passed | 0.435 | 0.251 |
| `__tests__/design-system/segmented-tabs.unit.test.tsx` | unit | 3 | 3 passed | 0.452 | 0.241 |
| `__tests__/design-system/side-panel.unit.test.tsx` | unit | 3 | 3 passed | 0.375 | 0.243 |
| `__tests__/design-system/states.unit.test.tsx` | unit | 3 | 3 passed | 0.318 | 0.306 |
| `__tests__/design-system/switch.unit.test.tsx` | unit | 2 | 2 passed | 0.147 | 0.205 |
| `__tests__/design-system/text-field.unit.test.tsx` | unit | 3 | 3 passed | 0.264 | 0.123 |
| `__tests__/design-system/toast.unit.test.tsx` | unit | 8 | 8 passed | 0.291 | 0.649 |
| `__tests__/dining-layer.integration.test.tsx` | integration | 10 | 10 passed | 42.242 | — |
| `__tests__/events-matching.integration.test.tsx` | integration | 14 | 14 passed | 44.941 | — |
| `__tests__/events-party-form.integration.test.tsx` | integration | 9 | 9 passed | 34.597 | — |
| `__tests__/events-recruiting.integration.test.tsx` | integration | 13 | 13 passed | 46.783 | — |
| `__tests__/events-tab.integration.test.tsx` | integration | 12 | 12 passed | 46.763 | — |
| `__tests__/features/dining-adapter.unit.test.ts` | unit | 19 | 19 passed | 0.342 | 1.550 |
| `__tests__/features/events-adapter.unit.test.ts` | unit | 26 | 26 passed | 0.085 | 1.566 |
| `__tests__/features/footprints-adapter.unit.test.ts` | unit | 10 | 10 passed | 0.245 | 0.067 |
| `__tests__/features/friends-adapter.unit.test.ts` | unit | 16 | 16 passed | 1.026 | 0.456 |
| `__tests__/features/main-controls-data.integration.test.tsx` | integration | 6 | 6 passed | 0.305 | — |
| `__tests__/features/map-adapter-people.unit.test.ts` | unit | 10 | 10 passed | 0.439 | 0.307 |
| `__tests__/features/map-adapter-places.unit.test.ts` | unit | 11 | 11 passed | 0.446 | 1.795 |
| `__tests__/features/next-quest.unit.test.ts` | unit | 3 | 3 passed | 0.124 | 0.042 |
| `__tests__/features/notifications-adapter.unit.test.ts` | unit | 13 | 13 passed | 0.124 | 0.100 |
| `__tests__/features/parties-adapter.unit.test.ts` | unit | 8 | 8 passed | 0.257 | 0.072 |
| `__tests__/features/party-finding.unit.test.ts` | unit | 6 | 6 passed | 0.135 | 0.110 |
| `__tests__/features/quest-rows.unit.test.ts` | unit | 8 | 8 passed | 0.124 | 0.150 |
| `__tests__/features/room-adapter.unit.test.ts` | unit | 34 | 34 passed | 0.087 | 1.537 |
| `__tests__/features/screen-data-failure.integration.test.tsx` | integration | 9 | 9 passed | 0.779 | — |
| `__tests__/features/screen-data.integration.test.tsx` | integration | 10 | 10 passed | 0.567 | — |
| `__tests__/features/short-name.unit.test.ts` | unit | 4 | 4 passed | 0.143 | 0.048 |
| `__tests__/features/shuttle-adapter.unit.test.ts` | unit | 23 | 23 passed | 0.762 | 2.645 |
| `__tests__/features/walking-route.integration.test.tsx` | integration | 7 | 7 passed | 0.365 | — |
| `__tests__/friend-panel.integration.test.tsx` | integration | 8 | 8 passed | 25.703 | — |
| `__tests__/friend-requests.integration.test.tsx` | integration | 5 | 5 passed | 17.151 | — |
| `__tests__/friends-add.integration.test.tsx` | integration | 12 | 12 passed | 41.415 | — |
| `__tests__/friends-list.integration.test.tsx` | integration | 8 | 8 passed | 31.073 | — |
| `__tests__/friends-server.integration.test.tsx` | integration | 19 | 19 passed | 45.026 | — |
| `__tests__/layers.integration.test.tsx` | integration | 13 | 13 passed | 39.114 | — |
| `__tests__/live.integration.test.tsx` | integration | 13 | 13 passed | 32.793 | — |
| `__tests__/loading.integration.test.tsx` | integration | 9 | 9 passed | 6.495 | — |
| `__tests__/main-card.integration.test.tsx` | integration | 16 | 16 passed | 50.180 | — |
| `__tests__/main-chat.integration.test.tsx` | integration | 18 | 18 passed | 60.873 | — |
| `__tests__/main-controls.integration.test.tsx` | integration | 18 | 18 passed | 56.179 | — |
| `__tests__/main-event-point.integration.test.tsx` | integration | 4 | 4 passed | 16.737 | — |
| `__tests__/main-lists.integration.test.tsx` | integration | 18 | 18 passed | 33.980 | — |
| `__tests__/main-location.integration.test.tsx` | integration | 10 | 10 passed | 25.481 | — |
| `__tests__/main-looks.integration.test.tsx` | integration | 1 | 1 passed | 4.098 | — |
| `__tests__/main-map-moves.unit.test.tsx` | unit | 7 | 7 passed | 0.294 | 0.245 |
| `__tests__/main-markers.integration.test.tsx` | integration | 10 | 10 passed | 28.453 | — |
| `__tests__/main-position.integration.test.tsx` | integration | 9 | 9 passed | 18.218 | — |
| `__tests__/main-room.integration.test.tsx` | integration | 16 | 16 passed | 46.566 | — |
| `__tests__/main-route.integration.test.tsx` | integration | 14 | 14 passed | 29.974 | — |
| `__tests__/main-selection.unit.test.tsx` | unit | 2 | 2 passed | 0.177 | 0.123 |
| `__tests__/main-walk.integration.test.tsx` | integration | 5 | 5 passed | 10.975 | — |
| `__tests__/main.integration.test.tsx` | integration | 10 | 10 passed | 21.114 | — |
| `__tests__/map-ageing.integration.test.tsx` | integration | 3 | 3 passed | 10.867 | — |
| `__tests__/map-camera-area.integration.test.tsx` | integration | 4 | 4 passed | 3.069 | — |
| `__tests__/map-camera.unit.test.tsx` | unit | 12 | 12 passed | 1.166 | 6.967 |
| `__tests__/map-check.integration.test.tsx` | integration | 6 | 6 passed | 2.692 | — |
| `__tests__/map-glide.unit.test.tsx` | unit | 5 | 5 passed | 0.498 | 1.141 |
| `__tests__/map-native-view.unit.test.tsx` | unit | 10 | 10 passed | 0.694 | 4.933 |
| `__tests__/map-native.unit.test.tsx` | unit | 2 | 2 passed | 0.399 | 0.168 |
| `__tests__/map-sources.integration.test.tsx` | integration | 4 | 4 passed | 13.238 | — |
| `__tests__/map.unit.test.tsx` | unit | 13 | 13 passed | 1.688 | 5.526 |
| `__tests__/marker-images.unit.test.tsx` | unit | 4 | 4 passed | 0.356 | 0.606 |
| `__tests__/marker-looks.unit.test.ts` | unit | 2 | 2 passed | 0.368 | 0.062 |
| `__tests__/master-switch.integration.test.tsx` | integration | 7 | 7 passed | 30.064 | — |
| `__tests__/me-versions.integration.test.tsx` | integration | 11 | 11 passed | 35.721 | — |
| `__tests__/me.integration.test.tsx` | integration | 18 | 18 passed | 88.935 | — |
| `__tests__/menus-screen.integration.test.tsx` | integration | 16 | 16 passed | 75.459 | — |
| `__tests__/native-ocr.unit.test.ts` | unit | 3 | 3 passed | 0.157 | 0.049 |
| `__tests__/notifications.integration.test.tsx` | integration | 11 | 11 passed | 48.136 | — |
| `__tests__/onboarding-fields.integration.test.tsx` | integration | 10 | 10 passed | 9.145 | — |
| `__tests__/onboarding-interests.integration.test.tsx` | integration | 9 | 9 passed | 13.066 | — |
| `__tests__/onboarding-rules.integration.test.tsx` | integration | 9 | 9 passed | 0.798 | — |
| `__tests__/onboarding.integration.test.tsx` | integration | 13 | 13 passed | 5.639 | — |
| `__tests__/party-boards.integration.test.tsx` | integration | 11 | 11 passed | 50.875 | — |
| `__tests__/party-find-mock.integration.test.tsx` | integration | 15 | 15 passed | 77.133 | — |
| `__tests__/party-find.integration.test.tsx` | integration | 17 | 17 passed | 59.705 | — |
| `__tests__/party-form-edit.integration.test.tsx` | integration | 8 | 8 passed | 44.738 | — |
| `__tests__/party-form-parts.integration.test.tsx` | integration | 8 | 8 passed | 30.889 | — |
| `__tests__/party-form.integration.test.tsx` | integration | 14 | 14 passed | 81.229 | — |
| `__tests__/party-invites.integration.test.tsx` | integration | 8 | 8 passed | 31.295 | — |
| `__tests__/party-mine-activation.integration.test.tsx` | integration | 4 | 4 passed | 17.524 | — |
| `__tests__/party-mine-mock.integration.test.tsx` | integration | 2 | 2 passed | 9.098 | — |
| `__tests__/party-mine.integration.test.tsx` | integration | 11 | 11 passed | 53.004 | — |
| `__tests__/position-sending.integration.test.tsx` | integration | 11 | 11 passed | 62.021 | — |
| `__tests__/private-party.integration.test.tsx` | integration | 6 | 6 passed | 25.250 | — |
| `__tests__/profile-edit.integration.test.tsx` | integration | 3 | 3 passed | 12.411 | — |
| `__tests__/quest-groups.integration.test.tsx` | integration | 1 | 1 passed | 4.648 | — |
| `__tests__/quests-screen.integration.test.tsx` | integration | 9 | 9 passed | 41.964 | — |
| `__tests__/room-activation.integration.test.tsx` | integration | 11 | 11 passed | 59.346 | — |
| `__tests__/room-done.integration.test.tsx` | integration | 2 | 2 passed | 10.995 | — |
| `__tests__/room-joining.integration.test.tsx` | integration | 11 | 11 passed | 42.645 | — |
| `__tests__/room-people.integration.test.tsx` | integration | 17 | 17 passed | 82.621 | — |
| `__tests__/room-plan.integration.test.tsx` | integration | 13 | 13 passed | 66.344 | — |
| `__tests__/room-typed-place.integration.test.tsx` | integration | 12 | 12 passed | 66.066 | — |
| `__tests__/room-walking.integration.test.tsx` | integration | 9 | 9 passed | 55.879 | — |
| `__tests__/room-wireframe.integration.test.tsx` | integration | 17 | 17 passed | 81.575 | — |
| `__tests__/server-app.integration.test.tsx` | integration | 8 | 8 passed | 16.154 | — |
| `__tests__/shell.integration.test.tsx` | integration | 17 | 17 passed | 41.402 | — |
| `__tests__/shuttle-layer.integration.test.tsx` | integration | 17 | 17 passed | 68.260 | — |
| `__tests__/shuttle-vehicles.integration.test.tsx` | integration | 9 | 9 passed | 55.138 | — |
| `__tests__/sign-in.integration.test.tsx` | integration | 17 | 17 passed | 4.443 | — |
| `__tests__/storage/kept-ids.integration.test.ts` | integration | 3 | 3 passed | 0.133 | — |
| `__tests__/timetable-import-pipeline.integration.test.tsx` | integration | 1 | 1 passed | 9.315 | — |
| `__tests__/timetable-import-plan.unit.test.ts` | unit | 3 | 3 passed | 3.101 | 7.460 |
| `__tests__/timetable-import.integration.test.tsx` | integration | 14 | 14 passed | 51.544 | — |
| `__tests__/timetable-ocr-cases.unit.test.ts` | unit | 17 | 17 passed | 3.544 | 3.998 |
| `__tests__/timetable-ocr-edges.unit.test.ts` | unit | 6 | 6 passed | 3.510 | 1.941 |
| `__tests__/timetable-ocr-grid.unit.test.ts` | unit | 12 | 12 passed | 3.202 | 3.967 |
| `__tests__/timetable-ocr-pixels.unit.test.ts` | unit | 6 | 6 passed | 3.114 | 2.021 |
| `__tests__/timetable-ocr-screenshots.unit.test.ts` | unit | 18 | 13 passed, 4 skipped, 1 todo | 7.478 | 5.107 |
| `__tests__/timetable-ocr-text.unit.test.ts` | unit | 18 | 18 passed | 2.982 | 4.440 |
| `__tests__/timetable-server.integration.test.tsx` | integration | 5 | 5 passed | 6.171 | — |
| `__tests__/timetable-versions-refused.integration.test.ts` | integration | 11 | 11 passed | 0.442 | — |
| `__tests__/timetable-versions-sync.integration.test.ts` | integration | 17 | 17 passed | 1.198 | — |
| `__tests__/timetable-versions.integration.test.ts` | integration | 14 | 14 passed | 0.532 | — |
| `__tests__/timetable-week.unit.test.ts` | unit | 12 | 12 passed | 0.131 | 0.097 |
| `__tests__/timetable.integration.test.tsx` | integration | 13 | 13 passed | 71.805 | — |

### 5.7 flow-tests

`pnpm test` and `pnpm test:admin-ui`, both in `flow-tests/`.

| Command | File | Level | Kind | Tests | Result | Time (s) |
|---|---|---|---|---:|---|---:|
| `pnpm test` | `test/campus-services.e2e.test.ts` | end-to-end | product | 1 | 1 passed | 0.950 |
| `pnpm test` | `test/deploy-stack.e2e.test.ts` | end-to-end | product | 6 | 6 passed | 15.600 |
| `pnpm test` | `test/event.e2e.test.ts` | end-to-end | product | 1 | 1 passed | 2.205 |
| `pnpm test` | `test/friend.e2e.test.ts` | end-to-end | product | 1 | 1 passed | 4.765 |
| `pnpm test` | `test/quest-group.e2e.test.ts` | end-to-end | product | 1 | 1 passed | 0.311 |
| `pnpm test` | `test/session.e2e.test.ts` | end-to-end | product | 1 | 1 passed | 1.705 |
| `pnpm test` | `test/stack.integration.test.ts` | integration | tooling (harness self-test) | 2 | 2 passed | 0.533 |
| `pnpm test:admin-ui` | `test/admin-ui/global-events.e2e.test.ts` | end-to-end | product | 2 | 2 passed | 3.924 |

Each test, with its result and time, as the JUnit reports give them:

| Command | File | Test | Result | Time (s) |
|---|---|---|---|---:|
| `pnpm test` | `test/campus-services.e2e.test.ts` | a student finds today's menus and a shuttle at its stop, collected by the worker | passed | 0.949 |
| `pnpm test` | `test/deploy-stack.e2e.test.ts` | Through the proxy, `/deploy-status` serves a JSON file placed in the status folder, and `/apk/` lists a file placed in the APK folder. | passed | 0.122 |
| `pnpm test` | `test/deploy-stack.e2e.test.ts` | Through the proxy, `/health/ready` answers 200 from the main server. | passed | 0.137 |
| `pnpm test` | `test/deploy-stack.e2e.test.ts` | Through the proxy, `/socket.io/?EIO=4&transport=polling` answers an engine.io handshake, and a socket.io client connecting over the WebSocket transport with a bad token receives the socket server's connection error, which shows the upgrade reached it. | passed | 0.123 |
| `pnpm test` | `test/deploy-stack.e2e.test.ts` | Through the proxy, an unknown path gets the main server's 404 body, not Caddy's. | passed | 0.128 |
| `pnpm test` | `test/deploy-stack.e2e.test.ts` | `docker compose config` shows the proxy as the only service with a published port, every service with `restart: unless-stopped`, and the json-file log limits on every service. | passed | 0.169 |
| `pnpm test` | `test/deploy-stack.e2e.test.ts` | `docker compose config` with the demo profile lists `demo-seed` and `demo-walker` and not `demo-menus`; without the profile it lists none of the three. | passed | 0.235 |
| `pnpm test` | `test/event.e2e.test.ts` | two students matched for an event meet in its Party and see each other on the way there | passed | 2.205 |
| `pnpm test` | `test/friend.e2e.test.ts` | two Friends from an Invite Link see each other, and stop seeing each other when they part | passed | 4.765 |
| `pnpm test` | `test/quest-group.e2e.test.ts` | a Leader accepts two Users into an Approval Quest and ends it with its Party, and the others are told each time | passed | 0.311 |
| `pnpm test` | `test/session.e2e.test.ts` | a sign-in on a second phone ends the first phone's Session, and only the second phone's positions reach a Friend | passed | 1.704 |
| `pnpm test` | `test/stack.integration.test.ts` | a stack of its own project, Compose files and settings file gets the generated values and the caller's | passed | 0.319 |
| `pnpm test` | `test/stack.integration.test.ts` | docker compose runs on the flow stack when no stack is named | passed | 0.214 |
| `pnpm test:admin-ui` | `test/admin-ui/global-events.e2e.test.ts` | W1: an Administrator publishes a Draft on the admin site, and a connected User is told and sees it | passed | 1.470 |
| `pnpm test:admin-ui` | `test/admin-ui/global-events.e2e.test.ts` | W2: a Draft without a start or a position cannot be published, the site names what is missing, and no User is told | passed | 2.454 |

### 5.8 mobile: device runs

`pnpm test:device` in `mobile/`: the Maestro flows on the Android emulator.

| File | Flow | Result | Time (s) | Failure |
|---|---|---|---:|---|
| `maestro/integration/m1-first-run.yaml` | M1 first run, then a relaunch to the map | passed | 44.253 | — |
| `maestro/integration/m2-invite-link-cold-start.yaml` | M2 an Invite Link opened on a cold start | **failed** | 74.846 | `Assertion is false: "유지안님의 친구 초대" is visible` |
| `maestro/integration/m2-invite-link-warm-start.yaml` | M2 an Invite Link opened on a warm start | passed | 57.518 | — |

### 5.9 infra: bats

`bats --recursive infra/deploy .github/release` on the Mac. The 8 tests marked **not ok** fail only on macOS and pass in CI (section 6.6). The 45 manifest checks of `targets.sh` are in section 6.7.

| # | Test | Folder | Result |
|---:|---|---|---|
| 1 | a fresh settings file holds every variable of the contract; the generated values are present, non-empty and distinct; exactly KAKAO_REST_API_KEY, INITIAL_ADMINISTRATOR_EMAILS and DEMO_ACCOUNT_EMAILS are CHANGE_ME; PUBLIC_URL, the two Google client ids, the fingerprints and COMPOSE_PROFILES have the spec's fixed values | `infra/deploy` | ok |
| 2 | the key pair is a P-256 pair in one-line PEM form that openssl reads back as PKCS8 private and SPKI public keys, and the public key matches the private | `infra/deploy` | ok |
| 3 | a second run leaves an existing settings file byte for byte as it was | `infra/deploy` | ok |
| 4 | with fakes for apt-get, git, systemctl and install, a first run installs the three packages and jq, clones, installs the five units and enables only the two timers; a second run on a prepared machine installs nothing again and fails nothing | `infra/deploy` | ok |
| 5 | the folders are created with the team group, the secrets and backups folders closed to others, the rest group-writable and readable by others | `infra/deploy` | ok |
| 6 | the unit files carry the schedule of the spec's "Timers" and the deploy service points its environment at the settings file, the status folder and the backups folder of the contract | `infra/deploy` | ok |
| 7 | the redeploy service writes the request file into the deploy service's status folder, then starts the deploy service without waiting for it, and nothing enables it | `infra/deploy` | ok |
| 8 | the settings example names the variables of a fresh settings file, each under a comment of its own | `infra/deploy` | ok |
| 9 | a team group of root stops the bootstrap before it changes anything | `infra/deploy` | ok |
| 10 | the settings file belongs to the team group and is closed to others | `infra/deploy` | ok |
| 11 | with the fakes, a successful run calls fetch, the check-runs request, the dump, reset and clean, compose build, compose up, the two smoke requests, the prunes, in that order, and writes a status file with every field of the spec's "The status file" and recreatedServices taken from Compose's output | `infra/deploy` | ok |
| 12 | a run that deploys logs a line for each of the eight steps, the clean among them, in their order | `infra/deploy` | ok |
| 13 | the tip equal to the last deployed commit gives up-to-date and no other command runs | `infra/deploy` | ok |
| 14 | all five required checks success gives deploy; one missing or in_progress gives waiting-for-ci; one failure gives ci-failed and the commit is not looked at again; a failed admin or mobile check alone still gives deploy | `infra/deploy` | ok |
| 15 | a required check that passed on one push of the commit counts as passed, though its run on another push failed | `infra/deploy` | ok |
| 16 | a required check whose only run was cancelled, went stale or awaits an action gives waiting-for-ci, also beside a failed run; failure, timed_out, startup_failure, neutral and skipped give ci-failed | `infra/deploy` | ok |
| 17 | after a failed build, attempts 1 and 2 retry the same commit, attempt 3 gives held, and a new tip clears the hold | `infra/deploy` | ok |
| 18 | a build that fails runs no compose up, so the containers that ran before keep running; a compose up that fails after the build gives unhealthy, deployedCommit stays the commit deployed before, recreatedServices comes from that compose up, and the commit is retried and held as after a failed build | `infra/deploy` | ok |
| 19 | nine dumps give the two oldest for deletion; no running database gives no dump | `infra/deploy` | ok |
| 20 | a run with a running database leaves the newest seven dumps, its own among them | `infra/deploy` | ok |
| 21 | CHANGE_ME in the settings file gives secrets-missing and no docker call | `infra/deploy` | ok |
| 22 | the exit status is non-zero for build-failed, unhealthy and secrets-missing, zero otherwise | `infra/deploy` | ok |
| 23 | a check-runs request that GitHub refuses, as it does past the hourly limit, gives waiting-for-ci | `infra/deploy` | ok |
| 24 | a failed fetch exits non-zero and leaves the status file as it was | `infra/deploy` | ok |
| 25 | a socket server answer that is not an engine.io handshake gives unhealthy | `infra/deploy` | ok |
| 26 | a held commit is tried again from attempt 1 by a run that finds the request file, which the run removes; without the file, a run under systemd, as systemctl start snu-now-deploy starts one, leaves it held | `infra/deploy` | ok |
| 27 | a run outside systemd, as sudo bash deploy.sh starts one, asks GitHub again about a ci-failed commit | `infra/deploy` | ok |
| 28 | the name check accepts a server's tag and an all tag, and gives the servers and the image tag | `.github/release` | ok |
| 29 | the name check refuses every other name, a branch and an app tag among them | `.github/release` | ok |
| 30 | the gate goes on once every CI job of the commit has passed, and only reads CI's runs and their jobs | `.github/release` | **not ok** |
| 31 | a job that failed in every run of the commit stops the gate | `.github/release` | **not ok** |
| 32 | a job that failed on the branch's push but still runs on the tag's is waited for, and one success of each job is enough | `.github/release` | **not ok** |
| 33 | a run that has not listed its jobs yet keeps a job that failed elsewhere waiting | `.github/release` | **not ok** |
| 34 | a job that failed on the branch's push is waited for until GitHub lists the tag's run | `.github/release` | **not ok** |
| 35 | the gate waits while the commit has no CI run, and fails once its limit passes | `.github/release` | ok |
| 36 | a run cancelled by a newer push to its branch is waited for, not failed | `.github/release` | **not ok** |
| 37 | GitHub not answering is waited for | `.github/release` | **not ok** |
| 38 | the secrets files hold every parameter, the database addresses with their passwords encoded, and the key pair with its line breaks, and no value is printed | `.github/release` | ok |
| 39 | a missing parameter, a key without line breaks, a value over two lines, or no database endpoint fails, naming the parameter and printing no value | `.github/release` | ok |
| 40 | after a rollout, only the generated ConfigMaps and Secrets that no Deployment and no pod names, and that are not new, are chosen for deletion | `.github/release` | **not ok** |

## 6. Other outputs of the run

The outputs that 2.2 refers to beside the coverage reports, copied as described in 1.1.

### 6.1 mobile (Jest): warnings in the log

Before this summary the log also has one warning from Jest, "A worker process has failed to exit gracefully and has been force exited."; the summary still counts every suite as passed. The same log holds 18 warnings that tests printed through `console.error`, all React's "An update to … inside a test was not wrapped in act(...)" (ToastProvider 4, WeekCard 4, MainScreen 2, QuestList 2, TimetableScreen 2, WeekGrid 2, BottomSheet 1, SidePanel 1). They fail no test, and the unit-only log has none.

### 6.2 mobile: device runs, the JUnit report

The text the failing step waits for, "유지안님의 친구 초대", is the title of the Invite screen, "Yujian's friend invitation": it names the user who sent the link in the in-app mock data, who is not yet a friend (`mobile/src/screens/friends/invite-screen.tsx`; the sender is in `OTHER_USERS` in `mobile/src/api/mock/data/friends.ts`).

The JUnit report Maestro wrote, `report.xml`, whole: the suite's totals, and each flow's name, file, time in seconds, status (`SUCCESS` or `ERROR`) and failure message:

```
<?xml version='1.0' encoding='UTF-8'?>
<testsuites>
  <testsuite name="Test Suite" device="emulator-5554" tests="3" failures="1" time="176.641" timestamp="2026-10-23T17:38:20">
    <testcase id="M2 an Invite Link opened on a warm start" name="M2 an Invite Link opened on a warm start" classname="M2 an Invite Link opened on a warm start" file="maestro/integration/m2-invite-link-warm-start.yaml" time="57.518" timestamp="2026-10-23T17:38:20" status="SUCCESS"/>
    <testcase id="M2 an Invite Link opened on a cold start" name="M2 an Invite Link opened on a cold start" classname="M2 an Invite Link opened on a cold start" file="maestro/integration/m2-invite-link-cold-start.yaml" time="74.846" timestamp="2026-10-23T17:39:18" status="ERROR">
      <failure>Assertion is false: "유지안님의 친구 초대" is visible</failure>
    </testcase>
    <testcase id="M1 first run, then a relaunch to the map" name="M1 first run, then a relaunch to the map" classname="M1 first run, then a relaunch to the map" file="maestro/integration/m1-first-run.yaml" time="44.253" timestamp="2026-10-23T17:40:33" status="SUCCESS"/>
  </testsuite>
</testsuites>
```

### 6.3 M2 on a cold start: rerun and adb check

Rerun alone right after the measurement (from 17:41 KST), the cold-start flow failed again at the same step. The rerun took 74.48 s; the measured flow took 74.85 s. The command, not part of the measurement:

`(cd mobile && JAVA_HOME=$(brew --prefix openjdk@17)/libexec/openjdk.jdk/Contents/Home PATH=$HOME/.maestro/bin:$PATH maestro test --format junit --output device-results/rerun-m2-cold/report.xml --test-output-dir device-results/rerun-m2-cold maestro/integration/m2-invite-link-cold-start.yaml)   # exits 1 the same way`

The adb check ran after the measurement, at 17:47:57 KST, on a second cold boot of the same emulator, with the commands below. The app stays installed and signed in from the flows above.

```
$ANDROID_HOME/emulator/emulator -avd Medium_Phone -no-snapshot-load -no-audio &
until [ "$(adb shell getprop sys.boot_completed | tr -d '\r')" = 1 ]; do sleep 2; done; sleep 10
adb shell am force-stop com.bonnieandclaude.snunow
adb shell am start -W -a android.intent.action.VIEW -d snunow://invite/from-yujian com.bonnieandclaude.snunow   # cold start: the map after 3 s
adb shell am start -W -a android.intent.action.VIEW -d snunow://invite/from-yujian com.bonnieandclaude.snunow   # app running: the accept screen after 2 s
adb emu kill
```

The `#` and `##` lines are the check's own headings, and the last line of each part ("map after 3 s", "accept screen after 2 s") was noted by hand from the screen; every other line is adb's output:

```
# By-hand check of M2 cold vs warm, 2026-10-23 17:47:57 KST, after the measurement, the app signed in by the rerun flow
## cold: am force-stop, then am start VIEW snunow://invite/from-yujian
Starting: Intent { act=android.intent.action.VIEW dat=snunow://invite/... pkg=com.bonnieandclaude.snunow }
Status: ok
LaunchState: COLD
Activity: com.bonnieandclaude.snunow/.MainActivity
TotalTime: 603
WaitTime: 606
Complete
map after 3 s
## warm: app running, am start VIEW snunow://invite/from-yujian again
Starting: Intent { act=android.intent.action.VIEW dat=snunow://invite/... pkg=com.bonnieandclaude.snunow }
Warning: Activity not started, intent has been delivered to currently running top-most instance.
Status: ok
LaunchState: UNKNOWN (0)
Activity: com.bonnieandclaude.snunow/.MainActivity
TotalTime: 0
WaitTime: 10
Complete
accept screen after 2 s
```

### 6.4 flow-tests: JUnit totals

The JUnit report's totals, its `<testsuites>` line:

```
<testsuites name="vitest tests" tests="13" failures="0" errors="0" time="26.070743249">
```

Duration counts from Vitest's start, so it includes the global setup (`test/global-setup.ts`), which builds the images and starts the stack with `docker compose up --build --wait` before the first test; in this run that build rebuilt the images' install and build layers, because the `package.json` files had changed. `tests`, 26.07 s, the same as the JUnit report's time, is the time the test files ran. The 13 tests in 7 files include the harness self-test (`test/stack.integration.test.ts`, 2 tests in 1 file), tooling that 2.2, Test counts, counts apart from the 11 end-to-end tests in 6 files.

### 6.5 flow-tests: admin UI, JUnit totals

The JUnit report's totals, its `<testsuites>` line:

```
<testsuites name="vitest tests" tests="2" failures="0" errors="0" time="3.924401958">
```

Duration counts from Vitest's start, so it includes the global setup (`test/admin-ui/global-setup.ts`), which builds the images and starts the stack with `docker compose up --build --wait` before the first test; in this run that build also rebuilt the images' install and build layers. `tests`, 3.92 s, the same as the JUnit report's time, is the time the test files ran.

### 6.6 infra: bats, the failing tests' output

bats prints TAP: a plan line, then one `ok` or `not ok` line per test; TAP has no totals line. Below are the plan line and each failing test's `not ok` line, with the three lines bats printed under it: the file and line, the command that failed, and the first line of the test's error output. Under `not ok 40`, the 3 further lines, `date`'s usage text, are left out. In 7 error lines bats printed the absolute path of the file on the measuring machine; it is shortened here to the repository-relative path, `.github/release/test/release.bats`, and nothing else in those lines is changed.

```
1..40
not ok 30 the gate goes on once every CI job of the commit has passed, and only reads CI's runs and their jobs
# (in test file .github/release/test/release.bats, line 101)
#   `mapfile -t jobs < <(ci_jobs completed success)' failed with status 127
# .github/release/test/release.bats: line 101: mapfile: command not found
not ok 31 a job that failed in every run of the commit stops the gate
# (in test file .github/release/test/release.bats, line 116)
#   `mapfile -t jobs < <(ci_jobs completed success mobile; echo 'mobile completed failure')' failed with status 127
# .github/release/test/release.bats: line 116: mapfile: command not found
not ok 32 a job that failed on the branch's push but still runs on the tag's is waited for, and one success of each job is enough
# (in test file .github/release/test/release.bats, line 129)
#   `mapfile -t branch_jobs < <(ci_jobs completed success mobile; echo 'mobile completed failure')' failed with status 127
# .github/release/test/release.bats: line 129: mapfile: command not found
not ok 33 a run that has not listed its jobs yet keeps a job that failed elsewhere waiting
# (in test file .github/release/test/release.bats, line 144)
#   `mapfile -t branch_jobs < <(ci_jobs completed success mobile; echo 'mobile completed failure')' failed with status 127
# .github/release/test/release.bats: line 144: mapfile: command not found
not ok 34 a job that failed on the branch's push is waited for until GitHub lists the tag's run
# (in test file .github/release/test/release.bats, line 159)
#   `mapfile -t branch_jobs < <(ci_jobs completed success mobile; echo 'mobile completed failure')' failed with status 127
# .github/release/test/release.bats: line 159: mapfile: command not found
not ok 36 a run cancelled by a newer push to its branch is waited for, not failed
# (in test file .github/release/test/release.bats, line 184)
#   `mapfile -t jobs < <(ci_jobs completed success flow-tests; echo 'flow-tests completed cancelled')' failed with status 127
# .github/release/test/release.bats: line 184: mapfile: command not found
not ok 37 GitHub not answering is waited for
# (in test file .github/release/test/release.bats, line 196)
#   `mapfile -t jobs < <(ci_jobs completed success)' failed with status 127
# .github/release/test/release.bats: line 196: mapfile: command not found
not ok 40 after a rollout, only the generated ConfigMaps and Secrets that no Deployment and no pod names, and that are not new, are chosen for deletion
# (in test file .github/release/test/release.bats, line 287)
#   `now=$(date -u -d 2026-11-13T03:00:00Z +%s)' failed
# date: illegal option -- d
```

Counted from its lines: 32 `ok` and 8 `not ok` of 40. The first 27 are `infra/deploy`'s, all `ok`; the 8 `not ok` are all in `.github/release/test/release.bats`. Rerun alone after the measurement, `release.bats` printed `1..13`, 5 `ok` and the same 8 `not ok`. In CI run [39917404454](https://github.com/snuhcs-course/swpp-2026-project-team-09/actions/runs/39917404454) at the same commit, on Ubuntu with bats 1.13.0, the job `release-script` printed `1..13` and 13 `ok`, and the job `deploy-scripts` printed `1..27` and 27 `ok`.

release.bats alone, after the measurement:

`bats .github/release/test/release.bats   # exits 1 on macOS: the same 8 of 13 fail`

### 6.7 infra: manifest checks

targets.sh prints one `ok:` or `not ok:` line per check, and a line `<n> failed` only when a check fails. Its whole output, 45 lines, all `ok:`, with no failure line; exit 0:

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
ok: git ignores secrets.env
ok: git ignores access-token-private-key.pem
ok: git ignores access-token-public-key.pem
```

### 6.8 match-server: one line that varies between runs

**match-server varies by one line between runs.** `src/matching/round.service.ts` line 72, the round timer's error handler, runs only when a round the timer started fails during the tests; it did not run here, but did in an earlier run of the same code, before the measurement, which gave 96.06 / 84.72 / 97.29 / 96.21 %. Every target is met either way.
