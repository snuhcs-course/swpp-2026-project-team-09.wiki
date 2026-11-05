# Testing Documentation – Iteration 3 Coverage Details

The details behind [Testing Documentation](https://github.com/snuhcs-course/swpp-2026-project-team-09/wiki/Testing-Documentation), 2.2 Results, Iteration 3: coverage per folder and per file, the unit-only runs, every test file, and the outputs that 2.2 points to. All figures are from one run at [`eb1f88bc`](https://github.com/snuhcs-course/swpp-2026-project-team-09/commit/eb1f88bc604e7c74123fc6433c9c526780047208) on `3.0/Main`, 2026-11-06, 05:58–06:43 KST, on a MacBook Air (Apple M2, 24 GB, macOS 26.6.2) with Node 24.14.0 and pnpm 12.6.0. The commands are in [Testing Documentation](https://github.com/snuhcs-course/swpp-2026-project-team-09/wiki/Testing-Documentation), 2.1, Reproducible commands. The Iteration 2 run's details stay on [Testing Documentation – Iteration 2 Coverage Details](https://github.com/snuhcs-course/swpp-2026-project-team-09/wiki/Testing-Documentation-%E2%80%93-Iteration-2-Coverage-Details).

**Outcome:** every coverage target is met on the whole suite, and flow-tests and the end-to-end journeys pass. One goal is not met: device run M2 on a cold start, the same product defect as in Iteration 2. Infra's bats tests pass 54 of 54 in CI at the same commit and 44 of 54 on the Mac, where macOS's bash and date lack features they use.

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

Each block below is the tool's own text output, copied verbatim from the run at [`eb1f88bc`](https://github.com/snuhcs-course/swpp-2026-project-team-09/commit/eb1f88bc604e7c74123fc6433c9c526780047208). Terminal colour codes are stripped and nothing else is changed; where a line is left out, the text says which. In the run, the Vitest and Jest commands also had reporter flags that save a JSON or JUnit copy of the results (for example `pnpm test:cov --reporter=default --reporter=json --outputFile.json=…`, and `--json --outputFile=…` for Jest); those flags change no figure.

Vitest (the four servers, admin and flow-tests) prints its test summary (Test Files, Tests, Start at, Duration) and then the coverage summary; Jest (mobile) prints the coverage summary first and then its test summary (Test Suites, Tests, Snapshots, Time); the one line in each that names the run's JSON report file is left out. The coverage tools floor each percentage to two decimals and drop trailing zeros, with covered/total beside it; Duration and Time are the runners' own timings. After each coverage block comes the table that `node ../scripts/coverage-by-file-set.ts coverage/coverage-summary.json` printed in the same package after that run, before the next one: each file set of the coverage goals, and the sets reported for the unit-only runs, with its file count and the same floored figures, written with two decimals, a space before %, and `– (0/0)` where a set has nothing to count.

## 2. Coverage per folder

Each package's folders, as its HTML coverage report lists them. A folder's figures sum the files directly in it, not those of its subfolders. The last row is the package total, the coverage tool's own. Whole suite, `pnpm test:cov`.

### 2.1 main-server

284 files in 52 folders.

| Folder | Files | Statements % | Branches % | Functions % | Lines % |
|---|---:|---:|---:|---:|---:|
| `src` | 7 | 2.38 (4/168) | 6.25 (3/48) | 5.26 (2/38) | 2.58 (4/155) |
| `src/administrators` | 3 | 100.00 (33/33) | 90.00 (9/10) | 100.00 (16/16) | 100.00 (31/31) |
| `src/administrators/dto` | 2 | 100.00 (2/2) | — (0/0) | 100.00 (1/1) | 100.00 (2/2) |
| `src/assistant` | 11 | 97.22 (175/180) | 91.20 (83/91) | 96.82 (61/63) | 97.54 (159/163) |
| `src/assistant/chat` | 1 | 100.00 (5/5) | — (0/0) | 100.00 (4/4) | 100.00 (5/5) |
| `src/assistant/dto` | 1 | 100.00 (15/15) | 100.00 (6/6) | 100.00 (6/6) | 100.00 (13/13) |
| `src/assistant/free-time` | 12 | 98.38 (365/371) | 89.09 (237/266) | 98.54 (135/137) | 98.81 (334/338) |
| `src/assistant/library` | 12 | 96.63 (459/475) | 91.95 (446/485) | 99.12 (113/114) | 96.70 (440/455) |
| `src/assistant/tools` | 15 | 98.18 (271/276) | 91.59 (218/238) | 100.00 (93/93) | 98.06 (253/258) |
| `src/assistant/tutorial` | 2 | 100.00 (11/11) | 83.33 (5/6) | 100.00 (5/5) | 100.00 (10/10) |
| `src/auth` | 12 | 95.33 (184/193) | 91.95 (80/87) | 95.45 (42/44) | 95.31 (183/192) |
| `src/auth/dto` | 6 | 100.00 (2/2) | — (0/0) | — (0/0) | 100.00 (2/2) |
| `src/collection` | 4 | 100.00 (20/20) | 84.61 (11/13) | 100.00 (11/11) | 100.00 (20/20) |
| `src/collection/dto` | 2 | 100.00 (1/1) | — (0/0) | — (0/0) | 100.00 (1/1) |
| `src/common` | 26 | 98.78 (162/164) | 95.65 (44/46) | 98.63 (72/73) | 98.70 (153/155) |
| `src/demo` | 4 | 97.36 (111/114) | 74.46 (35/47) | 100.00 (38/38) | 97.19 (104/107) |
| `src/friends` | 5 | 100.00 (158/158) | 93.84 (61/65) | 100.00 (61/61) | 100.00 (154/154) |
| `src/friends/dto` | 1 | 100.00 (6/6) | 50.00 (1/2) | 100.00 (3/3) | 100.00 (6/6) |
| `src/global-events` | 25 | 98.27 (1139/1159) | 92.85 (819/882) | 99.22 (384/387) | 98.10 (1037/1057) |
| `src/global-events/dto` | 6 | 100.00 (34/34) | 94.87 (37/39) | 100.00 (15/15) | 100.00 (32/32) |
| `src/health` | 2 | 100.00 (12/12) | — (0/0) | 100.00 (5/5) | 100.00 (12/12) |
| `src/invite-links` | 4 | 100.00 (48/48) | 94.44 (17/18) | 100.00 (17/17) | 100.00 (48/48) |
| `src/invite-links/dto` | 1 | — (0/0) | — (0/0) | — (0/0) | — (0/0) |
| `src/library` | 8 | 93.09 (310/333) | 79.71 (110/138) | 97.11 (101/104) | 92.48 (283/306) |
| `src/library/dto` | 1 | 100.00 (2/2) | — (0/0) | — (0/0) | 100.00 (2/2) |
| `src/lobby` | 3 | 100.00 (11/11) | 50.00 (2/4) | 100.00 (4/4) | 100.00 (11/11) |
| `src/lobby/dto` | 1 | — (0/0) | — (0/0) | — (0/0) | — (0/0) |
| `src/location-sharing` | 5 | 100.00 (109/109) | 97.05 (33/34) | 100.00 (35/35) | 100.00 (101/101) |
| `src/location-sharing/dto` | 2 | 100.00 (2/2) | — (0/0) | — (0/0) | 100.00 (2/2) |
| `src/matching` | 5 | 100.00 (112/112) | 95.65 (44/46) | 100.00 (30/30) | 100.00 (110/110) |
| `src/matching/dto` | 2 | 100.00 (9/9) | — (0/0) | 100.00 (1/1) | 100.00 (9/9) |
| `src/menus` | 5 | 100.00 (42/42) | 75.00 (6/8) | 100.00 (21/21) | 100.00 (39/39) |
| `src/menus/dto` | 2 | 100.00 (14/14) | 100.00 (2/2) | 100.00 (8/8) | 100.00 (12/12) |
| `src/parties` | 9 | 98.62 (286/290) | 92.30 (84/91) | 100.00 (92/92) | 98.58 (278/282) |
| `src/parties/dto` | 4 | 100.00 (21/21) | 100.00 (8/8) | 100.00 (12/12) | 100.00 (21/21) |
| `src/places` | 7 | 99.47 (190/191) | 95.28 (101/106) | 100.00 (72/72) | 99.41 (170/171) |
| `src/places/dto` | 3 | 100.00 (4/4) | — (0/0) | 100.00 (2/2) | 100.00 (4/4) |
| `src/quests` | 15 | 98.82 (504/510) | 93.56 (218/233) | 100.00 (191/191) | 98.74 (472/478) |
| `src/quests/dto` | 3 | 100.00 (51/51) | 92.68 (38/41) | 100.00 (18/18) | 100.00 (49/49) |
| `src/shuttle` | 5 | 96.87 (93/96) | 80.76 (21/26) | 97.61 (41/42) | 96.47 (82/85) |
| `src/shuttle/dto` | 4 | 100.00 (9/9) | — (0/0) | 100.00 (3/3) | 100.00 (8/8) |
| `src/study-spaces` | 4 | 97.64 (83/85) | 90.00 (45/50) | 100.00 (20/20) | 97.59 (81/83) |
| `src/study-spaces/dto` | 1 | — (0/0) | — (0/0) | — (0/0) | — (0/0) |
| `src/timetable` | 3 | 97.95 (48/49) | 83.33 (15/18) | 100.00 (22/22) | 97.77 (44/45) |
| `src/timetable/dto` | 2 | 100.00 (25/25) | 92.30 (12/13) | 100.00 (16/16) | 100.00 (21/21) |
| `src/travel` | 5 | 98.91 (182/184) | 82.05 (64/78) | 100.00 (35/35) | 98.83 (169/171) |
| `src/tutorial` | 5 | 99.20 (125/126) | 96.66 (58/60) | 100.00 (49/49) | 99.14 (116/117) |
| `src/tutorial/dto` | 1 | 100.00 (1/1) | — (0/0) | — (0/0) | 100.00 (1/1) |
| `src/users` | 4 | 97.61 (41/42) | 86.36 (19/22) | 100.00 (18/18) | 97.56 (40/41) |
| `src/users/dto` | 5 | 100.00 (16/16) | 100.00 (6/6) | 100.00 (9/9) | 100.00 (15/15) |
| `src/walking-route` | 3 | 100.00 (28/28) | 87.50 (7/8) | 100.00 (7/7) | 100.00 (27/27) |
| `src/walking-route/dto` | 3 | 100.00 (13/13) | 100.00 (3/3) | 100.00 (5/5) | 100.00 (11/11) |
| **total** | 284 | 95.29 (5548/5822) | 89.95 (3008/3344) | 97.38 (1896/1947) | 95.27 (5181/5438) |

### 2.2 match-server

19 files in 5 folders.

| Folder | Files | Statements % | Branches % | Functions % | Lines % |
|---|---:|---:|---:|---:|---:|
| `src` | 2 | 28.57 (2/7) | — (0/0) | 0.00 (0/1) | 28.57 (2/7) |
| `src/common` | 5 | 100.00 (24/24) | 84.61 (11/13) | 100.00 (7/7) | 100.00 (23/23) |
| `src/health` | 2 | 100.00 (9/9) | — (0/0) | 100.00 (4/4) | 100.00 (8/8) |
| `src/matching` | 9 | 97.63 (206/211) | 83.33 (45/54) | 98.36 (60/61) | 97.96 (193/197) |
| `src/matching/dto` | 1 | 100.00 (3/3) | 100.00 (5/5) | 100.00 (1/1) | 100.00 (3/3) |
| **total** | 19 | 96.06 (244/254) | 84.72 (61/72) | 97.29 (72/74) | 96.21 (229/238) |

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

42 files in 9 folders.

| Folder | Files | Statements % | Branches % | Functions % | Lines % |
|---|---:|---:|---:|---:|---:|
| `src` | 5 | 46.66 (21/45) | 38.88 (7/18) | 62.50 (5/8) | 44.18 (19/43) |
| `src/common` | 10 | 83.18 (94/113) | 54.16 (13/24) | 78.57 (22/28) | 83.63 (92/110) |
| `src/event` | 10 | 98.88 (354/358) | 93.57 (233/249) | 100.00 (81/81) | 98.84 (343/347) |
| `src/event/dto` | 2 | 100.00 (3/3) | — (0/0) | — (0/0) | 100.00 (3/3) |
| `src/health` | 2 | 100.00 (11/11) | 100.00 (2/2) | 100.00 (4/4) | 100.00 (11/11) |
| `src/menu` | 6 | 100.00 (98/98) | 88.88 (40/45) | 100.00 (43/43) | 100.00 (91/91) |
| `src/menu/dto` | 1 | 100.00 (2/2) | — (0/0) | — (0/0) | 100.00 (2/2) |
| `src/shuttle` | 4 | 100.00 (53/53) | 100.00 (22/22) | 100.00 (17/17) | 100.00 (53/53) |
| `src/shuttle/dto` | 2 | — (0/0) | — (0/0) | — (0/0) | — (0/0) |
| **total** | 42 | 93.11 (636/683) | 88.05 (317/360) | 95.02 (172/181) | 93.03 (614/660) |

### 2.5 admin

46 files in 16 folders.

| Folder | Files | Statements % | Branches % | Functions % | Lines % |
|---|---:|---:|---:|---:|---:|
| `src` | 4 | 60.74 (65/107) | 75.67 (28/37) | 54.16 (26/48) | 60.37 (64/106) |
| `src/app` | 1 | 0.00 (0/2) | — (0/0) | 0.00 (0/1) | 0.00 (0/2) |
| `src/app/(signed-in)` | 5 | 91.89 (34/37) | 88.63 (39/44) | 89.47 (17/19) | 91.89 (34/37) |
| `src/app/(signed-in)/administrators` | 4 | 90.69 (39/43) | 78.12 (25/32) | 100.00 (12/12) | 90.00 (36/40) |
| `src/app/(signed-in)/collection` | 1 | 100.00 (22/22) | 87.50 (28/32) | 100.00 (11/11) | 100.00 (22/22) |
| `src/app/(signed-in)/events` | 4 | 71.91 (64/89) | 82.50 (66/80) | 87.09 (27/31) | 71.59 (63/88) |
| `src/app/(signed-in)/events/[id]` | 5 | 93.75 (135/144) | 82.87 (121/146) | 100.00 (54/54) | 93.18 (123/132) |
| `src/app/(signed-in)/events/new` | 3 | 86.48 (32/37) | 65.38 (17/26) | 100.00 (10/10) | 85.71 (30/35) |
| `src/app/(signed-in)/places` | 3 | 32.32 (32/99) | 35.13 (13/37) | 57.57 (19/33) | 29.78 (28/94) |
| `src/app/(signed-in)/queue` | 3 | 95.34 (41/43) | 73.52 (25/34) | 100.00 (18/18) | 94.87 (37/39) |
| `src/app/(signed-in)/users` | 3 | 100.00 (14/14) | 83.33 (5/6) | 100.00 (9/9) | 100.00 (12/12) |
| `src/app/(signed-in)/users/[id]` | 3 | 90.16 (55/61) | 70.96 (22/31) | 96.15 (25/26) | 89.09 (49/55) |
| `src/app/health` | 1 | 100.00 (7/7) | 100.00 (4/4) | 100.00 (3/3) | 100.00 (5/5) |
| `src/app/health/live` | 1 | 0.00 (0/1) | — (0/0) | 0.00 (0/1) | 0.00 (0/1) |
| `src/app/health/ready` | 1 | 0.00 (0/6) | 0.00 (0/2) | 0.00 (0/2) | 0.00 (0/6) |
| `src/app/sign-in` | 4 | 81.63 (40/49) | 77.77 (35/45) | 90.90 (10/11) | 81.63 (40/49) |
| **total** | 46 | 76.21 (580/761) | 76.97 (428/556) | 83.39 (241/289) | 75.10 (543/723) |

### 2.6 mobile

473 files in 64 folders.

| Folder | Files | Statements % | Branches % | Functions % | Lines % |
|---|---:|---:|---:|---:|---:|
| `src` | 5 | 75.32 (58/77) | 75.00 (27/36) | 86.11 (31/36) | 79.16 (57/72) |
| `src/api` | 20 | 90.87 (279/307) | 78.88 (71/90) | 93.13 (190/204) | 90.49 (257/284) |
| `src/api/mock` | 11 | 70.68 (410/580) | 55.43 (153/276) | 73.35 (223/304) | 70.12 (345/492) |
| `src/api/mock/data` | 19 | 99.11 (112/113) | 84.61 (22/26) | 100.00 (28/28) | 99.09 (110/111) |
| `src/api/quest-parts` | 14 | 99.18 (122/123) | 89.70 (61/68) | 100.00 (63/63) | 99.09 (110/111) |
| `src/api/server` | 13 | 99.09 (330/333) | 97.84 (408/417) | 99.49 (197/198) | 99.07 (323/326) |
| `src/app` | 8 | 40.00 (10/25) | 44.44 (8/18) | 66.66 (6/9) | 40.00 (10/25) |
| `src/app/(signed-in)` | 9 | 100.00 (42/42) | 96.66 (29/30) | 100.00 (18/18) | 100.00 (42/42) |
| `src/app/(signed-in)/(tabs)` | 5 | 100.00 (16/16) | 100.00 (7/7) | 100.00 (12/12) | 100.00 (16/16) |
| `src/app/(signed-in)/boards` | 2 | 100.00 (4/4) | 75.00 (3/4) | 100.00 (2/2) | 100.00 (4/4) |
| `src/app/(signed-in)/invite` | 1 | 100.00 (2/2) | — (0/0) | 100.00 (1/1) | 100.00 (2/2) |
| `src/app/(signed-in)/me` | 1 | 100.00 (1/1) | — (0/0) | 100.00 (1/1) | 100.00 (1/1) |
| `src/app/(signed-in)/me/friends` | 3 | 100.00 (3/3) | — (0/0) | 100.00 (3/3) | 100.00 (3/3) |
| `src/app/(signed-in)/me/timetable` | 2 | 100.00 (3/3) | 100.00 (2/2) | 100.00 (2/2) | 100.00 (3/3) |
| `src/app/(signed-in)/post` | 1 | 100.00 (2/2) | — (0/0) | 100.00 (1/1) | 100.00 (2/2) |
| `src/app/(signed-in)/room` | 1 | 100.00 (2/2) | — (0/0) | 100.00 (1/1) | 100.00 (2/2) |
| `src/app/legal` | 1 | 100.00 (2/2) | 100.00 (2/2) | 100.00 (1/1) | 100.00 (2/2) |
| `src/auth` | 5 | 94.57 (122/129) | 93.93 (93/99) | 90.62 (29/32) | 94.53 (121/128) |
| `src/catalogue` | 4 | 84.72 (61/72) | 50.00 (2/4) | 77.50 (31/40) | 87.14 (61/70) |
| `src/design-system` | 33 | 98.91 (366/370) | 96.88 (373/385) | 100.00 (123/123) | 98.88 (356/360) |
| `src/features/assistant` | 1 | 97.33 (73/75) | 95.00 (19/20) | 100.00 (25/25) | 97.14 (68/70) |
| `src/features/dining` | 2 | 98.57 (69/70) | 94.44 (51/54) | 100.00 (29/29) | 98.30 (58/59) |
| `src/features/events` | 3 | 97.59 (81/83) | 81.11 (73/90) | 100.00 (36/36) | 97.36 (74/76) |
| `src/features/footprints` | 2 | 100.00 (8/8) | 100.00 (8/8) | 100.00 (3/3) | 100.00 (8/8) |
| `src/features/friends` | 6 | 94.23 (49/52) | 92.50 (37/40) | 92.59 (25/27) | 93.47 (43/46) |
| `src/features/map` | 6 | 100.00 (153/153) | 93.12 (176/189) | 100.00 (63/63) | 100.00 (140/140) |
| `src/features/notifications` | 2 | 100.00 (29/29) | 96.55 (28/29) | 100.00 (20/20) | 100.00 (23/23) |
| `src/features/parties` | 3 | 93.75 (15/16) | 90.90 (10/11) | 90.00 (9/10) | 92.85 (13/14) |
| `src/features/party` | 8 | 98.01 (296/302) | 83.53 (274/328) | 99.24 (132/133) | 98.13 (263/268) |
| `src/features/places` | 3 | 92.30 (36/39) | 80.00 (24/30) | 93.33 (14/15) | 94.44 (34/36) |
| `src/features/quests` | 9 | 98.51 (265/269) | 93.42 (270/289) | 100.00 (96/96) | 98.36 (240/244) |
| `src/features/sharing` | 1 | 100.00 (16/16) | 100.00 (2/2) | 100.00 (7/7) | 100.00 (15/15) |
| `src/features/shuttle` | 3 | 99.23 (130/131) | 78.87 (56/71) | 100.00 (43/43) | 99.17 (120/121) |
| `src/features/study` | 2 | 97.87 (92/94) | 85.24 (52/61) | 100.00 (36/36) | 97.64 (83/85) |
| `src/features/timetable` | 8 | 97.38 (335/344) | 85.16 (178/209) | 99.21 (126/127) | 97.48 (310/318) |
| `src/features/timetable-ocr` | 15 | 98.13 (895/912) | 84.50 (687/813) | 99.52 (208/209) | 98.04 (803/819) |
| `src/features/tutorial` | 3 | 96.90 (94/97) | 100.00 (48/48) | 100.00 (46/46) | 96.29 (78/81) |
| `src/hooks` | 6 | 97.93 (95/97) | 84.61 (33/39) | 100.00 (42/42) | 97.91 (94/96) |
| `src/library` | 16 | 95.71 (357/373) | 89.02 (146/164) | 95.90 (117/122) | 95.92 (353/368) |
| `src/library/cards` | 7 | 100.00 (110/110) | 86.76 (59/68) | 100.00 (59/59) | 100.00 (99/99) |
| `src/live` | 2 | 91.42 (96/105) | 74.62 (50/67) | 97.50 (39/40) | 91.08 (92/101) |
| `src/map` | 13 | 97.19 (347/357) | 93.69 (223/238) | 95.12 (117/123) | 97.33 (329/338) |
| `src/navigation` | 2 | 92.50 (37/40) | 85.00 (17/20) | 100.00 (14/14) | 92.30 (36/39) |
| `src/position` | 11 | 87.61 (283/323) | 80.00 (136/170) | 85.43 (88/103) | 88.14 (275/312) |
| `src/screens` | 12 | 86.91 (259/298) | 73.94 (88/119) | 87.23 (82/94) | 87.03 (255/293) |
| `src/screens/events` | 10 | 91.51 (151/165) | 80.00 (100/125) | 88.23 (60/68) | 92.07 (151/164) |
| `src/screens/friends` | 6 | 95.58 (173/181) | 80.76 (105/130) | 94.38 (84/89) | 95.90 (164/171) |
| `src/screens/main` | 39 | 96.68 (1080/1117) | 91.85 (699/761) | 96.53 (362/375) | 96.90 (1034/1067) |
| `src/screens/main/library` | 15 | 93.33 (420/450) | 83.80 (326/389) | 89.88 (151/168) | 93.70 (402/429) |
| `src/screens/main/tutorial` | 8 | 94.94 (244/257) | 87.16 (163/187) | 96.93 (95/98) | 95.52 (235/246) |
| `src/screens/me` | 17 | 90.14 (366/406) | 84.38 (227/269) | 90.19 (138/153) | 89.84 (354/394) |
| `src/screens/menus` | 1 | 100.00 (34/34) | 97.05 (33/34) | 100.00 (18/18) | 100.00 (30/30) |
| `src/screens/onboarding` | 19 | 96.61 (285/295) | 92.30 (132/143) | 95.93 (118/123) | 96.49 (275/285) |
| `src/screens/party` | 14 | 93.57 (306/327) | 83.73 (242/289) | 94.90 (149/157) | 94.19 (292/310) |
| `src/screens/party/form` | 11 | 96.19 (329/342) | 81.85 (221/270) | 94.48 (120/127) | 97.16 (309/318) |
| `src/screens/place-map` | 1 | 96.29 (26/27) | 83.33 (15/18) | 83.33 (5/6) | 96.29 (26/27) |
| `src/screens/places` | 1 | 96.66 (29/30) | 90.00 (18/20) | 90.90 (10/11) | 96.66 (29/30) |
| `src/screens/quests` | 1 | 100.00 (33/33) | 94.44 (34/36) | 100.00 (14/14) | 100.00 (30/30) |
| `src/screens/room` | 9 | 97.87 (323/330) | 92.27 (251/272) | 97.29 (144/148) | 97.77 (307/314) |
| `src/screens/shell` | 3 | 100.00 (22/22) | 100.00 (10/10) | 100.00 (9/9) | 100.00 (22/22) |
| `src/screens/timetable` | 3 | 94.44 (119/126) | 87.64 (78/89) | 96.77 (60/62) | 94.11 (112/119) |
| `src/session` | 3 | 97.40 (75/77) | 88.67 (47/53) | 100.00 (25/25) | 97.33 (73/75) |
| `src/storage` | 6 | 83.06 (103/124) | 85.95 (104/121) | 86.84 (33/38) | 85.71 (102/119) |
| `src/update` | 2 | 98.71 (77/78) | 97.01 (65/67) | 93.75 (15/16) | 100.00 (76/76) |
| **total** | 473 | 94.02 (10362/11020) | 86.77 (6876/7924) | 94.03 (4049/4306) | 94.25 (9756/10351) |

## 3. Coverage per file

Every measured file (section 1), by path. The file sets of 2.1's coverage goals sum these files; the sets' figures are in 2.2, File-set goals. Whole suite, `pnpm test:cov`.

### 3.1 main-server

284 files.

| File | Statements % | Branches % | Functions % | Lines % |
|---|---:|---:|---:|---:|
| `src/administrators/administrators.controller.ts` | 100.00 (6/6) | — (0/0) | 100.00 (5/5) | 100.00 (5/5) |
| `src/administrators/administrators.module.ts` | 100.00 (2/2) | — (0/0) | — (0/0) | 100.00 (2/2) |
| `src/administrators/administrators.service.ts` | 100.00 (25/25) | 90.00 (9/10) | 100.00 (11/11) | 100.00 (24/24) |
| `src/administrators/dto/administrator.dto.ts` | 100.00 (1/1) | — (0/0) | 100.00 (1/1) | 100.00 (1/1) |
| `src/administrators/dto/register-administrator.dto.ts` | 100.00 (1/1) | — (0/0) | — (0/0) | 100.00 (1/1) |
| `src/app.module.ts` | 100.00 (3/3) | 100.00 (2/2) | 100.00 (1/1) | 100.00 (3/3) |
| `src/assistant/adapter.ts` | 97.01 (65/67) | 93.87 (46/49) | 100.00 (23/23) | 96.61 (57/59) |
| `src/assistant/approval-line.ts` | 100.00 (14/14) | 81.81 (9/11) | 100.00 (4/4) | 100.00 (11/11) |
| `src/assistant/assistant.controller.ts` | 100.00 (4/4) | 50.00 (1/2) | 100.00 (2/2) | 100.00 (4/4) |
| `src/assistant/assistant.module.ts` | 80.00 (4/5) | — (0/0) | 66.66 (2/3) | 80.00 (4/5) |
| `src/assistant/assistant.service.ts` | 100.00 (35/35) | 100.00 (9/9) | 100.00 (5/5) | 100.00 (35/35) |
| `src/assistant/chat/chat-assistant.ts` | 100.00 (5/5) | — (0/0) | 100.00 (4/4) | 100.00 (5/5) |
| `src/assistant/dto/assistant-messages.dto.ts` | 100.00 (15/15) | 100.00 (6/6) | 100.00 (6/6) | 100.00 (13/13) |
| `src/assistant/facility-booking.ts` | 100.00 (11/11) | 100.00 (6/6) | 100.00 (5/5) | 100.00 (10/10) |
| `src/assistant/feature.ts` | 100.00 (7/7) | — (0/0) | 100.00 (3/3) | 100.00 (6/6) |
| `src/assistant/found-ids.ts` | 92.30 (12/13) | 75.00 (3/4) | 85.71 (6/7) | 100.00 (11/11) |
| `src/assistant/free-time/candidate-fit.ts` | 100.00 (30/30) | 96.77 (30/31) | 100.00 (6/6) | 100.00 (30/30) |
| `src/assistant/free-time/candidates.ts` | 100.00 (44/44) | 91.66 (44/48) | 100.00 (10/10) | 100.00 (44/44) |
| `src/assistant/free-time/free-time-rules.ts` | 100.00 (1/1) | — (0/0) | — (0/0) | 100.00 (1/1) |
| `src/assistant/free-time/free-time-services.ts` | — (0/0) | — (0/0) | — (0/0) | — (0/0) |
| `src/assistant/free-time/free-time-tools.ts` | 100.00 (51/51) | 97.43 (38/39) | 100.00 (16/16) | 100.00 (48/48) |
| `src/assistant/free-time/free-time.ts` | 100.00 (26/26) | 81.25 (13/16) | 100.00 (12/12) | 100.00 (26/26) |
| `src/assistant/free-time/meal-fit.ts` | 95.83 (69/72) | 90.19 (46/51) | 94.11 (32/34) | 98.18 (54/55) |
| `src/assistant/free-time/meal-tools.ts` | 96.84 (92/95) | 74.07 (40/54) | 100.00 (38/38) | 96.42 (81/84) |
| `src/assistant/free-time/restaurant-card.ts` | 100.00 (5/5) | 50.00 (1/2) | 100.00 (3/3) | 100.00 (5/5) |
| `src/assistant/free-time/tool-parts.ts` | 100.00 (17/17) | 100.00 (12/12) | 100.00 (4/4) | 100.00 (17/17) |
| `src/assistant/free-time/travel-boxes.ts` | 100.00 (12/12) | 100.00 (8/8) | 100.00 (8/8) | 100.00 (10/10) |
| `src/assistant/free-time/user-day.service.ts` | 100.00 (18/18) | 100.00 (5/5) | 100.00 (6/6) | 100.00 (18/18) |
| `src/assistant/korea-time.ts` | 100.00 (8/8) | — (0/0) | 100.00 (4/4) | 100.00 (8/8) |
| `src/assistant/library/booking-rules.ts` | 96.49 (110/114) | 91.93 (114/124) | 100.00 (21/21) | 96.39 (107/111) |
| `src/assistant/library/catalogue-file.ts` | 98.27 (57/58) | 94.00 (94/100) | 100.00 (12/12) | 98.27 (57/58) |
| `src/assistant/library/catalogue.ts` | 98.57 (69/70) | 94.33 (50/53) | 100.00 (21/21) | 98.38 (61/62) |
| `src/assistant/library/find-library-free-slots.ts` | 89.28 (25/28) | 80.95 (17/21) | 100.00 (5/5) | 89.28 (25/28) |
| `src/assistant/library/find-library-space.ts` | 100.00 (25/25) | 100.00 (9/9) | 100.00 (9/9) | 100.00 (21/21) |
| `src/assistant/library/free-time-port.ts` | 100.00 (3/3) | — (0/0) | 100.00 (2/2) | 100.00 (3/3) |
| `src/assistant/library/library-card-tools.ts` | 97.61 (41/42) | 93.75 (30/32) | 100.00 (8/8) | 97.61 (41/42) |
| `src/assistant/library/library-card.ts` | 92.10 (35/38) | 90.90 (50/55) | 91.66 (11/12) | 94.59 (35/37) |
| `src/assistant/library/library-parts.ts` | 98.21 (55/56) | 90.00 (54/60) | 100.00 (16/16) | 98.14 (53/54) |
| `src/assistant/library/library-rules.ts` | 100.00 (1/1) | — (0/0) | — (0/0) | 100.00 (1/1) |
| `src/assistant/library/library-tools.ts` | 100.00 (1/1) | — (0/0) | 100.00 (1/1) | 100.00 (1/1) |
| `src/assistant/library/propose-library-booking.ts` | 94.87 (37/39) | 90.32 (28/31) | 100.00 (7/7) | 94.59 (35/37) |
| `src/assistant/others-text.ts` | 83.33 (5/6) | 50.00 (1/2) | 100.00 (1/1) | 83.33 (5/6) |
| `src/assistant/proposal.ts` | 100.00 (10/10) | 100.00 (8/8) | 100.00 (6/6) | 100.00 (8/8) |
| `src/assistant/tools/fresh-ids.ts` | 76.92 (10/13) | 62.50 (5/8) | 100.00 (5/5) | 70.00 (7/10) |
| `src/assistant/tools/get-menus.ts` | 100.00 (17/17) | 91.66 (11/12) | 100.00 (10/10) | 100.00 (16/16) |
| `src/assistant/tools/get-shuttle.ts` | 100.00 (9/9) | 100.00 (4/4) | 100.00 (3/3) | 100.00 (9/9) |
| `src/assistant/tools/propose-quest.ts` | 97.89 (93/95) | 91.00 (91/100) | 100.00 (21/21) | 97.72 (86/88) |
| `src/assistant/tools/resolve-friend.ts` | 100.00 (10/10) | — (0/0) | 100.00 (5/5) | 100.00 (9/9) |
| `src/assistant/tools/resolve-global-event.ts` | 100.00 (12/12) | 84.61 (11/13) | 100.00 (5/5) | 100.00 (12/12) |
| `src/assistant/tools/resolve-place.ts` | 100.00 (9/9) | 100.00 (2/2) | 100.00 (3/3) | 100.00 (9/9) |
| `src/assistant/tools/resolved.ts` | 100.00 (11/11) | 100.00 (8/8) | 100.00 (3/3) | 100.00 (10/10) |
| `src/assistant/tools/search-candidates.ts` | 100.00 (14/14) | 88.23 (15/17) | 100.00 (6/6) | 100.00 (13/13) |
| `src/assistant/tools/search-global-events.ts` | 100.00 (19/19) | 83.33 (10/12) | 100.00 (7/7) | 100.00 (19/19) |
| `src/assistant/tools/search-recruiting-quests.ts` | 100.00 (28/28) | 97.05 (33/34) | 100.00 (8/8) | 100.00 (28/28) |
| `src/assistant/tools/search-window.ts` | 100.00 (16/16) | 100.00 (26/26) | 100.00 (7/7) | 100.00 (16/16) |
| `src/assistant/tools/show-global-events.ts` | 100.00 (9/9) | — (0/0) | 100.00 (4/4) | 100.00 (7/7) |
| `src/assistant/tools/show-on-map.ts` | 100.00 (5/5) | 100.00 (2/2) | 100.00 (2/2) | 100.00 (5/5) |
| `src/assistant/tools/show-quests.ts` | 100.00 (9/9) | — (0/0) | 100.00 (4/4) | 100.00 (7/7) |
| `src/assistant/tutorial/get-tutorial.ts` | 100.00 (10/10) | 83.33 (5/6) | 100.00 (5/5) | 100.00 (9/9) |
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
| `src/auth/sessions.service.ts` | 95.00 (19/20) | 100.00 (2/2) | 85.71 (6/7) | 94.73 (18/19) |
| `src/auth/worker.guard.ts` | 100.00 (10/10) | 83.33 (5/6) | 100.00 (3/3) | 100.00 (10/10) |
| `src/build-walking-table.ts` | 0.00 (0/88) | 0.00 (0/23) | 0.00 (0/25) | 0.00 (0/76) |
| `src/collection/admin-collection.controller.ts` | 100.00 (3/3) | — (0/0) | 100.00 (2/2) | 100.00 (3/3) |
| `src/collection/collection.controller.ts` | 100.00 (4/4) | 50.00 (1/2) | 100.00 (2/2) | 100.00 (4/4) |
| `src/collection/collection.module.ts` | 100.00 (2/2) | — (0/0) | — (0/0) | 100.00 (2/2) |
| `src/collection/collection.service.ts` | 100.00 (11/11) | 90.90 (10/11) | 100.00 (7/7) | 100.00 (11/11) |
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
| `src/common/search-sql.ts` | 100.00 (28/28) | 100.00 (10/10) | 100.00 (14/14) | 100.00 (27/27) |
| `src/common/seed-directory.ts` | 100.00 (2/2) | — (0/0) | 100.00 (1/1) | 100.00 (2/2) |
| `src/common/seoul-day.ts` | 100.00 (2/2) | — (0/0) | 100.00 (1/1) | 100.00 (2/2) |
| `src/common/settings.ts` | 96.42 (27/28) | 100.00 (10/10) | 100.00 (19/19) | 96.15 (25/26) |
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
| `src/friends/friends.service.ts` | 100.00 (110/110) | 100.00 (44/44) | 100.00 (36/36) | 100.00 (108/108) |
| `src/global-events/admin-global-events.controller.ts` | 100.00 (18/18) | — (0/0) | 100.00 (15/15) | 100.00 (18/18) |
| `src/global-events/application-lines.ts` | 100.00 (6/6) | 83.33 (10/12) | 100.00 (3/3) | 100.00 (6/6) |
| `src/global-events/collected-posts.service.ts` | 100.00 (31/31) | 100.00 (21/21) | 100.00 (14/14) | 100.00 (28/28) |
| `src/global-events/dto/change-global-event.dto.ts` | 100.00 (11/11) | 100.00 (7/7) | 100.00 (3/3) | 100.00 (11/11) |
| `src/global-events/dto/events-collected.dto.ts` | 100.00 (10/10) | — (0/0) | 100.00 (6/6) | 100.00 (8/8) |
| `src/global-events/dto/global-event.dto.ts` | 100.00 (11/11) | 93.75 (30/32) | 100.00 (6/6) | 100.00 (11/11) |
| `src/global-events/dto/same-event-queue.dto.ts` | 100.00 (1/1) | — (0/0) | — (0/0) | 100.00 (1/1) |
| `src/global-events/dto/stored-event-posts.dto.ts` | 100.00 (1/1) | — (0/0) | — (0/0) | 100.00 (1/1) |
| `src/global-events/dto/unsettled-post.dto.ts` | — (0/0) | — (0/0) | — (0/0) | — (0/0) |
| `src/global-events/global-events.controller.ts` | 100.00 (12/12) | 100.00 (2/2) | 100.00 (5/5) | 100.00 (12/12) |
| `src/global-events/global-events.module.ts` | 66.66 (2/3) | — (0/0) | 0.00 (0/1) | 66.66 (2/3) |
| `src/global-events/global-events.service.ts` | 98.64 (73/74) | 95.91 (47/49) | 100.00 (30/30) | 98.50 (66/67) |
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
| `src/global-events/same-event-choices.service.ts` | 100.00 (64/64) | 88.09 (37/42) | 100.00 (15/15) | 100.00 (61/61) |
| `src/global-events/same-event-queue.service.ts` | 94.02 (63/67) | 81.57 (31/38) | 100.00 (19/19) | 93.65 (59/63) |
| `src/global-events/same-event.ts` | 97.89 (93/95) | 94.59 (70/74) | 97.36 (37/38) | 97.61 (82/84) |
| `src/global-events/session-comparison.ts` | 100.00 (39/39) | 93.33 (42/45) | 100.00 (7/7) | 100.00 (37/37) |
| `src/global-events/session-settling.ts` | 93.67 (74/79) | 79.51 (66/83) | 100.00 (15/15) | 93.67 (74/79) |
| `src/global-events/session-verdict.ts` | 100.00 (17/17) | 100.00 (5/5) | 100.00 (8/8) | 100.00 (12/12) |
| `src/global-events/step-lock.ts` | 100.00 (5/5) | — (0/0) | 100.00 (2/2) | 100.00 (5/5) |
| `src/global-events/times-consistent.ts` | 100.00 (28/28) | 94.28 (33/35) | 100.00 (15/15) | 100.00 (26/26) |
| `src/health/health.controller.ts` | 100.00 (10/10) | — (0/0) | 100.00 (5/5) | 100.00 (10/10) |
| `src/health/health.module.ts` | 100.00 (2/2) | — (0/0) | — (0/0) | 100.00 (2/2) |
| `src/invite-links/asset-links.controller.ts` | 100.00 (4/4) | — (0/0) | 100.00 (2/2) | 100.00 (4/4) |
| `src/invite-links/dto/invite-links.dto.ts` | — (0/0) | — (0/0) | — (0/0) | — (0/0) |
| `src/invite-links/invite-links.controller.ts` | 100.00 (6/6) | 50.00 (1/2) | 100.00 (4/4) | 100.00 (6/6) |
| `src/invite-links/invite-links.module.ts` | 100.00 (2/2) | — (0/0) | — (0/0) | 100.00 (2/2) |
| `src/invite-links/invite-links.service.ts` | 100.00 (36/36) | 100.00 (16/16) | 100.00 (11/11) | 100.00 (36/36) |
| `src/library/dto/room-request.dto.ts` | 100.00 (2/2) | — (0/0) | — (0/0) | 100.00 (2/2) |
| `src/library/room-bookings.service.ts` | 95.16 (59/62) | 83.33 (20/24) | 100.00 (18/18) | 94.82 (55/58) |
| `src/library/room-consents.service.ts` | 93.54 (29/31) | 87.50 (14/16) | 100.00 (7/7) | 93.10 (27/29) |
| `src/library/room-request-parts.ts` | 90.69 (39/43) | 72.22 (13/18) | 95.00 (19/20) | 89.47 (34/38) |
| `src/library/room-request-sync.module.ts` | 100.00 (3/3) | — (0/0) | 100.00 (1/1) | 100.00 (3/3) |
| `src/library/room-request-sync.service.ts` | 93.93 (93/99) | 79.06 (34/43) | 100.00 (27/27) | 93.25 (83/89) |
| `src/library/room-requests.controller.ts` | 92.85 (13/14) | — (0/0) | 90.00 (9/10) | 92.85 (13/14) |
| `src/library/room-requests.module.ts` | 100.00 (2/2) | — (0/0) | — (0/0) | 100.00 (2/2) |
| `src/library/room-requests.service.ts` | 91.13 (72/79) | 78.37 (29/37) | 95.23 (20/21) | 90.41 (66/73) |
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
| `src/menus/menus.service.ts` | 100.00 (24/24) | 100.00 (2/2) | 100.00 (13/13) | 100.00 (22/22) |
| `src/menus/open-rule.ts` | 100.00 (2/2) | — (0/0) | 100.00 (2/2) | 100.00 (1/1) |
| `src/menus/restaurant-places.ts` | 100.00 (9/9) | 75.00 (3/4) | 100.00 (3/3) | 100.00 (9/9) |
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
| `src/places/place-lookup.ts` | 98.14 (53/54) | 94.64 (53/56) | 100.00 (17/17) | 98.00 (49/50) |
| `src/places/place-outlines.ts` | 100.00 (57/57) | 100.00 (26/26) | 100.00 (20/20) | 100.00 (48/48) |
| `src/places/places.controller.ts` | 100.00 (7/7) | 75.00 (3/4) | 100.00 (4/4) | 100.00 (7/7) |
| `src/places/places.module.ts` | 100.00 (2/2) | — (0/0) | — (0/0) | 100.00 (2/2) |
| `src/places/places.seed.ts` | 100.00 (48/48) | 100.00 (6/6) | 100.00 (20/20) | 100.00 (44/44) |
| `src/places/places.service.ts` | 100.00 (20/20) | 92.85 (13/14) | 100.00 (9/9) | 100.00 (17/17) |
| `src/quests/class-quests.service.ts` | 100.00 (26/26) | 80.95 (17/21) | 100.00 (12/12) | 100.00 (23/23) |
| `src/quests/clock.ts` | 100.00 (3/3) | — (0/0) | 100.00 (1/1) | 100.00 (2/2) |
| `src/quests/dto/quest-requests.dto.ts` | 100.00 (13/13) | 100.00 (4/4) | 100.00 (2/2) | 100.00 (13/13) |
| `src/quests/dto/quest.dto.ts` | 100.00 (33/33) | 91.89 (34/37) | 100.00 (14/14) | 100.00 (31/31) |
| `src/quests/dto/waiting.dto.ts` | 100.00 (5/5) | — (0/0) | 100.00 (2/2) | 100.00 (5/5) |
| `src/quests/invitations.controller.ts` | 100.00 (9/9) | 50.00 (1/2) | 100.00 (7/7) | 100.00 (9/9) |
| `src/quests/invitations.service.ts` | 98.11 (52/53) | 94.44 (17/18) | 100.00 (15/15) | 98.00 (49/50) |
| `src/quests/join-requests.controller.ts` | 100.00 (9/9) | 50.00 (1/2) | 100.00 (7/7) | 100.00 (9/9) |
| `src/quests/join-requests.service.ts` | 95.58 (65/68) | 88.46 (23/26) | 100.00 (17/17) | 95.38 (62/65) |
| `src/quests/leader.service.ts` | 100.00 (53/53) | 100.00 (29/29) | 100.00 (15/15) | 100.00 (51/51) |
| `src/quests/matching-quests.service.ts` | 97.05 (33/34) | 94.44 (17/18) | 100.00 (13/13) | 96.87 (31/32) |
| `src/quests/quests.controller.ts` | 100.00 (22/22) | — (0/0) | 100.00 (17/17) | 100.00 (22/22) |
| `src/quests/quests.module.ts` | 100.00 (2/2) | — (0/0) | — (0/0) | 100.00 (2/2) |
| `src/quests/quests.service.ts` | 98.98 (98/99) | 98.14 (53/54) | 100.00 (35/35) | 98.91 (91/92) |
| `src/quests/recruiting-search.ts` | 100.00 (15/15) | 100.00 (17/17) | 100.00 (6/6) | 100.00 (15/15) |
| `src/quests/recruiting.service.ts` | 100.00 (72/72) | 92.30 (36/39) | 100.00 (25/25) | 100.00 (65/65) |
| `src/quests/refusals.ts` | 100.00 (14/14) | 100.00 (1/1) | 100.00 (7/7) | 100.00 (11/11) |
| `src/quests/sub-quests.service.ts` | 100.00 (31/31) | 100.00 (6/6) | 100.00 (14/14) | 100.00 (30/30) |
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
| `src/timetable/dto/save-class.dto.ts` | 100.00 (11/11) | 100.00 (7/7) | 100.00 (6/6) | 100.00 (10/10) |
| `src/timetable/dto/timetable.dto.ts` | 100.00 (14/14) | 83.33 (5/6) | 100.00 (10/10) | 100.00 (11/11) |
| `src/timetable/timetable.controller.ts` | 100.00 (8/8) | 50.00 (1/2) | 100.00 (6/6) | 100.00 (8/8) |
| `src/timetable/timetable.module.ts` | 100.00 (2/2) | — (0/0) | — (0/0) | 100.00 (2/2) |
| `src/timetable/timetable.service.ts` | 97.43 (38/39) | 87.50 (14/16) | 100.00 (16/16) | 97.14 (34/35) |
| `src/travel/judgement-constants.ts` | 100.00 (9/9) | — (0/0) | — (0/0) | 100.00 (9/9) |
| `src/travel/travel.module.ts` | 100.00 (3/3) | — (0/0) | 100.00 (1/1) | 100.00 (3/3) |
| `src/travel/travel.ts` | 97.67 (42/43) | 85.00 (17/20) | 100.00 (10/10) | 97.50 (39/40) |
| `src/travel/walking-graph.ts` | 99.20 (125/126) | 81.03 (47/58) | 100.00 (24/24) | 99.13 (115/116) |
| `src/travel/walking-table.ts` | 100.00 (3/3) | — (0/0) | — (0/0) | 100.00 (3/3) |
| `src/tutorial/dto/tutorial.dto.ts` | 100.00 (1/1) | — (0/0) | — (0/0) | 100.00 (1/1) |
| `src/tutorial/tutorial-content.ts` | 97.91 (47/48) | 96.29 (26/27) | 100.00 (15/15) | 97.67 (42/43) |
| `src/tutorial/tutorial-state.ts` | 100.00 (13/13) | 100.00 (21/21) | 100.00 (5/5) | 100.00 (12/12) |
| `src/tutorial/tutorial.controller.ts` | 100.00 (9/9) | 50.00 (1/2) | 100.00 (7/7) | 100.00 (9/9) |
| `src/tutorial/tutorial.module.ts` | 100.00 (3/3) | — (0/0) | 100.00 (1/1) | 100.00 (3/3) |
| `src/tutorial/tutorial.service.ts` | 100.00 (53/53) | 100.00 (10/10) | 100.00 (21/21) | 100.00 (50/50) |
| `src/users/dto/complete-onboarding.dto.ts` | 100.00 (1/1) | — (0/0) | — (0/0) | 100.00 (1/1) |
| `src/users/dto/onboarding.dto.ts` | — (0/0) | — (0/0) | — (0/0) | — (0/0) |
| `src/users/dto/profile.dto.ts` | 100.00 (3/3) | 100.00 (2/2) | 100.00 (2/2) | 100.00 (3/3) |
| `src/users/dto/update-profile.dto.ts` | 100.00 (12/12) | 100.00 (4/4) | 100.00 (7/7) | 100.00 (11/11) |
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
| `src/matching/round.service.ts` | 98.86 (87/88) | 94.44 (17/18) | 100.00 (25/25) | 98.80 (83/84) |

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

42 files.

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

46 files.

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
| `src/main-server.ts` | 73.91 (34/46) | 100.00 (17/17) | 55.55 (15/27) | 73.33 (33/45) |
| `src/seoul-time.ts` | 100.00 (7/7) | — (0/0) | 100.00 (4/4) | 100.00 (7/7) |
| `src/session.ts` | 95.45 (21/22) | 87.50 (7/8) | 100.00 (6/6) | 95.45 (21/22) |

### 3.6 mobile

473 files.

| File | Statements % | Branches % | Functions % | Lines % |
|---|---:|---:|---:|---:|
| `src/api/assistant-types.ts` | 94.44 (17/18) | 93.75 (15/16) | 83.33 (5/6) | 100.00 (16/16) |
| `src/api/client.ts` | 98.94 (94/95) | 100.00 (2/2) | 98.93 (93/94) | 98.94 (94/95) |
| `src/api/errors.ts` | 100.00 (6/6) | 100.00 (7/7) | 100.00 (2/2) | 100.00 (6/6) |
| `src/api/idempotency-key.ts` | 100.00 (6/6) | 50.00 (1/2) | 100.00 (2/2) | 100.00 (5/5) |
| `src/api/matching-types.ts` | — (0/0) | — (0/0) | — (0/0) | — (0/0) |
| `src/api/menu-types.ts` | — (0/0) | — (0/0) | — (0/0) | — (0/0) |
| `src/api/mock/answer.ts` | 100.00 (11/11) | 100.00 (8/8) | 100.00 (3/3) | 100.00 (11/11) |
| `src/api/mock/assistant.ts` | 59.61 (31/52) | 32.35 (11/34) | 57.14 (12/21) | 56.81 (25/44) |
| `src/api/mock/client.ts` | 90.38 (94/104) | 66.66 (16/24) | 90.36 (75/83) | 92.50 (74/80) |
| `src/api/mock/data/boards.ts` | 100.00 (17/17) | 70.00 (7/10) | 100.00 (7/7) | 100.00 (16/16) |
| `src/api/mock/data/finding.ts` | 100.00 (2/2) | — (0/0) | — (0/0) | 100.00 (2/2) |
| `src/api/mock/data/footprints.ts` | 100.00 (1/1) | — (0/0) | — (0/0) | 100.00 (1/1) |
| `src/api/mock/data/frame.ts` | 100.00 (3/3) | — (0/0) | 100.00 (1/1) | 100.00 (3/3) |
| `src/api/mock/data/friends.ts` | 100.00 (15/15) | 100.00 (8/8) | 100.00 (4/4) | 100.00 (14/14) |
| `src/api/mock/data/library.ts` | 100.00 (9/9) | 100.00 (1/1) | 100.00 (1/1) | 100.00 (9/9) |
| `src/api/mock/data/menus.ts` | 100.00 (12/12) | 100.00 (5/5) | 100.00 (7/7) | 100.00 (12/12) |
| `src/api/mock/data/past-quests.ts` | 100.00 (5/5) | — (0/0) | — (0/0) | 100.00 (5/5) |
| `src/api/mock/data/places.ts` | 100.00 (2/2) | — (0/0) | 100.00 (1/1) | 100.00 (2/2) |
| `src/api/mock/data/quest-parts.ts` | 100.00 (15/15) | — (0/0) | 100.00 (3/3) | 100.00 (15/15) |
| `src/api/mock/data/quests.ts` | 100.00 (11/11) | — (0/0) | 100.00 (1/1) | 100.00 (11/11) |
| `src/api/mock/data/room-parts.ts` | 100.00 (2/2) | — (0/0) | — (0/0) | 100.00 (2/2) |
| `src/api/mock/data/shuttle.ts` | 85.71 (6/7) | 50.00 (1/2) | 100.00 (1/1) | 85.71 (6/7) |
| `src/api/mock/data/study-spaces.ts` | 100.00 (5/5) | — (0/0) | 100.00 (2/2) | 100.00 (5/5) |
| `src/api/mock/data/timetable.ts` | 100.00 (1/1) | — (0/0) | — (0/0) | 100.00 (1/1) |
| `src/api/mock/data/tutorial-quests-first.ts` | 100.00 (1/1) | — (0/0) | — (0/0) | 100.00 (1/1) |
| `src/api/mock/data/tutorial-quests-last.ts` | 100.00 (1/1) | — (0/0) | — (0/0) | 100.00 (1/1) |
| `src/api/mock/data/tutorial.ts` | 100.00 (2/2) | — (0/0) | — (0/0) | 100.00 (2/2) |
| `src/api/mock/data/waiting.ts` | 100.00 (2/2) | — (0/0) | — (0/0) | 100.00 (2/2) |
| `src/api/mock/events.ts` | 13.15 (5/38) | 0.00 (0/21) | 20.00 (3/15) | 12.12 (4/33) |
| `src/api/mock/friendships.ts` | 76.92 (80/104) | 63.04 (29/46) | 91.66 (44/48) | 73.33 (66/90) |
| `src/api/mock/library-replies.ts` | 71.87 (23/32) | 45.45 (10/22) | 100.00 (5/5) | 70.96 (22/31) |
| `src/api/mock/party.ts` | 24.00 (12/50) | 24.13 (7/29) | 34.37 (11/32) | 22.50 (9/40) |
| `src/api/mock/room.ts` | 43.63 (24/55) | 45.83 (11/24) | 30.76 (12/39) | 44.44 (20/45) |
| `src/api/mock/timetable.ts` | 92.98 (53/57) | 81.48 (22/27) | 100.00 (29/29) | 91.11 (41/45) |
| `src/api/mock/tutorial.ts` | 100.00 (56/56) | 94.59 (35/37) | 100.00 (25/25) | 100.00 (52/52) |
| `src/api/mock/walking-route.ts` | 100.00 (21/21) | 100.00 (4/4) | 100.00 (4/4) | 100.00 (21/21) |
| `src/api/party-types.ts` | — (0/0) | — (0/0) | — (0/0) | — (0/0) |
| `src/api/queries.ts` | 100.00 (96/96) | 100.00 (2/2) | 100.00 (42/42) | 100.00 (79/79) |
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
| `src/api/room-requests.ts` | 62.85 (44/70) | 65.30 (32/49) | 73.33 (33/45) | 62.85 (44/70) |
| `src/api/room-types.ts` | — (0/0) | — (0/0) | — (0/0) | — (0/0) |
| `src/api/screen-data.ts` | 100.00 (9/9) | 100.00 (2/2) | 100.00 (7/7) | 100.00 (6/6) |
| `src/api/server/answers.ts` | 100.00 (63/63) | 100.00 (110/110) | 100.00 (41/41) | 100.00 (60/60) |
| `src/api/server/assistant-client.ts` | 100.00 (31/31) | 100.00 (53/53) | 100.00 (13/13) | 100.00 (30/30) |
| `src/api/server/client.ts` | 97.77 (44/45) | 83.33 (5/6) | 97.22 (35/36) | 97.77 (44/45) |
| `src/api/server/event-client.ts` | 100.00 (11/11) | 100.00 (12/12) | 100.00 (8/8) | 100.00 (11/11) |
| `src/api/server/http.ts` | 96.96 (64/66) | 94.73 (54/57) | 100.00 (13/13) | 96.96 (64/66) |
| `src/api/server/library-card-answers.ts` | 100.00 (20/20) | 94.36 (67/71) | 100.00 (13/13) | 100.00 (19/19) |
| `src/api/server/menu-answers.ts` | 100.00 (8/8) | 100.00 (16/16) | 100.00 (3/3) | 100.00 (8/8) |
| `src/api/server/party-client.ts` | 100.00 (16/16) | 100.00 (13/13) | 100.00 (15/15) | 100.00 (15/15) |
| `src/api/server/room-client.ts` | 100.00 (28/28) | 88.88 (8/9) | 100.00 (25/25) | 100.00 (28/28) |
| `src/api/server/shuttle-answers.ts` | 100.00 (4/4) | 100.00 (8/8) | 100.00 (3/3) | 100.00 (4/4) |
| `src/api/server/study-answers.ts` | 100.00 (9/9) | 100.00 (16/16) | 100.00 (6/6) | 100.00 (8/8) |
| `src/api/server/tutorial-client.ts` | 100.00 (24/24) | 100.00 (29/29) | 100.00 (16/16) | 100.00 (24/24) |
| `src/api/server/waiting-answers.ts` | 100.00 (8/8) | 100.00 (17/17) | 100.00 (6/6) | 100.00 (8/8) |
| `src/api/servers.ts` | 100.00 (4/4) | 100.00 (5/5) | 100.00 (4/4) | 100.00 (4/4) |
| `src/api/shuttle-types.ts` | — (0/0) | — (0/0) | — (0/0) | — (0/0) |
| `src/api/study-types.ts` | — (0/0) | — (0/0) | — (0/0) | — (0/0) |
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
| `src/app/(signed-in)/_layout.tsx` | 100.00 (33/33) | 95.83 (23/24) | 100.00 (10/10) | 100.00 (33/33) |
| `src/app/(signed-in)/boards/[board].tsx` | 100.00 (2/2) | 50.00 (1/2) | 100.00 (1/1) | 100.00 (2/2) |
| `src/app/(signed-in)/boards/index.tsx` | 100.00 (2/2) | 100.00 (2/2) | 100.00 (1/1) | 100.00 (2/2) |
| `src/app/(signed-in)/invite/[token].tsx` | 100.00 (2/2) | — (0/0) | 100.00 (1/1) | 100.00 (2/2) |
| `src/app/(signed-in)/map-sources.tsx` | 100.00 (1/1) | — (0/0) | 100.00 (1/1) | 100.00 (1/1) |
| `src/app/(signed-in)/matching.tsx` | 100.00 (1/1) | — (0/0) | 100.00 (1/1) | 100.00 (1/1) |
| `src/app/(signed-in)/me/friends/add.tsx` | 100.00 (1/1) | — (0/0) | 100.00 (1/1) | 100.00 (1/1) |
| `src/app/(signed-in)/me/friends/index.tsx` | 100.00 (1/1) | — (0/0) | 100.00 (1/1) | 100.00 (1/1) |
| `src/app/(signed-in)/me/friends/requests.tsx` | 100.00 (1/1) | — (0/0) | 100.00 (1/1) | 100.00 (1/1) |
| `src/app/(signed-in)/me/parties.tsx` | 100.00 (1/1) | — (0/0) | 100.00 (1/1) | 100.00 (1/1) |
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
| `src/auth/sign-in.ts` | 98.03 (50/51) | 92.30 (36/39) | 100.00 (10/10) | 98.03 (50/51) |
| `src/auth/tokens.ts` | 93.75 (15/16) | 100.00 (8/8) | 100.00 (5/5) | 93.75 (15/16) |
| `src/catalogue/basics.tsx` | 72.22 (13/18) | — (0/0) | 64.28 (9/14) | 81.25 (13/16) |
| `src/catalogue/composites.tsx` | 85.18 (23/27) | 0.00 (0/2) | 84.61 (11/13) | 85.18 (23/27) |
| `src/catalogue/layout.tsx` | 100.00 (3/3) | 100.00 (2/2) | 100.00 (2/2) | 100.00 (3/3) |
| `src/catalogue/screens.tsx` | 91.66 (22/24) | — (0/0) | 81.81 (9/11) | 91.66 (22/24) |
| `src/clock.ts` | 100.00 (2/2) | 100.00 (2/2) | 100.00 (2/2) | 100.00 (2/2) |
| `src/design-system/app-bar.tsx` | 100.00 (6/6) | 100.00 (13/13) | 100.00 (3/3) | 100.00 (6/6) |
| `src/design-system/avatar.tsx` | 92.85 (13/14) | 92.30 (12/13) | 100.00 (3/3) | 92.85 (13/14) |
| `src/design-system/badge.tsx` | 100.00 (5/5) | 100.00 (11/11) | 100.00 (1/1) | 100.00 (5/5) |
| `src/design-system/bottom-nav.tsx` | 100.00 (13/13) | 100.00 (21/21) | 100.00 (7/7) | 100.00 (13/13) |
| `src/design-system/bottom-sheet.tsx` | 100.00 (18/18) | 100.00 (8/8) | 100.00 (4/4) | 100.00 (18/18) |
| `src/design-system/button.tsx` | 100.00 (8/8) | 100.00 (26/26) | 100.00 (2/2) | 100.00 (8/8) |
| `src/design-system/card.ts` | 100.00 (1/1) | — (0/0) | — (0/0) | 100.00 (1/1) |
| `src/design-system/chat-input.tsx` | 100.00 (22/22) | 100.00 (19/19) | 100.00 (10/10) | 100.00 (22/22) |
| `src/design-system/chip-row.tsx` | 100.00 (6/6) | 100.00 (5/5) | 100.00 (4/4) | 100.00 (5/5) |
| `src/design-system/chip.tsx` | 100.00 (12/12) | 100.00 (22/22) | 100.00 (3/3) | 100.00 (12/12) |
| `src/design-system/day-tile.tsx` | 100.00 (5/5) | 100.00 (8/8) | 100.00 (1/1) | 100.00 (5/5) |
| `src/design-system/dialog.tsx` | 100.00 (4/4) | 100.00 (15/15) | 100.00 (1/1) | 100.00 (4/4) |
| `src/design-system/event-card.tsx` | 100.00 (7/7) | 100.00 (17/17) | 100.00 (5/5) | 100.00 (7/7) |
| `src/design-system/full-screen-panel.tsx` | 93.75 (15/16) | 95.00 (19/20) | 100.00 (3/3) | 93.75 (15/16) |
| `src/design-system/icon.tsx` | 94.73 (18/19) | 75.00 (9/12) | 100.00 (6/6) | 94.44 (17/18) |
| `src/design-system/index.ts` | — (0/0) | — (0/0) | — (0/0) | — (0/0) |
| `src/design-system/insets.ts` | 100.00 (2/2) | 100.00 (2/2) | 100.00 (1/1) | 100.00 (2/2) |
| `src/design-system/list-row.tsx` | 100.00 (12/12) | 100.00 (18/18) | 100.00 (6/6) | 100.00 (12/12) |
| `src/design-system/map-group-pin.tsx` | 100.00 (15/15) | 50.00 (3/6) | 100.00 (7/7) | 100.00 (14/14) |
| `src/design-system/map-person.tsx` | 100.00 (10/10) | 100.00 (15/15) | 100.00 (2/2) | 100.00 (10/10) |
| `src/design-system/map-pin.tsx` | 100.00 (32/32) | 100.00 (43/43) | 100.00 (6/6) | 100.00 (32/32) |
| `src/design-system/map-study-cluster.tsx` | 100.00 (5/5) | 33.33 (1/3) | 100.00 (1/1) | 100.00 (5/5) |
| `src/design-system/map-tutorial-pin.tsx` | 100.00 (4/4) | — (0/0) | 100.00 (1/1) | 100.00 (4/4) |
| `src/design-system/overlay.tsx` | 100.00 (19/19) | 100.00 (4/4) | 100.00 (8/8) | 100.00 (19/19) |
| `src/design-system/search-field.tsx` | 100.00 (3/3) | 100.00 (3/3) | 100.00 (2/2) | 100.00 (3/3) |
| `src/design-system/segmented-tabs.tsx` | 100.00 (7/7) | 100.00 (13/13) | 100.00 (3/3) | 100.00 (7/7) |
| `src/design-system/side-panel.tsx` | 100.00 (7/7) | 100.00 (2/2) | 100.00 (1/1) | 100.00 (7/7) |
| `src/design-system/states.tsx` | 100.00 (4/4) | 100.00 (2/2) | 100.00 (3/3) | 100.00 (4/4) |
| `src/design-system/switch.tsx` | 100.00 (3/3) | 100.00 (3/3) | 100.00 (2/2) | 100.00 (3/3) |
| `src/design-system/text-field.tsx` | 100.00 (8/8) | 100.00 (18/18) | 100.00 (3/3) | 100.00 (8/8) |
| `src/design-system/toast.tsx` | 97.82 (45/46) | 91.30 (21/23) | 100.00 (19/19) | 97.50 (39/40) |
| `src/design-system/tokens.ts` | 100.00 (18/18) | — (0/0) | — (0/0) | 100.00 (18/18) |
| `src/design-system/use-slide.ts` | 100.00 (19/19) | 100.00 (20/20) | 100.00 (5/5) | 100.00 (18/18) |
| `src/dev-settings.ts` | 100.00 (20/20) | 100.00 (20/20) | 100.00 (10/10) | 100.00 (19/19) |
| `src/features/assistant/use-chat.ts` | 97.33 (73/75) | 95.00 (19/20) | 100.00 (25/25) | 97.14 (68/70) |
| `src/features/dining/adapter.ts` | 98.14 (53/54) | 92.85 (39/42) | 100.00 (24/24) | 97.72 (43/44) |
| `src/features/dining/use-dining.ts` | 100.00 (16/16) | 100.00 (12/12) | 100.00 (5/5) | 100.00 (15/15) |
| `src/features/events/adapter.ts` | 98.11 (52/53) | 91.66 (55/60) | 100.00 (26/26) | 97.95 (48/49) |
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
| `src/features/map/adapter.ts` | 100.00 (55/55) | 97.26 (71/73) | 100.00 (26/26) | 100.00 (52/52) |
| `src/features/map/place-groups.ts` | 100.00 (38/38) | 91.17 (31/34) | 100.00 (18/18) | 100.00 (30/30) |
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
| `src/features/study/adapter.ts` | 98.41 (62/63) | 87.50 (35/40) | 100.00 (26/26) | 98.18 (54/55) |
| `src/features/study/use-study.ts` | 96.77 (30/31) | 80.95 (17/21) | 100.00 (10/10) | 96.66 (29/30) |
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
| `src/features/tutorial/kwanjeong-check.ts` | 96.55 (28/29) | 100.00 (15/15) | 100.00 (8/8) | 96.42 (27/28) |
| `src/features/tutorial/rules.ts` | 100.00 (42/42) | 100.00 (33/33) | 100.00 (24/24) | 100.00 (32/32) |
| `src/features/tutorial/use-tutorial.ts` | 92.30 (24/26) | — (0/0) | 100.00 (14/14) | 90.47 (19/21) |
| `src/hooks/use-back-to-close.ts` | 100.00 (22/22) | 100.00 (14/14) | 100.00 (9/9) | 100.00 (22/22) |
| `src/hooks/use-keyboard-height.ts` | 100.00 (15/15) | 66.66 (6/9) | 100.00 (6/6) | 100.00 (15/15) |
| `src/hooks/use-loop.ts` | 88.88 (8/9) | 50.00 (1/2) | 100.00 (3/3) | 88.88 (8/9) |
| `src/hooks/use-now.ts` | 100.00 (10/10) | 100.00 (2/2) | 100.00 (5/5) | 100.00 (9/9) |
| `src/hooks/use-reduce-motion.ts` | 100.00 (13/13) | 50.00 (1/2) | 100.00 (6/6) | 100.00 (13/13) |
| `src/hooks/use-reveal-focused.ts` | 96.42 (27/28) | 90.00 (9/10) | 100.00 (13/13) | 96.42 (27/28) |
| `src/korea-time.ts` | 100.00 (33/33) | 83.33 (5/6) | 100.00 (18/18) | 100.00 (33/33) |
| `src/library/call-script.ts` | 100.00 (15/15) | 100.00 (15/15) | 100.00 (4/4) | 100.00 (15/15) |
| `src/library/cards/bookings.ts` | 100.00 (16/16) | 100.00 (20/20) | 100.00 (9/9) | 100.00 (16/16) |
| `src/library/cards/done.ts` | 100.00 (5/5) | 100.00 (2/2) | 100.00 (1/1) | 100.00 (5/5) |
| `src/library/cards/made.ts` | 100.00 (13/13) | 83.33 (5/6) | 100.00 (5/5) | 100.00 (13/13) |
| `src/library/cards/payloads.ts` | 100.00 (3/3) | 57.14 (4/7) | 100.00 (3/3) | 100.00 (3/3) |
| `src/library/cards/rooms.ts` | 100.00 (37/37) | 100.00 (11/11) | 100.00 (20/20) | 100.00 (30/30) |
| `src/library/cards/seats.ts` | 100.00 (16/16) | 85.71 (12/14) | 100.00 (10/10) | 100.00 (12/12) |
| `src/library/cards/times.ts` | 100.00 (20/20) | 62.50 (5/8) | 100.00 (11/11) | 100.00 (20/20) |
| `src/library/client.ts` | 94.23 (49/52) | 86.48 (32/37) | 100.00 (25/25) | 94.11 (48/51) |
| `src/library/end-session.ts` | 100.00 (10/10) | 100.00 (4/4) | 100.00 (3/3) | 100.00 (10/10) |
| `src/library/errors.ts` | 100.00 (6/6) | 100.00 (2/2) | 100.00 (2/2) | 100.00 (6/6) |
| `src/library/flag.ts` | 100.00 (13/13) | — (0/0) | 100.00 (6/6) | 100.00 (13/13) |
| `src/library/hidden-transport.ts` | 98.98 (98/99) | 87.50 (35/40) | 100.00 (21/21) | 98.98 (98/99) |
| `src/library/hidden-view.tsx` | 85.71 (12/14) | — (0/0) | 77.77 (7/9) | 84.61 (11/13) |
| `src/library/library-session.tsx` | 98.14 (53/54) | 85.71 (12/14) | 100.00 (16/16) | 98.11 (52/53) |
| `src/library/library.ts` | 100.00 (2/2) | — (0/0) | — (0/0) | 100.00 (2/2) |
| `src/library/login-view.tsx` | 90.90 (30/33) | 85.71 (12/14) | 84.61 (11/13) | 90.90 (30/33) |
| `src/library/press.ts` | 100.00 (2/2) | — (0/0) | 100.00 (1/1) | 100.00 (2/2) |
| `src/library/replies.ts` | — (0/0) | — (0/0) | — (0/0) | — (0/0) |
| `src/library/room-bookings.ts` | 89.58 (43/48) | 86.95 (20/23) | 92.30 (12/13) | 91.30 (42/46) |
| `src/library/site.ts` | 95.00 (19/20) | 92.30 (12/13) | 100.00 (8/8) | 95.00 (19/20) |
| `src/library/transport.ts` | — (0/0) | — (0/0) | — (0/0) | — (0/0) |
| `src/library/web-cookies.ts` | 100.00 (5/5) | 100.00 (2/2) | 100.00 (1/1) | 100.00 (5/5) |
| `src/live/connection.ts` | 87.30 (55/63) | 69.04 (29/42) | 94.73 (18/19) | 87.30 (55/63) |
| `src/live/live-updates.tsx` | 97.61 (41/42) | 84.00 (21/25) | 100.00 (21/21) | 97.36 (37/38) |
| `src/map/campus.ts` | 100.00 (16/16) | 100.00 (8/8) | 100.00 (4/4) | 100.00 (16/16) |
| `src/map/capture.ts` | 100.00 (4/4) | 75.00 (3/4) | 100.00 (1/1) | 100.00 (4/4) |
| `src/map/index.ts` | — (0/0) | — (0/0) | — (0/0) | — (0/0) |
| `src/map/map.tsx` | 100.00 (14/14) | 93.75 (15/16) | 100.00 (3/3) | 100.00 (14/14) |
| `src/map/marker-images.tsx` | 91.76 (78/85) | 96.66 (29/30) | 88.23 (30/34) | 92.40 (73/79) |
| `src/map/marker-looks.tsx` | 100.00 (36/36) | 100.00 (57/57) | 100.00 (6/6) | 100.00 (35/35) |
| `src/map/native-map.tsx` | 98.24 (56/57) | 89.79 (44/49) | 95.83 (23/24) | 98.14 (53/54) |
| `src/map/native-module.ts` | 100.00 (2/2) | — (0/0) | 100.00 (1/1) | 100.00 (2/2) |
| `src/map/plain-map.tsx` | 100.00 (41/41) | 100.00 (18/18) | 100.00 (21/21) | 100.00 (36/36) |
| `src/map/plain-route.tsx` | 95.45 (21/22) | 60.00 (6/10) | 100.00 (6/6) | 95.45 (21/22) |
| `src/map/plain-things.tsx` | 97.22 (35/36) | 100.00 (24/24) | 90.00 (9/10) | 97.14 (34/35) |
| `src/map/projection.ts` | 100.00 (44/44) | 86.36 (19/22) | 100.00 (13/13) | 100.00 (41/41) |
| `src/map/types.ts` | — (0/0) | — (0/0) | — (0/0) | — (0/0) |
| `src/navigation/edge-back.tsx` | 88.46 (23/26) | 75.00 (9/12) | 100.00 (9/9) | 88.00 (22/25) |
| `src/navigation/swipe-rule.ts` | 100.00 (14/14) | 100.00 (8/8) | 100.00 (5/5) | 100.00 (14/14) |
| `src/polyfills.ts` | 0.00 (0/19) | 0.00 (0/8) | 0.00 (0/5) | 0.00 (0/15) |
| `src/position/background-rules.ts` | 100.00 (17/17) | 100.00 (23/23) | 100.00 (4/4) | 100.00 (17/17) |
| `src/position/background-sharing.tsx` | 66.66 (34/51) | 33.33 (8/24) | 60.00 (12/20) | 68.75 (33/48) |
| `src/position/background-task.ts` | 0.00 (0/8) | 0.00 (0/4) | 0.00 (0/3) | 0.00 (0/8) |
| `src/position/background-upload.ts` | 100.00 (17/17) | 100.00 (10/10) | 100.00 (1/1) | 100.00 (17/17) |
| `src/position/background.ts` | 60.00 (15/25) | 63.63 (7/11) | 66.66 (4/6) | 60.00 (15/25) |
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
| `src/screens/legal-documents.ts` | 100.00 (3/3) | — (0/0) | 100.00 (1/1) | 100.00 (3/3) |
| `src/screens/legal-screen.tsx` | 100.00 (11/11) | 100.00 (4/4) | 100.00 (5/5) | 100.00 (11/11) |
| `src/screens/loading-screen.tsx` | 100.00 (22/22) | 90.00 (9/10) | 100.00 (6/6) | 100.00 (22/22) |
| `src/screens/main/ai-input.tsx` | 76.19 (16/21) | 75.00 (9/12) | 75.00 (3/4) | 76.19 (16/21) |
| `src/screens/main/bottom-controls.tsx` | 100.00 (19/19) | 94.44 (17/18) | 100.00 (6/6) | 100.00 (19/19) |
| `src/screens/main/card-choices.tsx` | 100.00 (21/21) | 100.00 (8/8) | 100.00 (11/11) | 100.00 (17/17) |
| `src/screens/main/card.tsx` | 100.00 (18/18) | 96.00 (24/25) | 100.00 (5/5) | 100.00 (18/18) |
| `src/screens/main/chat-bubbles.tsx` | 92.85 (26/28) | 100.00 (30/30) | 88.23 (15/17) | 92.85 (26/28) |
| `src/screens/main/chat-cards.tsx` | 100.00 (26/26) | 81.81 (9/11) | 100.00 (9/9) | 100.00 (22/22) |
| `src/screens/main/chat-event-cards.tsx` | 100.00 (10/10) | 50.00 (1/2) | 87.50 (7/8) | 100.00 (8/8) |
| `src/screens/main/chat-markdown.tsx` | 90.98 (111/122) | 87.15 (95/109) | 95.83 (23/24) | 91.52 (108/118) |
| `src/screens/main/chat-proposal-card.tsx` | 94.44 (17/18) | 92.85 (26/28) | 87.50 (7/8) | 100.00 (16/16) |
| `src/screens/main/chat-quest-cards.tsx` | 100.00 (6/6) | 75.00 (3/4) | 100.00 (3/3) | 100.00 (6/6) |
| `src/screens/main/chat-restaurant-cards.tsx` | 100.00 (19/19) | 94.44 (17/18) | 100.00 (10/10) | 100.00 (19/19) |
| `src/screens/main/chat-sheet.tsx` | 100.00 (56/56) | 90.00 (9/10) | 100.00 (21/21) | 100.00 (55/55) |
| `src/screens/main/chat-travel-box.tsx` | 100.00 (11/11) | 100.00 (23/23) | 100.00 (4/4) | 100.00 (11/11) |
| `src/screens/main/friend-list.tsx` | 100.00 (29/29) | 100.00 (15/15) | 100.00 (12/12) | 100.00 (29/29) |
| `src/screens/main/friend-panel.tsx` | 100.00 (35/35) | 96.29 (26/27) | 100.00 (17/17) | 100.00 (33/33) |
| `src/screens/main/layers.tsx` | 100.00 (31/31) | 95.23 (20/21) | 100.00 (18/18) | 100.00 (26/26) |
| `src/screens/main/layout.ts` | 100.00 (42/42) | 94.44 (17/18) | 100.00 (11/11) | 100.00 (42/42) |
| `src/screens/main/library/book-room-card.tsx` | 87.14 (61/70) | 81.42 (57/70) | 84.00 (21/25) | 90.32 (56/62) |
| `src/screens/main/library/book-seat-card.tsx` | 98.27 (57/58) | 90.00 (36/40) | 94.44 (17/18) | 98.18 (54/55) |
| `src/screens/main/library/bookings-cards.tsx` | 98.00 (49/50) | 91.02 (71/78) | 95.23 (20/21) | 97.87 (46/47) |
| `src/screens/main/library/chat-library-cards.tsx` | 88.88 (16/18) | 81.25 (13/16) | 100.00 (4/4) | 88.88 (16/18) |
| `src/screens/main/library/library-done.tsx` | 100.00 (3/3) | 100.00 (4/4) | 100.00 (2/2) | 100.00 (3/3) |
| `src/screens/main/library/library-parts.tsx` | 100.00 (15/15) | 88.57 (31/35) | 100.00 (9/9) | 100.00 (15/15) |
| `src/screens/main/library/own-bubbles.ts` | 100.00 (3/3) | 50.00 (1/2) | 100.00 (2/2) | 100.00 (3/3) |
| `src/screens/main/library/room-parts.tsx` | 100.00 (6/6) | 100.00 (5/5) | 100.00 (4/4) | 100.00 (6/6) |
| `src/screens/main/library/room-party.tsx` | 94.44 (51/54) | 84.44 (38/45) | 93.33 (14/15) | 94.23 (49/52) |
| `src/screens/main/library/room-times.ts` | 100.00 (4/4) | 50.00 (2/4) | 100.00 (2/2) | 100.00 (3/3) |
| `src/screens/main/library/seat-map.tsx` | 100.00 (28/28) | 92.30 (12/13) | 100.00 (8/8) | 100.00 (28/28) |
| `src/screens/main/library/seats-card.tsx` | 90.47 (38/42) | 76.47 (26/34) | 83.33 (15/18) | 89.74 (35/39) |
| `src/screens/main/library/slot-steps.tsx` | 83.33 (10/12) | 75.00 (3/4) | 71.42 (5/7) | 83.33 (10/12) |
| `src/screens/main/library/use-confirming.ts` | 90.00 (18/20) | 66.66 (8/12) | 80.00 (4/5) | 90.00 (18/20) |
| `src/screens/main/library/use-library-call.ts` | 91.04 (61/67) | 70.37 (19/27) | 85.71 (24/28) | 90.90 (60/66) |
| `src/screens/main/list-parts.tsx` | 100.00 (24/24) | 100.00 (16/16) | 100.00 (11/11) | 100.00 (23/23) |
| `src/screens/main/location-explanation.tsx` | 100.00 (1/1) | 100.00 (4/4) | 100.00 (1/1) | 100.00 (1/1) |
| `src/screens/main/main-screen.tsx` | 97.50 (78/80) | 96.22 (51/53) | 100.00 (21/21) | 97.46 (77/79) |
| `src/screens/main/map-bottom.tsx` | 100.00 (18/18) | 96.15 (25/26) | 100.00 (7/7) | 100.00 (18/18) |
| `src/screens/main/quest-list-rows.ts` | 100.00 (6/6) | 50.00 (1/2) | 100.00 (6/6) | 100.00 (4/4) |
| `src/screens/main/quest-list.tsx` | 100.00 (44/44) | 91.17 (31/34) | 100.00 (14/14) | 100.00 (43/43) |
| `src/screens/main/room-consent.tsx` | 88.23 (60/68) | 75.55 (34/45) | 88.23 (15/17) | 87.87 (58/66) |
| `src/screens/main/room-consented.tsx` | 100.00 (19/19) | 0.00 (0/4) | 100.00 (5/5) | 100.00 (19/19) |
| `src/screens/main/shuttle-notice.tsx` | 75.00 (3/4) | — (0/0) | 50.00 (1/2) | 75.00 (3/4) |
| `src/screens/main/study-rows.tsx` | 90.47 (19/21) | 90.00 (18/20) | 75.00 (6/8) | 95.00 (19/20) |
| `src/screens/main/tutorial/tutorial-pager.tsx` | 93.93 (31/33) | 88.23 (30/34) | 100.00 (13/13) | 93.93 (31/33) |
| `src/screens/main/tutorial/tutorial-places.tsx` | 93.33 (14/15) | 100.00 (14/14) | 87.50 (7/8) | 100.00 (13/13) |
| `src/screens/main/tutorial/tutorial-said.tsx` | 100.00 (18/18) | 100.00 (14/14) | 100.00 (3/3) | 100.00 (18/18) |
| `src/screens/main/tutorial/tutorial-sheet.tsx` | 96.87 (31/32) | 100.00 (29/29) | 90.90 (10/11) | 100.00 (30/30) |
| `src/screens/main/tutorial/tutorial-start-button.tsx` | 100.00 (3/3) | 100.00 (2/2) | 100.00 (2/2) | 100.00 (3/3) |
| `src/screens/main/tutorial/use-map-tap.ts` | 100.00 (43/43) | 100.00 (17/17) | 100.00 (18/18) | 100.00 (42/42) |
| `src/screens/main/tutorial/use-tutorial-flow.ts` | 91.42 (64/70) | 60.41 (29/48) | 100.00 (30/30) | 90.62 (58/64) |
| `src/screens/main/tutorial/use-tutorial-pin.ts` | 93.02 (40/43) | 96.55 (28/29) | 92.30 (12/13) | 93.02 (40/43) |
| `src/screens/main/use-active-party-room.tsx` | 90.90 (10/11) | 83.33 (5/6) | 100.00 (4/4) | 90.00 (9/10) |
| `src/screens/main/use-asked-person.ts` | 100.00 (10/10) | 87.50 (7/8) | 100.00 (3/3) | 100.00 (9/9) |
| `src/screens/main/use-camera-moves.ts` | 100.00 (36/36) | 91.66 (11/12) | 100.00 (13/13) | 100.00 (36/36) |
| `src/screens/main/use-location-explanation.ts` | 92.00 (23/25) | 85.71 (6/7) | 83.33 (10/12) | 95.65 (22/23) |
| `src/screens/main/use-main-layers.ts` | 100.00 (27/27) | 100.00 (8/8) | 100.00 (10/10) | 100.00 (25/25) |
| `src/screens/main/use-main-map.ts` | 100.00 (24/24) | 100.00 (7/7) | 100.00 (10/10) | 100.00 (22/22) |
| `src/screens/main/use-me.ts` | 96.66 (29/30) | 96.42 (27/28) | 100.00 (4/4) | 96.66 (29/30) |
| `src/screens/main/use-proposal-making.ts` | 100.00 (44/44) | 100.00 (16/16) | 100.00 (11/11) | 100.00 (41/41) |
| `src/screens/main/use-route.ts` | 97.56 (40/41) | 95.00 (19/20) | 100.00 (9/9) | 97.56 (40/41) |
| `src/screens/main/use-selection.ts` | 100.00 (26/26) | 90.00 (18/20) | 100.00 (7/7) | 100.00 (24/24) |
| `src/screens/main/use-things.ts` | 100.00 (40/40) | 100.00 (44/44) | 100.00 (9/9) | 100.00 (35/35) |
| `src/screens/main/zoom-control.tsx` | 100.00 (6/6) | 100.00 (2/2) | 100.00 (3/3) | 100.00 (6/6) |
| `src/screens/map-check-screen.tsx` | 100.00 (40/40) | 80.00 (8/10) | 100.00 (14/14) | 100.00 (39/39) |
| `src/screens/map-sources-screen.tsx` | 100.00 (5/5) | — (0/0) | 100.00 (3/3) | 100.00 (5/5) |
| `src/screens/me/background-row.tsx` | 27.27 (6/22) | 7.14 (1/14) | 16.66 (1/6) | 27.27 (6/22) |
| `src/screens/me/library-card.tsx` | 87.50 (7/8) | 83.33 (5/6) | 75.00 (3/4) | 87.50 (7/8) |
| `src/screens/me/library-section.tsx` | 100.00 (9/9) | 100.00 (11/11) | 100.00 (5/5) | 100.00 (9/9) |
| `src/screens/me/me-screen.tsx` | 94.00 (47/50) | 87.50 (28/32) | 92.59 (25/27) | 93.87 (46/49) |
| `src/screens/me/menu-lift.ts` | 100.00 (15/15) | 100.00 (4/4) | 100.00 (3/3) | 100.00 (14/14) |
| `src/screens/me/my-parties-screen.tsx` | 100.00 (2/2) | — (0/0) | 100.00 (1/1) | 100.00 (2/2) |
| `src/screens/me/notifications-screen.tsx` | 94.73 (18/19) | 95.45 (21/22) | 100.00 (7/7) | 94.73 (18/19) |
| `src/screens/me/profile-edit-screen.tsx` | 89.61 (69/77) | 84.21 (48/57) | 92.00 (23/25) | 88.88 (64/72) |
| `src/screens/me/sharing-card.tsx` | 84.61 (22/26) | 72.72 (16/22) | 85.71 (6/7) | 84.00 (21/25) |
| `src/screens/me/tutorial-row.tsx` | 100.00 (16/16) | 100.00 (10/10) | 100.00 (6/6) | 100.00 (16/16) |
| `src/screens/me/unfinished-switch.tsx` | 100.00 (4/4) | 100.00 (2/2) | 100.00 (1/1) | 100.00 (4/4) |
| `src/screens/me/use-sharing-switch.ts` | 100.00 (20/20) | 100.00 (8/8) | 100.00 (5/5) | 100.00 (20/20) |
| `src/screens/me/version-line.ts` | 100.00 (6/6) | 100.00 (12/12) | 100.00 (2/2) | 100.00 (6/6) |
| `src/screens/me/version-menu.tsx` | 93.87 (46/49) | 90.00 (27/30) | 90.47 (19/21) | 93.61 (44/47) |
| `src/screens/me/version-rename.tsx` | 87.50 (7/8) | 50.00 (1/2) | 100.00 (4/4) | 87.50 (7/8) |
| `src/screens/me/week-card.tsx` | 100.00 (11/11) | 100.00 (14/14) | 80.00 (4/5) | 100.00 (11/11) |
| `src/screens/me/week-grid.tsx` | 95.31 (61/64) | 82.60 (19/23) | 95.83 (23/24) | 95.16 (59/62) |
| `src/screens/menus/menus-screen.tsx` | 100.00 (34/34) | 97.05 (33/34) | 100.00 (18/18) | 100.00 (30/30) |
| `src/screens/ocr-check-screen.tsx` | 0.00 (0/35) | 0.00 (0/22) | 0.00 (0/10) | 0.00 (0/34) |
| `src/screens/onboarding/choice-fields.tsx` | 100.00 (17/17) | 100.00 (10/10) | 100.00 (9/9) | 100.00 (17/17) |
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
| `src/screens/party/find-tab.tsx` | 100.00 (31/31) | 93.75 (30/32) | 100.00 (18/18) | 100.00 (30/30) |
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
| `src/screens/party/mine-card.tsx` | 100.00 (20/20) | 96.66 (29/30) | 100.00 (9/9) | 100.00 (20/20) |
| `src/screens/party/mine-tab.tsx` | 85.18 (23/27) | 85.00 (17/20) | 80.00 (8/10) | 87.50 (21/24) |
| `src/screens/party/official-banner.tsx` | 97.95 (48/49) | 85.71 (18/21) | 100.00 (23/23) | 97.82 (45/46) |
| `src/screens/party/party-screen.tsx` | 100.00 (13/13) | 100.00 (12/12) | 100.00 (5/5) | 100.00 (13/13) |
| `src/screens/party/post-card.tsx` | 93.75 (15/16) | 82.35 (14/17) | 100.00 (12/12) | 93.75 (15/16) |
| `src/screens/party/post-reasons.tsx` | 100.00 (4/4) | 100.00 (4/4) | 100.00 (3/3) | 100.00 (4/4) |
| `src/screens/party/post-screen.tsx` | 92.00 (46/50) | 80.76 (42/52) | 95.45 (21/22) | 93.75 (45/48) |
| `src/screens/party/quest-photo.tsx` | 86.66 (13/15) | 75.00 (12/16) | 100.00 (5/5) | 86.66 (13/15) |
| `src/screens/party/use-party-actions.ts` | 96.00 (48/50) | 100.00 (10/10) | 100.00 (22/22) | 95.34 (41/43) |
| `src/screens/place-map/place-map-screen.tsx` | 96.29 (26/27) | 83.33 (15/18) | 83.33 (5/6) | 96.29 (26/27) |
| `src/screens/places/place-picker.tsx` | 96.66 (29/30) | 90.00 (18/20) | 90.90 (10/11) | 96.66 (29/30) |
| `src/screens/quests/quests-screen.tsx` | 100.00 (33/33) | 94.44 (34/36) | 100.00 (14/14) | 100.00 (30/30) |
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
| `src/session/session-events.ts` | 100.00 (12/12) | — (0/0) | 100.00 (5/5) | 100.00 (12/12) |
| `src/session/session.tsx` | 97.91 (47/48) | 89.28 (25/28) | 100.00 (19/19) | 97.82 (45/46) |
| `src/session/start.ts` | 94.11 (16/17) | 88.00 (22/25) | 100.00 (1/1) | 94.11 (16/17) |
| `src/storage/kept-ids.ts` | 90.90 (20/22) | 83.33 (10/12) | 85.71 (6/7) | 95.00 (19/20) |
| `src/storage/kept-photo.ts` | 0.00 (0/8) | 0.00 (0/2) | 0.00 (0/1) | 0.00 (0/8) |
| `src/storage/kept.ts` | 96.42 (27/28) | 100.00 (32/32) | 88.88 (8/9) | 100.00 (27/27) |
| `src/storage/party-chat.ts` | 88.00 (22/25) | 91.66 (22/24) | 88.88 (8/9) | 91.66 (22/24) |
| `src/storage/quest-entries.ts` | 80.00 (24/30) | 70.58 (24/34) | 87.50 (7/8) | 82.75 (24/29) |
| `src/storage/timetable-versions.ts` | 90.90 (10/11) | 94.11 (16/17) | 100.00 (4/4) | 90.90 (10/11) |
| `src/update/app-version.ts` | 100.00 (39/39) | 100.00 (47/47) | 100.00 (5/5) | 100.00 (38/38) |
| `src/update/update-check.tsx` | 97.43 (38/39) | 90.00 (18/20) | 90.90 (10/11) | 100.00 (38/38) |

## 4. Unit-only coverage

`pnpm test:cov:unit` runs only a package's unit-level tests (Testing Documentation, 2.1, Test levels), with the same coverage settings as `pnpm test:cov`. It ran exactly the unit-level tests of the whole suite in every package. No target is set on these figures. They are low in the servers and admin by design: the servers' rules are tested at the integration level against real databases, and admin's pages through its integration tests.

Beside the file sets of the coverage goals, the unit-only tables print these sets, which have no target: each server's logic (`src/**/*.ts` without controllers, services, gateways, modules, collectors, guards, interceptors, filters, entry points, `**/*.seed.ts`, `src/demo/**` and `src/generated/**`; match-server's logic also includes `src/matching/{round,placement}.service.ts`, which hold pure functions); admin's modules (`src/**` without `**/page.tsx`, `**/layout.tsx` and `**/route.ts`); mobile's state and rules (`src/features`, `src/auth`, `src/session`, `src/storage`, `src/hooks`; printed as "logic" in the unit-only file-set tables, and not the targeted logic set); mobile's API client (`src/api` without `src/api/mock`); mobile's design-system and map (`src/design-system`, `src/map`). These unit-only sets were last worded in commit `3cc027d4`, before the Iteration 2 run; `scripts/coverage-by-file-set.ts` is unchanged at `eb1f88bc`.

