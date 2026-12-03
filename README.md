# 🚀 End-to-End Kubernetes DevSecOps Project

A containerized React Tetris application deployed on Kubernetes, with an automated DevSecOps pipeline, container security hardening, vulnerability scanning, and GitOps-based continuous delivery.

[![DevSecOps CI Pipeline](https://img.shields.io/badge/CI%2FCD-GitHub%20Actions-blue)](https://github.com/Amansingh651/End-to-End-Kubernetes-DevSecOps-Tetris-Project/actions)
![Docker](https://img.shields.io/badge/Docker-Containerization-blue)
![Kubernetes](https://img.shields.io/badge/Kubernetes-Orchestration-326CE5)
![Helm](https://img.shields.io/badge/Helm-Package%20Management-0F1689)
![Argo CD](https://img.shields.io/badge/Argo%20CD-GitOps-orange)
![Trivy](https://img.shields.io/badge/Trivy-Security%20Scanning-1904DA)

## 📌 Project Overview

This project demonstrates an end-to-end DevSecOps workflow for a React-based Tetris application.

It integrates application building, Docker image creation, automated security scanning, multi-platform image publishing, Kubernetes deployment configuration, and GitOps-based delivery using Argo CD.

Security is integrated throughout the CI/CD workflow rather than treated as a final step.

## 🏗️ Architecture

```text
Developer
    |
    v
GitHub Repository
    |
    v
GitHub Actions CI/CD
    |
    +---- Gitleaks (Secret Scanning)
    |
    +---- Checkov (Kubernetes/Helm Security)
    |
    +---- npm Build
    |
    +---- Trivy (Filesystem Scanning)
    |
    +---- Docker Build
    |
    +---- Trivy (Image Scanning)
    |
    v
Multi-platform Docker Image
    |
    v
GitHub Container Registry (GHCR)
    |
    v
Helm Chart / Kubernetes
    |
    v
Argo CD GitOps Delivery
    |
    v
Tetris Application
```

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| React.js | Frontend application |
| Docker | Containerization |
| GitHub Actions | CI/CD automation |
| GitHub Container Registry | Container image storage |
| Kubernetes | Container orchestration |
| Helm | Kubernetes package management |
| Argo CD | GitOps continuous delivery |
| Trivy | Filesystem and image vulnerability scanning |
| Gitleaks | Secret detection |
| Checkov | Infrastructure configuration security scanning |

## 🔐 Security Implementation

This project incorporates multiple security practices:

- **Secret Scanning:** Gitleaks checks the repository for exposed credentials and secrets.
- **Kubernetes Configuration Scanning:** Checkov analyzes Helm configurations for security misconfigurations.
- **Filesystem Scanning:** Trivy scans project files for vulnerabilities, secrets, and misconfigurations.
- **Container Image Scanning:** Trivy scans the built Docker image for vulnerabilities.
- **Non-root Container:** The application uses the Nginx unprivileged image.
- **Container Hardening:** Privilege escalation is disabled, the root filesystem is read-only, and unnecessary Linux capabilities are dropped.
- **Pod Security:** Kubernetes security context uses a non-root user and the RuntimeDefault seccomp profile.
- **Resource Management:** CPU and memory requests and limits are configured.
- **Temporary Storage:** A dedicated writable `/tmp` volume supports the read-only container filesystem.

## ⚙️ CI/CD Pipeline

The GitHub Actions workflow automates the following stages:

1. Checks out the source code.
2. Scans the repository for exposed secrets using Gitleaks.
3. Scans Helm configurations using Checkov.
4. Installs dependencies and builds the React application.
5. Performs filesystem security scanning with Trivy.
6. Builds the Docker image.
7. Scans the Docker image with Trivy.
8. Authenticates with GitHub Container Registry.
9. Builds and publishes multi-platform images for `linux/amd64` and `linux/arm64`.

The workflow is triggered by pushes and pull requests targeting the `master` branch, and can also be started manually.

## ☸️ Kubernetes and GitOps

The project uses Kubernetes manifests packaged as a Helm chart.

Argo CD monitors the configured Git repository and Helm chart path. It reconciles the Kubernetes application state with the configuration stored in Git.

This demonstrates GitOps principles, including declarative configuration and automated synchronization.

## 🐳 Container Image

The application image is published to GitHub Container Registry:

**Image:** `ghcr.io/amansingh651/tetris-v1:latest`

The image is built for both AMD64 and ARM64 architectures.

## 📂 Repository Structure

```text
.
├── .github/
│   └── workflows/
│       └── devsecops.yml
│
├── Tetris-V1/
│   ├── Dockerfile
│   └── React application source
│
├── tetris/
│   ├── Chart.yaml
│   ├── values.yaml
│   └── templates/
│
└── README.md
```

## 🚀 Getting Started

### Prerequisites

- Git
- Docker
- Kubernetes cluster (for deployment)
- kubectl
- Helm

### Clone the repository

```bash
git clone https://github.com/Amansingh651/End-to-End-Kubernetes-DevSecOps-Tetris-Project.git

cd End-to-End-Kubernetes-DevSecOps-Tetris-Project
```

### Validate the Helm chart

```bash
helm lint ./tetris
```

This checks the Helm chart for common errors.

### Render Kubernetes manifests

```bash
helm template tetris-gitops ./tetris
```

This renders the Kubernetes resources without deploying them.

For actual deployment, configure a Kubernetes cluster and Argo CD according to your environment.

## 🎯 Key Learning Outcomes

- Building automated DevSecOps pipelines.
- Integrating security scanning into CI/CD.
- Building and publishing multi-platform Docker images.
- Hardening containers using least-privilege security practices.
- Managing Kubernetes applications using Helm.
- Implementing GitOps workflows using Argo CD.
- Understanding declarative infrastructure and deployment management.

## 👨‍💻 Author

**Aman Kumar Singh**

- GitHub: [Amansingh651](https://github.com/Amansingh651)
- LinkedIn: [Connect with me](https://www.linkedin.com/in/aman-devops/)

---

*Built as a hands-on project to develop practical Cloud, Kubernetes, DevOps, and DevSecOps engineering skills.*
