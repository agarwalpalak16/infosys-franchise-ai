# FranchiseOps AI – Intelligent Franchise Operations Platform

An AI-powered franchise operations management platform designed to streamline franchise operations, automate business workflows, monitor outlet performance, and support data-driven decision-making through intelligent AI agents and an AI Copilot.

**Project:** FranchiseOps AI  
**Internship:** Infosys Springboard Internship 7.0  
**Repository:** infosys-franchise-ai

---

## About the Project

FranchiseOps AI is a centralized intelligent platform developed to simplify and improve the management of franchise businesses.

Managing multiple franchise outlets involves several operational challenges, including inventory management, workforce coordination, sales monitoring, approval workflows, customer feedback, and business performance analysis.

FranchiseOps AI addresses these challenges by bringing essential operational activities together into a unified platform powered by automation, analytics, AI agents, and intelligent assistance.

The platform provides administrators and franchise managers with operational visibility, actionable insights, and tools to make better business decisions.

## Key Features

### 1. Command Center
- Centralized franchise operations dashboard.
- Outlet-wise performance monitoring.
- Business KPIs and operational metrics.
- Interactive maps and data visualizations.
- Real-time operational monitoring.

### 2. AI Copilot
- Natural-language interaction for business queries.
- SQL-powered analytical responses.
- Retrieval-Augmented Generation (RAG).
- Knowledge-based question answering.
- Context-aware responses and source references.
- Intelligent business insights.

### 3. Multi-Agent System

The platform includes eight specialized AI agents:

| Agent | Responsibility |
|---|---|
| Outlet Agent | Outlet performance monitoring |
| Inventory Agent | Inventory and stock monitoring |
| Workforce Agent | Workforce-related operations |
| Marketing Agent | Marketing performance insights |
| Audit Agent | Operational audit monitoring |
| Feedback Agent | Customer feedback analysis |
| Anomaly Agent | Identification of unusual patterns |
| Digest Agent | Operational summaries |

### 4. Inventory Management
- Stock monitoring.
- Inventory-related alerts.
- Replenishment insights.
- Inventory performance analysis.

### 5. Workforce Management
- Workforce monitoring.
- Staff-related operational insights.
- Workforce performance visualization.

### 6. Approval Management
- Centralized approval workflows.
- Pending approval monitoring.
- Role-based approval handling.

### 7. Digital Twin & Simulation
- Interactive business simulations.
- What-if scenario analysis.
- Outlet performance simulations.
- Decision-support insights.

### 8. Security & Access Management
- JWT-based authentication.
- Role-Based Access Control (RBAC).
- Admin, Store Manager and Staff access.
- Outlet-level data isolation.
- Sensitive information masking.

---

## Technology Stack

| Category | Technologies |
|---|---|
| Backend | Python, FastAPI, Uvicorn |
| Frontend | HTML, CSS, JavaScript |
| Database | SQLite, SQL |
| AI & ML | Transformers, Sentence Transformers |
| AI Architecture | RAG, Hybrid Retrieval, AI Agents |
| LLM | Qwen2.5 |
| Translation | NLLB-200 |
| Data Visualization | ECharts, Leaflet |
| Deployment | Docker, Docker Compose |
| GPU Acceleration | NVIDIA CUDA |
| Testing | Python, Functional and Regression Testing |

---

## Project Development – Milestones

The project was developed incrementally through four milestones.

### Milestone 1 – Project Foundation
Initial project development and establishment of the franchise operations platform.

**Deliverables:**
- Initial project implementation.
- Project notebook.
- Supporting screenshots.
- Milestone documentation.

### Milestone 2 – Feature Development
Further development and enhancement of the FranchiseOps AI platform.

**Deliverables:**
- Updated project implementation.
- Feature development.
- Supporting screenshots.
- Milestone documentation.

### Milestone 3 – Intelligent Franchise Operations
Further development of the intelligent franchise operations platform.

**Deliverables:**
- Updated application implementation.
- AI-powered operational capabilities.
- Supporting screenshots.
- Milestone documentation.

### Milestone 4 – Dockerized Deployment & AI Copilot Hardening

The fourth milestone focuses on deployment, application reliability, hardware-aware AI execution, and enhanced AI Copilot capabilities.