The commands, in the order of the Iteration 3 run; the whole-suite runs are those of Testing Documentation, 2.1, Reproducible commands:

```
for p in main-server match-server socket-server worker-server admin mobile; do
  (cd "$p" && pnpm test:cov:unit && node ../scripts/coverage-by-file-set.ts coverage/coverage-summary.json)
  (cd "$p" && pnpm test:cov && node ../scripts/coverage-by-file-set.ts coverage/coverage-summary.json)
done
```

Results of the unit-only runs, each with exit 0: main-server 1128 tests in 60 files, of which 354 (25) are the AI evaluations' tooling tests, 6 s; match-server 39 (4), 2 s; socket-server 32 (2), 2 s; worker-server 127 (10), 4 s; admin 66 (3), 3 s; mobile 1070 (77), 38 s, with 1065 passed, 4 skipped and 1 todo. The times are each command's own, from start to exit, coverage report included. No test failed.

### 4.1 main-server

Unit tests only, `pnpm test:cov:unit`:

```
 Test Files  60 passed (60)
      Tests  1128 passed (1128)
   Start at  05:58:38
   Duration  4.67s (transform 3.29s, setup 0ms, import 15.57s, tests 5.24s, environment 5ms)

 % Coverage report from v8

=============================== Coverage summary ===============================
Statements   : 23.22% ( 1352/5822 )
Branches     : 28.67% ( 959/3344 )
Functions    : 21.62% ( 421/1947 )
Lines        : 22.69% ( 1234/5438 )
================================================================================
```

