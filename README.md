# Custodian AI — Adaptive, Evidence-Based Exam Proctor

> **Fairness to Students > Privacy > Explainability > Simplicity > Scale.**  
> An adaptive AI exam proctoring platform that treats unexplained behaviour as **probabilistic evidence under uncertainty** — never as instant guilt.  
> Built by **Shiwani Yaduka** (BTech CSE, Lovely Professional University).

![Python](https://img.shields.io/badge/Python-3.11-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-Microservices-009688?logo=fastapi&logoColor=white)
![React](https://img.shields.io/badge/React-TypeScript%20%2B%20WASM-61DAFB?logo=react&logoColor=black)
![Kubernetes](https://img.shields.io/badge/AWS%20EKS-Kubernetes-326CE5?logo=kubernetes&logoColor=white)
![CloudFormation](https://img.shields.io/badge/IaC-AWS%20CloudFormation-FF9900?logo=amazonaws&logoColor=white)
![Trivy](https://img.shields.io/badge/Security-Trivy%20%2B%20Gitleaks%20%2B%20OIDC-1904DA)

---

## Table of Contents

1. [Why Custodian AI?](#1-why-custodian-ai)
2. [Interactive System Architecture](#2-interactive-system-architecture)
3. [How Bayesian Investigation Works](#3-how-bayesian-investigation-works)
4. [Risk Tier State Machine](#4-risk-tier-state-machine)
5. [DevSecOps & AWS EKS Pipeline](#5-devsecops--aws-eks-pipeline)
6. [Fairness Benchmark Results](#6-fairness-benchmark-results)
7. [Quickstart (Run Locally in 5 Commands)](#7-quickstart-run-locally-in-5-commands)
8. [Cloud Deployment & Observability](#8-cloud-deployment--observability)
9. [Repository Layout & Docs](#9-repository-layout--docs)

---

## 1. Why Custodian AI?

Traditional proctoring tools treat minor anomalies as instant violations: a 3-second glance away, a flickering webcam, or a sibling walking past can falsely flag or terminate an exam.

**Custodian AI** replaces brittle rules with a transparent, multi-stage evidence pipeline:
- **Edge-Only Privacy:** Computer vision (`MediaPipe Face Landmarker` via WebAssembly) and audio RMS energy (`Web Audio API`) run **inside the student's browser**. **Zero raw video or speech audio ever leaves the device.**
- **Decaying, Capped Channels:** Every sensor channel is strictly capped (`K_c = 40.0`) below the first warning threshold (`45.0`) and decays exponentially (`H = 240s`). A single noisy webcam or mic can **never** trigger a warning alone.
- **Bayesian Investigation Agent:** Ambiguous observations are held in escrow while an agent updates posteriors over `H = {ordinary, technical, deliberate}` using Expected Information Gain probes.
- **No Automatic Failing:** The highest possible system action is pausing the exam (`HELD`) and referring a corroborated, human-readable dossier to a faculty reviewer.

---

## 2. Interactive System Architecture

> *GitHub renders Mermaid diagrams interactively — pan, zoom, and inspect each service boundary.*

```mermaid
flowchart TD
    subgraph Browser["Student Browser (web/) — Edge-Only Processing"]
        Cam["Webcam"] --> MP["MediaPipe Face Landmarker (WASM)"]
        Mic["Microphone"] --> Audio["Web Audio API (RMS Volume)"]
        Win["Exam Window (Focus / Visibility)"]
        MP -->|"3D Pose & Gaze"| Batch["Feature Batcher (5 fps JSON — No Video!)"]
        Audio --> Batch
        Win --> Batch
    end

    Batch -->|"HTTPS via NGINX (:8080)"| GW["web / NGINX Reverse Proxy"]

    subgraph K8s["Kubernetes Namespace: custodian (EKS / Local)"]
        GW -->|"/api/capture/"| S1["1. capture-detect (:8001)\nBaseline Calibration & Signal Extraction"]
        GW -->|"/api/risk/"| S2["2. risk-engine (:8002)\nDecay (H=240s), Caps (K=40), Corroboration"]
        GW -->|"/api/investigator/"| S3["3. investigator (:8003)\nBayesian Agent & EIG Probe Selection"]
        GW -->|"/api/warn/"| S4["4. warn-escalate (:8004)\n2-Channel Gate & 6s Hysteresis"]
        GW -->|"/api/review/"| S5["5. review-report (:8005)\nEvidence Ledger, Student & Faculty APIs"]
        GW -->|"/grafana/"| Graf["Grafana (:3000)\nExam-Day Dashboards"]

        S1 --> S2
        S2 <-->|"Escrow & Multipliers"| S3
        S2 --> S4
        S4 --> S5

        Redis[("Redis (:6379)\nLive Session State")]
        PG[("PostgreSQL 16 (:5432)\nAppend-Only Evidence Ledger")]
        Prom["Prometheus (:9090)\nScrapes /metrics"]

        S2 <--> Redis
        S4 --> PG
        S5 <--> PG
        Prom -.->|"Scrape"| S1
        Prom -.->|"Scrape"| S2
        Prom -.->|"Scrape"| S3
        Prom -.->|"Scrape"| S4
        Prom -.->|"Scrape"| S5
        Graf -->|"PromQL"| Prom
    end
```

---

## 3. How Bayesian Investigation Works

Instead of immediately penalizing ambiguous signals, `risk-engine` escrows suspicious weight and asks `investigator` to run low-intrusion probes:

```mermaid
sequenceDiagram
    autonumber
    participant B as Student Browser (WASM)
    participant CD as capture-detect
    participant RE as risk-engine
    participant INV as investigator
    participant WE as warn-escalate
    participant RR as review-report (Ledger)

    B->>CD: Feature batch {gaze, head_pose, rms, focus}
    CD->>RE: Observation (signal, confidence, duration)
    alt Low confidence, recurring, or would raise tier
        RE->>INV: Escrow weight & open investigation case
        loop Up to 3 probes (or leading P(h) > 0.70)
            INV->>INV: Pick probe p* = argmax EIG / (1 + cost)
            INV->>INV: Bayes update P(h|e) over {ordinary, technical, deliberate}
        end
        INV-->>RE: Resolution multiplier (Tech=0, Ordinary=0.15, Inconclusive=0.4, Deliberate=1.0)
        INV->>RR: Log human-readable reasoning to student-visible ledger
    end
    RE->>WE: Total risk R(t) + contributing channels (m)
    WE->>WE: Check procedural gates (>=2 channels, 6s hysteresis)
    WE->>RR: Record warning / hold for human faculty review
```

---

## 4. Risk Tier State Machine

Good behaviour naturally lowers the score via exponential decay (`H = 240s`). Every tier transition requires the score to hold for **6 seconds** (hysteresis) to prevent alert flapping.

```mermaid
stateDiagram-v2
    [*] --> CLEAR: Session starts (0-24)
    CLEAR --> WATCHING: Score 25-44 (internal only)
    WATCHING --> CLEAR: Exponential decay
    WATCHING --> WARNED: Score 45-64 AND >=2 channels
    WARNED --> WATCHING: Decay below 45
    WARNED --> ELEVATED: Score 65-79 + strong evidence + 2 prior warnings (+10 min)
    ELEVATED --> WARNED: Decay below 65
    ELEVATED --> HELD: Score 80-100 + DELIBERATE resolution + 2 seen warnings
    HELD --> [*]: Exam paused & referred to human teacher (Never auto-fail)
```

### Core Risk Equations
- **Observation Weight:** $w_i = b_s \cdot c_i \cdot d_i \cdot r_i$ where $d_i = \text{clamp}\left(\frac{\tau_i - g_s}{f_s - g_s}, 0, 1\right)$ and $r_i = 1 + 0.35 \cdot \min(n - 1, 4)$
- **Channel Accumulator:** $A_c(t) = \min\left(K_c, \sum_{i \in c} w_i \cdot 2^{-(t - t_i)/H}\right)$ with $K_c = 40 < 45$
- **Corroborated Total Risk:** $R(t) = \min\left(100, \left[\sum_c A_c(t)\right] \cdot (1 + \lambda(m - 1))\right)$ with $\lambda = 0.20$

---

## 5. DevSecOps & AWS EKS Pipeline

Every commit passes automated testing, fairness regression, secret scanning, and container vulnerability scanning before touching AWS:

```mermaid
flowchart LR
    Dev["Push / PR to main"] --> CI

    subgraph CI["GitHub Actions: ci.yml"]
        direction TB
        Test["Pytest + Vitest + yamllint"]
        Fair["34-Scenario Fairness Gate"]
        Sec["Gitleaks Secret Scan"]
        Build["Docker Buildx (6 Slim Non-Root Images)"]
        Trivy["Trivy Scan (Fail on HIGH/CRITICAL)"]
        Test --> Build
        Fair --> Build
        Sec --> Build
        Build --> Trivy
    end

    Trivy -->|"Push on main"| GHCR["GitHub Container Registry (ghcr.io)"]

    GHCR -->|"Manual workflow_dispatch"| Deploy

    subgraph Deploy["GitHub Actions: deploy.yml (Zero Static Keys)"]
        OIDC["AWS OIDC -> IAM Role"] --> CFN["CloudFormation\nbaseline.yaml + cluster.yaml (c7i-flex.large)"]
        CFN --> EKS["Amazon EKS (custodian namespace)"]
        EKS --> Edge["edge.yaml (HTTPS Endpoint)"]
    end

    Deploy -->|"After demo"| Tear["teardown.yml\nDeletes cluster & edge stacks"]
```

---

## 6. Fairness Benchmark Results

Custodian AI includes a 34-scenario fairness regression suite (`fairness/`) covering brief glances, network drops, siblings walking by, failing webcams, low light, neurodivergent movement patterns, and true violations:

| Proctoring System | Innocent False Alarms (28 Scenarios) | Violations Caught (6 Scenarios) | Miss Rate |
|---|---|---|---|
| **Legacy Fixed-Threshold Baseline** | 25 / 28 (89.3%) | 6 / 6 (100.0%) | 0.0% |
| **Custodian AI Adaptive Engine** | **0 / 28 (0.0%)** | **6 / 6 (100.0%)** | **0.0%** |
| **Net Improvement** | **-89.3 percentage points false alarms** | **100% violation recall** | **0% misses** |

---

## 7. Quickstart (Run Locally in 5 Commands)

Requires **Python 3.11+** and **Node 20+** (no Docker or AWS account required for local development):

```powershell
# 1. Set up Python virtual environment and dependencies
python scripts/dev.py setup

# 2. Seed demo accounts (student1, student2, faculty1) and Demo Exam
python scripts/dev.py seed

# 3. Run unit and regression tests
python scripts/dev.py test

# 4. Run the 34-scenario fairness benchmark suite
python scripts/dev.py fairness

# 5. Start all 5 microservices and the React web app
python scripts/dev.py run
```

Open **`http://127.0.0.1:5173/`** in your browser. Press **`D`** on any exam screen to open the **Scenario Panel (DEMO MODE)** and replay scenarios in fast-forwarded virtual time.

To stop all local services:
```powershell
python scripts/dev.py stop
```

---

## 8. Cloud Deployment & Observability

1. **Deploy:** Trigger **Actions → Deploy** (`deploy.yml`) in GitHub. It authenticates via **AWS OIDC**, provisions the disposable EKS cluster (`infra/cluster.yaml` using Free-Tier–eligible `c7i-flex.large` nodes), deploys `k8s/01-data.yaml` through `k8s/04-monitoring.yaml`, and prints the live **HTTPS app URL** and **Grafana URL** (`/grafana/`) in the workflow summary.
2. **Prometheus (internal):** Exposed internally as `ClusterIP` on port `9090`. To inspect raw Prometheus locally:
   ```bash
   kubectl -n custodian port-forward svc/prometheus 9090:9090
   ```
3. **Teardown (Cost Safety):** Always run **Actions → Teardown** (`teardown.yml`) after your demo so the EKS control plane and nodes stop billing.

---

## 9. Repository Layout & Docs

```text
custodian-ai/
├── .github/workflows/   # ci.yml, deploy.yml, teardown.yml, debug-stack.yml
├── core/                # Core risk math, Bayesian investigator, procedural gates
├── docs/                # DEMO_SCRIPT.md, STATUS.md
├── fairness/            # 34-scenario fairness regression suite
├── infra/               # CloudFormation: baseline.yaml, cluster.yaml, edge.yaml
├── k8s/                 # Kubernetes manifests (data, services, web, monitoring)
├── scripts/             # dev.py local runner & seed.py
├── services/            # 5 FastAPI microservices (ports 8001-8005)
├── shared/              # Shared Pydantic config, logging, metrics, models
├── simulator/           # What-if policy simulator
└── web/                 # React + TypeScript + MediaPipe WASM frontend
```

- [docs/DEMO_SCRIPT.md](docs/DEMO_SCRIPT.md) — 10-minute live demonstration walkthrough script
- [docs/STATUS.md](docs/STATUS.md) — Architecture status and submission notes
- [AGENTS.md](AGENTS.md) — Project constitution, risk formulas, and engineering rules
