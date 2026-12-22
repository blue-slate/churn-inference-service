# Churn Inference Service

[![Tests](https://github.com/blue-slate/churn-inference-service/actions/workflows/tests.yml/badge.svg?branch=main)](https://github.com/blue-slate/churn-inference-service/actions/workflows/tests.yml)
[![Build](https://github.com/blue-slate/churn-inference-service/actions/workflows/build.yml/badge.svg?branch=main)](https://github.com/blue-slate/churn-inference-service/actions/workflows/build.yml)
[![Deploy](https://github.com/blue-slate/churn-inference-service/actions/workflows/deploy.yml/badge.svg?branch=main)](https://github.com/blue-slate/churn-inference-service/actions/workflows/deploy.yml)
[![GitHub Release](https://img.shields.io/github/v/release/blue-slate/churn-inference-service)](https://github.com/blue-slate/churn-inference-service/releases/latest)

## Overview

This project is a production-inspired MLOps service for customer churn prediction.

It exposes a machine learning model through a **FastAPI application**, packages the service with **Docker**, provisions infrastructure with **Terraform**, and uses **GitHub Actions** for **CI/CD**. It also integrates **Prometheus and Grafana** for monitoring, reflecting real-world deployment and security practices.

The goal is not to build the most complex model, but to demonstrate how an ML service can be structured, deployed, monitored, and maintained in a clean and professional way.

**Tech stack:** FastAPI · scikit-learn · Docker · GitHub Actions · Terraform · AWS EC2 · Prometheus · Grafana

## Contents

- [Overview](#overview)
- [Architecture](#architecture)
- [Run locally](#run-locally)
  - [Prerequisites](#prerequisites)
  - [Quickstart](#quickstart)
  - [Verify the service](#verify-the-service)
  - [API Endpoints](#api-endpoints)
- [Security](#security)
- [Monitoring](#monitoring)
- [Roadmap and Future Improvements](#roadmap-and-future-improvements)

## Architecture

![Architecture diagram](docs/architecture-diagram.svg)

The project implements a simple **end-to-end ML service**, with a deployment flow inspired by real-world production setups.

- **FastAPI** exposes the prediction API and operational endpoints.
- A **scikit-learn pipeline** is loaded by the service to generate predictions.
- **Docker** packages the application into a container.
- **GitHub Actions** handles CI/CD tasks, including testing, linting, image builds, and deployment.
- **Terraform** provisions the AWS infrastructure.
- The service runs on an **AWS EC2 instance**.
- **Prometheus** scrapes application metrics.
- **Grafana** visualizes service health and performance through dashboards.

At a high level, the system covers the full lifecycle of an ML service: packaging, deployment, delivery, monitoring, and basic production reliability practices.

## Run locally

### Prerequisites

- Git
- Docker
- Make 4.3+
- Python 3.11+ (only required for running the application outside Docker)

### Quickstart

Clone the repository and start the API:

```bash
git clone https://github.com/blue-slate/churn-inference-service.git
cd churn-inference-service

make docker-build
make docker-run
```

Alternatively, run the application directly with Python and Uvicorn:

```bash
make install
make run
```

### Verify the service

**Health check:**

```bash
curl http://localhost:8000/health
```

**Prediction request:**

```bash
curl -X POST \
  http://localhost:8000/predict \
  -H 'accept: application/json' \
  -H 'Content-Type: application/json' \
  -d '{
    "gender": "Female",
    "SeniorCitizen": 0,
    "Partner": "Yes",
    "Dependents": "No",
    "tenure": 1,
    "PhoneService": "No",
    "MultipleLines": "No phone service",
    "InternetService": "DSL",
    "OnlineSecurity": "No",
    "OnlineBackup": "Yes",
    "DeviceProtection": "No",
    "TechSupport": "No",
    "StreamingTV": "No",
    "StreamingMovies": "No",
    "Contract": "Month-to-month",
    "PaperlessBilling": "Yes",
    "PaymentMethod": "Electronic check",
    "MonthlyCharges": 29.85,
    "TotalCharges": 29.85
  }'
```

### API Endpoints

The API exposes the following endpoints:

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/health` | Checks the API's health status. |
| `POST` | `/predict` | Generates predictions from input data. |
| `GET` | `/model-info` | Retrieves information about the loaded ML model. |
| `GET` | `/metrics` | Exposes application metrics for Prometheus monitoring. |

For interactive API documentation and request schemas, visit `/docs` (Swagger UI) or `/redoc` (ReDoc) while the API is running.

## Security

The project incorporates several security measures:

- **Secrets management:** Secrets used by the CI pipeline are stored in GitHub Secrets and injected at runtime, keeping them out of the source code.
- **AWS authentication:** OIDC is used to authenticate CI workflows with AWS, avoiding long-lived AWS credentials in the repository.
- **Vulnerability scanning:** The CI pipeline scans Python dependencies for known vulnerabilities and uses Trivy to scan the Docker image.

## Monitoring

> **Note:** Monitoring is currently implemented in the local development stack. Integration with the deployed environment is still pending.

The application exposes Prometheus metrics through the `/metrics` endpoint. A Docker Compose configuration is provided to run Prometheus and Grafana locally.

This allows the collection and visualization of key API signals, including request volume, latency, error rates, and service health.

**Example Grafana dashboard from the local monitoring stack:**

![Grafana dashboard](docs/grafana-example-dashboard.png)

### Local setup

Start the monitoring stack with:

```bash
cd api/monitoring
docker compose up -d
```

Grafana uses the default credentials in the local environment.

The next step is to integrate the monitoring components into the deployed environment and add persistent storage for time-series data retention.

## Roadmap and Future Improvements

Future improvements will focus on reliability, scalability, and safer delivery practices:

- Finalize monitoring integration in the deployed environment and add structured logging.
- Add post-deployment smoke tests to validate application health and core prediction flows.
- Introduce automatic rollbacks when a new version fails smoke tests.
- Implement auto-scaling to improve elasticity under changing traffic conditions.
- Apply additional security hardening across infrastructure, runtime, and configuration management.
- Deploy the service on Kubernetes to support more advanced orchestration patterns.
- Implement advanced alerting for failures, latency degradation, and service instability.
- Explore canary deployments for safer, progressive rollouts.

These improvements would strengthen the project's operational maturity while keeping the architecture aligned with real-world MLOps and DevOps practices.