File sets after the unit-only run, `node ../scripts/coverage-by-file-set.ts coverage/coverage-summary.json`:

| File set | Files | Statements | Branches | Functions | Lines |
|---|---|---|---|---|---|
| main-server | 284 | 23.22 % (1352/5822) | 28.67 % (959/3344) | 21.62 % (421/1947) | 22.69 % (1234/5438) |
| services, controllers, gateways, collectors and guards | 83 | 0.55 % (14/2507) | 0.55 % (6/1085) | 0.11 % (1/863) | 0.58 % (14/2391) |
| services, gateways, collectors and guards | 50 | 0.62 % (14/2246) | 0.57 % (6/1035) | 0.14 % (1/682) | 0.65 % (14/2131) |
| entry points, seeds and command-line scripts | 5 | 0.00 % (0/77) | 0.00 % (0/23) | 0.00 % (0/12) | 0.00 % (0/76) |
| logic | 160 | 41.91 % (1247/2975) | 42.86 % (934/2179) | 38.90 % (384/987) | 41.86 % (1140/2723) |

### 4.2 match-server

Unit tests only, `pnpm test:cov:unit`:

```
 Test Files  4 passed (4)
      Tests  39 passed (39)
   Start at  06:04:02
   Duration  590ms (transform 151ms, setup 0ms, import 937ms, tests 17ms, environment 0ms)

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
   Start at  06:04:19
   Duration  339ms (transform 41ms, setup 0ms, import 291ms, tests 17ms, environment 0ms)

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
 Test Files  10 passed (10)
      Tests  127 passed (127)
   Start at  06:04:24
   Duration  3.11s (transform 420ms, setup 0ms, import 2.41s, tests 7.31s, environment 1ms)

 % Coverage report from v8

=============================== Coverage summary ===============================
Statements   : 47.87% ( 327/683 )
Branches     : 67.22% ( 242/360 )
Functions    : 45.85% ( 83/181 )
Lines        : 48.48% ( 320/660 )
================================================================================
```

