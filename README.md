# 🚀 DevLaunch IDP: Enterprise Internal Developer Platform (IDP)

[![GitHub License](https://img.shields.io/github/license/jaiminpanchal2002/DevLaunch-IDP?style=flat-square&color=blue)](LICENSE)
[![Platform Engineering Year](https://img.shields.io/badge/Platform%20Engineering-2026%20Standard-brightgreen?style=flat-square)](https://github.com/jaiminpanchal2002/DevLaunch-IDP)
[![Docker Ready](https://img.shields.io/badge/Docker-Supported-blue?style=flat-square&logo=docker)](https://www.docker.com/)
[![Kubernetes Ready](https://img.shields.io/badge/Kubernetes-Kind-blue?style=flat-square&logo=kubernetes)](https://kubernetes.io/)

An advanced, enterprise-grade Internal Developer Platform (IDP) built on **Spotify's Backstage** framework. This platform offers a developer self-service portal that scaffolds, publishes, and deploys a complete microservice stack (Source Code, Dockerfile, GitHub Actions CI, Helm Chart, ArgoCD GitOps Application, and Grafana Dashboards) in one click.

> [!TIP]
> **Recruiter & Engineering Managers**: Check out our dedicated business-centric deep-dive in the [Case Study](file:///e:/DevLaunch-IDP/docs/case_study.md) to understand the business challenges, solutions, and engineering results of this platform.

---

## 🗺️ System Diagrams

### 1. Overall System Architecture
How developers interact with the Backstage Portal to trigger automated code generation and local GitOps deployment.

```mermaid
graph TD
    subgraph Control Plane [Platform Control Plane]
        Dev([Developer]) -->|Forms Input| Backstage[Backstage Portal]
        Backstage -->|Scaffolder Engine| GitOpsRepo[GitHub Service Repository]
        Backstage -->|Catalog Registry| Catalog[Catalog Database]
    end

    subgraph CI/CD [Continuous Integration]
        GitOpsRepo -->|Webhook Trigger| GHA[GitHub Actions]
        GHA -->|Build & Lint| DockerBuild[Docker Build]
        DockerBuild -->|Publish Image| Registry[GitHub Container Registry / Local]
    end

    subgraph Cluster [Kubernetes Run-Time Engine]
        Argo[ArgoCD Controller] -->|Pulls Helm Chart| GitOpsRepo
        Argo -->|Deploys Resources| K8s[Kind Cluster]
        K8s -->|Runs Pods| Microservice[Node.js Express Service]
        Prom[Prometheus] -->|Scrapes /metrics| Microservice
        Grafana[Grafana Dashboard] -->|Queries| Prom
    end
```

### 2. Deployment Topology
How containers and tools are mapped onto the local Kind cluster.

```mermaid
graph LR
    subgraph Host OS [Developer Machine]
        Docker[Docker Desktop / WSL2]
        PortForward8080[Host Port 8080] -->|Port-Forward| ArgoCDServer[ArgoCD Server UI]
        PortForward3001[Host Port 3001] -->|Port-Forward| GrafanaServer[Grafana Dashboard]
        PortForward9090[Host Port 9090] -->|Port-Forward| PromServer[Prometheus UI]
    end

    subgraph Docker Network [Kind Node Container]
        subgraph Namespace: argocd
            ArgoCDServer
        end
        subgraph Namespace: monitoring
            PromServer --> GrafanaServer
        end
        subgraph Namespace: default
            Pods[App Replica Pods]
        end
    end
```

### 3. API Request & Scraping Flow
How client traffic and monitoring metrics flow to and from the deployed microservice.

```mermaid
graph TD
    Client([HTTP Clients / Web]) -->|Port 80/443| Ingress[Kubernetes Ingress]
    Ingress -->|Forwards API| Service[ClusterIP Service]
    Service -->|Load Balances| Pod1[App Pod Replica 1]
    Service -->|Load Balances| Pod2[App Pod Replica 2]

    subgraph Pods [Application Pods]
        Pod1 -->|Exposes /metrics| PromScraper[Prometheus Operator]
        Pod2 -->|Exposes /metrics| PromScraper
    end

    PromScraper -->|Feeds Data| Grafana[Grafana Metrics Panel]
```

---

## 📂 Folder Structure

The repository is structured as a yarn monorepo to house both the Backstage developer portal control plane and the templates skeleton.

```text
E:\DevLaunch-IDP
├── .github/                 # GitHub workflows configuration
├── backlog/                 # Project planning logs (Private)
├── docs/
│   └── case_study.md        # Recruiters Case Study Narrative
├── examples/                # Default Backstage entities configurations
├── packages/
│   ├── app/                 # React frontend for Backstage Portal
│   └── backend/             # Node.js backend configuration for Backstage
├── plugins/                 # Backstage plugins directory
├── template/
│   ├── template.yaml        # Scaffolder Form & Action Definition
│   └── skeleton/            # Scaffolding payload (the Golden Path codebase)
│       ├── .github/         # Generated CI workflow
│       ├── argocd/          # Generated GitOps Application manifest
│       ├── grafana/         # Preconfigured dashboard JSON
│       ├── helm/            # Customizable Helm deployment charts
│       ├── Dockerfile       # Multi-stage production Docker build
│       ├── index.js         # Express App with Prometheus instrumentation
│       └── package.json     # Node script configuration
├── app-config.yaml          # Main Backstage Catalog settings
├── setup-infra.ps1          # Unified Kubernetes & Stack bootstrap script
└── yarn.lock
```

---

## ⚙️ Tech Stack Matrix

| Layer | Technology | Detail |
| :--- | :--- | :--- |
| **Portal Control Plane** | React, TypeScript, Node.js | Backstage CLI-managed monorepo. |
| **Runtime Cluster** | Kubernetes (Kind), Docker | Isolated local cluster running container nodes. |
| **GitOps** | ArgoCD Helm Chart | Manages automated state synchronization and reconciliation. |
| **CI/CD** | GitHub Actions | Configured to perform testing, code quality checks, and builds. |
| **Observability** | Prometheus, Grafana | Visualizes request rates, duration histograms, and system load. |

---

## 🚀 Installation & Local Run Guide

### 1. System Setup
Ensure **Docker Desktop** is open and running on your system.

### 2. Configure GitHub Credentials
In the root directory, create a file named `app-config.local.yaml` to store your GitHub Personal Access Token (this file is automatically ignored by Git):
```yaml
integrations:
  github:
    - host: github.com
      token: ghp_YourPersonalAccessTokenHere
```

### 3. Bootstrap Kubernetes & Dependencies
Open Windows PowerShell (Run as Administrator) and execute:
```powershell
powershell -ExecutionPolicy Bypass -File ./setup-infra.ps1
```
This automated script will verify, download, and configure Kind, Helm charts, ArgoCD, Prometheus, and Grafana.

### 4. Start the Portal
Run the dev server:
```powershell
node .yarn/releases/yarn-4.4.1.cjs start
```
Once Webpack finishes compiling, open **`http://localhost:3000/create`** to launch the self-service form.

---

## 📡 Scaffolded Application API Documentation

Every microservice provisioned by our template exposes a standardized REST API and metrics payload:

### `GET /`
Returns the status, service metadata, and dynamic timestamp.
* **Response (JSON)**:
  ```json
  {
    "status": "healthy",
    "message": "Welcome to my-cool-service!",
    "description": "My first service",
    "timestamp": "2026-07-05T21:47:00.000Z"
  }
  ```

### `GET /api/users`
Mock payload database simulation.
* **Response (JSON)**:
  ```json
  [
    { "id": 1, "name": "Alice" },
    { "id": 2, "name": "Bob" }
  ]
  ```

### `GET /metrics`
Exposes system-level Node metrics (GC, memory load) and app-level tracking (HTTP request duration buckets, hit counts) in Prometheus text format.

---

## 🧪 Testing & CI/CD Strategy

Our scaffolder templates promote a **quality-first golden path**. Every created service comes equipped with:
1. **Unit Testing**: Configured via Jest/Mocha to validate business logic.
2. **API Verification Tests**: Checks status codes on all active HTTP endpoints.
3. **CI Pipeline (GitHub Actions)**:
   * **Linting & Code Quality**: Enforces styling standards.
   * **Test Checks**: Prevents commits with failing tests from merging.
   * **Docker Build Verification**: Runs container builds locally to confirm dependency compliance.

---

## 🗺️ Roadmap
- [ ] Add support for Python / FastAPI template scaffolding.
- [ ] Implement secure container registry push step inside GHA workflows using repository secrets.
- [ ] Integrate Kustomize overlays for Dev/Staging/Production environments.
- [ ] Add alert notifications to Slack/Discord via Prometheus Alertmanager.

---

## 📄 License
Licensed under the [MIT License](LICENSE).
