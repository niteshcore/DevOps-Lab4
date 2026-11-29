# Lab 4 – Advanced Deployment Strategies & Enterprise DevOps

Student: Nitesh Sharma  
Roll Number: 2301010151  
Course: DevOps and Automation LAB  
Course Code: ENSP461  
University: K.R. Mangalam University

This repository contains reproducible implementations and actual evidence for Disaster Recovery, GitOps delivery, Vault secret management, and NGINX canary deployment. Blue-Green is studied theoretically in Task 3 and was not implemented.

## Prerequisites

- macOS on Apple Silicon, Python 3.13, Flask, Docker Desktop
- `kubectl` and Kind for Task 2
- Internet access only for the first container/Argo CD downloads
- ReportLab installed at `Lab_4/.vendor` to regenerate PDFs

No paid cloud resources or real credentials are used.

## Reproduce in required order

Run commands from `Lab_4/`.

### Task 1 – Disaster Recovery

```sh
cd Task_1_Disaster_Recovery
python3 run_dr_test.py
PYTHONPATH='../.vendor' python3 ../make_evidence_image.py evidence/dr_execution.txt evidence/dr_execution.png
PYTHONPATH='../.vendor' python3 generate_report.py
```

The test initializes three records, creates a separate backup, stops the primary Flask process, verifies standby service, deletes active rows, restores atomically, and checks exact content plus SQLite integrity.

### Task 2 – GitOps

```sh
cd Task_2_GitOps
docker build -t lab4-library:v1 app
kind create cluster --config kind-config.yaml
kind load docker-image lab4-library:v1 --name lab4
kubectl create namespace argocd
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
# Build/load git-server as described by git-server/Dockerfile, then:
kubectl apply -f git-server.yaml
kubectl apply -f argocd/application.yaml
sh run_gitops_evidence.sh
PYTHONPATH='../.vendor' python3 generate_report.py
```

The saved evidence records the actual v2 commit revision, runtime response, manual drift and self-heal. The local Git server is cluster-internal.

### Task 4 – Secret Management

```sh
cd Task_4_Secret_Management
docker pull hashicorp/vault:1.21
sh run_vault_test.sh
PYTHONPATH='../.vendor' python3 generate_report.py
docker rm -f lab4-vault 2>/dev/null || true
```

All dummy credentials and tokens are generated at runtime. `runtime/` is ignored and mode-restricted. Evidence contains metadata only.

### Task 5 – Canary Deployment

```sh
cd Task_5_Canary_Deployment
python3 run_canary_test.py
PYTHONPATH='../.vendor' python3 generate_report.py
```

The script executes all traffic stages, failure injection, threshold evaluation and rollback. Compose cleanup runs even on failure.

### Task 3 – Comparative Report

```sh
cd Task_3_Advanced_Report
PYTHONPATH='../.vendor' python3 generate_report.py
```

## Cleanup

```sh
docker compose -f Task_5_Canary_Deployment/docker-compose.yaml down
docker rm -f lab4-vault 2>/dev/null || true
kind delete cluster --name lab4
```

Docker Desktop may then be stopped manually. Generated runtime data is ignored. Task 1 backups can be retained as evidence or removed manually after grading.

## Reports

All five final PDFs are in `reports/`. Each practical report is five A4 pages; the comparative report is designed for 6–9 A4 pages. Evidence logs and rendered terminal captures remain under each task's `evidence/` directory.
