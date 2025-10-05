# 🚀 ML Projects with Deployment Portfolio
**End-to-End Machine Learning | MLOps | Docker | AWS | Azure | CI/CD | Network Security**

> Inspired by open-source MLOps practices and guided by [Krish Naik](https://github.com/krishnaik06)

---

## 🧠 Overview
This repository showcases multiple **production-ready Machine Learning projects** designed to demonstrate complete **MLOps workflows** — from model training and containerization to automated cloud deployment using GitHub Actions.

Each project in this portfolio emphasizes **scalability, automation, and reliability**, integrating modern DevOps and cloud technologies for real-world readiness.

---

## 🔍 Included Projects

### 1️⃣ End-to-End Machine Learning Project
- Develops and deploys a full ML pipeline (training → testing → deployment).
- Dockerized with **AWS ECR integration**.
- Automated CI/CD using **GitHub Actions**.
- EC2 configured as a **self-hosted runner** for deployment.

**GitHub Secrets Required:**
```
AWS_ACCESS_KEY_ID=
AWS_SECRET_ACCESS_KEY=
AWS_REGION=us-east-1
AWS_ECR_LOGIN_URI=566373416292.dkr.ecr.ap-south-1.amazonaws.com
ECR_REPOSITORY_NAME=simple-app
```

**EC2 Setup Commands:**
```bash
sudo apt-get update -y
sudo apt-get upgrade -y
curl -fsSL https://get.docker.com -o get-docker.sh
sudo sh get-docker.sh
sudo usermod -aG docker ubuntu
newgrp docker
```

**Build & Push:**
```bash
docker build -t simple-app:latest .
docker login -u AWS -p $(aws ecr get-login-password --region us-east-1)     566373416292.dkr.ecr.ap-south-1.amazonaws.com
docker push 566373416292.dkr.ecr.ap-south-1.amazonaws.com/simple-app:latest
```

---

### 2️⃣ Network Security / Phishing Detection Project
- Trains and deploys an ML model to classify **phishing URLs**.
- Uses **AWS Elastic Container Registry (ECR)** for image hosting.
- **Automated via GitHub Actions** for CI/CD on EC2.

**GitHub Secrets:**
```
AWS_ACCESS_KEY_ID=
AWS_SECRET_ACCESS_KEY=
AWS_REGION=us-east-1
AWS_ECR_LOGIN_URI=788614365622.dkr.ecr.us-east-1.amazonaws.com/networkssecurity
ECR_REPOSITORY_NAME=networkssecurity
```

**EC2 Setup Commands:**
```bash
sudo apt-get update -y
sudo apt-get upgrade -y
curl -fsSL https://get.docker.com -o get-docker.sh
sudo sh get-docker.sh
sudo usermod -aG docker ubuntu
newgrp docker
```

---

### 3️⃣ ML Project Deployment on Azure
- Demonstrates **containerization and registry push** to Azure Container Registry.
- Simple Docker workflow with manual and automated CI/CD.

**Commands:**
```bash
docker build -t testdockerkrish.azurecr.io/mltest:latest .
docker login testdockerkrish.azurecr.io
docker push testdockerkrish.azurecr.io/mltest:latest
```

---

## 🧩 Repository Structure
```
ML-Projects-with-Deployment/
│
├── end_to_end_ml/
│   ├── Dockerfile
│   ├── app.py
│   ├── requirements.txt
│   └── workflow.yml
│
├── network_security_phishing/
│   ├── model/
│   ├── docker-compose.yml
│   └── github-actions.yml
│
├── azure_deployment/
│   └── Dockerfile
│
└── README.md
```

---

## ⚙️ CI/CD Workflow Summary
**GitHub Actions** automate:
- Docker image build and test
- Push to AWS ECR / Azure ACR
- EC2 self-hosted runner deployment

Each project includes:
- **Dockerfile** → Build instructions  
- **requirements.txt** → Dependencies  
- **GitHub Workflow YAML** → Automation pipeline

---

## ☁️ Cloud Deployment Overview

| Platform | Purpose | Service |
|:--|:--|:--|
| **AWS** | Container registry + deployment | EC2, ECR, IAM |
| **Azure** | Alternative container registry | Azure Container Registry |
| **GitHub Actions** | CI/CD automation | Workflow runner |
| **Docker** | Containerization | Local + Cloud deployment |

---

## 🧠 Learning Outcomes
- Deploy ML models as production-ready APIs using Docker.
- Implement CI/CD pipelines with GitHub Actions.
- Push Docker images to **AWS ECR** and **Azure ACR**.
- Configure **EC2 self-hosted runners** for live deployments.
- Develop understanding of **secure cloud DevOps practices**.

---

## 📦 Tech Stack
| Category | Tools |
|:--|:--|
| **Programming** | Python |
| **Automation** | GitHub Actions |
| **Containerization** | Docker |
| **Cloud** | AWS (ECR, EC2, IAM), Azure ACR |
| **Model Hosting** | Flask / FastAPI (depending on project) |
| **Monitoring** | CloudWatch, GitHub Logs |

---

## 🙌 References & Acknowledgements
> **Special thanks to [Krish Naik](https://github.com/krishnaik06)** for open-source educational resources and mentorship on MLOps.  
> Inspired by industry best practices in Machine Learning Deployment and CI/CD automation.

---
