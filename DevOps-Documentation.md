# SNU Now: DevOps Documentation

**Team 9, Bonnie and Claude:** 김태현 · 안진영 · 윤유상 · 함재현

**Version:** 5.0 · **Describes:** commit [9b0206a3](https://github.com/snuhcs-course/swpp-2026-project-team-09/commit/9b0206a3f) on main · **Last updated:** 2026-12-13

**Contents**

1. [Document Revision History](#1-document-revision-history)
2. [Overview](#2-overview)
3. [Production on AWS](#3-production-on-aws)
4. [Availability](#4-availability)
5. [Security and Secrets](#5-security-and-secrets)
6. [Environments](#6-environments)
7. [CI/CD Pipeline](#7-cicd-pipeline)
8. [Monitoring and Operations](#8-monitoring-and-operations)
9. [Known Limits and Plans](#9-known-limits-and-plans)

## 1. Document Revision History

| Version | Date | Key changes |
| ----- | ----- | ----- |
| 3.0 | 2026-11-06 | First version: the two environments, Production on AWS, availability, the CI/CD pipeline, security, and monitoring. |
| 5.0 | 2026-12-13 | **Added:** the merge queue, three CI levels with a nightly run, server logs and crash alerts in Slack, crash reports in Sentry, and usage data in PostHog.<br>**Changed:** Production runs three servers and the admin site, Releases are tagged on commits of main, and the nodes' disks are 40 GiB.<br>**Retired:** the match server. |

## 2. Overview

SNU Now's Production is one Amazon EKS cluster of two small Arm nodes in two Availability Zones behind one load balancer, with PostgreSQL on Amazon RDS (Figure 1). Every change enters main through a pull request, CI, one approving review, and a merge queue. A **Release** tag on a commit of main then deploys its target to Production on Amazon EKS, and the app's JavaScript reaches phones **over the air** through EAS Update.

![Production on AWS: the admin site and the SNU Now app reach an Application Load Balancer over HTTPS, found through Route 53. In the Seoul Region a VPC spans Availability Zones a and c, whose public subnets hold the EKS cluster of two t4g.small nodes. Each node runs a main-server, a socket-server, and a Fluent Bit pod, and worker-server, admin, and Redis run one pod each on either node. The pods reach RDS for PostgreSQL in zone a and outside APIs. Fluent Bit sends server logs to Slack, and the app sends crashes to Sentry and usage to PostHog. GitHub Actions assumes an IAM role, pushes images to ECR, reads secrets from Parameter Store, and applies manifests. Team members run Terraform with its state in S3. The app takes OTA bundles from EAS Update and the APK from GitHub Releases](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/final/devops/fig1-aws-architecture.png)

Figure 1. Where SNU Now runs: the clients, the parts in AWS, and the outside services.

The design follows five choices:

* **No downtime from a deploy or a single failure.** The servers that answer requests run two pods in two Availability Zones, and a rollout never removes the last healthy pod.
* **No long-lived secrets.** People and the Release workflow reach AWS with short-lived credentials, and secret values live only in Parameter Store.
* **Separate services, released one at a time.** The backend is three servers and the admin site, each with its own image, manifests, and Release tag. Each deploys alone, without touching the others, and only at a commit of main whose full CI run passed.
* **App updates without a new APK.** JavaScript reaches phones over the air, and a fingerprint of the native part stops an update that the installed app cannot run.
* **Low cost.** Two small Arm nodes, a Single-AZ database, and no NAT gateway keep Production within a team member's credits.

Production has been running since 2026-10-22 at https://api.snunow.com and https://admin.snunow.com. As of 2026-12-13, the Release workflow has finished 245 runs, and 240 of them succeeded. The latest Releases went out on 2026-12-13 with native build 1.0.7 of the app, and the nightly CI run, which adds the slow integration tests, passed on each of its last six runs.

This document describes the configuration at commit 9b0206a3 on main. The runbooks with every command are [infra/production/README.md](https://github.com/snuhcs-course/swpp-2026-project-team-09/blob/main/infra/production/README.md) for Production and [infra/deploy/README.md](https://github.com/snuhcs-course/swpp-2026-project-team-09/blob/main/infra/deploy/README.md) for the Dev Server.

## 3. Production on AWS

**In short:** Production is one EKS cluster of two small Arm nodes behind one load balancer, with PostgreSQL on RDS. Terraform builds the infrastructure, and each Release deploys the workloads. Figure 1 shows the parts and the outside services they use.

### 3.1 AWS components

One Terraform configuration in [infra/production/terraform/](https://github.com/snuhcs-course/swpp-2026-project-team-09/tree/main/infra/production/terraform) creates every component below except four: the domain, the state bucket, the team members' IAM users, and the secret values. The AWS Load Balancer Controller makes the load balancer from the cluster's Ingresses.

| Component | What it does | Configuration |
| ----- | ----- | ----- |
| Amazon VPC | The network | 10.0.0.0/16 over zones a and c. A public subnet per zone for the nodes and the load balancer, and a database subnet per zone with no internet route. No NAT gateway. |
| Amazon EKS | Runs the containers | Cluster snunow, Kubernetes 1.37, public API endpoint. Add-ons vpc-cni (which also enforces NetworkPolicies), CoreDNS, kube-proxy, and metrics-server. |
| Amazon EC2 node group | The cluster's machines | Two on-demand t4g.small (Arm64, 2 GiB) on Amazon Linux 2023, one per zone, with 40 GiB encrypted disks. The count is fixed at two, and node auto repair is on. |
| Application Load Balancer | Takes every request | One internet-facing ALB for both hosts. HTTPS with the ACM certificate, HTTP redirected, and health checks at GET /health/ready. |
| Route 53 and ACM | DNS and TLS | The domain snunow.com, alias records for api and admin, and one certificate for both hosts, renewed by ACM. |
| Amazon RDS for PostgreSQL | The main server's data | PostgreSQL 18.6 on db.t4g.micro, Single-AZ, 20 GB encrypted, no public address, and TLS only. Automated backups for 7 days. |
| Amazon ECR | The image registry | One repository each for the three servers and the admin site, keeping the newest 10 images. |
| Parameter Store | Secret values | Parameters under /snunow/production/, entered by hand. |
| AWS IAM | Who may do what | An IAM user per team member, GitHub's OIDC provider with the deploy role, and the load balancer controller's role. |
| AWS Budgets | Cost alerts | A $300 budget to the end of 2026 that counts spend before credits and emails the team at every $50. |

### 3.2 Workloads in the cluster

The app runs in the namespace snunow, where each server is a Kustomize part with its Deployment, Service, and NetworkPolicy. A shared part holds Redis, the two Ingresses, the shared NetworkPolicies, the settings, and the Secret. Every image is built for arm64.

| Workload (port) | Pods | Rollout | Memory request / limit | Reaches |
| ----- | ----- | ----- | ----- | ----- |
| main-server, REST API (3000) | 2, one per zone | Rolling, one extra pod | 256 / 512 MiB | Redis, the database, outside APIs on 443 |
| socket-server, WebSocket (3001) | 2, one per zone | Rolling, one extra pod | 128 / 256 MiB | Redis |
| worker-server, Collections (3002) | 1 | Recreate | 256 MiB / 1 GiB | main-server, outside sources on 443 |
| admin, admin site (3100) | 1 | Rolling, one extra pod | 128 / 256 MiB | main-server |
| Redis 8 (6379) | 1 | Applied by every Release | 64 / 256 MiB | Nothing |
| Fluent Bit, in namespace logging | 1 per node | Terraform's Helm release | 32 / 64 MiB | Slack on 443 |

The load balancer routes by host and path. On api.snunow.com, /socket.io goes to socket-server, /admin returns 404 so that the administrator routes are reachable only from the admin site inside the cluster, and every other path goes to main-server. admin.snunow.com goes to the admin site.

PostgreSQL holds everything that must last. Redis holds only short-lived state, such as shared positions and the shuttle's vehicles, and carries the events that main-server publishes to every socket-server pod. It runs without a volume.

## 4. Availability

The aim is that a deploy, a crashed pod, or a lost node does not take the app down. The database and Redis each stay a single instance, sized for a course project and a team member's credits. The database is protected by backups, and Redis is rebuilt.

| Choice | Why |
| ----- | ----- |
| Two Availability Zones for the nodes, the load balancer, and the database subnets | EKS, an ALB, and an RDS subnet group each need two, and the stateless servers survive the loss of a zone |
| Two pods of main-server and socket-server, spread by zone | They answer every request, so one failed node leaves one pod serving |
| Readiness checks at the load balancer, and readiness gates | A pod that cannot reach its database or Redis gets no traffic, and a rollout never removes the last healthy target |
| Rolling updates with one extra pod and a 10-second wait before a pod stops | Old pods serve until the new one is ready, and the load balancer stops sending requests to a pod before it stops |
| One worker pod, replaced by Recreate | Each Collection must run once, and the worker is not on the app's request path |
| Node auto repair | EKS replaces a node that fails or stops reporting Ready |
| Single-AZ database with 7-day backups | Multi-AZ would double the database's cost, and recovery is a restore |
| Redis as one pod without a volume | It holds only state that expires or can be rebuilt |

| Failure | Effect | Recovery |
| ----- | ----- | ----- |
| A main-server or socket-server pod crashes | The other pod keeps serving | Kubernetes restarts the container |
| A node is lost | main-server and socket-server keep a pod in the other zone. Single pods on the lost node stop | Node auto repair replaces the node, and the pods are placed again |
| Zone a is lost | The database is unreachable, so main-server stops reporting ready | The zone's return, or a restore from backups |
| Redis restarts | Shared positions and the shuttle's vehicles are empty until the next update, and each User's Assistant message count for the day starts again | They fill again as phones and the worker send updates |
| A Release whose pods never become ready | Old pods of main-server, socket-server, and the admin site keep serving. The worker stays down | A Release of a fixed commit, or an earlier one run again |
| A migration stopped halfway | main-server's pods keep restarting with error P3009 | A team member resolves it by hand |

## 5. Security and Secrets

No secret value is in the repository or in GitHub's logs. Values live in Parameter Store and reach the pods only through each Release, and access is short-lived wherever a person or the workflow reaches AWS.

| Area | What is in place |
| ----- | ----- |
| Team members' access | Each team member has an IAM user with MFA. On a laptop, aws login gives short-lived credentials, so no access key is stored. Each user has a cluster-administrator access entry. |
| The Release workflow's access | GitHub holds no AWS key. The workflow gets a short-lived token from GitHub's OIDC provider, and the deploy role trusts only this repository's snunow/* tags. It may push to ECR, look up the cluster, and read /snunow/production/, and in the cluster it administers the namespace snunow only. |
| Secret values | Parameter Store under /snunow/production/: the database password, the access-token key pair, the worker's token, the Kakao REST API key, the OpenRouter API key, and the first Administrators' emails. Optional parameters add the crash-alert webhook and its Sentry secret, the PostHog token, and further AI keys. A value is rotated by overwriting it and pushing an all Release. |
| Network | Only the load balancer faces the internet. The database has no public address and admits port 5432 only from the nodes. In snunow every pod starts with no traffic allowed in or out, and NetworkPolicies allow only the connections in 3.2, which CI checks. |
| Encryption | HTTPS at the load balancer, and TLS to the database. The servers verify its certificate and host name, and migrations connect over TLS without that check. The database, the nodes' disks, the parameters, and the state bucket are encrypted at rest. Traffic between pods is plain HTTP. |
| Pod Security | snunow enforces Kubernetes' baseline level. Fluent Bit needs to read the nodes' logs, so it runs in its own namespace, where the deploy role has no rights. |
| Personal data in alerts | Server log posts keep only the level, context, request ID, message, and stack, never request bodies or User IDs. Crash alerts carry no stack and no User. |

## 6. Environments

SNU Now runs in two places. The Dev Server is where the team saw merged changes running with Demo Data, and Production is what testers and users reach.

| Aspect | Dev Server | Production |
| ----- | ----- | ----- |
| Purpose | The team's shared test system, with Demo Data | The system that testers and users reach, with seed data only |
| Where | Server B, one of the two servers that the course lends the team: an unprivileged Incus (LXC) container with Ubuntu 24.04 | A team member's AWS account, in the Seoul Region (ap-northeast-2) |
| Runtime | Docker Compose: the three servers, PostgreSQL, Redis, and a Caddy proxy | Amazon EKS 1.37: the three servers, the admin site, and Redis as pods, with PostgreSQL on Amazon RDS |
| Address | Plain HTTP through the course's ingress | https://api.snunow.com for the app and https://admin.snunow.com for the admin site |
| How a deploy starts | Pulled: a systemd timer deploys the tip of development once its server checks have passed | Pushed: a Release tag starts a GitHub Actions workflow |
| Backups | A pg_dumpall before each deploy, the newest 7 kept | RDS automated backups for 7 days, with point-in-time restore |

The course servers accept ssh only from the university's network, and their containers cannot run Kubernetes, so the Dev Server pulls its deployments and runs Docker Compose ([ADR 0003](https://github.com/snuhcs-course/swpp-2026-project-team-09/blob/main/docs/adr/0003-the-dev-server-pulls-its-deployments.md), [ADR 0004](https://github.com/snuhcs-course/swpp-2026-project-team-09/blob/main/docs/adr/0004-compose-not-kubernetes-on-the-course-servers.md)). Production needs HTTPS on its own domain for Google sign-in and for Users' tokens and positions, so it runs on EKS, and GitHub Actions pushes each Release to it ([ADR 0006](https://github.com/snuhcs-course/swpp-2026-project-team-09/blob/main/docs/adr/0006-production-runs-on-eks-and-releases-are-pushed.md)).

## 7. CI/CD Pipeline

**In short:** A pull request runs quick checks and merges through review and a merge queue, and main then gets a full CI run. A Release tag on such a commit deploys it to Production, and the app's bundle follows over the air. A slower nightly run adds the tests that take over an hour.

![The path of a change in three rows. A, merge: a pull request runs basic CI, passes review, enters the merge queue, and main gets a full CI run, with a nightly run beside it. B, Release: a tag on a commit of main passes the CI gate, builds the image, deploys, and only that server's pods roll out in Production. C, app update: for app and all Releases a fingerprint check, an APK build only if the native part changed, EAS Update, and phones download the bundle at next start. The Dev Server pulls development beside the main line](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/final/devops/fig2-cicd-pipeline.png)

Figure 2. The path of a change, from a pull request to Production and to phones.

### 7.1 Branches and review

All work merges into main. A ruleset on main requires a pull request with one approving review and every review thread resolved, and it allows squash merges only. History stays linear, and main cannot be force-pushed or deleted. CODEOWNERS names all four team members for every path, so each pull request requests a review from all of them, and one approval is enough.

A pull request enters the **merge queue** once its 14 required checks pass on a branch that is up to date with main. The queue builds up to three entries at once on top of main, merges up to three together, and removes an entry whose checks fail.

### 7.2 CI levels and jobs

CI is one workflow, [.github/workflows/ci.yml](https://github.com/snuhcs-course/swpp-2026-project-team-09/blob/main/.github/workflows/ci.yml), with 15 check names. Every run reports all 15, but each job first asks [.github/ci/changes.sh](https://github.com/snuhcs-course/swpp-2026-project-team-09/blob/main/.github/ci/changes.sh) whether the run's changes reach it and at which level. So a run skips work, never a check, and a documentation change does not wait for the app's tests.

| Level | When | What runs |
| ----- | ----- | ----- |
| Basic | A push to a working branch, and the merge queue | The jobs that the changed paths reach, with lint, format, types, and unit tests only |
| Full | A push to main or development, and a Release tag | Every job and every test, except the app's and main-server's integration tests |
| Nightly | Scheduled for 03:00 KST each night on main, or started by hand | Every job and every test |

| Job | What it checks |
| ----- | ----- |
| main-server, socket-server, worker-server, admin, mobile | Each project's lint, format check, type check, and tests |
| flow-tests | Starts the three servers in Docker and runs the demo flows across them, end to end |
| mobile-tests (1/4 to 4/4) | The app's integration tests, packed across four runners by each file's measured time, at the nightly level |
| app-fingerprint | Whether the app's native part changed without a raised version, the same decision a Release makes |
| deploy-scripts, release-script | ShellCheck and the bats tests of the Dev Server's scripts and of the Release scripts |
| terraform | terraform fmt and terraform validate, and the tests of the Fluent Bit log pipeline in Docker |
| manifests | Renders the five Kustomize targets, and checks that the NetworkPolicies allow exactly the listed connections |

The ruleset requires every check but app-fingerprint. The app's integration tests take about 75 minutes even across four runners, which is why they run nightly and no Release waits for them.

### 7.3 The Dev Server

A systemd timer on the Dev Server deploys the tip of development once its server checks have passed in CI. It dumps the databases, rebuilds with Docker Compose, and checks health through the proxy.

### 7.4 Production Releases

A Release is a tag `snunow/<target>/YY.MM.DD-N` on a commit of main whose full CI run passed. The target is one server (main-server, socket-server, or worker-server), admin for the admin site, app for the app's bundle, or all for the four and then the app. Pushing the tag starts [.github/workflows/release.yml](https://github.com/snuhcs-course/swpp-2026-project-team-09/blob/main/.github/workflows/release.yml):

1. **CI gate.** It waits until every job has passed in the commit's full-level runs. A failed job fails the Release before any AWS step.
2. **AWS sign-in.** It assumes the deploy role through GitHub's OIDC provider (Section 5).
3. **Image.** It builds the server's arm64 image on an Arm runner and pushes it to ECR, tagged with the commit and the Release. An image already built for the commit is tagged again, not rebuilt.
4. **Secret.** It reads /snunow/production/ from Parameter Store and writes the files from which Kustomize makes the Secret.
5. **Deploy.** It applies the target with kubectl apply --server-side, waits up to 10 minutes for the rollout, and deletes the settings and Secrets that no pod uses anymore.
6. **App.** For app and all, it publishes the app's bundle. For all, this starts only once every server has rolled out, so a new bundle never calls a server that is not there yet.

A newer Release of a server cancels that server's running one, and Releases of different servers deploy in parallel. Merging never deploys Production by itself, so each Release is a chosen step on a chosen commit, and each server can be released alone.

Database migrations run when main-server starts. Its container applies pending Prisma migrations with prisma migrate deploy and loads the seed before it listens, and a startup check gives it up to five minutes.

### 7.5 The app: over-the-air updates and native builds

The app takes its JavaScript from EAS Update on the production channel. An update reaches an installed app only when its runtime version, a fingerprint of the app's native part, equals the app's own. Most changes are JavaScript only. An installed app downloads them at its next start and runs them from the start after that, without a new APK.

The release app job computes the Android and iOS fingerprints and compares them with app-version.json, a file on the GitHub Release app-version that describes the latest native build:

* **Fingerprints unchanged.** It publishes the bundle for Android and iOS.
* **Native part changed and version raised.** It builds the APK in CI, checks its fingerprint and signature, attaches it to the tag's GitHub Release, and replaces app-version.json. Then it publishes the bundle.
* **Native part changed and version not raised.** It fails before publishing. CI's app-fingerprint job catches the same mistake on every push.

A Release from a pushed tag never publishes a bundle older than the newest one already published, while a run started by hand always publishes, which serves as a rollback. After publishing, the job checks that EAS Update stored each platform under the computed fingerprint and uploads the bundle's source maps to Sentry. The app reads app-version.json at start and offers a newer APK when one exists.

### 7.6 Rollback

A bad Release is normally replaced by a new Release of a fixed commit. Going back is for emergencies and follows these rules.

* **Inside Kubernetes.** A new version of main-server, socket-server, or the admin site that never becomes ready replaces nothing, and the old pods keep serving.
* **Deploying an earlier Release again.** In an emergency, the Release workflow is run by hand on an earlier tag. It deploys that tag's target at its commit and, for app and all, publishes that commit's bundle again, within the current native build only.
* **Never across a migration.** Migrations only move forward, so if one came in between the two tags, the fix is a new Release.

## 8. Monitoring and Operations

Warnings and crashes reach the team in Slack within seconds, and usage data comes from Users who chose to send it. Full logs last only as long as their pods.

| Signal | Where it is seen | Kept for |
| ----- | ----- | ----- |
| Health | Each server's /health/ready. https://api.snunow.com/health/ready reports the database and Redis | Live only |
| Server warnings and errors | A private Slack channel per server, through Fluent Bit, at most 10 lines a minute each | As long as Slack keeps them |
| App crashes | Sentry, and a line in a private Slack channel for each new or returning crash | As long as Sentry keeps them |
| Usage data | PostHog, only from Users who chose to send it | As long as PostHog keeps it |

The manifests change only through a pull request and a Release, since a Release overwrites changes made by hand. The infrastructure changes through a pull request and then terraform apply from a laptop. The steps that publish collected posts or call the AI model each have a switch that can be turned off without a build.

## 9. Known Limits and Plans

The setup favors low cost over redundancy. These limits are known and accepted for the course:

* The database is one instance in one zone, with no standby, and Redis is one pod without a volume.
* The worker, the admin site, and the load balancer controller run one pod each, and nothing scales by itself.
* Full logs last only as long as their pods, and nothing alerts on latency or downtime.
* Traffic between pods is not encrypted.
* Anyone who can push may push a Release tag, though the CI gate still applies, and a repository admin can bypass the ruleset on main.
* The iOS build is made by hand and not distributed, and the APK is signed with a shared key rather than a release key.
* The Dev Server has not followed main since 2026-11-30.

Planned, not built, as the Production spec lists them: a ruleset or a reviewed environment that guards Release tags, larger nodes if memory runs short, and a Helm chart if a second Kubernetes environment is added.
