# DevFlow

**Branch-driven multi-environment CI/CD platform.** Push to a branch, and that branch decides which
environment receives the build — no manual environment selection, no configuration drift between
staging and production.

```
git push → Jenkins → lint → unit tests → integration tests (real PostgreSQL)
                   → SonarQube quality gate → Docker build → Trivy scan
                   → push to registry → [manual approval for production]
                   → Helm deploy to the branch's namespace → smoke test
                   → automatic rollback on failure
```

Every layer lives in this repository: the application, the pipeline, the AWS infrastructure, the
configuration management, the Kubernetes manifests, and the monitoring stack.

---

## Contents

- [Problem and solution](#problem-and-solution)
- [Architecture](#architecture)
- [Branch → environment mapping](#branch--environment-mapping)
- [Technology stack](#technology-stack)
- [Repository layout](#repository-layout)
- [Components](#components)
  - [Application](#1-application-app)
  - [Pipeline – Jenkins](#2-pipeline--jenkins-jenkinsfile)
  - [Kubernetes and Helm](#3-kubernetes-and-helm-chartsdevflow-k8s)
  - [Infrastructure – Terraform](#4-infrastructure--terraform-terraform)
  - [Server configuration – Ansible](#5-server-configuration--ansible-ansible)
  - [Monitoring – CloudWatch](#6-monitoring--cloudwatch)
  - [Monitoring – Prometheus and Grafana](#7-monitoring--prometheus-and-grafana)
- [Local CI environment](#local-ci-environment)
- [Deployment guide](#deployment-guide)
- [Design notes](#design-notes)
- [Cost and clean-up](#cost-and-clean-up)
- [Future enhancements](#future-enhancements)

---

## Problem and solution

Manual deployments are slow and error-prone. Configuration drifts between environments, testing and
production end up running different versions, and rollbacks are improvised under pressure.

DevFlow replaces `build → test → copy to server → restart`, done by hand, with a pipeline triggered by
every push:

- **Infrastructure as code** — Terraform creates every AWS resource.
- **Configuration as code** — Ansible installs and configures everything on the host.
- **Pipeline as code** — the `Jenkinsfile` lints, tests, analyses, builds, scans, deploys and verifies.
- **Isolation by construction** — each environment is its own Kubernetes namespace with its own
  resource quota and its own Helm values file.
- **Quality gates before deployment** — static analysis, coverage and image vulnerability scanning all
  run before anything is released.
- **Verified deployments** — a post-deploy smoke test decides whether the release stands, and a
  failure rolls the namespace back automatically.
- **Observability** — Prometheus and Grafana for live application metrics, CloudWatch for host metrics,
  logs and email alerts.

---

## Architecture

```mermaid
flowchart LR
    dev[Developer] -->|git push| gh[GitHub repo]
    gh -->|webhook| jk[Jenkins]

    subgraph ci[CI pipeline]
        jk --> lint[Lint]
        lint --> unit[Unit tests]
        unit --> integ[Integration tests<br/>postgres:16-alpine sidecar]
        integ --> sonar[SonarQube<br/>+ quality gate]
        sonar --> build[Docker build]
        build --> trivy[Trivy image scan]
        trivy --> push[Push to registry]
    end

    push --> detect{Branch?}
    detect -->|feature/*| stop[CI only, no deploy]
    detect -->|main| approve[Manual approval]
    approve --> helm
    detect -->|develop / testing / staging| helm[Helm upgrade --install]

    subgraph k8s[Kubernetes]
        helm --> nsd[development :30001]
        helm --> nst[testing :30002]
        helm --> nss[staging :30003]
        helm --> nsp[production :30004]
        nsd & nst & nss & nsp --> smoke[Smoke test]
        smoke -->|fail| rb[Automatic Helm rollback]
        prom[Prometheus] --> graf[Grafana]
    end

    subgraph ec2[AWS EC2 – Ubuntu 22.04]
        agent[CloudWatch agent]
    end

    agent --> cw[CloudWatch<br/>metrics · logs · alarms · dashboard]
    cw --> sns[SNS email alerts]
    tf[Terraform] -.provisions.-> ec2
    tf -.-> s3[(S3: state + artifacts)]
    ans[Ansible] -.configures.-> ec2
```

Terraform provisions and Ansible configures the AWS host that runs Jenkins, the CloudWatch agent and
the monitoring stack. The application itself is deployed by Helm into Kubernetes namespaces, with each
environment published on its own NodePort.

---

## Branch → environment mapping

The pipeline resolves the target environment from the branch name. Feature branches get the full CI run
but never deploy, so a broken feature branch cannot reach a live environment.

| Git branch | Namespace | NodePort | Deploys | Purpose |
|---|---|---|---|---|
| `develop` | development | 30001 | automatic | Feature integration and early testing |
| `testing` | testing | 30002 | automatic | Functional and automated testing |
| `staging` | staging | 30003 | automatic | Pre-production validation |
| `main` | production | 30004 | **manual approval** | Live, stable application |
| any other (e.g. `feature/*`) | – | – | never | Built, tested and scanned only |

Promotion flow: `feature/*` → `develop` → `testing` → `staging` → `main`.

The mapping is defined in four places, which must stay in sync: `Jenkinsfile` (`ENVIRONMENTS`),
`charts/devflow/values-<env>.yaml`, `ansible/group_vars/all.yml` (`environments`) and
`terraform/variables.tf` (`app_ports`, which still opens the legacy host ports `3001–3004` in the
security group).

---

## Technology stack

| Area | Tool |
|---|---|
| Cloud | AWS – EC2, S3, IAM, CloudWatch, SNS |
| Infrastructure as code | Terraform ≥ 1.10 (AWS provider 5.x) |
| Configuration management | Ansible (tested with ansible-core 2.16) |
| CI/CD | Jenkins LTS (Multibranch Pipeline, configuration-as-code) |
| Code quality | SonarQube, ESLint, Jest coverage |
| Security | Trivy image vulnerability scanning |
| Containers | Docker Engine, Docker Compose |
| Orchestration | Kubernetes, Helm, Kustomize |
| Monitoring | Prometheus, Grafana, node-exporter, cAdvisor; Amazon CloudWatch |
| Application | Node.js 20, Express 4, PostgreSQL 16, prom-client, Jest + Supertest |
| Version control | Git, GitHub |
| OS | Ubuntu 22.04 LTS |

---

## Repository layout

```
.
├── app/                          Node.js application
│   ├── src/app.js                Express routes
│   ├── src/server.js             Entry point (PORT, APP_ENV)
│   ├── src/db.js                 PostgreSQL access layer
│   ├── src/metrics.js            Prometheus instrumentation
│   ├── tests/unit/               Unit tests + in-memory fake repository
│   ├── tests/integration/        Integration tests against real PostgreSQL
│   ├── Dockerfile                node:20-alpine, non-root, HEALTHCHECK
│   └── package.json
├── Jenkinsfile                   The pipeline
├── charts/devflow/               Helm chart
│   ├── templates/                Deployment, Service, ConfigMap, Secret,
│   │                             PostgreSQL, HPA, PDB
│   └── values-<env>.yaml         Per-environment overrides
├── k8s/
│   ├── namespaces.yaml           One namespace per environment
│   ├── quotas.yaml               Per-namespace ResourceQuotas
│   ├── jenkins-rbac.yaml         Service account + role for the deploy stage
│   └── monitoring/               Prometheus, Grafana, kustomization, dashboards
├── terraform/
│   ├── bootstrap/main.tf         One-time S3 bucket for remote state
│   ├── versions.tf               Providers + S3 backend
│   ├── variables.tf
│   ├── main.tf                   EC2, EIP, security group, IAM, S3 artifacts bucket
│   ├── cloudwatch.tf             Alarms, SNS, log groups, metric filter, dashboard
│   ├── outputs.tf
│   ├── backend.hcl.example
│   └── terraform.tfvars.example
├── ansible/
│   ├── site.yml                  Main playbook
│   ├── group_vars/all.yml        Environments, ports, versions
│   ├── inventory.ini.example     (real inventory.ini is generated by Terraform)
│   └── roles/                    common · docker · jenkins · cloudwatch ·
│                                 app_env · monitoring
├── ci/
│   ├── jenkins/Dockerfile        Jenkins image
│   ├── jenkins/casc.yaml         Jenkins configuration-as-code
│   ├── jenkins/plugins.txt       Pinned plugin list
│   └── docker-compose.yml        Local CI stack
├── scripts/setup.ps1             Bring up the local CI environment
├── scripts/teardown.ps1          Tear it down
├── docs/jenkins-setup.md         Jenkins job + GitHub webhook setup
├── docs/demo-script.md           End-to-end walkthrough
└── sonar-project.properties      SonarQube configuration
```

---

## Components

### 1. Application (`app/`)

A small Express task API, deliberately simple so the delivery pipeline is the interesting part.

| Route | Response |
|---|---|
| `GET /` | Service info: environment name, version and Jenkins build number |
| `GET /live` | Liveness probe — process is up |
| `GET /health` | Readiness probe, including PostgreSQL connectivity |
| `GET /metrics` | Prometheus metrics (`prom-client`) |
| `GET /api/tasks` | List tasks |
| `GET /api/tasks/:id` | Fetch one task |
| `POST /api/tasks` | Create a task |
| `DELETE /api/tasks/:id` | Delete a task |

- Configured entirely through environment variables: `PORT`, `APP_ENV`, `BUILD_NUMBER`, `DATABASE_URL`.
- Tested at two levels: unit tests against an in-memory fake repository, and integration tests against
  a real PostgreSQL instance. Coverage is reported to SonarQube; JUnit results are published to Jenkins.
- The image uses `node:20-alpine`, installs production dependencies only, runs as the non-root `node`
  user and ships a `HEALTHCHECK`.

Separate liveness and readiness endpoints matter in Kubernetes: `/live` says the process is running,
while `/health` says it can actually serve traffic. Conflating them makes a pod with a dead database
look healthy.

```bash
cd app
npm ci
npm run lint
npm run test:unit
npm run test:integration    # needs a PostgreSQL instance
npm start                   # http://localhost:3000
```

### 2. Pipeline – Jenkins (`Jenkinsfile`)

A declarative pipeline run by a **Multibranch Pipeline** job and triggered by a GitHub webhook.
Concurrent builds of the same branch are disabled, builds time out after 40 minutes, and build logs
rotate at 15.

| # | Stage | What happens |
|---|---|---|
| 1 | Resolve Environment | Maps `BRANCH_NAME` to namespace, NodePort and image tag; renames the build, e.g. `#12 develop -> development` |
| 2 | Install Dependencies | `npm ci` against the pinned lockfile |
| 3 | Lint | ESLint over the application source |
| 4 | Unit Tests | Jest with JUnit reporting |
| 5 | Integration Tests | Boots a real `postgres:16-alpine` sidecar on the CI network and runs the suite with coverage against it — not a mock |
| 6 | SonarQube Analysis | Static analysis and coverage upload |
| 7 | Quality Gate | **Blocks the pipeline** if the project fails its Sonar quality gate |
| 8 | Build Image | Builds `devflow:<env>-<build>` with the build number baked in |
| 9 | Security Scan | Trivy vulnerability scan of the built image |
| 10 | Push Image | Pushes to the registry (environment branches only) |
| 11 | Approve Production | Manual approval gate, `main` only |
| 12 | Deploy (Helm) | `helm upgrade --install` into the branch's namespace |
| 13 | Smoke Test | Hits the deployed service's health endpoint; **failure triggers an automatic Helm rollback** |
| – | Post | Retains the three newest images per environment and prunes dangling images |

Safety properties:

- A failed lint, test, quality gate or image scan stops the pipeline **before** deployment, so live
  environments are never touched by a bad build.
- Branches outside the mapping are fully verified but never deployed.
- Production requires a human to confirm intent, and that gate is in the pipeline rather than in a
  runbook someone has to remember.

Jenkins job and webhook setup: [docs/jenkins-setup.md](docs/jenkins-setup.md). An end-to-end
walkthrough: [docs/demo-script.md](docs/demo-script.md).

### 3. Kubernetes and Helm (`charts/devflow`, `k8s/`)

One Helm chart deploys all four environments, parameterised by `values-<environment>.yaml`.

| Template | Purpose |
|---|---|
| `deployment.yaml` | Application pods with liveness/readiness probes and resource requests and limits |
| `service.yaml` | NodePort service, one port per environment |
| `configmap.yaml` | Non-secret configuration |
| `secret-db.yaml` | Database credentials |
| `postgres.yaml` | PostgreSQL with a persistent volume |
| `hpa.yaml` | HorizontalPodAutoscaler — production runs 2–4 replicas targeting 70% CPU |
| `pdb.yaml` | PodDisruptionBudget, so rolling updates and node drains cannot take the service down |

Cluster-level manifests in `k8s/` create one namespace per environment, apply a **ResourceQuota** to
each so no environment can starve the others, and define **RBAC** for the Jenkins service account
scoped to what the deploy stage actually needs — the pipeline does not run as cluster admin.

Defaults are deliberately small (50m CPU / 64Mi requests) so all four environments and the monitoring
stack coexist on a modest host. Autoscaling is off everywhere except production.

### 4. Infrastructure – Terraform (`terraform/`)

**Bootstrap** (`terraform/bootstrap/`, run once) creates the S3 bucket that stores Terraform state —
versioned, AES-256 encrypted, with all public access blocked. It keeps its own state locally, so the
main stack never bootstraps its own backend.

**Main stack** (state in S3 with native lock files):

| Resource | Details |
|---|---|
| EC2 instance | Ubuntu 22.04 (latest Canonical AMI), `t3.small`, 20 GB encrypted gp3, IMDSv2 required |
| Elastic IP | Fixed public IP, so the GitHub webhook URL survives a stop/start |
| Security group | SSH `22` from `admin_cidrs` only · Jenkins `8080` · app ports `3001–3004` · Grafana `3000` |
| IAM role, inline policy, managed policy attachment, instance profile | `CloudWatchAgentServerPolicy` plus read/write on the artifacts bucket — **no static access keys on the host** |
| S3 artifacts bucket | `devflow-artifacts-<account-id>`, private, versioned, old versions expire after 30 days via a lifecycle rule |
| Key pair | From `ssh_public_key_path` |
| `ansible/inventory.ini` | Generated with the Elastic IP, SSH user and key, bucket name and region |

**Inputs** (`terraform.tfvars`): `admin_cidrs` (required), `alert_email`, `aws_region` (default
`ap-south-1`), `instance_type`, `root_volume_size`, `jenkins_cidrs`, `grafana_cidrs`, `grafana_port`,
`app_ports` and the three alarm thresholds.

**Outputs:** `public_ip`, `ssh_command`, `jenkins_url`, `github_webhook_url`, `app_urls`,
`artifacts_bucket`, `cloudwatch_dashboard_url`.

### 5. Server configuration – Ansible (`ansible/`)

`site.yml` applies six roles to the `devflow` host. The playbook is idempotent — re-running it changes
only what has drifted.

| Role | What it does |
|---|---|
| `common` | git, curl, unzip, jq, timezone (`Asia/Kolkata`), and **2 GB of swap** so Jenkins and the workloads fit in 2 GB of RAM |
| `docker` | Docker Engine, Buildx and Compose from Docker's apt repo. Container logs capped at 3 × 10 MB. `ubuntu` added to the `docker` group. |
| `jenkins` | OpenJDK 21 and Jenkins LTS (which requires Java 21+). `jenkins` added to the `docker` group. Waits for Jenkins to start, then prints the initial admin password. |
| `cloudwatch` | Installs the CloudWatch agent and templates its config: CPU, memory, swap and disk metrics (namespace `DevFlow`, aggregated by `InstanceId`); ships `/var/log/syslog` and container logs |
| `app_env` | Writes `/opt/devflow/{development,testing,staging,production}.env` with `APP_ENV`, `PORT`, `HOST_PORT` and `GIT_BRANCH` |
| `monitoring` | Prometheus + Grafana stack via Docker Compose in `/opt/monitoring` |

Ansible does not run natively on Windows; use WSL (Ubuntu). See [ansible/README.md](ansible/README.md).

### 6. Monitoring – CloudWatch

Defined in `terraform/cloudwatch.tf`; metrics come from the agent installed by Ansible.

**Alarms**, each notifying the `devflow-alerts` SNS topic on trigger and on recovery:

| Alarm | Condition |
|---|---|
| `devflow-cpu-high` | CPU > 80% for 10 min |
| `devflow-memory-high` | Memory > 85% for 10 min |
| `devflow-disk-high` | Root disk > 85% |
| `devflow-status-check-failed` | EC2 instance or system status check failing |

Thresholds are variables, not literals, so they can be tuned per deployment without editing resources.

**Logs:** `/devflow/system` (syslog) and `/devflow/containers`, each retained 14 days. A metric filter
counts error lines (`Error`, `ERROR`, `error`, `Exception`) as `DevFlow/ContainerErrors`.

**Dashboard `devflow`:** links to all four environments and Jenkins; charts for CPU, memory and swap,
disk usage, network and container error count; alarm status; and the 50 most recent container log lines.

### 7. Monitoring – Prometheus and Grafana

Installed by the Ansible `monitoring` role as a Docker Compose stack in `/opt/monitoring`, with
equivalent manifests under `k8s/monitoring/` for in-cluster deployment. CloudWatch is the AWS-native
view with email alerts; Grafana is the live, per-environment view.

| Container | Role | Exposed |
|---|---|---|
| `prometheus` | Scrapes every 15 s, retains 7 days | `127.0.0.1:9090` (host only) |
| `node-exporter` | Host CPU, memory, swap, disk, network | internal |
| `cadvisor` | Per-container CPU, memory and network | internal |
| `grafana` | Dashboards | **`http://<public_ip>:3000`** |

The **DevFlow – Environments & Server** dashboard is provisioned automatically and set as Grafana's home
page: environments running, host CPU/memory/disk gauges, uptime, per-environment CPU, memory and
network, host CPU/memory/swap over time, and memory for every container. It refreshes every 10 s, so a
deploy is visible as it happens.

**Access:** dashboards are anonymous read-only. The `admin` password is generated on the host on first
run and is not in git:

```bash
ssh -i ~/.ssh/devflow_ed25519 ubuntu@<public_ip> 'sudo cat /opt/monitoring/grafana.env'
```

Every container has a memory limit (roughly 800 MB in total) so the monitoring stack cannot starve
Jenkins or the application. cAdvisor must be **v0.60+** (`ghcr.io/google/cadvisor`); older versions
cannot read Docker 29's storage layout and silently report no per-container metrics.

---

## Local CI environment

The whole pipeline can be exercised locally without AWS. `ci/` holds a Jenkins image built from
`ci/jenkins/Dockerfile` with a pinned plugin list and **configuration-as-code** (`casc.yaml`), so
Jenkins comes up already configured rather than through the setup wizard.

```bash
./scripts/setup.ps1      # Jenkins, local registry and supporting services
./scripts/teardown.ps1
```

Images are pushed to a `localhost:5000` registry. Pipeline-launched containers join the `devflow-ci`
Docker network so Jenkins can reach them by name, and Kubernetes NodePorts are published on the Docker
host.

---

## Deployment guide

### Prerequisites

- An AWS account with a billing budget and alert configured
- An IAM user with `AmazonEC2FullAccess`, `IAMFullAccess`, `AmazonS3FullAccess`,
  `CloudWatchFullAccess` and `AmazonSNSFullAccess`, set up via `aws configure` (region `ap-south-1`)
- Terraform ≥ 1.10, AWS CLI v2
- WSL Ubuntu with Ansible (`sudo apt install ansible`)
- A Kubernetes cluster and Helm 3 for the deploy stages
- An SSH key pair at `~/.ssh/id_ed25519`

### 1. Create the state bucket (once)

```bash
cd terraform/bootstrap
terraform init
terraform apply -var="state_bucket_name=devflow-tfstate-<unique-suffix>"
```

### 2. Provision AWS

```bash
cd terraform
cp backend.hcl.example backend.hcl            # set bucket name
cp terraform.tfvars.example terraform.tfvars  # set admin_cidrs, alert_email
terraform init -backend-config=backend.hcl
terraform plan
terraform apply
```

Confirm the SNS subscription email AWS sends, or alarms will fire with nowhere to go.

### 3. Configure the host (WSL)

```bash
mkdir -p ~/.ssh && cp /mnt/c/Users/<you>/.ssh/id_ed25519* ~/.ssh/ && chmod 600 ~/.ssh/id_ed25519
cd ansible
ansible-galaxy collection install -r requirements.yml
ANSIBLE_HOST_KEY_CHECKING=False ansible devflow -i inventory.ini -m ping
ANSIBLE_HOST_KEY_CHECKING=False ansible-playbook -i inventory.ini site.yml
```

### 4. Prepare Kubernetes

```bash
kubectl apply -f k8s/namespaces.yaml
kubectl apply -f k8s/quotas.yaml
kubectl apply -f k8s/jenkins-rbac.yaml
kubectl apply -k k8s/monitoring
```

### 5. Set up Jenkins

Follow [docs/jenkins-setup.md](docs/jenkins-setup.md) for the `DevFlow` Multibranch Pipeline job, the
SonarQube credentials and the GitHub webhook.

### 6. Deploy and promote

Push to `develop` and confirm `http://<host>:30001` reports *environment: development*. Then promote
`develop → testing → staging → main`, approving the production deploy when the pipeline pauses.

---

## Design notes

**Why branch-driven deployment?** Manual environment selection is where configuration drift starts.
Binding the environment to the branch makes the deployment target a property of the code rather than of
whoever happened to run the job.

**Why a quality gate before the image build?** Failing on static analysis and coverage is far cheaper
than failing after an image has been built, scanned, pushed and deployed. The pipeline is ordered so
the cheapest checks fail first.

**Why a smoke test with automatic rollback?** A deploy can succeed at the Helm level and still leave a
service that does not serve traffic. Making the running service's health the pass condition closes that
gap, and an automatic rollback returns the namespace to its previous release without anyone being
paged.

**Why is production the only manual gate?** Every other environment is fully automated, which is the
point of the pipeline. Production is the one place where a human should confirm intent — and keeping
that gate in the pipeline, rather than in a runbook, means it cannot be skipped.

**Why namespaces plus quotas rather than one shared namespace?** Isolation by construction. A runaway
pod in staging cannot consume the capacity production needs, and the blast radius of a bad deploy stops
at the namespace boundary.

---

## Cost and clean-up

`t3.small` is **not** in the free tier. It costs roughly USD 0.02 per hour in `ap-south-1`, plus a small
charge for the Elastic IP and a few cents for S3 and CloudWatch.

- Between sessions, stop the instance from the EC2 console — the Elastic IP keeps the same address.
- To remove everything, run `terraform destroy` in `terraform/`, then empty the versioned state bucket
  in the S3 console and run `terraform destroy` in `terraform/bootstrap/`.

---

## Future enhancements

- Blue-green and canary deployments
- A managed registry (Amazon ECR) instead of the local registry
- Managed Kubernetes (EKS) in place of a self-managed cluster
- Slack / Discord deployment notifications
- `npm audit` and dependency scanning alongside the Trivy image scan
- Automated performance and load testing
- Multi-region deployment