**Major Deliverables:**
- Docker and Docker Compose deployment.
- CPU and NVIDIA GPU deployment configurations.
- Hardware-aware AI execution modes: FULL, LITE, OFF and AUTO.
- Enhanced AI Copilot with SQL analytics and RAG.
- Eight specialized operational agents.
- Validated knowledge dataset containing 233 questions.
- Security and RBAC validation.
- Regression and functional testing.
- Docker implementation and verification reports.

For detailed documentation, refer to the `Milestone4/README.md` file.

---

## System Architecture

The platform follows a modular architecture consisting of the following components:

1. **Frontend Layer:** Provides dashboards, operational interfaces, visualizations and AI Copilot interaction.
2. **Backend Layer:** FastAPI-based application that manages APIs, business logic and application services.
3. **Database Layer:** SQLite-based data storage and operational information management.
4. **AI Agent Layer:** Specialized agents for different franchise operational activities.
5. **AI Copilot Layer:** Combines taught knowledge, SQL analytics, hybrid RAG retrieval and optional LLM capabilities.
6. **Simulation Layer:** Supports digital twin and what-if scenario analysis.
7. **Deployment Layer:** Docker-based containerization with CPU and NVIDIA GPU configurations.

---

## Milestone 4 – Testing & Validation

The following results are documented in the Milestone 4 test reports.

| Test Category | Result |
|---|---|
| Copilot Benchmark | 94.7% in-scope pass rate |
| Security & RBAC | 13/13 passed |
| Regression Testing | 32/32 passed |
| Functional Testing | 40/41 passed |
| Hardware Mode Resolution | 20/20 passed |
| AI Agents & Simulators | Verified |

**Testing Notes:**
- One Hindi benchmark question was blocked because NLLB translation was unavailable in OFF mode.
- FULL and LITE live model execution was blocked on the tested host due to hardware limitations.
- One functional test was separately verified after encountering a temporary HTTP rate limit.

Refer to the Milestone 4 test reports for detailed results.

---

## Repository Structure

```text
infosys-franchise-ai/
│
├── Milestone1/
│   ├── screenshots/
│   ├── INFOSYS_INTERN.ipynb
│   └── README.md
│
├── Milestone2/
│   ├── screenshots/
│   ├── Project Files
│   └── README.md
│
├── Milestone3/
│   ├── Screenshots/
│   ├── Project Files
│   └── README.md
│
├── Milestone4/
│   ├── app/
│   ├── tests/
│   │   └── results/
│   ├── Dockerfile
│   ├── docker-compose.yml
│   ├── docker-compose.gpu.yml
│   ├── entrypoint.sh
│   ├── requirements.txt
│   ├── .env.example
│   ├── .dockerignore
│   └── README.md
│
├── LICENSE
└── README.md
```

---

## Installation & Execution

### Prerequisites
- Python 3.11
- Docker Desktop
- Docker Compose
- Git

### Run Milestone 4 Using Docker

Navigate to the Milestone 4 directory:

```bash
cd Milestone4
```

Create your environment configuration:

```bash
cp .env.example .env
```

Configure the required environment variables in `.env`.

Build the Docker image:

```bash
docker compose build
```

Start the application:

```bash
AI_MODE=auto IMPORT_VALIDATED_TAUGHT=1 docker compose up -d
```

Open the application in your browser:

```text
http://localhost:8000
```

Check application health:

```text
http://localhost:8000/api/health
```

For NVIDIA GPU deployment and other hardware configurations, refer to the Milestone 4 README.

---

## Documentation

Each milestone has its own README containing milestone-specific implementation details.

| Milestone | Documentation |
|---|---|
| Milestone 1 | `Milestone1/README.md` |
| Milestone 2 | `Milestone2/README.md` |
| Milestone 3 | `Milestone3/README.md` |
| Milestone 4 | `Milestone4/README.md` |

Milestone 4 also includes Docker implementation reports, build reports, hardware mode reports, functional testing reports, benchmark results, and verification screenshots.

---

## Project Contributors

Developed collaboratively as part of the **Infosys Springboard Internship 7.0** project.

---

## License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.

---

**FranchiseOps AI – Making Franchise Operations Smarter Through AI, Automation and Analytics.**