File sets after the unit-only run, `node ../scripts/coverage-by-file-set.ts coverage/coverage-summary.json`:

| File set | Files | Statements | Branches | Functions | Lines |
|---|---|---|---|---|---|
| worker-server | 42 | 47.87 % (327/683) | 67.22 % (242/360) | 45.85 % (83/181) | 48.48 % (320/660) |
| services, controllers, gateways, collectors and guards | 5 | 2.52 % (5/198) | 3.33 % (2/60) | 3.22 % (2/62) | 2.13 % (4/187) |
| services, gateways, collectors and guards | 4 | 2.64 % (5/189) | 3.44 % (2/58) | 3.44 % (2/58) | 2.24 % (4/178) |
| entry points, seeds and command-line scripts | 4 | 0.00 % (0/43) | 0.00 % (0/18) | 0.00 % (0/8) | 0.00 % (0/41) |
| logic | 25 | 75.58 % (322/426) | 85.10 % (240/282) | 72.97 % (81/111) | 75.96 % (316/416) |

### 4.5 admin

Unit tests only, `pnpm test:cov:unit`:

```
 Test Files  3 passed (3)
      Tests  66 passed (66)
   Start at  06:04:41
   Duration  520ms (transform 72ms, setup 0ms, import 114ms, tests 72ms, environment 0ms)

 % Coverage report from v8

=============================== Coverage summary ===============================
Statements   : 6.04% ( 46/761 )
Branches     : 5.21% ( 29/556 )
Functions    : 6.57% ( 19/289 )
Lines        : 5.94% ( 43/723 )
================================================================================
```

