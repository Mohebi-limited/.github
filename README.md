<p align="center">
  <img src="https://raw.githubusercontent.com/Mohebi-limited/.github/main/profile/logo.png" alt="Mohebi Limited logo" width="130">
</p>

<h1 align="center">Welcome to Mohebi Limited 👋</h1>

<p align="center"><b>We build secure, production-ready cloud platforms on AWS and Kubernetes.</b></p>

<p align="center">
  <img src="https://img.shields.io/badge/AWS-FF9900?style=for-the-badge" alt="AWS">
  <img src="https://img.shields.io/badge/Amazon_EKS-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white" alt="Amazon EKS">
  <img src="https://img.shields.io/badge/Terraform-844FBA?style=for-the-badge&logo=terraform&logoColor=white" alt="Terraform">
  <img src="https://img.shields.io/badge/Argo_CD-EF7B4D?style=for-the-badge&logo=argo&logoColor=white" alt="Argo CD">
  <br>
  <img src="https://img.shields.io/badge/Helm-0F1689?style=for-the-badge&logo=helm&logoColor=white" alt="Helm">
  <img src="https://img.shields.io/badge/Karpenter-2EC4B6?style=for-the-badge" alt="Karpenter">
  <img src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white" alt="GitHub Actions">
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python">
</p>

---

## 🚀 Our platform

A hub-and-spoke Kubernetes platform on Amazon EKS. Terraform creates the AWS infrastructure, and Argo CD deploys everything that runs on it from Git.

```mermaid
flowchart LR
  TF["🏗️ Terraform"] -->|creates| HUB["🧭 Hub cluster<br/>Argo CD"]
  TF -->|creates| SPOKE["☸️ Workload clusters"]
  GIT["📦 Git"] -->|read by| HUB
  HUB -->|deploys to| SPOKE

  classDef tf fill:#844FBA,stroke:#5C3587,color:#ffffff
  classDef hub fill:#C2410C,stroke:#7C2D12,color:#ffffff
  classDef spoke fill:#326CE5,stroke:#1E429F,color:#ffffff
  classDef git fill:#14213D,stroke:#2EC4B6,color:#ffffff
  class TF tf
  class HUB hub
  class SPOKE spoke
  class GIT git
```

## 💡 How we work

- 🔄 **Git is the source of truth.** Every change goes through a pull request.
- 🔑 **No long-lived cloud credentials.** Workloads use short-lived AWS roles.
- 🔐 **Secure by default.** Access is least-privilege, and secrets never go in Git.

## 🚧 Status

The platform is in active development. Repositories will be published here as they're ready.

