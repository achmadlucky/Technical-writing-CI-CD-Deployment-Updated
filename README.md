# Technical-writing-CI-CD-Deployment-Updated
Technical Writing — Deployment Environment Development (DEV) dengan CI/CD

Overview

Dokumen ini menjelaskan arsitektur dan alur deployment untuk environment Development (DEV) menggunakan:

[GitHub](https://github.com?utm_source=chatgpt.com) sebagai source code management

[Google Cloud Build](https://cloud.google.com/build?utm_source=chatgpt.com) sebagai CI/CD pipeline

[Google Artifact Registry](https://cloud.google.com/artifact-registry?utm_source=chatgpt.com) sebagai container image repository

[Terraform](https://www.terraform.io?utm_source=chatgpt.com) untuk provisioning infrastructure

[Ansible](https://www.ansible.com?utm_source=chatgpt.com) untuk configuration management

[Kubernetes](https://kubernetes.io?utm_source=chatgpt.com) sebagai container orchestration platform



---

1. Tujuan

Tujuan dari implementasi ini adalah:

Membuat proses deployment otomatis untuk environment DEV

Menjamin konsistensi deployment antar environment

Meminimalisir human error

Mempercepat delivery aplikasi

Menyediakan infrastructure yang reproducible menggunakan Infrastructure as Code (IaC)



---

2. Arsitektur Sistem

Komponen Utama

Komponen	Fungsi

GitHub	Menyimpan source code aplikasi
Cloud Build	Menjalankan pipeline build dan deployment
Artifact Registry	Menyimpan Docker image
Terraform	Provisioning infrastructure Kubernetes
Ansible	Konfigurasi server dan deployment setup
Kubernetes Cluster	Menjalankan aplikasi containerized



---

3. Flow CI/CD

Alur Deployment

Developer Push Code
        ↓
     GitHub
        ↓
 Cloud Build Trigger
        ↓
 Build Docker Image
        ↓
 Push Image ke Artifact Registry
        ↓
 Terraform Apply Infrastructure
        ↓
 Ansible Configuration
        ↓
 Deploy ke Kubernetes DEV


---

4. Struktur Repository

Struktur Monorepo

project-root/
│
├── app/
│   ├── src/
│   ├── Dockerfile
│   └── package.json
│
├── terraform/
│   ├── dev/
│   ├── modules/
│   └── main.tf
│
├── ansible/
│   ├── inventory/
│   ├── playbooks/
│   └── roles/
│
├── kubernetes/
│   ├── deployment.yaml
│   ├── service.yaml
│   └── ingress.yaml
│
├── cloudbuild.yaml
└── README.md


---

5. GitHub Configuration

Branching Strategy

Branch	Fungsi

main	Production
staging	Staging environment
develop	Development environment
feature/*	Feature development


Trigger CI/CD

Pipeline deployment DEV dijalankan otomatis ketika ada:

Push ke branch develop

Pull request merge ke develop



---

6. Cloud Build Configuration

Fungsi Cloud Build

Cloud Build bertanggung jawab untuk:

1. Build Docker image


2. Push image ke Artifact Registry


3. Menjalankan Terraform


4. Menjalankan Ansible


5. Deploy manifest Kubernetes




---

Contoh cloudbuild.yaml

steps:

# Build Docker Image
- name: 'gcr.io/cloud-builders/docker'
  args:
    - 'build'
    - '-t'
    - 'asia-southeast2-docker.pkg.dev/$PROJECT_ID/dev-repo/app:$COMMIT_SHA'
    - '.'

# Push Docker Image
- name: 'gcr.io/cloud-builders/docker'
  args:
    - 'push'
    - 'asia-southeast2-docker.pkg.dev/$PROJECT_ID/dev-repo/app:$COMMIT_SHA'

# Terraform Init
- name: 'hashicorp/terraform:latest'
  dir: 'terraform/dev'
  args:
    - 'init'

# Terraform Apply
- name: 'hashicorp/terraform:latest'
  dir: 'terraform/dev'
  args:
    - 'apply'
    - '-auto-approve'

# Deploy Kubernetes
- name: 'gcr.io/cloud-builders/kubectl'
  args:
    - 'apply'
    - '-f'
    - 'kubernetes/'
  env:
    - 'CLOUDSDK_COMPUTE_REGION=asia-southeast2'
    - 'CLOUDSDK_CONTAINER_CLUSTER=dev-cluster'

images:
- 'asia-southeast2-docker.pkg.dev/$PROJECT_ID/dev-repo/app:$COMMIT_SHA'


---

7. Artifact Registry

Fungsi

Artifact Registry digunakan untuk menyimpan Docker image hasil build CI.

Struktur Repository

asia-southeast2-docker.pkg.dev
└── project-id
    └── dev-repo
        └── app

Naming Convention

app:<commit-sha>
app:latest


---

8. Terraform Infrastructure

Resource yang Dikelola

Terraform digunakan untuk provisioning:

Kubernetes Cluster (GKE)

VPC Network

Subnet

Service Account

IAM Roles

Artifact Registry

Cloud Build Permissions



---

Contoh Terraform GKE

resource "google_container_cluster" "dev_cluster" {
  name     = "dev-cluster"
  location = "asia-southeast2"

  remove_default_node_pool = true
  initial_node_count       = 1
}

resource "google_container_node_pool" "dev_nodes" {
  name       = "dev-node-pool"
  location   = "asia-southeast2"
  cluster    = google_container_cluster.dev_cluster.name
  node_count = 2

  node_config {
    machine_type = "e2-medium"
  }
}


---

9. Ansible Configuration

Fungsi Ansible

Ansible digunakan untuk:

Setup dependency server

Konfigurasi Kubernetes tools

Install monitoring tools

Setup environment variables

Hardening basic configuration



---

Contoh Playbook

- hosts: kubernetes
  become: yes

  tasks:
    - name: Install kubectl
      apt:
        name: kubectl
        state: present

    - name: Install Helm
      shell: curl https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3 | bash


---

10. Kubernetes Deployment

Deployment Manifest

apiVersion: apps/v1
kind: Deployment

metadata:
  name: dev-app

spec:
  replicas: 2

  selector:
    matchLabels:
      app: dev-app

  template:
    metadata:
      labels:
        app: dev-app

    spec:
      containers:
        - name: dev-app
          image: asia-southeast2-docker.pkg.dev/project-id/dev-repo/app:latest

          ports:
            - containerPort: 3000


---

11. Security Best Practice

Secret Management

Gunakan:

[Google Secret Manager](https://cloud.google.com/secret-manager?utm_source=chatgpt.com)

Kubernetes Secret

Service Account minimum privilege


IAM Principle

Implementasikan:

Least privilege access

Separate service account untuk CI/CD

Role-based access control (RBAC)



---

12. Monitoring dan Logging

Rekomendasi Tools

Tool	Fungsi

Cloud Logging	Centralized logs
Cloud Monitoring	Metrics monitoring
Prometheus	Kubernetes metrics
Grafana	Visualization dashboard



---

13. Deployment Strategy DEV

Strategy

Environment DEV menggunakan:

Rolling Update deployment

Auto redeploy setiap push ke branch develop

Dynamic image tagging menggunakan commit SHA



---

14. Recovery dan Rollback

Rollback Kubernetes

kubectl rollout undo deployment/dev-app

Rollback Terraform

terraform destroy
terraform apply


---

15. Best Practice

CI/CD

Gunakan immutable image tag

Hindari penggunaan latest

Gunakan environment separation

Gunakan automated testing sebelum deployment


Terraform

Pisahkan state tiap environment

Gunakan remote backend

Gunakan reusable module


Kubernetes

Gunakan readiness probe

Gunakan liveness probe

Set resource limit dan request