File sets after the unit-only run, `node ../scripts/coverage-by-file-set.ts coverage/coverage-summary.json`:

| File set | Files | Statements | Branches | Functions | Lines |
|---|---|---|---|---|---|
| admin | 46 | 6.04 % (46/761) | 5.21 % (29/556) | 6.57 % (19/289) | 5.94 % (43/723) |
| modules | 32 | 6.94 % (46/662) | 6.41 % (29/452) | 7.94 % (19/239) | 6.81 % (43/631) |

### 4.6 mobile (Jest)

Unit tests only, `pnpm test:cov:unit`:

```
=============================== Coverage summary ===============================
Statements   : 34.25% ( 3775/11020 )
Branches     : 29.49% ( 2337/7924 )
Functions    : 23.45% ( 1010/4306 )
Lines        : 34.35% ( 3556/10351 )
================================================================================

Test Suites: 77 passed, 77 total
Tests:       4 skipped, 1 todo, 1065 passed, 1070 total
Snapshots:   0 total
Time:        34.929 s
Ran all test suites.
```

File sets after the unit-only run, `node ../scripts/coverage-by-file-set.ts coverage/coverage-summary.json`:

| File set | Files | Statements | Branches | Functions | Lines |
|---|---|---|---|---|---|
| mobile | 473 | 34.25 % (3775/11020) | 29.49 % (2337/7924) | 23.45 % (1010/4306) | 34.35 % (3556/10351) |
| logic (src/api, src/features) | 154 | 47.41 % (1966/4146) | 45.06 % (1428/3169) | 33.04 % (569/1722) | 47.98 % (1798/3747) |
| UI (src/screens, src/design-system) | 203 | 20.20 % (972/4810) | 12.85 % (456/3546) | 9.38 % (173/1843) | 20.65 % (952/4609) |
| I/O wrappers (src/position, src/live) | 13 | 5.84 % (25/428) | 0.00 % (0/237) | 0.00 % (0/143) | 6.05 % (25/413) |
| in-app mock (src/api/mock) | 30 | 23.52 % (163/693) | 7.28 % (22/302) | 9.63 % (32/332) | 26.53 % (160/603) |
| route files (src/app) | 34 | 2.94 % (3/102) | 0.00 % (0/63) | 0.00 % (0/51) | 2.94 % (3/102) |
| catalogue (src/catalogue) | 4 | 0.00 % (0/72) | 0.00 % (0/4) | 0.00 % (0/40) | 0.00 % (0/70) |
| logic (src/features, src/auth, src/session, src/storage, src/hooks) | 97 | 55.50 % (1730/3117) | 50.84 % (1324/2604) | 49.34 % (524/1062) | 55.15 % (1567/2841) |
| API client (src/api without src/api/mock) | 47 | 28.04 % (214/763) | 27.30 % (157/575) | 11.82 % (55/465) | 29.26 % (211/721) |
| design-system and map (src/design-system, src/map) | 46 | 92.43 % (672/727) | 82.82 % (516/623) | 90.24 % (222/246) | 92.40 % (645/698) |

## 5. Every test file

Every test file of each run, from the runners' reports: the JSON reports of Vitest and Jest, the JUnit reports of flow-tests and Maestro, and bats's TAP output.

- **Level** is the file's suffix (`.unit.test`, `.integration.test`, `.e2e.test`; 2.1, Test levels). **Kind** is product, or tooling: tests of the project's own test tools, which 2.2, Test counts, counts apart from the product.
- **Result** counts the file's tests. **Time** is the report's own time for the file, in seconds.
- In 5.1–5.6 the files run in parallel, so their times do not add up to the command's. flow-tests runs one file at a time and Maestro one flow at a time, so in 5.7 the times add up to the report's total (81.48 s for `pnpm test`, 4.48 s for `pnpm test:admin-ui`), and in 5.8 they come to 387.28 s of the report's 387.32 s for the device suite. The rest of each command's time (85 s, 28 s, 35 s) is the global setup, which builds the images and starts the stack, and for `pnpm test:device` installing the APK and starting Maestro.
- The rows are the whole-suite run. The unit-only run ran the same unit-level files with the same counts; its time for each file is the last column, and `—` marks a file it does not run.

### 5.1 main-server

`pnpm test:cov`: 3406 tests in 240 files.

