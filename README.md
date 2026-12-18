# SpendWise - Smart Expense Tracker


<p align="center">
  <img src="https://img.shields.io/badge/SpendWise-AI-6366F1?style=for-the-badge&logo=cashapp&logoColor=white" />
  <img src="https://img.shields.io/badge/DevOps-Project-00C7B7?style=for-the-badge" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white" />
  <img src="https://img.shields.io/badge/React-087EA4?style=for-the-badge&logo=react&logoColor=white" />
  <img src="https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white" />
  <img src="https://img.shields.io/badge/Express.js-303030?style=for-the-badge&logo=express&logoColor=white" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white" />
  <img src="https://img.shields.io/badge/Chart.js-FF6384?style=for-the-badge&logo=chartdotjs&logoColor=white" />
  <img src="https://img.shields.io/badge/Jest-C21325?style=for-the-badge&logo=jest&logoColor=white" />
  <img src="https://img.shields.io/badge/JWT-000000?style=for-the-badge&logo=jsonwebtokens&logoColor=white" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" />
  <img src="https://img.shields.io/badge/Jenkins-D24939?style=for-the-badge&logo=jenkins&logoColor=white" />
  <img src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Ansible-EE0000?style=for-the-badge&logo=ansible&logoColor=white" />
  <img src="https://img.shields.io/badge/Kubernetes-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white" />
  <img src="https://img.shields.io/badge/Docker_Compose-2496ED?style=for-the-badge&logo=docker&logoColor=white" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/REST_API-009688?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white" />
  <img src="https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black" />
</p>


SpendWise is a full-stack personal finance application for recording income and expenses, monitoring budgets, tracking savings goals, managing recurring payments, and reviewing spending insights. It includes an AI-assisted financial copilot with a deterministic offline mode, alongside a DevOps setup for containerization, CI, and Kubernetes deployment.

> **Project type:** Full-stack web application + DevOps deployment demonstration  
> **Runtime:** Node.js 20+  
> **Frontend:** React 18, Vite, Chart.js  
> **Backend:** Node.js, Express  
> **Containerization:** Docker, Docker Compose  
> **Automation and deployment:** Jenkins, GitHub Actions, Ansible, Kubernetes

---

## Contents

