# SNU Now: DevOps Documentation

**Team 9, Bonnie and Claude:** 김태현 · 안진영 · 윤유상 · 함재현

**Version:** 3.0 (Iteration 3) · **Last updated:** 2026-11-06

This page is the team's DevOps documentation: where SNU Now runs, how a change reaches it, and how it is kept running. It describes what the repository's configuration does at commit `8e69748c` on `3.0/Main`; anything not built yet is marked as a plan. The runbooks with every command are in the repository: [`infra/production/README.md`](https://github.com/snuhcs-course/swpp-2026-project-team-09/blob/3.0/Main/infra/production/README.md) for Production and [`infra/deploy/README.md`](https://github.com/snuhcs-course/swpp-2026-project-team-09/blob/3.0/Main/infra/deploy/README.md) for the Dev Server.

| Section | What it covers |
|---|---|
| [1. Environments](#1-environments) | The Dev Server and Production, and why they are built differently |
| [2. Production Architecture on AWS](#2-production-architecture-on-aws) | The diagram, each AWS component, and the workloads in the cluster |
| [3. Availability](#3-availability) | What keeps the app up through a deploy or a failure, and why |
| [4. CI/CD Pipeline](#4-cicd-pipeline) | From a pull request to the Dev Server and Production, rollback, app OTA |
| [5. Security and Secrets](#5-security-and-secrets) | Access, secret values, network isolation, and encryption |
| [6. Monitoring and Operations](#6-monitoring-and-operations) | Health checks, logs, metrics, cost alerts, and the Release history |
| [7. Known Limits and Plans](#7-known-limits-and-plans) | What is not redundant or not watched, and the work planned for later |

## 1. Environments

SNU Now runs in two places. The Dev Server is where the team sees each merged change running with Demo Data. Production is what testers reach in user testing, the beta test, and the final demo.

| Aspect | Dev Server | Production |
|---|---|---|
| Purpose | The team's shared test system, with Demo Data | The system real Users reach; seed data only, never Demo Data |
| Where | Server B of the two the course lends the team: an unprivileged Incus (LXC) container with Ubuntu 24.04 | A team member's AWS account, in the Seoul Region (`ap-northeast-2`) |
| Runtime | Docker Compose: the four servers, PostgreSQL, Redis, and a Caddy reverse proxy | Amazon EKS (Kubernetes 1.37): the four servers, the admin site, and Redis as pods; PostgreSQL on Amazon RDS |
| Address | `http://swpp26t09.147-46-242-174.sslip.io`, plain HTTP through the course's ingress | `https://api.snunow.com` for the app, `https://admin.snunow.com` for the admin site |
| Admin site | Not deployed; run on a laptop against the Dev Server | Deployed |
| How a deploy starts | Pulled: a systemd timer deploys the newest commit of `development` whose server checks passed | Pushed: a Release tag starts a GitHub Actions workflow |
| Infrastructure as code | [`infra/deploy/`](https://github.com/snuhcs-course/swpp-2026-project-team-09/tree/3.0/Main/infra/deploy) (bootstrap script, systemd units) and `compose.deploy.yaml` | [`infra/production/terraform/`](https://github.com/snuhcs-course/swpp-2026-project-team-09/tree/3.0/Main/infra/production/terraform) (Terraform) and [`infra/production/k8s/`](https://github.com/snuhcs-course/swpp-2026-project-team-09/tree/3.0/Main/infra/production/k8s) (Kustomize manifests) |
| The app | Dev APKs, built by hand, listed at `/apk/` | The Production APK on GitHub Releases, built in CI; an iOS build made by hand; JavaScript updates over EAS Update |
| Backups | A `pg_dumpall` before each deploy, newest 7 kept | RDS automated backups for 7 days, with point-in-time restore |

**Why two models.** The course servers accept ssh only from the university's network, so GitHub cannot push to them. They are unprivileged containers that cannot run Kubernetes (no `/dev/kmsg`, no kernel modules, and only some cgroup controllers delegated). So the Dev Server pulls its deployments and runs Docker Compose ([ADR 0003](https://github.com/snuhcs-course/swpp-2026-project-team-09/blob/3.0/Main/docs/adr/0003-the-dev-server-pulls-its-deployments.md), [ADR 0004](https://github.com/snuhcs-course/swpp-2026-project-team-09/blob/3.0/Main/docs/adr/0004-compose-not-kubernetes-on-the-course-servers.md)). Neither limit holds on AWS. Production also needs HTTPS on its own domain, for Google sign-in on the admin site and for the tokens and positions that Users send, which the course's plain-HTTP ingress cannot give. So Production runs on Kubernetes, and GitHub Actions pushes each Release to it ([ADR 0006](https://github.com/snuhcs-course/swpp-2026-project-team-09/blob/3.0/Main/docs/adr/0006-production-runs-on-eks-and-releases-are-pushed.md)).

## 2. Production Architecture on AWS

### 2.1 Diagram

![Production on AWS: the SNU Now app and the admin site reach an Application Load Balancer over HTTPS, found through Route 53 and using an ACM certificate; in the Seoul Region a VPC spans Availability Zones a and c, whose public subnets hold the EKS cluster of two t4g.small nodes, each running a main-server and a socket-server pod, with one pod each of worker-server, match-server, admin, and Redis on either node; the pods reach RDS for PostgreSQL in zone a's database subnet and outside APIs over HTTPS; GitHub Actions assumes an IAM role through OIDC to push images to ECR, read secrets from Parameter Store, and apply manifests; team members run Terraform with its state in S3; AWS Budgets alerts on spend; the app also downloads OTA bundles from EAS Update and the APK from GitHub Releases](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-09/images/iteration-3/devops/architecture.png)

**Figure 1.** Production on AWS, drawn with the AWS Architecture Icons. Solid arrows are requests, dashed arrows are deployment, and dotted arrows are what the app downloads. The connections between pods are listed in 2.3.

### 2.2 AWS components

Terraform (one root configuration in [`infra/production/terraform/`](https://github.com/snuhcs-course/swpp-2026-project-team-09/tree/3.0/Main/infra/production/terraform)) creates every component below except four: the domain, the Terraform state bucket, the team members' IAM users, and the secret values. The load balancer is made by the AWS Load Balancer Controller from the cluster's Ingresses, and Terraform finds it by its tag to point the DNS records at it.

| Component | What it does | Configuration |
|---|---|---|
| Amazon VPC | The network | `10.0.0.0/16` over zones `a` and `c`. In each zone, a public subnet (`/20`) for the nodes and the load balancer, and a database subnet (`/24`) whose route table holds only the VPC's local route. An internet gateway and no NAT gateway: the nodes reach out through their own public IPv4 addresses. |
| Amazon EKS | Runs the app's containers; AWS runs the control plane | Cluster `snunow`, Kubernetes 1.37, kept on standard support. Public API endpoint, access entries for sign-in, control-plane logging off. Add-ons: `vpc-cni` (which also enforces NetworkPolicies), CoreDNS, `kube-proxy`, and `metrics-server`. |
| Amazon EC2 (EKS managed node group) | The cluster's two machines | Two on-demand `t4g.small` (Arm64 Graviton, 2 GiB), one per zone, on Amazon Linux 2023, with 20 GB encrypted gp3 root volumes. The count is fixed at two. Node auto repair is on. |
| Application Load Balancer | Takes every request from the internet | One internet-facing ALB for both hosts. HTTPS on 443 with the ACM certificate, HTTP redirected to HTTPS. It sends to pod IPs and checks them at `GET /health/ready`. |
| AWS Load Balancer Controller | Makes and updates the ALB from the Ingresses | Helm chart 3.6.0, one replica in `kube-system`, with its own IAM role through IRSA. |
| AWS Certificate Manager | The TLS certificate | One certificate for `api.snunow.com` and `admin.snunow.com`, validated through DNS records in Route 53 and renewed by ACM. |
| Amazon Route 53 | DNS for `snunow.com` | The domain was registered in Route 53, which made its hosted zone. Alias A records point `api` and `admin` at the ALB. |
| Amazon RDS for PostgreSQL | The main and match servers' data | PostgreSQL 18 on `db.t4g.micro`, Single-AZ in zone `a`, 20 GB encrypted gp3, no public address, TLS only. Two databases, `main` and `match`, each owned by its server's own role. 7-day automated backups with point-in-time restore, and a final snapshot on teardown. |
| Amazon ECR | The image registry | One repository per server, five in all. A lifecycle rule keeps the newest 10 images in each. |
| AWS Systems Manager Parameter Store | Production's secret values | Nine parameters under `/snunow/production/`, entered by hand (section 5). |
| AWS IAM | Who may do what | An IAM user for each team member; GitHub's OIDC provider and the deploy role that the Release workflow assumes; the load balancer controller's role. |
| Amazon S3 | Terraform's state | A versioned bucket, made by hand once, that holds the state, its lock file, and the variables file. |
| AWS Budgets | Cost alerts | A $300 cost budget for the rest of 2026 that counts gross spend, credits included, and emails every team member at each $50 spent. |

### 2.3 Workloads in the cluster

The app runs in the namespace `snunow`. Each server is a Kustomize part with its Deployment, Service, and NetworkPolicy. A shared part holds Redis, the two Ingresses, the shared NetworkPolicies, a ConfigMap of settings, and the Secret. All servers run from arm64 images, built for the Graviton nodes.

| Workload (port) | Pods | Rollout | Memory, request / limit | Readiness check | Reaches |
|---|---|---|---|---|---|
| `main-server`, REST API (3000) | 2, one per zone | Rolling: one extra pod, none unavailable | 256 / 512 MiB | Database and Redis reachable | Redis, `match-server`, the database, the internet on 443 |
| `socket-server`, WebSocket (3001) | 2, one per zone | Rolling: one extra pod, none unavailable | 128 / 256 MiB | Redis reachable | Redis |
| `worker-server`, Collections (3002) | 1 | Recreate: the old pod stops first | 256 MiB / 1 GiB | `main-server` reachable | `main-server`, the internet on 443 |
| `match-server`, Matching (3003) | 1 | Recreate: the old pod stops first | 192 / 384 MiB | Database reachable | `main-server`, the database |
| `admin`, admin site (3100) | 1 | Rolling: one extra pod, none unavailable | 128 / 256 MiB | `main-server` reachable | `main-server` |
| Redis 8 (6379) | 1 | Applied by every Release, image unchanged | 64 / 256 MiB | `redis-cli ping` | Nothing |

**Routing.** The ALB routes by host and path. On `api.snunow.com`, `/socket.io` goes to `socket-server`, `/admin` answers 404 so that the administrator routes are reachable only from the admin site inside the cluster, and every other path goes to `main-server`. `admin.snunow.com` goes to `admin`.

**What each data store holds.** PostgreSQL holds everything that must last, Users' sessions included. Redis holds only short-lived state and messages: Users' shared positions (10 minutes), the shuttle vehicles' positions (1 minute), the Assistant's per-User request counts (2 days), request idempotency keys, and the events that the main server publishes to every `socket-server` pod. Redis runs without a volume and never evicts a key.

**Settings and health.** Settings that are not secret come from a generated ConfigMap and secret values from a generated Secret, whose names carry a hash of their content, so a server takes up a changed value when it is next deployed. Every server has `/health/live` and `/health/ready`. Kubernetes restarts a container whose liveness check fails, and a startup check gives the main and match servers up to five minutes for their first migrations and seed.

**Pod budget.** Two `t4g.small` nodes hold 18 pods after the per-node daemons. The steady state is 13 pods: 8 of the app, and 5 in `kube-system` (the load balancer controller, two CoreDNS pods, and two `metrics-server` pods). A Release of `main-server`, `socket-server`, and `admin` at once adds three surge pods, 16 in all.

## 3. Availability

Production is sized for a course project's traffic and a team member's $200 of credits: about $144 per 30 days, as estimated at Seoul's prices on 2026-10-22 (the EKS control plane $72, the ALB about $24, the database about $21, the two nodes about $15 with one under the T4g free trial, and the nodes' public addresses, storage, the registry, and DNS about $12). The aim is that a deploy, a crashed pod, or a lost node does not take the app down, while the data stores stay single and are protected by backups.

| Choice | What it does | Why |
|---|---|---|
| Two Availability Zones | The nodes, the ALB, and the database subnets span zones `a` and `c` | EKS, an ALB, and an RDS subnet group each need two zones, and it lets the stateless servers survive a zone's loss |
| Two pods, spread by zone | `main-server` and `socket-server` run two pods each, and a topology spread constraint keeps them in different zones | These two answer every request of the app, so one node or zone failing leaves one pod serving |
| Load balancer health checks | The ALB sends only to pods that answer `/health/ready`; a pod that cannot reach its database or Redis leaves rotation | A pod that is up but cannot work gets no traffic |
| Readiness gates | A new pod counts as ready only once the ALB finds it healthy | A rollout never removes the last healthy target from the load balancer |
| Rolling updates without downtime | One extra pod, none unavailable, and a 10-second wait before a pod stops | Old pods serve until the new one is ready, and the ALB has stopped sending to a pod before it stops |
| One worker and one match server | `Recreate`: a Release stops the old pod before it starts the new one | Each Collection must run once and each matching round once; neither is on the app's request path, so a short gap is accepted |
| Node auto repair | EKS replaces a node that fails or stops reporting Ready | The single pods on a lost node come back at the latest when the node is replaced |
| Single-AZ database with backups | One RDS instance; 7 days of automated backups with point-in-time restore | Multi-AZ would double the database's cost; recovery is a restore |
| Redis as one pod | No ElastiCache, no volume | It holds only state that expires within minutes or days and can be rebuilt |

**What a failure does.**

| Failure | Effect | Recovery |
|---|---|---|
| A `main-server` or `socket-server` pod crashes | The other pod keeps serving, and the ALB stops sending to the failed one | Kubernetes restarts the container |
| A node is lost | `main-server` and `socket-server` keep a pod in the other zone. Single pods on the lost node stop, since one `t4g.small` cannot hold every pod | Node auto repair replaces the node, and the pods are placed again |
| Zone `a` is lost | The database is unreachable, so the main and match servers stop answering ready | The zone's return, or a restore of the database from its backups |
| Redis restarts | Shared positions and the shuttle's vehicles are empty until the next update; Assistant request counts restart | They fill again as phones and the worker send |
| A Release whose servers do not become ready | For the main and socket servers and the admin site, the old pods keep serving and the Release fails after 10 minutes. The worker and match servers stay down | A Release of a fixed commit, or an earlier Release run again (4.4) |
| A migration stopped halfway | The server's pods keep restarting with Prisma's error P3009 | A team member resolves the migration by hand, as the runbook says |

## 4. CI/CD Pipeline

A change goes from a pull request through CI and review into the iteration branch. From there it reaches the Dev Server when `development` is brought up to the iteration branch, and Production when a team member pushes a Release tag on a reviewed commit.

### 4.1 From a pull request to the main line

CI ([`.github/workflows/ci.yml`](https://github.com/snuhcs-course/swpp-2026-project-team-09/blob/3.0/Main/.github/workflows/ci.yml)) runs on every push, to any branch or tag.

| CI job | What it checks |
|---|---|
| `main-server`, `socket-server`, `worker-server`, `match-server`, `admin`, `mobile`, `flow-tests` | Each project's lint, format check, type check, and tests; `flow-tests` starts the four servers in Docker and runs the demo flows across them |
| `mobile-tests` (1/4 to 4/4) | The app's tests, split across four runners |
| `app-fingerprint` | Whether the app's native part changed without a raised `version`, the same decision a Release makes |
| `deploy-scripts`, `release-script` | ShellCheck and the bats tests of the Dev Server's scripts and the Release script |
| `terraform` | `terraform fmt -check` and `terraform validate`, without a backend or AWS credentials |
| `manifests` | Renders all six Kustomize targets and checks the NetworkPolicies against the list of allowed connections |

A ruleset protects the iteration branch (`3.0/Main` in Iteration 3). A change comes in only through a pull request with one approving review and every review thread resolved. The fifteen CI checks above, all but `app-fingerprint`, must pass on a branch that is up to date with it. Merges are squash merges, history stays linear, and the branch cannot be force-pushed or deleted.

### 4.2 The Dev Server

A systemd timer on the server starts a deploy run a minute after the last one ends:

1. It fetches `development`. If its newest commit is already deployed, the run stops.
2. It reads that commit's CI results from GitHub's public API, without a token. The `main-server`, `socket-server`, `worker-server`, `match-server`, and `flow-tests` checks must have passed.
3. It dumps the databases and keeps the newest 7 dumps.
4. It resets the checkout to the commit, builds the images with Docker Compose, and starts them, which recreates only the services whose image or settings changed.
5. It checks through the proxy that `/health/ready` answers and the socket server completes a handshake.
6. It writes the result to `status.json`, served at `/deploy-status`.

A failed build leaves the running containers as they were. A commit that fails to build or to become healthy is tried on the next two runs and then held until a new commit arrives; nothing is rolled back. The branch `development` is brought up to the iteration branch by a fast-forward merge from a checkout. A second timer rewrites the Demo Data's dates around today, every day at 04:00 in Seoul.

### 4.3 Production Releases

A Release is a tag `snunow/<target>/YY.MM.DD-N` on a reviewed commit of the iteration branch. The target is one server (`main-server`, `socket-server`, `worker-server`, `match-server`, or `admin`), `app` for the app's bundle, or `all` for the five servers and then the app. Pushing the tag starts the Release workflow ([`.github/workflows/release.yml`](https://github.com/snuhcs-course/swpp-2026-project-team-09/blob/3.0/Main/.github/workflows/release.yml)):

1. **Name check.** A tag that does not match the pattern fails here.
2. **CI gate.** It waits until every CI job has passed on the tagged commit. A failed job fails the Release before any AWS step.
3. **AWS sign-in.** It assumes the deploy role through GitHub's OIDC provider (section 5).
4. **Image.** It builds the server's arm64 image on an Arm runner and pushes it to ECR, tagged with the commit and the Release. An image already built for the commit is tagged again, not rebuilt.
5. **Secret.** It reads `/snunow/production/` from Parameter Store and writes the files from which Kustomize makes the Secret.
6. **Deploy.** It applies the target, the shared part and the server's part, with `kubectl apply --server-side`, and waits up to 10 minutes for the Deployment to roll out.
7. **Clean-up.** It deletes the generated ConfigMaps and Secrets that no pod uses any more.
8. **App.** For `app` and `all`, it publishes the app's bundle (4.5). For `all`, this starts only once every server has rolled out, so a new bundle never calls a server that is not there yet.

A newer Release of a server cancels that server's running one, and Releases of different servers deploy at once. Merging never deploys Production by itself: a Release is a deliberate step on a chosen commit, and each server can be released alone. A change that spans servers goes out in an order that keeps the old and new versions working together, or as one `all` Release.

### 4.4 Rollback

- **Inside Kubernetes.** A new version of the main or socket server or the admin site that never becomes ready replaces nothing: the old pods keep serving.
- **Fixing forward.** A bad Release is normally fixed by a new Release of a fixed commit.
- **Deploying an earlier Release again.** In an emergency, the Release workflow is run by hand on an earlier tag. It deploys that tag's target at its commit and puts back that commit's shared part. For an `app` or `all` tag it publishes that commit's bundle again as the newest update, within the current native build only.
- **Never across a migration.** The servers apply their pending migrations when they start, and migrations only move forward. Before going back, `git diff --stat <earlier tag> <current tag>` over the two `prisma/migrations` folders shows whether a migration came in between; if one did, the fix is a new Release.

### 4.5 The app: OTA updates and native releases

The app takes its JavaScript from EAS Update on the `production` channel. An update reaches an installed app only when the update's runtime version, a fingerprint of the app's native part, equals the app's own. Most changes are JavaScript only and reach phones the next time the app starts, without a new APK.

The `release app` job computes the Android and iOS fingerprints and compares them with `app-version.json`, a file on the GitHub Release `app-version` that describes the latest native build:

- **Fingerprints unchanged.** It publishes the bundle for Android and iOS.
- **Native part changed and `version` raised.** It first builds the APK in CI, checks that it embeds the fingerprint and is signed with the team's shared key, attaches it to the tag's GitHub Release, and replaces `app-version.json`. Then it publishes the bundle.
- **Native part changed and `version` not raised.** It fails before publishing. CI's `app-fingerprint` job catches the same mistake on every push.

A Release from a pushed tag never publishes a bundle older than the newest one already published, while a run by hand always publishes, as a rollback. After publishing, the job checks that EAS Update stored each platform under the fingerprint it computed. The app reads `app-version.json` when it starts: it offers a newer APK when one exists, and a `minimum` above the installed version asks the User to update. The iOS build is made by hand in Xcode from a Release's commit and is not distributed; it takes the same bundles.

## 5. Security and Secrets

| Area | What is in place |
|---|---|
| Team members' access | Each team member has an IAM user of their own, with MFA. On a laptop, `aws login` gives short-lived credentials, so no access key is stored. Each user has a cluster-administrator access entry, removed with the user. |
| The Release workflow's access | GitHub holds no AWS key. The workflow gets a short-lived token from GitHub's OIDC provider, and the deploy role trusts only this repository's `snunow/*` tags, matched by the owner's and repository's fixed IDs. The role may push to the five ECR repositories, look up the cluster, and read `/snunow/production/`. In the cluster it administers the namespace `snunow` only, so it cannot change the infrastructure. |
| Secret values | Nine parameters in Parameter Store: the two servers' database passwords, the access-token signing key pair, the worker's and match server's tokens, the Kakao REST API key, the OpenRouter API key (eight `SecureString` values), and the first Administrators' emails. Team members enter them by hand. Each Release writes them into a Kubernetes Secret; a value is rotated by overwriting the parameter and pushing an `all` Release. |
| What GitHub holds | Repository variables that are not secret (the region, the role's ARN, the cluster's name, the registry, the database's endpoint, and the app's build settings), and two repository secrets for the app job: the EAS token and the Kakao native app key. |
| Network | Only the ALB faces the internet. The database has no public address, sits in subnets without an internet route, and admits port 5432 only from the nodes. Inside `snunow`, every pod starts with no traffic in or out, and NetworkPolicies allow each server only the connections in 2.3. CI checks them against the list of allowed connections, and a script tries every connection in a throwaway k3s cluster. |
| Encryption in transit | HTTPS at the ALB, with HTTP redirected. RDS accepts only TLS, and the servers verify its certificate and host name (`sslmode=verify-full`). Traffic between pods inside the cluster is plain HTTP. |
| Encryption at rest | The database's storage, the nodes' volumes, the `SecureString` parameters, and the state bucket are encrypted. |
| Pod Security | The namespace enforces Kubernetes' `baseline` level, so no privileged or host-network pod runs there, which also bounds what the deploy role can do. |
| Terraform | The database's master password exists only in Terraform's state and is used once per database, to create the servers' roles. The variables file names team members, so git ignores it and the state bucket keeps it. |

## 6. Monitoring and Operations

| Signal | Where it is seen | Kept for |
|---|---|---|
| Health | Each server's `/health/ready`; `https://api.snunow.com/health/ready` reports the database and Redis | Live only |
| Load balancer target health | The ALB's target groups in the AWS console | Live only |
| Pods and restarts | `kubectl get pods`, `kubectl describe pod` (for example `OOMKilled`), k9s, and Freelens | Live only |
| Logs | `kubectl logs` across a server's pods; `--previous` for the last crash | Only while the pod exists |
| Memory and CPU | `kubectl top` through `metrics-server`, and Freelens | Live only |
| Deploys | A GitHub Actions run per Release tag, with its summary; the Dev Server's `/deploy-status` | As long as GitHub keeps the runs |
| Cost | AWS Budgets emails every team member at each $50 spent | To the end of 2026 |

**What is not watched.** Production keeps no logs beyond its pods: control-plane logging is off, and nothing ships logs to CloudWatch. There is no metrics history, no dashboard, and no alert on errors, latency, or downtime. So a tester's report is looked into on the same day, before the next Release replaces the pods, and the log lines that matter are copied into the issue.

**Changing Production.** Looking and restarting from kubectl, k9s, or Freelens is open to every team member. The manifests change only through a pull request and a Release, since a Release overwrites changes made by hand. The infrastructure changes through a pull request and then `terraform apply` from a laptop. Secret values change with `aws ssm put-parameter` and an `all` Release. The automatic steps that call the AI model or publish collected posts each have a switch in the shared ConfigMap, which can be turned off at once without a build.

**Moving to another account.** If the credits run out, the runbook moves Production to a second team member's account: a Terraform apply there, a copy of the parameters, and a dump and restore of the databases, with 10 to 30 minutes of downtime and the same addresses.

**Release history.** From the first Release on 2026-10-22 to 2026-11-06, the Release workflow ran 14 times: 5 `all` Releases and 9 `app` runs, 2 of them run by hand on the same tags. Two failed, both on 2026-11-02 in the new APK build steps. In the `all` Release, every server had deployed before its app job failed. Pull requests [#190](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/190) and [#191](https://github.com/snuhcs-course/swpp-2026-project-team-09/pull/191) fixed the build, and the Releases after them succeeded.

## 7. Known Limits and Plans

**Limits of the current setup.**

- The database is one instance in one zone, with no standby.
- Redis is one pod without a volume.
- The worker and match servers, the admin site, and the load balancer controller run one pod each.
- Nothing scales by itself: the cluster has two nodes, and one node cannot hold every pod.
- Logs last only as long as their pods, and nothing raises an alert.
- Traffic between pods is not encrypted.
- Any team member who can push may push a Release tag; the CI gate still applies.
- The iOS build is made by hand and not distributed, and the APK is signed with a shared key rather than a release key.

**Planned, not built.** The Production spec lists these for when they are wanted:

- After the beta test, scale the nodes to zero and stop the database until the final demo, to save cost.
- Raise the node size if memory runs short, or if a lost node keeps the single pods down too long.
- Guard Releases with a GitHub environment that needs a reviewer, or a ruleset on the tags.
- Move the manifests to a Helm chart with values per environment, if a second Kubernetes environment comes.