| File | Level | Kind | Tests | Result | Time (s) | Unit-only (s) |
|---|---|---|---:|---|---:|---:|
| `test/admin-changing-refusals.integration.test.ts` | integration | product | 10 | 10 passed | 0.839 | — |
| `test/admin-friends-refusals.integration.test.ts` | integration | product | 12 | 12 passed | 0.841 | — |
| `test/admin-friendship-ending.integration.test.ts` | integration | product | 6 | 6 passed | 1.381 | — |
| `test/admin-friendships.integration.test.ts` | integration | product | 10 | 10 passed | 3.700 | — |
| `test/admin-global-event-creation.integration.test.ts` | integration | product | 4 | 4 passed | 0.315 | — |
| `test/admin-global-event-edits.integration.test.ts` | integration | product | 9 | 9 passed | 0.706 | — |
| `test/admin-global-event-fields.integration.test.ts` | integration | product | 31 | 31 passed | 1.851 | — |
| `test/admin-global-event-quests.integration.test.ts` | integration | product | 3 | 3 passed | 1.470 | — |
| `test/admin-global-event-signals.integration.test.ts` | integration | product | 10 | 10 passed | 1.737 | — |
| `test/admin-global-event-states.integration.test.ts` | integration | product | 29 | 29 passed | 1.133 | — |
| `test/admin-global-event.integration.test.ts` | integration | product | 7 | 7 passed | 0.364 | — |
| `test/admin-global-events.integration.test.ts` | integration | product | 10 | 10 passed | 1.022 | — |
| `test/admin-places.integration.test.ts` | integration | product | 3 | 3 passed | 1.346 | — |
| `test/admin-reading-refusals.integration.test.ts` | integration | product | 15 | 15 passed | 0.993 | — |
| `test/admin-users.integration.test.ts` | integration | product | 7 | 7 passed | 2.447 | — |
| `test/administrator-auth.integration.test.ts` | integration | product | 21 | 21 passed | 1.217 | — |
| `test/administrators.integration.test.ts` | integration | product | 13 | 13 passed | 2.122 | — |
| `test/asset-links.integration.test.ts` | integration | product | 1 | 1 passed | 0.106 | — |
| `test/assistant-approval-line.integration.test.ts` | integration | product | 9 | 9 passed | 2.680 | — |
| `test/assistant-closed-proposals.integration.test.ts` | integration | product | 8 | 8 passed | 1.042 | — |
| `test/assistant-free-time-cards.integration.test.ts` | integration | product | 4 | 4 passed | 3.037 | — |
| `test/assistant-free-time-meals.integration.test.ts` | integration | product | 9 | 9 passed | 3.547 | — |
| `test/assistant-free-time-shuttle.integration.test.ts` | integration | product | 4 | 4 passed | 4.401 | — |
| `test/assistant-free-time.integration.test.ts` | integration | product | 9 | 9 passed | 2.370 | — |
| `test/assistant-global-events.integration.test.ts` | integration | product | 9 | 9 passed | 0.717 | — |
| `test/assistant-join-or-recruit.integration.test.ts` | integration | product | 21 | 21 passed | 1.143 | — |
| `test/assistant-library-booking.integration.test.ts` | integration | product | 8 | 8 passed | 0.506 | — |
| `test/assistant-library-cards.integration.test.ts` | integration | product | 5 | 5 passed | 0.669 | — |
| `test/assistant-library-chat.integration.test.ts` | integration | product | 5 | 5 passed | 0.650 | — |
| `test/assistant-library-companions.integration.test.ts` | integration | product | 5 | 5 passed | 0.952 | — |
| `test/assistant-library-labels.integration.test.ts` | integration | product | 4 | 4 passed | 0.795 | — |
| `test/assistant-library-off.integration.test.ts` | integration | product | 3 | 3 passed | 0.408 | — |
| `test/assistant-library-privacy.integration.test.ts` | integration | product | 1 | 1 passed | 0.812 | — |
| `test/assistant-library-spaces.integration.test.ts` | integration | product | 6 | 6 passed | 0.846 | — |
| `test/assistant-limits.integration.test.ts` | integration | product | 13 | 13 passed | 1.915 | — |
| `test/assistant-proposal-booking.integration.test.ts` | integration | product | 5 | 5 passed | 0.826 | — |
| `test/assistant-proposals.integration.test.ts` | integration | product | 23 | 23 passed | 0.987 | — |
| `test/assistant-recruiting-quests.integration.test.ts` | integration | product | 7 | 7 passed | 1.502 | — |
| `test/assistant-reply-text.integration.test.ts` | integration | product | 8 | 8 passed | 0.423 | — |
| `test/assistant-resolvers.integration.test.ts` | integration | product | 10 | 10 passed | 0.441 | — |
| `test/assistant-search-candidate-fields.integration.test.ts` | integration | product | 9 | 9 passed | 1.857 | — |
| `test/assistant-search-nearby.integration.test.ts` | integration | product | 16 | 16 passed | 2.117 | — |
| `test/assistant-search-ranking.integration.test.ts` | integration | product | 18 | 18 passed | 2.938 | — |
| `test/assistant-search-room.integration.test.ts` | integration | product | 16 | 16 passed | 5.800 | — |
| `test/assistant-search-window.integration.test.ts` | integration | product | 17 | 17 passed | 3.230 | — |
| `test/assistant-search-window.unit.test.ts` | unit | product | 13 | 13 passed | 0.010 | 0.006 |
| `test/assistant-tutorial.integration.test.ts` | integration | product | 4 | 4 passed | 0.709 | — |
| `test/assistant.integration.test.ts` | integration | product | 16 | 16 passed | 0.433 | — |
| `test/auth.integration.test.ts` | integration | product | 18 | 18 passed | 2.431 | — |
| `test/campus-boundary.integration.test.ts` | integration | product | 2 | 2 passed | 0.007 | — |
| `test/candidate-fit.unit.test.ts` | unit | product | 5 | 5 passed | 0.012 | 0.009 |
| `test/class-quest-refusals.integration.test.ts` | integration | product | 56 | 56 passed | 15.116 | — |
| `test/class-quests.integration.test.ts` | integration | product | 14 | 14 passed | 2.726 | — |
| `test/collection-statuses.integration.test.ts` | integration | product | 1 | 1 passed | 0.150 | — |
| `test/collection.integration.test.ts` | integration | product | 13 | 13 passed | 0.865 | — |
| `test/database.integration.test.ts` | integration | product | 2 | 2 passed | 0.485 | — |
| `test/demo-seed.integration.test.ts` | integration | product | 3 | 3 passed | 3.416 | — |
| `test/demo-walk.unit.test.ts` | unit | product | 4 | 4 passed | 0.423 | 0.126 |
| `test/ended-global-events.integration.test.ts` | integration | product | 8 | 8 passed | 0.922 | — |
| `test/eval-actions.unit.test.ts` | unit | tooling (AI evaluation) | 23 | 23 passed | 0.069 | 0.047 |
| `test/eval-approval-line.integration.test.ts` | integration | tooling (AI evaluation) | 2 | 2 passed | 2.772 | — |
| `test/eval-case-fields.integration.test.ts` | integration | tooling (AI evaluation) | 4 | 4 passed | 6.865 | — |
| `test/eval-cases.integration.test.ts` | integration | tooling (AI evaluation) | 28 | 28 passed | 10.821 | — |
| `test/eval-checks.unit.test.ts` | unit | tooling (AI evaluation) | 33 | 33 passed | 0.082 | 0.047 |
| `test/eval-collection-agreement.unit.test.ts` | unit | tooling (AI evaluation) | 7 | 7 passed | 0.008 | 0.005 |
| `test/eval-collection-run-options.unit.test.ts` | unit | tooling (AI evaluation) | 5 | 5 passed | 0.014 | 0.003 |
| `test/eval-collection-run-unpublished.unit.test.ts` | unit | tooling (AI evaluation) | 3 | 3 passed | 0.371 | 0.213 |
| `test/eval-collection-run.unit.test.ts` | unit | tooling (AI evaluation) | 11 | 11 passed | 0.477 | 0.253 |
| `test/eval-collection-score-a.unit.test.ts` | unit | tooling (AI evaluation) | 15 | 15 passed | 0.099 | 0.081 |
| `test/eval-collection-score-b-ai.unit.test.ts` | unit | tooling (AI evaluation) | 13 | 13 passed | 0.053 | 0.039 |
| `test/eval-collection-score-b.unit.test.ts` | unit | tooling (AI evaluation) | 15 | 15 passed | 0.114 | 0.073 |
| `test/eval-collection-set.unit.test.ts` | unit | tooling (AI evaluation) | 26 | 26 passed | 0.031 | 0.018 |
| `test/eval-cut-steps.integration.test.ts` | integration | tooling (AI evaluation) | 3 | 3 passed | 3.102 | — |
| `test/eval-free-time-checks.unit.test.ts` | unit | tooling (AI evaluation) | 6 | 6 passed | 0.037 | 0.013 |
| `test/eval-free-time-normalise.unit.test.ts` | unit | tooling (AI evaluation) | 11 | 11 passed | 0.013 | 0.007 |
| `test/eval-large-world-answers.unit.test.ts` | unit | tooling (AI evaluation) | 17 | 17 passed | 0.027 | 0.012 |
| `test/eval-large-world-report.unit.test.ts` | unit | tooling (AI evaluation) | 6 | 6 passed | 0.113 | 0.045 |
| `test/eval-large-world.integration.test.ts` | integration | tooling (AI evaluation) | 84 | 84 passed | 8.144 | — |
| `test/eval-large-world.unit.test.ts` | unit | tooling (AI evaluation) | 30 | 30 passed | 1.513 | 0.718 |
| `test/eval-library-normalise.unit.test.ts` | unit | tooling (AI evaluation) | 18 | 18 passed | 0.059 | 0.045 |
| `test/eval-library-refusals.unit.test.ts` | unit | tooling (AI evaluation) | 4 | 4 passed | 0.044 | 0.040 |
| `test/eval-normalise.unit.test.ts` | unit | tooling (AI evaluation) | 23 | 23 passed | 0.037 | 0.016 |
| `test/eval-observed.unit.test.ts` | unit | tooling (AI evaluation) | 15 | 15 passed | 0.024 | 0.008 |
| `test/eval-options.integration.test.ts` | integration | tooling (AI evaluation) | 33 | 33 passed | 1.066 | — |
| `test/eval-p4-cases.integration.test.ts` | integration | tooling (AI evaluation) | 14 | 14 passed | 22.846 | — |
| `test/eval-p4-histories.integration.test.ts` | integration | tooling (AI evaluation) | 4 | 4 passed | 0.185 | — |
| `test/eval-p4-holdout.integration.test.ts` | integration | tooling (AI evaluation) | 12 | 12 passed | 0.550 | — |
| `test/eval-p4-holdout.unit.test.ts` | unit | tooling (AI evaluation) | 13 | 13 passed | 2.150 | 0.959 |
| `test/eval-p4-report.unit.test.ts` | unit | tooling (AI evaluation) | 14 | 14 passed | 0.287 | 0.102 |
| `test/eval-p5-cases.integration.test.ts` | integration | tooling (AI evaluation) | 21 | 21 passed | 14.968 | — |
| `test/eval-p5-report.unit.test.ts` | unit | tooling (AI evaluation) | 9 | 9 passed | 0.080 | 0.033 |
| `test/eval-p6-suite.unit.test.ts` | unit | tooling (AI evaluation) | 21 | 21 passed | 0.067 | 0.025 |
| `test/eval-p6-world.integration.test.ts` | integration | tooling (AI evaluation) | 4 | 4 passed | 0.171 | — |
| `test/eval-request-fields.unit.test.ts` | unit | tooling (AI evaluation) | 5 | 5 passed | 0.007 | 0.004 |
| `test/eval-run-score.unit.test.ts` | unit | tooling (AI evaluation) | 11 | 11 passed | 0.032 | 0.021 |
| `test/eval-runner.integration.test.ts` | integration | tooling (AI evaluation) | 12 | 12 passed | 4.046 | — |
| `test/eval-scorecard.integration.test.ts` | integration | tooling (AI evaluation) | 11 | 11 passed | 0.076 | — |
| `test/eval-tool-errors.integration.test.ts` | integration | tooling (AI evaluation) | 1 | 1 passed | 1.020 | — |
| `test/facility-booking-file.unit.test.ts` | unit | product | 4 | 4 passed | 0.008 | 0.005 |
| `test/free-time-judgement.integration.test.ts` | integration | product | 34 | 34 passed | 7.630 | — |
| `test/friend-answers.integration.test.ts` | integration | product | 9 | 9 passed | 2.217 | — |
| `test/friend-concurrency.integration.test.ts` | integration | product | 4 | 4 passed | 1.955 | — |
| `test/friend-id.integration.test.ts` | integration | product | 9 | 9 passed | 2.909 | — |
| `test/friend-requests.integration.test.ts` | integration | product | 9 | 9 passed | 2.665 | — |
| `test/friend-sharing.integration.test.ts` | integration | product | 8 | 8 passed | 4.654 | — |
| `test/friend-signals.integration.test.ts` | integration | product | 7 | 7 passed | 2.934 | — |
| `test/friends.integration.test.ts` | integration | product | 8 | 8 passed | 2.510 | — |
| `test/geometry.unit.test.ts` | unit | product | 16 | 16 passed | 0.005 | 0.006 |
| `test/global-events.integration.test.ts` | integration | product | 65 | 65 passed | 6.687 | — |
| `test/health.integration.test.ts` | integration | product | 6 | 6 passed | 2.295 | — |
| `test/idempotency.integration.test.ts` | integration | product | 11 | 11 passed | 2.170 | — |
| `test/invite-link-refusals.integration.test.ts` | integration | product | 7 | 7 passed | 3.397 | — |
| `test/invite-links.integration.test.ts` | integration | product | 9 | 9 passed | 3.759 | — |
| `test/judgement-campus-and-times.integration.test.ts` | integration | product | 2 | 2 passed | 2.816 | — |
| `test/judgement-checks-time-reading.unit.test.ts` | unit | product | 13 | 13 passed | 0.071 | 0.038 |
| `test/judgement-checks.unit.test.ts` | unit | product | 44 | 44 passed | 0.122 | 0.033 |
| `test/judgement-draft-values.unit.test.ts` | unit | product | 3 | 3 passed | 0.005 | 0.003 |
| `test/judgement-failures.integration.test.ts` | integration | product | 11 | 11 passed | 3.925 | — |
| `test/judgement-period.integration.test.ts` | integration | product | 5 | 5 passed | 6.002 | — |
| `test/judgement-period.unit.test.ts` | unit | product | 25 | 25 passed | 0.500 | 0.029 |
| `test/judgement-placement.unit.test.ts` | unit | product | 13 | 13 passed | 0.008 | 0.006 |
| `test/judgement-post.unit.test.ts` | unit | product | 27 | 27 passed | 0.013 | 0.007 |
| `test/judgement-publication.integration.test.ts` | integration | product | 7 | 7 passed | 4.409 | — |
| `test/judgement-sessions.integration.test.ts` | integration | product | 8 | 8 passed | 2.698 | — |
| `test/judgement-settings.integration.test.ts` | integration | product | 9 | 9 passed | 3.928 | — |
| `test/judgement-time-reading.integration.test.ts` | integration | product | 11 | 11 passed | 4.642 | — |
| `test/judgement-time.unit.test.ts` | unit | product | 106 | 106 passed | 0.051 | 0.011 |
| `test/library-booking-rules.unit.test.ts` | unit | product | 35 | 35 passed | 0.016 | 0.020 |
| `test/library-card-key.unit.test.ts` | unit | product | 21 | 21 passed | 0.014 | 0.003 |
| `test/library-catalogue.unit.test.ts` | unit | product | 26 | 26 passed | 0.216 | 0.076 |
| `test/lobby.integration.test.ts` | integration | product | 4 | 4 passed | 1.438 | — |
| `test/master-switch.integration.test.ts` | integration | product | 4 | 4 passed | 1.481 | — |
| `test/matching-placements.integration.test.ts` | integration | product | 16 | 16 passed | 3.771 | — |
| `test/matching-quests.integration.test.ts` | integration | product | 13 | 13 passed | 4.687 | — |
| `test/matching-requests.integration.test.ts` | integration | product | 15 | 15 passed | 2.819 | — |
| `test/matching-standing.integration.test.ts` | integration | product | 6 | 6 passed | 1.379 | — |
| `test/matching-states.integration.test.ts` | integration | product | 10 | 10 passed | 0.212 | — |
| `test/matching-unanswered.integration.test.ts` | integration | product | 6 | 6 passed | 1.328 | — |
| `test/meal-open-rule.unit.test.ts` | unit | product | 4 | 4 passed | 0.005 | 0.004 |
| `test/menus.integration.test.ts` | integration | product | 18 | 18 passed | 0.474 | — |
| `test/named-place.unit.test.ts` | unit | product | 63 | 63 passed | 1.876 | 0.829 |
| `test/onboarding-guard.integration.test.ts` | integration | product | 13 | 13 passed | 1.727 | — |
| `test/onboarding.integration.test.ts` | integration | product | 14 | 14 passed | 0.944 | — |
| `test/own-quests.integration.test.ts` | integration | product | 14 | 14 passed | 2.192 | — |
| `test/parties.integration.test.ts` | integration | product | 20 | 20 passed | 5.391 | — |
| `test/party-concurrency.integration.test.ts` | integration | product | 6 | 6 passed | 3.592 | — |
| `test/party-end.integration.test.ts` | integration | product | 5 | 5 passed | 6.561 | — |
| `test/party-entry.integration.test.ts` | integration | product | 20 | 20 passed | 11.759 | — |
| `test/party-invitations.integration.test.ts` | integration | product | 16 | 16 passed | 6.696 | — |
| `test/party-join-request-answers.integration.test.ts` | integration | product | 12 | 12 passed | 6.383 | — |
| `test/party-join-requests.integration.test.ts` | integration | product | 11 | 11 passed | 4.602 | — |
| `test/party-leader.integration.test.ts` | integration | product | 15 | 15 passed | 9.318 | — |
| `test/party-leaving.integration.test.ts` | integration | product | 10 | 10 passed | 6.353 | — |
| `test/party-list.integration.test.ts` | integration | product | 8 | 8 passed | 5.320 | — |
| `test/party-sharing.integration.test.ts` | integration | product | 8 | 8 passed | 7.039 | — |
| `test/party-waiting-ends.integration.test.ts` | integration | product | 6 | 6 passed | 7.282 | — |
| `test/place-at-position.integration.test.ts` | integration | product | 10 | 10 passed | 0.180 | — |
| `test/place-lookup.integration.test.ts` | integration | product | 11 | 11 passed | 0.089 | — |
| `test/places.integration.test.ts` | integration | product | 8 | 8 passed | 0.482 | — |
| `test/position-session-end.integration.test.ts` | integration | product | 4 | 4 passed | 3.875 | — |
| `test/position-signals.integration.test.ts` | integration | product | 10 | 10 passed | 3.977 | — |
| `test/positions.integration.test.ts` | integration | product | 14 | 14 passed | 6.815 | — |
| `test/post-sources.unit.test.ts` | unit | product | 7 | 7 passed | 0.005 | 0.001 |
| `test/profile-privacy.integration.test.ts` | integration | product | 4 | 4 passed | 1.998 | — |
| `test/profile-validation.integration.test.ts` | integration | product | 34 | 34 passed | 5.851 | — |
| `test/profile.integration.test.ts` | integration | product | 16 | 16 passed | 2.802 | — |
| `test/publication-step.integration.test.ts` | integration | product | 16 | 16 passed | 4.611 | — |
| `test/published-global-events.integration.test.ts` | integration | product | 7 | 7 passed | 0.553 | — |
| `test/quest-boards.integration.test.ts` | integration | product | 28 | 28 passed | 4.445 | — |
| `test/quest-drop.integration.test.ts` | integration | product | 7 | 7 passed | 2.131 | — |
| `test/quest-end.integration.test.ts` | integration | product | 6 | 6 passed | 4.829 | — |
| `test/quest-entry-by-answer.integration.test.ts` | integration | product | 10 | 10 passed | 5.579 | — |
| `test/quest-invitation-cancels.integration.test.ts` | integration | product | 9 | 9 passed | 7.700 | — |
| `test/quest-invitations.integration.test.ts` | integration | product | 14 | 14 passed | 8.147 | — |
| `test/quest-join-concurrency.integration.test.ts` | integration | product | 3 | 3 passed | 2.175 | — |
| `test/quest-join-requests.integration.test.ts` | integration | product | 19 | 19 passed | 4.857 | — |
| `test/quest-joining.integration.test.ts` | integration | product | 11 | 11 passed | 3.258 | — |
| `test/quest-leader.integration.test.ts` | integration | product | 9 | 9 passed | 3.642 | — |
| `test/quest-progress.integration.test.ts` | integration | product | 13 | 13 passed | 2.864 | — |
| `test/quest-settings.integration.test.ts` | integration | product | 12 | 12 passed | 4.425 | — |
| `test/quest-waiting-requests.integration.test.ts` | integration | product | 4 | 4 passed | 3.042 | — |
| `test/quests.integration.test.ts` | integration | product | 14 | 14 passed | 3.113 | — |
| `test/recruiting-quests.integration.test.ts` | integration | product | 6 | 6 passed | 3.091 | — |
| `test/redis-idempotency-store.integration.test.ts` | integration | product | 19 | 19 passed | 11.210 | — |
| `test/redis-module.integration.test.ts` | integration | product | 1 | 1 passed | 0.600 | — |
| `test/refresh.integration.test.ts` | integration | product | 13 | 13 passed | 3.347 | — |
| `test/restaurant-places.integration.test.ts` | integration | product | 2 | 2 passed | 0.234 | — |
| `test/room-request-declines.integration.test.ts` | integration | product | 8 | 8 passed | 13.713 | — |
| `test/room-request-privacy.integration.test.ts` | integration | product | 4 | 4 passed | 9.017 | — |
| `test/room-requests.integration.test.ts` | integration | product | 14 | 14 passed | 13.303 | — |
| `test/route-case.integration.test.ts` | integration | product | 1 | 1 passed | 0.183 | — |
| `test/same-event-choice.integration.test.ts` | integration | product | 16 | 16 passed | 12.848 | — |
| `test/same-event-choice.unit.test.ts` | unit | product | 22 | 22 passed | 0.170 | 0.062 |
| `test/same-event-detach.integration.test.ts` | integration | product | 10 | 10 passed | 5.174 | — |
| `test/same-event-judged.integration.test.ts` | integration | product | 10 | 10 passed | 4.890 | — |
| `test/same-event-links.integration.test.ts` | integration | product | 18 | 18 passed | 4.892 | — |
| `test/same-event-queue.integration.test.ts` | integration | product | 12 | 12 passed | 11.180 | — |
| `test/same-event-races.integration.test.ts` | integration | product | 8 | 8 passed | 7.198 | — |
| `test/same-event-titles.integration.test.ts` | integration | product | 16 | 16 passed | 6.578 | — |
| `test/same-event-unplaced.integration.test.ts` | integration | product | 12 | 12 passed | 6.311 | — |
| `test/same-event.unit.test.ts` | unit | product | 30 | 30 passed | 0.012 | 0.008 |
| `test/seed-outlines.integration.test.ts` | integration | product | 12 | 12 passed | 5.851 | — |
| `test/seed-place-outlines.integration.test.ts` | integration | product | 12 | 12 passed | 12.572 | — |
| `test/seed.integration.test.ts` | integration | product | 5 | 5 passed | 10.669 | — |
| `test/session-verdict.unit.test.ts` | unit | product | 16 | 16 passed | 0.012 | 0.002 |
| `test/session.integration.test.ts` | integration | product | 11 | 11 passed | 2.226 | — |
| `test/settings.integration.test.ts` | integration | product | 1 | 1 passed | 1.333 | — |
| `test/settings.unit.test.ts` | unit | product | 73 | 73 passed | 0.148 | 0.039 |
| `test/shuttle-departures.unit.test.ts` | unit | product | 21 | 21 passed | 0.067 | 0.018 |
| `test/shuttle-fault-free-day.unit.test.ts` | unit | product | 4 | 4 passed | 0.045 | 0.014 |
| `test/shuttle-score.unit.test.ts` | unit | product | 9 | 9 passed | 0.045 | 0.054 |
| `test/shuttle-seed.integration.test.ts` | integration | product | 9 | 9 passed | 15.449 | — |
| `test/shuttle-sets-and-moves.unit.test.ts` | unit | product | 22 | 22 passed | 0.012 | 0.011 |
| `test/shuttle.integration.test.ts` | integration | product | 26 | 26 passed | 0.904 | — |
| `test/sign-out.integration.test.ts` | integration | product | 6 | 6 passed | 2.077 | — |
| `test/signals.integration.test.ts` | integration | product | 3 | 3 passed | 0.208 | — |
| `test/source-posts-migration.integration.test.ts` | integration | product | 28 | 28 passed | 0.572 | — |
| `test/source-posts.integration.test.ts` | integration | product | 13 | 13 passed | 2.616 | — |
| `test/startup.integration.test.ts` | integration | product | 3 | 3 passed | 11.615 | — |
| `test/stored-event-posts.integration.test.ts` | integration | product | 4 | 4 passed | 0.435 | — |
| `test/student-number.unit.test.ts` | unit | product | 24 | 24 passed | 0.008 | 0.008 |
| `test/study-spaces-file.unit.test.ts` | unit | product | 12 | 12 passed | 0.099 | 0.069 |
| `test/study-spaces.integration.test.ts` | integration | product | 9 | 9 passed | 1.603 | — |
| `test/sub-quests.integration.test.ts` | integration | product | 24 | 24 passed | 5.005 | — |
| `test/times-consistent.unit.test.ts` | unit | product | 26 | 26 passed | 0.117 | 0.022 |
| `test/timetable-classes.integration.test.ts` | integration | product | 18 | 18 passed | 2.804 | — |
| `test/timetable-limit.integration.test.ts` | integration | product | 3 | 3 passed | 1.522 | — |
| `test/timetable-overlaps.integration.test.ts` | integration | product | 6 | 6 passed | 1.973 | — |
| `test/timetable.integration.test.ts` | integration | product | 12 | 12 passed | 1.692 | — |
| `test/tutorial-content.integration.test.ts` | integration | product | 8 | 8 passed | 2.680 | — |
| `test/tutorial-content.unit.test.ts` | unit | product | 17 | 17 passed | 0.189 | 0.089 |
| `test/tutorial-eligibility.integration.test.ts` | integration | product | 17 | 17 passed | 2.753 | — |
| `test/tutorial-progress.integration.test.ts` | integration | product | 29 | 29 passed | 7.587 | — |
| `test/tutorial-state.unit.test.ts` | unit | product | 25 | 25 passed | 0.044 | 0.032 |
| `test/visibility.integration.test.ts` | integration | product | 201 | 201 passed | 149.655 | — |
| `test/walking-fit.unit.test.ts` | unit | product | 4 | 4 passed | 0.004 | 0.001 |
| `test/walking-graph.unit.test.ts` | unit | product | 27 | 27 passed | 0.015 | 0.011 |
| `test/walking-route.integration.test.ts` | integration | product | 23 | 23 passed | 0.263 | — |
| `test/walking-score.unit.test.ts` | unit | product | 12 | 12 passed | 0.011 | 0.008 |
| `test/walking-table.unit.test.ts` | unit | product | 1 | 1 passed | 0.223 | 0.050 |

### 5.2 match-server

`pnpm test:cov`: 99 tests in 14 files.

| File | Level | Tests | Result | Time (s) | Unit-only (s) |
|---|---|---:|---|---:|---:|
| `test/database.integration.test.ts` | integration | 1 | 1 passed | 0.156 | — |
| `test/grouping.unit.test.ts` | unit | 6 | 6 passed | 0.004 | 0.002 |
| `test/health.integration.test.ts` | integration | 4 | 4 passed | 0.099 | — |
| `test/main-server-token.integration.test.ts` | integration | 5 | 5 passed | 0.137 | — |
| `test/match-quests.integration.test.ts` | integration | 6 | 6 passed | 1.029 | — |
| `test/matching-requests.integration.test.ts` | integration | 11 | 11 passed | 0.385 | — |
| `test/matching-withdrawal.integration.test.ts` | integration | 10 | 10 passed | 0.381 | — |
| `test/placements.integration.test.ts` | integration | 13 | 13 passed | 1.499 | — |
| `test/placements.unit.test.ts` | unit | 10 | 10 passed | 0.012 | 0.003 |
| `test/rounds.integration.test.ts` | integration | 7 | 7 passed | 2.142 | — |
| `test/rounds.unit.test.ts` | unit | 6 | 6 passed | 0.010 | 0.002 |
| `test/settings.integration.test.ts` | integration | 1 | 1 passed | 0.162 | — |
| `test/settings.unit.test.ts` | unit | 17 | 17 passed | 0.014 | 0.005 |
| `test/startup.integration.test.ts` | integration | 2 | 2 passed | 5.757 | — |

### 5.3 socket-server

`pnpm test:cov`: 56 tests in 8 files.

| File | Level | Tests | Result | Time (s) | Unit-only (s) |
|---|---|---:|---|---:|---:|
| `test/access-token.unit.test.ts` | unit | 12 | 12 passed | 0.033 | 0.009 |
| `test/health.integration.test.ts` | integration | 4 | 4 passed | 0.058 | — |
| `test/settings.integration.test.ts` | integration | 1 | 1 passed | 0.286 | — |
| `test/settings.unit.test.ts` | unit | 20 | 20 passed | 0.021 | 0.006 |
| `test/shuttle.integration.test.ts` | integration | 1 | 1 passed | 0.037 | — |
| `test/signals.integration.test.ts` | integration | 6 | 6 passed | 0.251 | — |
| `test/startup.integration.test.ts` | integration | 1 | 1 passed | 0.494 | — |
| `test/users.integration.test.ts` | integration | 11 | 11 passed | 1.465 | — |

### 5.4 worker-server

`pnpm test:cov`: 197 tests in 17 files.

| File | Level | Tests | Result | Time (s) | Unit-only (s) |
|---|---|---:|---|---:|---:|
| `test/demo-menus.unit.test.ts` | unit | 2 | 2 passed | 4.853 | 1.708 |
| `test/event-collector.integration.test.ts` | integration | 17 | 17 passed | 8.337 | — |
| `test/event-list-page-parser.unit.test.ts` | unit | 6 | 6 passed | 0.466 | 0.310 |
| `test/event-page-parser.unit.test.ts` | unit | 49 | 49 passed | 4.108 | 1.870 |
| `test/extra-snu-collection-problems.integration.test.ts` | integration | 10 | 10 passed | 3.722 | — |
| `test/extra-snu-collector.integration.test.ts` | integration | 12 | 12 passed | 4.561 | — |
| `test/extra-snu-list-page-parser.unit.test.ts` | unit | 4 | 4 passed | 0.343 | 0.229 |
| `test/extra-snu-page-parser.unit.test.ts` | unit | 18 | 18 passed | 1.293 | 0.792 |
| `test/health.integration.test.ts` | integration | 4 | 4 passed | 0.086 | — |
| `test/menu-collector.integration.test.ts` | integration | 14 | 14 passed | 10.631 | — |
| `test/menu-page-parser.unit.test.ts` | unit | 15 | 15 passed | 3.495 | 1.681 |
| `test/settings.integration.test.ts` | integration | 1 | 1 passed | 0.382 | — |
| `test/settings.unit.test.ts` | unit | 15 | 15 passed | 0.010 | 0.008 |
| `test/shuttle-collector.integration.test.ts` | integration | 12 | 12 passed | 1.332 | — |
| `test/shuttle-route-page-parser.unit.test.ts` | unit | 5 | 5 passed | 0.090 | 0.107 |
| `test/shuttle-vehicle-positions-parser.unit.test.ts` | unit | 6 | 6 passed | 0.006 | 0.008 |
| `test/veterinary-menu-page-parser.unit.test.ts` | unit | 7 | 7 passed | 0.785 | 0.582 |

### 5.5 admin

`pnpm test:cov`: 190 tests in 20 files.