- [Overview](#overview)
- [Features](#features)
- [Technology Stack](#technology-stack)
- [Application Screenshot](#application-screenshot)
- [Architecture](#architecture)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
- [Environment Configuration](#environment-configuration)
- [Running with Docker](#running-with-docker)
- [Testing and Build](#testing-and-build)
- [CI/CD Pipeline](#cicd-pipeline)
- [Kubernetes Deployment](#kubernetes-deployment)
- [Ansible Deployment](#ansible-deployment)
- [Health Check and Useful Commands](#health-check-and-useful-commands)
- [API Overview](#api-overview)
- [Data Storage](#data-storage)
- [Security Notes](#security-notes)
- [Troubleshooting](#troubleshooting)

## Overview

SpendWise brings common personal-finance tasks into one dashboard. Users can maintain an income and expense ledger, understand where money is being spent, set category budgets, and monitor progress towards savings goals. The application also provides recurring-payment tracking and reports.

The repository demonstrates a complete application delivery workflow:

1. Develop the frontend and backend as separate Node.js projects.
2. Run automated backend tests and build the frontend.
3. Package the application into a multi-stage Docker image.
4. Run the application with Docker Compose.
5. Validate changes through GitHub Actions or Jenkins.
6. Deploy the container to Kubernetes directly or through Ansible.

## Features

### Personal finance

- **Dashboard:** View balance, income, expenses, savings rate, and budget usage.
- **Transactions:** Add, view, edit, delete, search, filter, sort, paginate, and export income or expense records.
- **Categories:** Review spending totals and category-wise distribution.
- **Budgets:** Set monthly category limits and monitor spending progress and alerts.
- **Savings goals:** Create goals, set target amounts and dates, and record contributions.
- **Recurring payments:** Maintain recurring income or payment entries and view upcoming items.
- **Reports and exports:** Review monthly information and export account or transaction data.
- **Settings:** Manage profile and application preferences.

### AI financial copilot

The copilot can answer questions using the user's stored financial records and provide spending-related suggestions.

- **Offline/demo mode:** Uses the application's deterministic calculations and does not require an external AI API key.
- **Live AI mode:** Can use a configured OpenAI-compatible chat-completions endpoint when an API key is supplied.
- The application distinguishes calculated account information from suggestions. AI-generated suggestions should not be treated as professional financial advice.

### DevOps capabilities

- Multi-stage Docker build for the frontend and backend.
- Docker Compose configuration for the application and a MySQL service.
- Backend health endpoint and Docker health check.
- Backend automated tests with Jest and Supertest.
- GitHub Actions workflow for tests, frontend build, and Docker health verification.
- Jenkins pipeline for checkout, dependency installation, testing, frontend build, and artifact archiving.
- Kubernetes manifests for namespace, configuration, secret, persistent volume claim, deployment, and service.
- Ansible role to render and apply Kubernetes resources.

## Technology Stack

| Area | Technologies |
|---|---|
| Frontend | React 18, Vite, Chart.js, react-chartjs-2, Lucide React |
| Backend | Node.js 20+, Express 4 |
| Authentication | JSON Web Tokens (JWT), bcryptjs |
| API and middleware | REST endpoints, CORS, Morgan, rate-limiting middleware |
| Application data | JSON files stored under `backend/data` by default |
| Testing | Jest, Supertest, Jest JUnit reporter |
| Containerization | Docker, Docker Compose |
| CI | GitHub Actions, Jenkins |
| Deployment | Kubernetes, Kustomize, Ansible |

## Application Screenshot

<!-- SCREENSHOT SPACE: Insert the SpendWise dashboard screenshot below. -->

![SpendWise application dashboard](docs/screenshots/spendwise-dashboard.png)

---

## Architecture

```text
                         User / Web Browser
                                |
                                | HTTP
                                v
                   React Frontend (Vite SPA)
                    Development: port 5173
                                |
                                | REST API requests
                                v
                     Express Backend (Node.js)
                           port 4000
                                |
              +-----------------+------------------+
              |                 |                  |
              v                 v                  v
       Authentication     Finance API routes   AI Copilot
         and JWT           and calculations    offline/live
              |                 |                  |
              +-----------------+------------------+
                                |
                                v
                    JSON file persistence
                       backend/data/

        Delivery and deployment around the application:
        GitHub Actions / Jenkins -> Docker image -> Kubernetes
                                              ^
                                              |
                                      Ansible automation
```

**Note:** The backend's current `store.js` implementation reads and writes JSON files. Although `docker-compose.yml` also defines a MySQL 8.0 service and database environment variables, the inspected application storage module does not connect to MySQL. Do not assume that application records are being persisted in MySQL without implementing and verifying that integration.

## Project Structure

```text
SpendWise/
├── .github/
│   └── workflows/
│       └── ci.yml                 # GitHub Actions pipeline
├── ansible/
│   ├── group_vars/all.yml         # Deployment variables
│   ├── inventory.ini              # Local Kubernetes inventory
│   ├── site.yml                   # Ansible playbook
│   └── roles/spendwise/           # Tasks, handlers, and templates
├── backend/
│   ├── src/
│   │   ├── middleware/            # Authentication and rate limiting
│   │   ├── routes/                # REST API route modules
│   │   ├── lib/                   # Finance and AI-related logic
│   │   ├── server.js              # Express application and server
│   │   └── store.js               # JSON file persistence
│   ├── data/                      # Runtime application data
│   ├── tests/                     # Backend tests
│   └── package.json
├── frontend/
│   ├── src/                       # React application and styles
│   ├── public/                    # Static assets
│   └── package.json
├── k8s/                           # Kubernetes manifests
├── scripts/                       # Environment and cluster helper scripts
├── docs/
│   └── screenshots/
│       └── spendwise-dashboard.png
├── Dockerfile                     # Multi-stage production image
├── docker-compose.yml             # Application and MySQL services
├── Jenkinsfile                    # Jenkins pipeline
├── package.json                   # Root convenience scripts
└── README.md
```

## Getting Started

### Prerequisites

For local development:

- Node.js **20 or later**
- npm **10 or later**
- Git

For container-based execution:

- Docker Desktop or Docker Engine
- Docker Compose plugin

### 1. Clone the repository

```bash
git clone https://github.com/manishdotin/SpendWise.git
cd spendwise-devops-main
```


### 2. Install dependencies

Run this command from the project root:

```bash
npm run install:all
```

This installs the backend and frontend dependencies using their lock files.

### 3. Start the backend

Open a terminal in the project root:

```bash
npm run dev --prefix backend
```

The Express API starts at:

```text
http://localhost:4000
```

### 4. Start the frontend

Open a second terminal in the project root:

```bash
npm run dev --prefix frontend
```

Open the Vite development URL:

```text
http://localhost:5173
```

The Vite configuration proxies `/api` and `/health` requests to the backend on port `4000`.

### 5. Create an account and load demo data

Register through the application. Use the application's demo-data action if you want sample transactions for exploring the dashboard. The backend also exposes an authenticated `POST /api/seed` endpoint; it only adds the sample records when the signed-in user has no existing transaction records.

## Environment Configuration

The repository includes `.env.example` as a configuration reference. Create a local `.env` file when using environment-based deployment configuration:

```bash
cp .env.example .env
```

On Windows PowerShell, use:

```powershell
Copy-Item .env.example .env
```

Set a strong, unique `JWT_SECRET` before running outside a local demonstration environment. Never commit `.env` or real credentials.

| Variable | Purpose | Example / default |
|---|---|---|
| `PORT` | Backend listening port | `4000` |
| `NODE_ENV` | Runtime environment | `development` or `production` |
| `JWT_SECRET` | Signs and verifies authentication tokens | Set your own secret |
| `DATA_DIR` | Directory for JSON application data | `backend/data` locally; `/app/backend/data` in container |
| `AI_API_KEY` | Optional key for live AI mode | Empty for offline/demo mode |
| `AI_API_URL` | AI chat-completions endpoint | `https://api.openai.com/v1/chat/completions` |
| `AI_MODEL` | Model identifier sent to the provider | `gpt-4o-mini` |
| `VITE_API_URL` | Optional frontend API base URL | Empty for the Vite proxy / same-origin setup |
| `DB_HOST`, `DB_PORT`, `DB_NAME`, `DB_USER`, `DB_PASSWORD` | MySQL service configuration in Compose | See `.env.example` |
| `MYSQL_ROOT_PASSWORD` | MySQL root password in Compose | Set a strong local value |

The `DB_*` and `MYSQL_ROOT_PASSWORD` settings configure the MySQL container in Docker Compose. They do not, by themselves, enable MySQL persistence in the current JSON-backed application store.

## Running with Docker

### Build the image

Run from the project root:

```bash
docker build -t spendwise:latest .
```

### Run the application container

```bash
docker run -d \
  --name spendwise-app \
  -p 4000:4000 \
  -e NODE_ENV=production \
  -e JWT_SECRET="replace-with-a-strong-secret" \
  -v spendwise-data:/app/backend/data \
  spendwise:latest
```

PowerShell users can run the command on one line:

```powershell
docker run -d --name spendwise-app -p 4000:4000 -e NODE_ENV=production -e JWT_SECRET="replace-with-a-strong-secret" -v spendwise-data:/app/backend/data spendwise:latest
```

Open `http://localhost:4000` after the container starts.

### Run with Docker Compose

Docker Compose starts the SpendWise application and the MySQL 8.0 service defined in `docker-compose.yml`:

```bash
docker compose up -d --build
```

Check the services and logs:

```bash
docker compose ps
docker compose logs -f app
```

Open:

```text
http://localhost:4000
```

Stop the services:

```bash
docker compose down
```

To also delete the named volumes and their stored data, use `docker compose down -v`. **This permanently removes the data stored in those volumes.**

## Testing and Build

Run backend tests from the project root:

```bash
npm test
```

The root test script runs the backend Jest test suite with coverage.

Build the frontend production bundle:

```bash
npm run build
```

The generated frontend files are written to `frontend/dist/`.

You can also run the commands directly inside each project:

```bash
npm test --prefix backend
npm run build --prefix frontend
```

## CI/CD Pipeline

### GitHub Actions

Workflow file: `.github/workflows/ci.yml`

The workflow runs for pushes and pull requests targeting `main` or `master`. It contains three jobs:

1. **Backend Test Suite & Coverage** — installs backend dependencies and runs the Jest tests.
2. **Frontend Production Build** — installs frontend dependencies and runs the Vite production build.
3. **Docker Build & Probe** — runs after the first two jobs succeed, builds the Docker image, starts a test container, and checks the `/health` endpoint.

### Jenkins

Pipeline file: `Jenkinsfile`

The Jenkins pipeline includes these stages:

1. Checkout source code and record the commit identifier.
2. Install backend and frontend dependencies.
3. Run backend Jest tests and publish test and coverage reports.
4. Build the frontend using Vite.
5. Archive the frontend build output as a compressed artifact.

**Jenkins setup requirements:** Configure a Jenkins NodeJS tool installation named `node20` to match the `Jenkinsfile`. The pipeline uses shell (`sh`) steps and therefore expects a compatible Unix-like Jenkins agent. Configure the required Jenkins plugins for NodeJS, JUnit, HTML publishing, and workspace cleanup. A webhook can be used instead of the configured SCM polling trigger.

## Kubernetes Deployment

The `k8s/` directory contains Kubernetes resources for:

| File | Purpose |
|---|---|
| `namespace.yaml` | Creates the `spendwise` namespace |
| `configmap.yaml` | Stores non-sensitive runtime configuration |
| `secret.yaml` | Defines JWT and optional AI credentials |
| `pvc.yaml` | Requests persistent storage for application data |
| `deployment.yaml` | Runs the SpendWise container with two replicas and health probes |
| `service.yaml` | Exposes the application inside the cluster |
| `kustomization.yaml` | Groups the manifests for `kubectl apply -k` |

### Requirements

- A working Kubernetes cluster
- `kubectl` configured to access the cluster
- A container image named `spendwise-ai:1.0.0` available to the cluster
- A StorageClass named `local-path` for the supplied PVC, or an updated PVC using a StorageClass available in your cluster

Build the image:

```bash
docker build -t spendwise-ai:1.0.0 .
```

For a local `kind` cluster, load the image into the cluster after building it:

```bash
kind load docker-image spendwise-ai:1.0.0
```

Apply the manifests:

```bash
kubectl apply -k k8s/
```

Check deployment status:

```bash
kubectl -n spendwise rollout status deployment/spendwise
kubectl -n spendwise get pods,deploy,svc,pvc -o wide
```

Access the service locally using port forwarding:

```bash
kubectl -n spendwise port-forward svc/spendwise 8081:80
```

Then open `http://localhost:8081`.

Before using the supplied Kubernetes Secret outside a local demonstration, replace its placeholder credentials. For real deployments, use a suitable secret-management solution rather than committing credentials to version control.

## Ansible Deployment

The Ansible playbook in `ansible/site.yml` deploys SpendWise resources to the Kubernetes cluster through `kubectl`.

### Requirements

- Ansible installed on the machine running the playbook
- `kubectl` installed and configured for the target cluster
- Kubernetes cluster already running
- The target container image available to the cluster

Run from the repository root:

```bash
ansible-playbook -i ansible/inventory.ini ansible/site.yml \
  -e app_replicas=3 \
  -e app_image=spendwise-ai:1.0.0
```

The role uses variables from `ansible/group_vars/all.yml` and templates in `ansible/roles/spendwise/templates/`. It renders resources into `ansible/.rendered/`, applies them to Kubernetes, waits for the rollout, and reports the resulting resources.

For deployments, provide secrets through environment variables instead of storing real values in source files:

```bash
export SPENDWISE_JWT_SECRET='replace-with-a-strong-secret'
export SPENDWISE_AI_API_KEY='your-provider-key'
```

The AI key is optional. On PowerShell, set environment variables with `$env:SPENDWISE_JWT_SECRET = '...'` and `$env:SPENDWISE_AI_API_KEY = '...'`.

## Health Check and Useful Commands

The application exposes a public health endpoint:

```bash
curl http://localhost:4000/health
```

Expected response shape:

```json
{
  "status": "ok",
  "time": "<ISO-8601 timestamp>"
}
```

Useful Docker commands:

```bash
docker ps
docker logs -f spendwise-app
docker stop spendwise-app
docker start spendwise-app
docker rm spendwise-app
```

Useful Kubernetes commands:

```bash
kubectl -n spendwise get all
kubectl -n spendwise describe deployment spendwise
kubectl -n spendwise logs deployment/spendwise
kubectl -n spendwise scale deployment/spendwise --replicas=3
kubectl -n spendwise rollout status deployment/spendwise
```

## API Overview

All API routes are prefixed with `/api`. Except for registration, login, and the public health endpoint, the application routes require authentication using the JWT bearer token.

| Method | Endpoint | Purpose |
|---|---|---|
| `GET` | `/health` | Public application health check |
| `POST` | `/api/auth/register` | Register a user |
| `POST` | `/api/auth/login` | Authenticate and receive a token |
| `GET` | `/api/auth/me` | Get the authenticated user |
| `GET`, `POST` | `/api/expenses` | List and create transactions |
| `PUT`, `DELETE` | `/api/expenses/:id` | Update or delete a transaction |
| `GET` | `/api/expenses/export` | Export transaction data as CSV |
| `GET` | `/api/expenses/meta/categories` | Retrieve available categories |
| `GET` | `/api/expenses/meta/payment-methods` | Retrieve payment methods |
| `GET` | `/api/stats` | Retrieve financial summary statistics |
| `GET` | `/api/stats/periods` | Retrieve period-based summaries |
| `GET`, `POST` | `/api/budgets` | List and create monthly budgets |
| `DELETE` | `/api/budgets/:id` | Delete a budget |
| `GET` | `/api/budgets/status/overview` | Retrieve budget usage and status |
| `GET` | `/api/budgets/suggestions` | Retrieve budget suggestions |
| `GET`, `POST` | `/api/goals` | List and create savings goals |
| `PUT`, `DELETE` | `/api/goals/:id` | Update or delete a savings goal |
| `POST` | `/api/goals/:id/contribute` | Add a contribution to a goal |
| `GET`, `POST` | `/api/recurring` | List and create recurring entries |
| `GET` | `/api/recurring/upcoming` | Retrieve upcoming recurring entries |
| `POST` | `/api/recurring/:id/skip` | Skip a recurring cycle |
| `DELETE` | `/api/recurring/:id` | Delete a recurring entry |
| `GET` | `/api/ai/status` | Check AI mode/status |
| `POST` | `/api/ai/chat` | Send a copilot message |
| `GET`, `PUT` | `/api/settings` | Read or update preferences |
| `PUT` | `/api/settings/profile` | Update profile information |
| `GET` | `/api/settings/export-all` | Export account data as JSON |
| `DELETE` | `/api/settings/data` | Delete the user's application data |
| `GET` | `/api/system/health` | Retrieve authenticated system health information |
| `GET` | `/api/system/info` | Retrieve system information |
| `POST` | `/api/seed` | Add demo records when the user has no transactions |

Protected endpoints expect the token in the request header:

```http
Authorization: Bearer <your-jwt-token>
```

For request fields, filters, pagination options, and response schemas, refer to the corresponding route files under `backend/src/routes/`.

## Data Storage

The default storage implementation is file-based. JSON files are written under `backend/data/` (or the directory supplied through `DATA_DIR`). In Docker, the application volume is mounted at `/app/backend/data` so records can survive container replacement.

Back up the data directory or Docker volume before maintenance. Do not delete the volume unless you intend to remove the stored application data.

The Compose file also starts MySQL 8.0 and declares database-related environment variables. The current backend storage module uses JSON files rather than a MySQL driver, so the MySQL service is infrastructure included in the Compose demonstration and is not currently the application's active record store.

## Security Notes

- Passwords are hashed with `bcryptjs` rather than stored as plain text.
- Protected API routes use JWT authentication.
- The backend includes authentication and rate-limiting middleware.
- Keep JWT secrets and AI provider keys on the server; never place them in frontend source code.
- Use unique, strong secrets and rotate them if exposed.
- Do not commit `.env`, production credentials, or real user data.
- Use HTTPS and an appropriate secret-management solution in production.
- This repository is an educational/demo project. Review and harden authentication, authorization, storage, backups, and deployment settings before handling real financial information.

## Troubleshooting

| Problem | What to check |
|---|---|
| Frontend cannot reach the API | Confirm the backend is running on port `4000`; check the Vite proxy configuration. |
| Port `4000` or `5173` is already in use | Stop the process using the port or configure a different port. |
| Docker container exits | Run `docker logs spendwise-app` or `docker compose logs app` and inspect the error. |
| Health check fails | Confirm the container is running and that `http://localhost:4000/health` responds. |
| Kubernetes pod is pending | Check PVC status, StorageClass availability, and cluster capacity. |
| Kubernetes image pull error | Make sure the image tag matches the Deployment and that the image is available to the cluster. |
| Ansible cannot apply manifests | Check Ansible installation, `kubectl` context, cluster access, and required variables. |
| Live AI responses are unavailable | Check `AI_API_KEY`, `AI_API_URL`, `AI_MODEL`, and provider access; offline mode works without the key. |

---

## Project Summary

SpendWise combines personal expense management with a practical DevOps workflow. The project demonstrates a React and Express application, REST API development, authentication, automated testing, Docker packaging, CI/CD automation, and Kubernetes deployment managed directly or through Ansible.