| File | Level | Tests | Result | Time (s) | Unit-only (s) |
|---|---|---:|---|---:|---:|
| `__tests__/administrators.integration.test.tsx` | integration | 8 | 8 passed | 1.240 | — |
| `__tests__/collection.integration.test.tsx` | integration | 4 | 4 passed | 0.554 | — |
| `__tests__/event-changes.integration.test.tsx` | integration | 6 | 6 passed | 0.911 | — |
| `__tests__/event-form.integration.test.tsx` | integration | 11 | 11 passed | 1.048 | — |
| `__tests__/event-map.integration.test.tsx` | integration | 4 | 4 passed | 0.771 | — |
| `__tests__/event-page.integration.test.tsx` | integration | 5 | 5 passed | 0.450 | — |
| `__tests__/event-refusals.integration.test.tsx` | integration | 4 | 4 passed | 0.833 | — |
| `__tests__/events.integration.test.tsx` | integration | 12 | 12 passed | 0.996 | — |
| `__tests__/health-answer.unit.test.ts` | unit | 7 | 7 passed | 0.051 | 0.024 |
| `__tests__/judgement-panel.integration.test.tsx` | integration | 19 | 19 passed | 1.506 | — |
| `__tests__/main-server.unit.test.ts` | unit | 21 | 21 passed | 0.067 | 0.038 |
| `__tests__/new-event.integration.test.tsx` | integration | 3 | 3 passed | 1.020 | — |
| `__tests__/places.integration.test.tsx` | integration | 8 | 8 passed | 0.727 | — |
| `__tests__/same-event-queue.integration.test.tsx` | integration | 10 | 10 passed | 0.993 | — |
| `__tests__/session.integration.test.tsx` | integration | 4 | 4 passed | 0.312 | — |
| `__tests__/sign-in.integration.test.tsx` | integration | 8 | 8 passed | 0.701 | — |
| `__tests__/site-path.unit.test.ts` | unit | 38 | 38 passed | 0.007 | 0.005 |
| `__tests__/site/health.integration.test.ts` | integration | 2 | 2 passed | 0.059 | — |
| `__tests__/site/session.integration.test.ts` | integration | 4 | 4 passed | 0.153 | — |
| `__tests__/users.integration.test.tsx` | integration | 12 | 12 passed | 1.353 | — |

### 5.6 mobile

`pnpm test:cov`: 2352 tests in 204 files.

| File | Level | Tests | Result | Time (s) | Unit-only (s) |
|---|---|---:|---|---:|---:|
| `__tests__/android-stack.integration.test.tsx` | integration | 3 | 3 passed | 18.926 | — |
| `__tests__/api/answers-parties-and-places.unit.test.ts` | unit | 157 | 157 passed | 0.428 | 0.381 |
| `__tests__/api/answers-quests.unit.test.ts` | unit | 118 | 118 passed | 0.112 | 0.229 |
| `__tests__/api/answers-users.unit.test.ts` | unit | 137 | 137 passed | 0.485 | 0.312 |
| `__tests__/api/client.integration.test.ts` | integration | 13 | 13 passed | 0.454 | — |
| `__tests__/api/errors.unit.test.ts` | unit | 2 | 2 passed | 0.121 | 0.136 |
| `__tests__/api/http-renewal.unit.test.ts` | unit | 8 | 8 passed | 0.410 | 0.234 |
| `__tests__/api/mock-me.integration.test.ts` | integration | 6 | 6 passed | 0.174 | — |
| `__tests__/api/quest-parts.integration.test.ts` | integration | 12 | 12 passed | 0.700 | — |
| `__tests__/api/room-parts.integration.test.ts` | integration | 6 | 6 passed | 0.268 | — |
| `__tests__/api/server-features.integration.test.ts` | integration | 11 | 11 passed | 1.303 | — |
| `__tests__/api/server-friends.integration.test.ts` | integration | 19 | 19 passed | 0.357 | — |
| `__tests__/api/server-me.integration.test.ts` | integration | 13 | 13 passed | 0.490 | — |
| `__tests__/api/server-session.integration.test.ts` | integration | 13 | 13 passed | 0.391 | — |
| `__tests__/api/server-tutorial.integration.test.ts` | integration | 19 | 19 passed | 0.424 | — |
| `__tests__/api/sign-in.integration.test.ts` | integration | 15 | 15 passed | 0.339 | — |
| `__tests__/app-version.unit.test.ts` | unit | 30 | 30 passed | 0.106 | 0.164 |
| `__tests__/auth/google-sign-in.integration.test.ts` | integration | 23 | 23 passed | 0.401 | — |
| `__tests__/auth/google.unit.test.ts` | unit | 10 | 10 passed | 0.202 | 0.168 |
| `__tests__/auth/id-token.unit.test.ts` | unit | 18 | 18 passed | 0.097 | 0.152 |
| `__tests__/auth/server-sign-in.integration.test.ts` | integration | 13 | 13 passed | 0.407 | — |
| `__tests__/background-sharing.integration.test.ts` | integration | 16 | 16 passed | 0.590 | — |
| `__tests__/catalogue.integration.test.tsx` | integration | 3 | 3 passed | 2.619 | — |
| `__tests__/chat-closed-proposal.integration.test.tsx` | integration | 8 | 8 passed | 61.423 | — |
| `__tests__/chat-event-cards.integration.test.tsx` | integration | 5 | 5 passed | 43.994 | — |
| `__tests__/chat-library-book.integration.test.tsx` | integration | 13 | 13 passed | 120.245 | — |
| `__tests__/chat-library-bookings.integration.test.tsx` | integration | 9 | 9 passed | 58.909 | — |
| `__tests__/chat-library-finished.integration.test.tsx` | integration | 6 | 6 passed | 46.072 | — |
| `__tests__/chat-library-room-reports.integration.test.tsx` | integration | 2 | 2 passed | 14.238 | — |
| `__tests__/chat-library-room-requests.integration.test.tsx` | integration | 5 | 5 passed | 44.438 | — |
| `__tests__/chat-library-rooms-seats.integration.test.tsx` | integration | 9 | 9 passed | 94.323 | — |
| `__tests__/chat-library-seat-numbers.integration.test.tsx` | integration | 4 | 4 passed | 22.218 | — |
| `__tests__/chat-map-buttons.integration.test.tsx` | integration | 5 | 5 passed | 36.129 | — |
| `__tests__/chat-markdown.integration.test.tsx` | integration | 3 | 3 passed | 26.990 | — |
| `__tests__/chat-markdown.unit.test.ts` | unit | 10 | 10 passed | 0.454 | 0.635 |
| `__tests__/chat-proposal-card.integration.test.tsx` | integration | 9 | 9 passed | 70.662 | — |
| `__tests__/chat-proposal-edit.integration.test.tsx` | integration | 6 | 6 passed | 93.606 | — |
| `__tests__/chat-quest-cards.integration.test.tsx` | integration | 6 | 6 passed | 87.792 | — |
| `__tests__/chat-restaurant-card.integration.test.tsx` | integration | 7 | 7 passed | 53.250 | — |
| `__tests__/chat-travel-box.integration.test.tsx` | integration | 10 | 10 passed | 64.386 | — |
| `__tests__/consent.integration.test.tsx` | integration | 15 | 15 passed | 7.944 | — |
| `__tests__/department-colleges.unit.test.ts` | unit | 3 | 3 passed | 0.119 | 0.139 |
| `__tests__/design-system/app-bar.unit.test.tsx` | unit | 4 | 4 passed | 0.578 | 0.480 |
| `__tests__/design-system/avatar.unit.test.tsx` | unit | 3 | 3 passed | 0.395 | 0.237 |
| `__tests__/design-system/badge.unit.test.tsx` | unit | 1 | 1 passed | 0.193 | 0.165 |
| `__tests__/design-system/bottom-nav.unit.test.tsx` | unit | 6 | 6 passed | 0.663 | 0.613 |
| `__tests__/design-system/bottom-sheet.unit.test.tsx` | unit | 5 | 5 passed | 0.639 | 0.669 |
| `__tests__/design-system/button.unit.test.tsx` | unit | 2 | 2 passed | 3.531 | 0.464 |
| `__tests__/design-system/chat-input.unit.test.tsx` | unit | 4 | 4 passed | 0.702 | 0.621 |
| `__tests__/design-system/chip-row.unit.test.tsx` | unit | 3 | 3 passed | 0.482 | 0.522 |
| `__tests__/design-system/chip.unit.test.tsx` | unit | 4 | 4 passed | 0.893 | 0.719 |
| `__tests__/design-system/dialog.unit.test.tsx` | unit | 7 | 7 passed | 1.004 | 1.680 |
| `__tests__/design-system/event-card.unit.test.tsx` | unit | 2 | 2 passed | 0.254 | 0.232 |
| `__tests__/design-system/full-screen-panel.unit.test.tsx` | unit | 3 | 3 passed | 1.180 | 0.468 |
| `__tests__/design-system/icon.unit.test.tsx` | unit | 2 | 2 passed | 0.372 | 0.275 |
| `__tests__/design-system/list-row.unit.test.tsx` | unit | 3 | 3 passed | 0.667 | 0.338 |
| `__tests__/design-system/map-person.unit.test.tsx` | unit | 6 | 6 passed | 0.747 | 0.313 |
| `__tests__/design-system/map-pin.unit.test.tsx` | unit | 5 | 5 passed | 0.359 | 0.252 |
| `__tests__/design-system/search-field.unit.test.tsx` | unit | 2 | 2 passed | 0.714 | 0.372 |
| `__tests__/design-system/segmented-tabs.unit.test.tsx` | unit | 3 | 3 passed | 0.491 | 0.300 |
| `__tests__/design-system/side-panel.unit.test.tsx` | unit | 3 | 3 passed | 0.930 | 0.425 |
| `__tests__/design-system/states.unit.test.tsx` | unit | 3 | 3 passed | 0.380 | 0.671 |
| `__tests__/design-system/switch.unit.test.tsx` | unit | 2 | 2 passed | 0.187 | 0.190 |
| `__tests__/design-system/text-field.unit.test.tsx` | unit | 3 | 3 passed | 0.329 | 0.230 |
| `__tests__/design-system/toast.unit.test.tsx` | unit | 9 | 9 passed | 0.401 | 1.908 |
| `__tests__/dining-layer.integration.test.tsx` | integration | 10 | 10 passed | 67.654 | — |
| `__tests__/events-matching.integration.test.tsx` | integration | 14 | 14 passed | 128.549 | — |
| `__tests__/events-party-form.integration.test.tsx` | integration | 9 | 9 passed | 99.888 | — |
| `__tests__/events-recruiting.integration.test.tsx` | integration | 13 | 13 passed | 111.858 | — |
| `__tests__/events-tab.integration.test.tsx` | integration | 12 | 12 passed | 126.959 | — |
| `__tests__/features/dining-adapter.unit.test.ts` | unit | 19 | 19 passed | 1.303 | 8.612 |
| `__tests__/features/events-adapter.unit.test.ts` | unit | 39 | 39 passed | 0.093 | 2.857 |
| `__tests__/features/footprints-adapter.unit.test.ts` | unit | 10 | 10 passed | 0.066 | 0.100 |
| `__tests__/features/friends-adapter.unit.test.ts` | unit | 16 | 16 passed | 0.876 | 0.698 |
| `__tests__/features/kwanjeong-check.unit.test.ts` | unit | 21 | 21 passed | 0.108 | 0.209 |
| `__tests__/features/main-controls-data.integration.test.tsx` | integration | 6 | 6 passed | 0.404 | — |
| `__tests__/features/map-adapter-people.unit.test.ts` | unit | 10 | 10 passed | 2.093 | 1.218 |
| `__tests__/features/map-adapter-places.unit.test.ts` | unit | 10 | 10 passed | 0.673 | 3.157 |
| `__tests__/features/next-quest.unit.test.ts` | unit | 3 | 3 passed | 0.081 | 0.115 |
| `__tests__/features/notifications-adapter.unit.test.ts` | unit | 13 | 13 passed | 0.099 | 0.204 |
| `__tests__/features/parties-adapter.unit.test.ts` | unit | 8 | 8 passed | 0.070 | 0.103 |
| `__tests__/features/party-finding.unit.test.ts` | unit | 6 | 6 passed | 0.211 | 0.244 |
| `__tests__/features/place-groups.unit.test.ts` | unit | 7 | 7 passed | 0.195 | 0.320 |
| `__tests__/features/quest-rows.unit.test.ts` | unit | 8 | 8 passed | 0.155 | 0.200 |
| `__tests__/features/room-adapter.unit.test.ts` | unit | 34 | 34 passed | 0.116 | 2.573 |
| `__tests__/features/screen-data-failure.integration.test.tsx` | integration | 9 | 9 passed | 1.604 | — |
| `__tests__/features/screen-data.integration.test.tsx` | integration | 10 | 10 passed | 2.393 | — |
| `__tests__/features/short-name.unit.test.ts` | unit | 4 | 4 passed | 0.070 | 0.114 |
| `__tests__/features/shuttle-adapter.unit.test.ts` | unit | 23 | 23 passed | 0.887 | 9.397 |
| `__tests__/features/tutorial-rules.unit.test.ts` | unit | 30 | 30 passed | 0.124 | 0.243 |
| `__tests__/features/walking-route.integration.test.tsx` | integration | 7 | 7 passed | 0.363 | — |
| `__tests__/friend-panel.integration.test.tsx` | integration | 8 | 8 passed | 38.523 | — |
| `__tests__/friend-requests.integration.test.tsx` | integration | 5 | 5 passed | 25.651 | — |
| `__tests__/friends-add.integration.test.tsx` | integration | 12 | 12 passed | 57.811 | — |
| `__tests__/friends-list.integration.test.tsx` | integration | 8 | 8 passed | 45.652 | — |
| `__tests__/friends-server.integration.test.tsx` | integration | 19 | 19 passed | 136.752 | — |
| `__tests__/hooks/use-reveal-focused.unit.test.tsx` | unit | 5 | 5 passed | 0.272 | 0.426 |
| `__tests__/layers.integration.test.tsx` | integration | 13 | 13 passed | 66.076 | — |
| `__tests__/library-call-script.unit.test.ts` | unit | 14 | 14 passed | 0.654 | 0.445 |
| `__tests__/library-cards.unit.test.ts` | unit | 15 | 15 passed | 0.122 | 3.465 |
| `__tests__/library-client.integration.test.ts` | integration | 17 | 17 passed | 0.397 | — |
| `__tests__/library-hidden-transport.unit.test.ts` | unit | 18 | 18 passed | 0.235 | 0.516 |
| `__tests__/library-login-check.unit.test.ts` | unit | 4 | 4 passed | 0.094 | 0.178 |
| `__tests__/library-session.integration.test.tsx` | integration | 7 | 7 passed | 0.832 | — |
| `__tests__/library-sign-out.integration.test.tsx` | integration | 9 | 9 passed | 0.567 | — |
| `__tests__/live.integration.test.tsx` | integration | 13 | 13 passed | 56.276 | — |
| `__tests__/loading.integration.test.tsx` | integration | 9 | 9 passed | 8.160 | — |
| `__tests__/main-card.integration.test.tsx` | integration | 16 | 16 passed | 82.887 | — |
| `__tests__/main-chat-scroll.integration.test.tsx` | integration | 3 | 3 passed | 18.342 | — |
| `__tests__/main-chat.integration.test.tsx` | integration | 18 | 18 passed | 228.382 | — |
| `__tests__/main-controls.integration.test.tsx` | integration | 18 | 18 passed | 80.245 | — |
| `__tests__/main-event-point.integration.test.tsx` | integration | 4 | 4 passed | 21.486 | — |
| `__tests__/main-lists.integration.test.tsx` | integration | 18 | 18 passed | 114.608 | — |
| `__tests__/main-location.integration.test.tsx` | integration | 10 | 10 passed | 87.037 | — |
| `__tests__/main-looks.integration.test.tsx` | integration | 1 | 1 passed | 2.519 | — |
| `__tests__/main-map-moves.unit.test.tsx` | unit | 7 | 7 passed | 0.774 | 0.638 |
| `__tests__/main-markers.integration.test.tsx` | integration | 10 | 10 passed | 39.601 | — |
| `__tests__/main-place-group.integration.test.tsx` | integration | 5 | 5 passed | 49.064 | — |
| `__tests__/main-position.integration.test.tsx` | integration | 9 | 9 passed | 66.076 | — |
| `__tests__/main-room-consent.integration.test.tsx` | integration | 3 | 3 passed | 19.463 | — |
| `__tests__/main-room.integration.test.tsx` | integration | 16 | 16 passed | 59.973 | — |
| `__tests__/main-route.integration.test.tsx` | integration | 14 | 14 passed | 104.935 | — |
| `__tests__/main-selection.unit.test.tsx` | unit | 2 | 2 passed | 0.271 | 0.245 |
| `__tests__/main-walk.integration.test.tsx` | integration | 5 | 5 passed | 15.132 | — |
| `__tests__/main.integration.test.tsx` | integration | 10 | 10 passed | 28.045 | — |
| `__tests__/map-ageing.integration.test.tsx` | integration | 3 | 3 passed | 16.928 | — |
| `__tests__/map-camera-area.integration.test.tsx` | integration | 4 | 4 passed | 3.083 | — |
| `__tests__/map-camera.unit.test.tsx` | unit | 12 | 12 passed | 1.872 | 18.652 |
| `__tests__/map-check.integration.test.tsx` | integration | 6 | 6 passed | 2.614 | — |
| `__tests__/map-glide.unit.test.tsx` | unit | 5 | 5 passed | 0.935 | 1.504 |
| `__tests__/map-native-view.unit.test.tsx` | unit | 10 | 10 passed | 1.552 | 18.347 |
| `__tests__/map-native.unit.test.tsx` | unit | 2 | 2 passed | 0.647 | 0.910 |
| `__tests__/map-sources.integration.test.tsx` | integration | 5 | 5 passed | 22.529 | — |
| `__tests__/map-tap.unit.test.ts` | unit | 10 | 10 passed | 0.355 | 0.353 |
| `__tests__/map.unit.test.tsx` | unit | 13 | 13 passed | 2.837 | 15.299 |
| `__tests__/marker-images.unit.test.tsx` | unit | 4 | 4 passed | 0.859 | 1.462 |
| `__tests__/marker-looks.unit.test.ts` | unit | 3 | 3 passed | 0.867 | 0.281 |
| `__tests__/master-switch.integration.test.tsx` | integration | 7 | 7 passed | 37.691 | — |
| `__tests__/me-version-line.unit.test.ts` | unit | 5 | 5 passed | 0.126 | 0.152 |
| `__tests__/me-versions.integration.test.tsx` | integration | 11 | 11 passed | 102.237 | — |
| `__tests__/me.integration.test.tsx` | integration | 20 | 20 passed | 198.200 | — |
| `__tests__/menu-lift.unit.test.ts` | unit | 4 | 4 passed | 1.100 | 0.376 |
| `__tests__/menus-screen.integration.test.tsx` | integration | 17 | 17 passed | 90.557 | — |
| `__tests__/native-ocr.unit.test.ts` | unit | 3 | 3 passed | 0.091 | 0.124 |
| `__tests__/notifications.integration.test.tsx` | integration | 11 | 11 passed | 89.519 | — |
| `__tests__/onboarding-fields.integration.test.tsx` | integration | 10 | 10 passed | 26.658 | — |
| `__tests__/onboarding-interests.integration.test.tsx` | integration | 9 | 9 passed | 14.854 | — |
| `__tests__/onboarding-rules.integration.test.tsx` | integration | 9 | 9 passed | 1.703 | — |
| `__tests__/onboarding.integration.test.tsx` | integration | 13 | 13 passed | 9.379 | — |
| `__tests__/party-boards.integration.test.tsx` | integration | 11 | 11 passed | 79.278 | — |
| `__tests__/party-find-mock.integration.test.tsx` | integration | 15 | 15 passed | 191.101 | — |
| `__tests__/party-find.integration.test.tsx` | integration | 19 | 19 passed | 180.230 | — |
| `__tests__/party-form-edit.integration.test.tsx` | integration | 8 | 8 passed | 61.816 | — |
| `__tests__/party-form-parts.integration.test.tsx` | integration | 8 | 8 passed | 55.638 | — |
| `__tests__/party-form.integration.test.tsx` | integration | 14 | 14 passed | 161.256 | — |
| `__tests__/party-invites.integration.test.tsx` | integration | 8 | 8 passed | 41.840 | — |
| `__tests__/party-mine-activation.integration.test.tsx` | integration | 4 | 4 passed | 24.893 | — |
| `__tests__/party-mine-mock.integration.test.tsx` | integration | 2 | 2 passed | 11.445 | — |
| `__tests__/party-mine.integration.test.tsx` | integration | 14 | 14 passed | 147.234 | — |
| `__tests__/position-sending.integration.test.tsx` | integration | 11 | 11 passed | 82.732 | — |
| `__tests__/private-party.integration.test.tsx` | integration | 6 | 6 passed | 35.672 | — |
| `__tests__/profile-edit-library.integration.test.tsx` | integration | 7 | 7 passed | 48.091 | — |
| `__tests__/profile-edit.integration.test.tsx` | integration | 4 | 4 passed | 23.916 | — |
| `__tests__/quest-groups.integration.test.tsx` | integration | 1 | 1 passed | 5.688 | — |
| `__tests__/quests-screen.integration.test.tsx` | integration | 9 | 9 passed | 52.250 | — |
| `__tests__/room-activation.integration.test.tsx` | integration | 11 | 11 passed | 78.442 | — |
| `__tests__/room-done.integration.test.tsx` | integration | 2 | 2 passed | 15.263 | — |
| `__tests__/room-joining.integration.test.tsx` | integration | 11 | 11 passed | 105.749 | — |
| `__tests__/room-keyboard.integration.test.tsx` | integration | 1 | 1 passed | 7.156 | — |
| `__tests__/room-people.integration.test.tsx` | integration | 17 | 17 passed | 221.439 | — |
| `__tests__/room-plan.integration.test.tsx` | integration | 13 | 13 passed | 127.157 | — |
| `__tests__/room-typed-place.integration.test.tsx` | integration | 12 | 12 passed | 98.145 | — |
| `__tests__/room-walking.integration.test.tsx` | integration | 9 | 9 passed | 70.048 | — |
| `__tests__/room-wireframe.integration.test.tsx` | integration | 17 | 17 passed | 216.312 | — |
| `__tests__/server-app.integration.test.tsx` | integration | 8 | 8 passed | 24.806 | — |
| `__tests__/shell.integration.test.tsx` | integration | 17 | 17 passed | 96.849 | — |
| `__tests__/shuttle-layer.integration.test.tsx` | integration | 17 | 17 passed | 198.101 | — |
| `__tests__/shuttle-vehicles.integration.test.tsx` | integration | 9 | 9 passed | 132.388 | — |
| `__tests__/sign-in.integration.test.tsx` | integration | 17 | 17 passed | 4.480 | — |
| `__tests__/storage/kept-ids.integration.test.ts` | integration | 3 | 3 passed | 0.128 | — |
| `__tests__/study-layer.integration.test.tsx` | integration | 13 | 13 passed | 182.202 | — |
| `__tests__/swipe.integration.test.tsx` | integration | 20 | 20 passed | 117.904 | — |
| `__tests__/timetable-import-pipeline.integration.test.tsx` | integration | 1 | 1 passed | 9.277 | — |
| `__tests__/timetable-import-plan.unit.test.ts` | unit | 3 | 3 passed | 3.219 | 11.763 |
| `__tests__/timetable-import.integration.test.tsx` | integration | 14 | 14 passed | 123.333 | — |
| `__tests__/timetable-ocr-cases.unit.test.ts` | unit | 17 | 17 passed | 3.208 | 7.332 |
| `__tests__/timetable-ocr-edges.unit.test.ts` | unit | 6 | 6 passed | 3.289 | 4.258 |
| `__tests__/timetable-ocr-grid.unit.test.ts` | unit | 12 | 12 passed | 2.848 | 4.272 |
| `__tests__/timetable-ocr-pixels.unit.test.ts` | unit | 6 | 6 passed | 3.698 | 3.967 |
| `__tests__/timetable-ocr-screenshots.unit.test.ts` | unit | 18 | 13 passed, 4 skipped, 1 todo | 8.562 | 9.647 |
| `__tests__/timetable-ocr-text.unit.test.ts` | unit | 18 | 18 passed | 2.933 | 7.318 |
| `__tests__/timetable-server.integration.test.tsx` | integration | 5 | 5 passed | 10.401 | — |
| `__tests__/timetable-versions-refused.integration.test.ts` | integration | 11 | 11 passed | 0.502 | — |
| `__tests__/timetable-versions-sync.integration.test.ts` | integration | 17 | 17 passed | 1.002 | — |
| `__tests__/timetable-versions.integration.test.ts` | integration | 14 | 14 passed | 0.539 | — |
| `__tests__/timetable-week.unit.test.ts` | unit | 12 | 12 passed | 0.092 | 0.188 |
| `__tests__/timetable.integration.test.tsx` | integration | 13 | 13 passed | 176.880 | — |
| `__tests__/tutorial-kwanjeong-check.integration.test.tsx` | integration | 13 | 13 passed | 166.441 | — |
| `__tests__/tutorial-me.integration.test.tsx` | integration | 8 | 8 passed | 54.795 | — |
| `__tests__/tutorial-pager.integration.test.tsx` | integration | 14 | 14 passed | 84.211 | — |
| `__tests__/tutorial-place-pin.integration.test.tsx` | integration | 9 | 9 passed | 99.719 | — |
| `__tests__/tutorial-sheet.integration.test.tsx` | integration | 11 | 11 passed | 62.269 | — |
| `__tests__/update-check.integration.test.tsx` | integration | 12 | 12 passed | 1.266 | — |
| `__tests__/web-cookies.unit.test.ts` | unit | 3 | 3 passed | 0.104 | 0.110 |

### 5.7 flow-tests

`pnpm test` and `pnpm test:admin-ui`, both in `flow-tests/`.

| Command | File | Level | Kind | Tests | Result | Time (s) |
|---|---|---|---|---:|---|---:|
| `pnpm test:admin-ui` | `test/admin-ui/global-events.e2e.test.ts` | end-to-end | product | 2 | 2 passed | 4.481 |
| `pnpm test` | `test/campus-services.e2e.test.ts` | end-to-end | product | 1 | 1 passed | 1.065 |
| `pnpm test` | `test/deploy-stack.e2e.test.ts` | end-to-end | product | 6 | 6 passed | 70.170 |
| `pnpm test` | `test/event.e2e.test.ts` | end-to-end | product | 1 | 1 passed | 2.879 |
| `pnpm test` | `test/friend.e2e.test.ts` | end-to-end | product | 1 | 1 passed | 4.827 |
| `pnpm test` | `test/quest-group.e2e.test.ts` | end-to-end | product | 1 | 1 passed | 0.376 |
| `pnpm test` | `test/session.e2e.test.ts` | end-to-end | product | 1 | 1 passed | 1.736 |
| `pnpm test` | `test/stack.integration.test.ts` | integration | tooling (harness self-test) | 2 | 2 passed | 0.427 |

Each test, with its result and time, as the JUnit reports give them:

| Command | File | Test | Result | Time (s) |
|---|---|---|---|---:|
| `pnpm test:admin-ui` | `test/admin-ui/global-events.e2e.test.ts` | W1: an Administrator publishes a Draft on the admin site, and a connected User is told and sees it | passed | 1.769 |
| `pnpm test:admin-ui` | `test/admin-ui/global-events.e2e.test.ts` | W2: a Draft without a start or a position cannot be published, the site names what is missing, and no User is told | passed | 2.712 |
| `pnpm test` | `test/campus-services.e2e.test.ts` | a student finds today's menus and a shuttle at its stop, collected by the worker | passed | 1.065 |
| `pnpm test` | `test/deploy-stack.e2e.test.ts` | Through the proxy, `/deploy-status` serves a JSON file placed in the status folder, and `/apk/` lists a file placed in the APK folder. | passed | 0.156 |
| `pnpm test` | `test/deploy-stack.e2e.test.ts` | Through the proxy, `/health/ready` answers 200 from the main server. | passed | 0.152 |
| `pnpm test` | `test/deploy-stack.e2e.test.ts` | Through the proxy, `/socket.io/?EIO=4&transport=polling` answers an engine.io handshake, and a socket.io client connecting over the WebSocket transport with a bad token receives the socket server's connection error, which shows the upgrade reached it. | passed | 0.152 |
| `pnpm test` | `test/deploy-stack.e2e.test.ts` | Through the proxy, an unknown path gets the main server's 404 body, not Caddy's. | passed | 0.283 |
| `pnpm test` | `test/deploy-stack.e2e.test.ts` | `docker compose config` shows the proxy as the only service with a published port, every service with `restart: unless-stopped`, and the json-file log limits on every service. | passed | 0.254 |
| `pnpm test` | `test/deploy-stack.e2e.test.ts` | `docker compose config` with the demo profile lists `demo-seed` and `demo-walker` and not `demo-menus`; without the profile it lists none of the three. | passed | 0.328 |
| `pnpm test` | `test/event.e2e.test.ts` | two students matched for an event meet in its Party and see each other on the way there | passed | 2.878 |
| `pnpm test` | `test/friend.e2e.test.ts` | two Friends from an Invite Link see each other, and stop seeing each other when they part | passed | 4.826 |
| `pnpm test` | `test/quest-group.e2e.test.ts` | a Leader accepts two Users into an Approval Quest and ends it with its Party, and the others are told each time | passed | 0.376 |
| `pnpm test` | `test/session.e2e.test.ts` | a sign-in on a second phone ends the first phone's Session, and only the second phone's positions reach a Friend | passed | 1.735 |
| `pnpm test` | `test/stack.integration.test.ts` | a stack of its own project, Compose files and settings file gets the generated values and the caller's | passed | 0.219 |
| `pnpm test` | `test/stack.integration.test.ts` | docker compose runs on the flow stack when no stack is named | passed | 0.207 |

### 5.8 mobile: device runs

`pnpm test:device` in `mobile/`: the Maestro flows on the Android emulator.

| File | Flow | Result | Time (s) | Failure |
|---|---|---|---:|---|
| `maestro/integration/m1-first-run.yaml` | M1 first run, then a relaunch to the map | passed | 159.616 | — |
| `maestro/integration/m2-invite-link-cold-start.yaml` | M2 an Invite Link opened on a cold start | **failed** | 127.214 | `Assertion is false: "유지안님의 친구 초대" is visible` |
| `maestro/integration/m2-invite-link-warm-start.yaml` | M2 an Invite Link opened on a warm start | passed | 100.445 | — |

### 5.9 infra: bats

`bats --recursive infra/deploy .github/release` on the Mac. The 10 tests marked **not ok** fail only on macOS and pass in CI (section 6.6). The 45 manifest checks of `targets.sh` are in section 6.7.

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
| 28 | the name check accepts a server's tag, an app tag and an all tag, and gives the servers, the app and the image tag | `.github/release` | **not ok** |
| 29 | the name check refuses every other name, a branch among them | `.github/release` | ok |
| 30 | the app's update is published when both fingerprints are the latest native build's | `.github/release` | ok |
| 31 | a changed native part with an unchanged version fails, in a Release and in CI, saying to raise version and make a native Release | `.github/release` | ok |
| 32 | a changed native part with a lower version, a commit from before the latest native Release, fails a Release and is behind in CI | `.github/release` | ok |
| 33 | a changed native part with a raised version is published, saying a new native build is needed | `.github/release` | ok |
| 34 | a missing, empty or unreadable app-version.json, or a malformed version, fails | `.github/release` | ok |
| 35 | a pushed Release whose commit is behind the published update's skips, and every other push publishes | `.github/release` | ok |
| 36 | a Release run by hand always publishes, even an older commit's | `.github/release` | ok |
| 37 | the published updates pass when each platform's runtime version is its fingerprint | `.github/release` | ok |
| 38 | the published updates fail when a runtime version is not its fingerprint, or a platform is missing | `.github/release` | **not ok** |
| 39 | an APK that embeds the computed fingerprint and is signed by the shared debug key passes | `.github/release` | ok |
| 40 | an APK's signer is read from build-tools 37's and from an SDK range's lines too | `.github/release` | ok |
| 41 | an APK with another or no embedded fingerprint, or another, a second or no signer, fails | `.github/release` | ok |
| 42 | the new app-version.json gives the build's version, fingerprints and APK, and keeps the old minimum | `.github/release` | ok |
| 43 | a new app-version.json fails without a readable old file, or with a malformed version, fingerprint or address | `.github/release` | ok |
| 44 | the gate goes on once every CI job of the commit has passed, and only reads CI's runs and their jobs | `.github/release` | **not ok** |
| 45 | a job that failed in every run of the commit stops the gate | `.github/release` | **not ok** |
| 46 | a job that failed on the branch's push but still runs on the tag's is waited for, and one success of each job is enough | `.github/release` | **not ok** |
| 47 | a run that has not listed its jobs yet keeps a job that failed elsewhere waiting | `.github/release` | **not ok** |
| 48 | a job that failed on the branch's push is waited for until GitHub lists the tag's run | `.github/release` | **not ok** |
| 49 | the gate waits while the commit has no CI run, and fails once its limit passes | `.github/release` | ok |
| 50 | a run cancelled by a newer push to its branch is waited for, not failed | `.github/release` | **not ok** |
| 51 | GitHub not answering is waited for | `.github/release` | **not ok** |
| 52 | the secrets files hold every parameter, the database addresses with their passwords encoded, and the key pair with its line breaks, and no value is printed | `.github/release` | ok |
| 53 | a missing parameter, a key without line breaks, a value over two lines, or no database endpoint fails, naming the parameter and printing no value | `.github/release` | ok |
| 54 | after a rollout, only the generated ConfigMaps and Secrets that no Deployment and no pod names, and that are not new, are chosen for deletion | `.github/release` | **not ok** |

## 6. Other outputs of the run

The outputs that 2.2 refers to beside the coverage reports, copied as described in 1.1.

### 6.1 mobile (Jest): warnings in the log

Before this summary the log also has one warning from Jest, "A worker process has failed to exit gracefully and has been force exited."; the summary still counts every suite as passed. The same log holds 81 warnings that tests printed through `console.error`, all React's "An update to … inside a test was not wrapped in act(...)" (MainScreen 23, FriendList 20, FriendPanel 20, ToastProvider 4, WeekCard 4, QuestList 3, TimetableScreen 2, WeekGrid 2, BottomSheet 1, HiddenLibraryView 1, SidePanel 1), and 1 through `console.warn`, React Native's "InteractionManager has been deprecated and will be removed in a future release." They fail no test, and the unit-only log has none.

### 6.2 mobile: device runs, the JUnit report

The text the failing step waits for, "유지안님의 친구 초대", is the title of the Invite screen, "Yujian's friend invitation": it names the user who sent the link in the in-app mock data, who is not yet a friend (`mobile/src/screens/friends/invite-screen.tsx`; the sender is in `OTHER_USERS` in `mobile/src/api/mock/data/friends.ts`).

The JUnit report Maestro wrote, `report.xml`, whole: the suite's totals, and each flow's name, file, time in seconds, status (`SUCCESS` or `ERROR`) and failure message:

```
<?xml version='1.0' encoding='UTF-8'?>
<testsuites>
  <testsuite name="Test Suite" device="Medium_Phone" tests="3" failures="1" time="387.321" timestamp="2026-11-06T06:36:19">
    <testcase id="M2 an Invite Link opened on a warm start" name="M2 an Invite Link opened on a warm start" classname="M2 an Invite Link opened on a warm start" file="maestro/integration/m2-invite-link-warm-start.yaml" time="100.445" timestamp="2026-11-06T06:36:19" status="SUCCESS"/>
    <testcase id="M2 an Invite Link opened on a cold start" name="M2 an Invite Link opened on a cold start" classname="M2 an Invite Link opened on a cold start" file="maestro/integration/m2-invite-link-cold-start.yaml" time="127.214" timestamp="2026-11-06T06:38:00" status="ERROR">
      <failure>Assertion is false: "유지안님의 친구 초대" is visible</failure>
    </testcase>
    <testcase id="M1 first run, then a relaunch to the map" name="M1 first run, then a relaunch to the map" classname="M1 first run, then a relaunch to the map" file="maestro/integration/m1-first-run.yaml" time="159.616" timestamp="2026-11-06T06:40:07" status="SUCCESS"/>
  </testsuite>
</testsuites>
```

### 6.3 M2 on a cold start: rerun and adb check

Rerun alone right after the measurement, the cold-start flow failed again at the same step: `[Failed] M2 an Invite Link opened on a cold start (1m 18s) (Assertion is false: "유지안님의 친구 초대" is visible)`. The rerun took 77.96 s; the measured flow took 127.21 s. The command, not part of the measurement, on a fresh cold boot of the same emulator:

`(cd mobile && JAVA_HOME=$(brew --prefix openjdk@17)/libexec/openjdk.jdk/Contents/Home PATH=$HOME/.maestro/bin:$PATH maestro test --format junit --output device-results/rerun-m2-cold/report.xml --test-output-dir device-results/rerun-m2-cold maestro/integration/m2-invite-link-cold-start.yaml)   # exits 1 the same way`

The adb check ran after the rerun, on the same boot, with the commands below. The app stays installed and signed in from the rerun flow. A screen capture was taken 5 s after the first `am start` and 4 s after the second.

```
adb shell am force-stop com.bonnieandclaude.snunow
adb shell am start -W -a android.intent.action.VIEW -d snunow://invite/from-yujian com.bonnieandclaude.snunow   # cold start: the map
adb exec-out screencap -p > adb-cold.png
adb shell am start -W -a android.intent.action.VIEW -d snunow://invite/from-yujian com.bonnieandclaude.snunow   # app running: the accept screen
adb exec-out screencap -p > adb-warm.png
adb emu kill
```

The `#` and `##` lines are the check's own headings; every other line is adb's output. The screen captures show the map after the first command and the accept screen, "유지안님의 친구 초대", after the second.

```
# By-hand check of M2 cold vs warm, 2026-11-06 06:48:12 KST, after the measurement, the app signed in by the rerun flow
## cold: am force-stop, then am start VIEW snunow://invite/from-yujian
Starting: Intent { act=android.intent.action.VIEW dat=snunow://invite/... pkg=com.bonnieandclaude.snunow }
Status: ok
LaunchState: COLD
Activity: com.bonnieandclaude.snunow/.MainActivity
TotalTime: 624
WaitTime: 630
Complete
## warm: app running, am start VIEW snunow://invite/from-yujian again
Starting: Intent { act=android.intent.action.VIEW dat=snunow://invite/... pkg=com.bonnieandclaude.snunow }
Warning: Activity not started, intent has been delivered to currently running top-most instance.
Status: ok
LaunchState: UNKNOWN (0)
Activity: com.bonnieandclaude.snunow/.MainActivity
TotalTime: 0
WaitTime: 6
Complete
```

### 6.4 flow-tests: JUnit totals

The JUnit report's totals, its `<testsuites>` line:

```
<testsuites name="vitest tests" tests="13" failures="0" errors="0" time="81.480535292">
```

Vitest's Duration, 162.36s, counts from Vitest's start, so it includes the global setup (`test/global-setup.ts`), which builds the images and starts the stack with `docker compose up --build --wait` before the first test. `tests`, 81.48 s, the same as the JUnit report's time, is the time the test files ran. The 13 tests in 7 files include the harness self-test (`test/stack.integration.test.ts`, 2 tests in 1 file), tooling that 2.2, Test counts, counts apart from the 11 end-to-end tests in 6 files.

### 6.5 flow-tests: admin UI, JUnit totals

The JUnit report's totals, its `<testsuites>` line:

```
<testsuites name="vitest tests" tests="2" failures="0" errors="0" time="4.481262083">
```

Vitest's Duration, 30.59s, counts from Vitest's start, so it includes the global setup (`test/admin-ui/global-setup.ts`), which builds the images and starts the stack with `docker compose up --build --wait` before the first test. `tests`, 4.48 s, the same as the JUnit report's time, is the time the test files ran.

### 6.6 infra: bats, the failing tests' output

bats prints TAP: a plan line, then one `ok` or `not ok` line per test; TAP has no totals line. Below are the plan line and each failing test's `not ok` line, with at most three lines bats printed under it: the file and line, the command that failed, and the first line of the test's error output, where there is one. 3 further lines, `date`'s usage text under the last failure, are left out. Where bats printed the absolute path of the file on the measuring machine, it is shortened here to the repository-relative path, `.github/release/test/release.bats`, and nothing else in those lines is changed.

```
1..54
not ok 28 the name check accepts a server's tag, an app tag and an all tag, and gives the servers, the app and the image tag
# (in test file .github/release/test/release.bats, line 89)
#   `[ "$output" = $'servers=[]\napp=true\nimage-tag=app-26.11.13-2' ]' failed
not ok 38 the published updates fail when a runtime version is not its fingerprint, or a platform is missing
# (in test file .github/release/test/release.bats, line 245)
#   `[ "$status" -eq 1 ]' failed
not ok 44 the gate goes on once every CI job of the commit has passed, and only reads CI's runs and their jobs
# (in test file .github/release/test/release.bats, line 359)
#   `mapfile -t jobs < <(ci_jobs completed success)' failed with status 127
# .github/release/test/release.bats: line 359: mapfile: command not found
not ok 45 a job that failed in every run of the commit stops the gate
# (in test file .github/release/test/release.bats, line 374)
#   `mapfile -t jobs < <(ci_jobs completed success mobile; echo 'mobile completed failure')' failed with status 127
# .github/release/test/release.bats: line 374: mapfile: command not found
not ok 46 a job that failed on the branch's push but still runs on the tag's is waited for, and one success of each job is enough
# (in test file .github/release/test/release.bats, line 387)
#   `mapfile -t branch_jobs < <(ci_jobs completed success mobile; echo 'mobile completed failure')' failed with status 127
# .github/release/test/release.bats: line 387: mapfile: command not found
not ok 47 a run that has not listed its jobs yet keeps a job that failed elsewhere waiting
# (in test file .github/release/test/release.bats, line 402)
#   `mapfile -t branch_jobs < <(ci_jobs completed success mobile; echo 'mobile completed failure')' failed with status 127
# .github/release/test/release.bats: line 402: mapfile: command not found
not ok 48 a job that failed on the branch's push is waited for until GitHub lists the tag's run
# (in test file .github/release/test/release.bats, line 417)
#   `mapfile -t branch_jobs < <(ci_jobs completed success mobile; echo 'mobile completed failure')' failed with status 127
# .github/release/test/release.bats: line 417: mapfile: command not found
not ok 50 a run cancelled by a newer push to its branch is waited for, not failed
# (in test file .github/release/test/release.bats, line 442)
#   `mapfile -t jobs < <(ci_jobs completed success flow-tests; echo 'flow-tests completed cancelled')' failed with status 127
# .github/release/test/release.bats: line 442: mapfile: command not found
not ok 51 GitHub not answering is waited for
# (in test file .github/release/test/release.bats, line 454)
#   `mapfile -t jobs < <(ci_jobs completed success)' failed with status 127
# .github/release/test/release.bats: line 454: mapfile: command not found
not ok 54 after a rollout, only the generated ConfigMaps and Secrets that no Deployment and no pod names, and that are not new, are chosen for deletion
# (in test file .github/release/test/release.bats, line 545)
#   `now=$(date -u -d 2026-11-13T03:00:00Z +%s)' failed
# date: illegal option -- d
```

Counted from its lines: 44 `ok` and 10 `not ok` of 54. The first 27 are `infra/deploy`'s, all `ok`; the 10 `not ok` are all in `.github/release/test/release.bats`. Rerun alone after the measurement, `release.bats` printed `1..27`, 17 `ok` and the same 10 `not ok`.

The causes, from the lines above and from running `release.sh` with macOS's `/bin/bash` 3.2.57 (below): 7 tests call `mapfile`, which bash 3.2 lacks (it exists from bash 4); 1 calls GNU `date -d`, which BSD `date` lacks; the name check (`not ok 28`) stops at `servers[@]: unbound variable`, because bash before 4.4 treats an empty array as unset under `set -u`; and the check of the published updates (`not ok 38`) stops at `local -A`: bash 3.2 has no associative arrays, so `[android]` is read as an unset variable. In CI run [42060503843](https://github.com/snuhcs-course/swpp-2026-project-team-09/actions/runs/42060503843) at the same commit, on Ubuntu 26.04 with bats 1.13.0, the job `release-script` printed `1..27` and 27 `ok`, and the job `deploy-scripts` printed `1..27` and 27 `ok`.

The two new failures run as follows with `/bin/bash` alone, outside bats, after the measurement (`release-sh-bash32.log`); `release.sh` still exits 0 in both, and the bats assertions then fail on the output (`not ok 28`) and on the exit status (`not ok 38`):

```
$ /bin/bash --version | head -1
GNU bash, version 3.2.57(1)-release (arm64-apple-darwin25)
$ /bin/bash .github/release/release.sh check-name refs/tags/snunow/app/26.11.13-2
.github/release/release.sh: line 42: servers[@]: unbound variable
servers=
app=true
image-tag=app-26.11.13-2
exit 0
$ jq -nc '[{platform:"android",runtimeVersion:"a",group:"g"},{platform:"ios",runtimeVersion:"c",group:"g"}]' | /bin/bash .github/release/release.sh check-published a b
.github/release/release.sh: line 135: android: unbound variable
exit 0
```

release.bats alone, after the measurement:

`bats .github/release/test/release.bats   # exits 1 on macOS: the same 10 of 27 fail`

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

**match-server varies by one line between runs.** `src/matching/round.service.ts` line 72, the round timer's error handler, runs only when a round the timer started fails during the tests. It ran in this run, which gives 96.06 / 84.72 / 97.29 / 96.21 %. It did not run in the Iteration 2 run of the same match-server code, which gave 95.66 / 84.72 / 95.94 / 95.79 %; match-server's `src/` is unchanged since `3cc027d4`. Every target is met either way.
