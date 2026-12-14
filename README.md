# Hi, I'm Omotayo Ogunrinde 👋

### Cloud Engineer | Azure | Terraform | CI/CD | Cloud Infrastructure | Platform Engineering

I'm a software engineer with 8+ years of experience building backend and full-stack applications, now specializing in **cloud infrastructure and platform engineering**.

I build hands-on Azure environments that go beyond provisioning resources. My projects focus on **governance, security, automation, reliability, observability, and cost control**, with infrastructure defined as code and validated through real tests against live subscriptions, not just `terraform plan`.

I document the architecture, engineering decisions, trade-offs, failures, troubleshooting, and production limitations behind each build.

---

## ☁️ Cloud Engineering Portfolio

### 🏗️ Multi-Subscription Azure Landing Zone

**Azure Management Groups · Azure Policy · RBAC · Entra ID · Terraform · GitHub Actions · OIDC · Cost Governance**

A Terraform-managed Azure Landing Zone spanning **three subscriptions under one Entra ID tenant**: Platform, Production, and NonProd.

The environment implements:

* Management Group hierarchy
* Policy-as-code guardrails
* Custom RBAC roles
* Entra ID security groups managed as code
* Subscription-level budgets and alerts
* OIDC-authenticated GitHub Actions
* Human approval before production changes
* Differentiated Production and NonProd governance

The project also validates the controls through deliberate enforcement tests rather than assuming that a deployed policy works.

**→ [View the Landing Zone repository](https://github.com/GreatOmotayo/azure-multi-subscription-landing-zone)**

---

### 🔐 Hub-and-Spoke Network Architecture with Zero-Trust Access Control

**Azure Firewall · Azure Bastion · VNet Peering · Route Tables · NSGs · Log Analytics · Terraform · Multi-Subscription**

A Terraform-managed hub-and-spoke network topology built on top of the Landing Zone above, adding centralized traffic inspection and zero-trust access control across Production and NonProd.

The environment implements:

* Hub VNet hosting Azure Firewall (Standard, Deny-mode threat intelligence) and Azure Bastion (Standard, native client tunneling)
* Forced-tunneling user-defined routes on every spoke subnet — no spoke can reach another directly, no direct spoke-to-spoke peering exists
* Zero public SSH/RDP anywhere in the environment — access is exclusively through SSO-gated Bastion
* Centralized Log Analytics workspace for Firewall and Bastion diagnostics
* AKS-ready node subnets, pre-integrated with routing, NSGs, and logging, for a future workload

Every control was independently validated post-deployment against live infrastructure, not just asserted from the Terraform code: forced tunneling confirmed via effective route tables pulled from a real VM, spoke-to-spoke isolation confirmed by a deliberate blocked connection attempt with a matching Firewall deny log, and zero public IP exposure confirmed with an Azure Resource Graph query across all three subscriptions. Deploying against real organizational governance also surfaced genuine issues along the way — a policy blocking a feature for a root cause that took real investigation to isolate, an Azure Resource Manager timing issue, a Terraform dependency race condition — each diagnosed and fixed, documented in the decision log rather than quietly patched over.

**→ [View the Hub-and-Spoke repository](https://github.com/GreatOmotayo/azure-hub-spoke-zero-trust-network)**

---

### ☸️ AKS Container Platform with GitOps Delivery

**AKS · Kubernetes · Cilium · ArgoCD · Helm · Workload Identity · Terraform · GitHub Actions · k6 · Velero**

A private AKS cluster running a two-service application — an API and a queue-driven worker — fully GitOps-managed through ArgoCD, with autoscaling validated under real load and every stored credential eliminated in favor of Workload Identity.

The environment implements:

* Private AKS control plane, reached only through a single locked-down access point
* Zero stored credentials anywhere — every workload authenticates through Workload Identity; CI through OIDC federated credentials
* GitOps delivery via ArgoCD's App-of-Apps pattern — the entire cluster's workload state reconstructs from Git, including automatic self-heal from manual drift
* HPA and Cluster Autoscaler, both validated against a real k6 load test, not just configured and assumed correct
* NetworkPolicy enforcement via Cilium's eBPF data plane, proven with a 7-test deny-and-verify suite — actual blocked traffic, not just written rules
* Chaos testing — a pod force-killed mid-job, and a live node drained under load, both with real recovery confirmed
* Velero backup and Trivy image scanning, both integrated into the actual delivery pipeline

This project was originally built on a fully private architecture — private endpoints on every backend service, a dedicated Firewall and Bastion — and later rebuilt for cost reasons, removing that layer deliberately and documenting exactly what was traded away rather than describing the cheaper version as an equivalent. One debugging thread in particular is worth calling out on its own: a Load Balancer that silently stopped routing all traffic to a fully healthy backend, traced back to a health probe request the Ingress Controller correctly rejected — invisible from inside the cluster, since every pod and NetworkPolicy involved was genuinely fine the whole time.

**→ [View the AKS Container Platform repository](https://github.com/GreatOmotayo/azure-aks-container-platform)**

---

### ☸️ Enterprise Azure Kubernetes Platform: Infrastructure, Observability & Application Monitoring

**Azure Kubernetes Service (AKS) · Terraform · Helm · Azure CNI · Calico · Workload Identity · Key Vault · PostgreSQL · Azure Monitor · Prometheus · Grafana · Application Insights**

An end-to-end Azure Kubernetes platform built with Terraform and AKS, hosting a containerized Node.js ecommerce microservices application. The project brings together cloud infrastructure, Kubernetes workload management, identity integration, secure configuration, ingress traffic management, and application and infrastructure observability.

The environment implements:

* Terraform-managed Azure infrastructure, including networking, AKS, managed identities, container registry, monitoring and supporting resources.
* AKS networking using Azure CNI Overlay and Calico network policies.
* Separate system and user node pools, with workload autoscaling.
* Microsoft Entra ID integration, Azure RBAC and workload identity for Kubernetes workloads.
* Azure Key Vault Secrets Provider integration for securely delivering application secrets to workloads.
* Azure Database for PostgreSQL Flexible Server with private network connectivity and separate databases for the ecommerce microservices.
* Helm-based deployment of five Node.js microservices: products, cart, orders, payment and checkout.
* F5 NGINX Ingress Controller for external application traffic routing.
* cert-manager and Let's Encrypt integration for automated TLS certificate provisioning.
* Container Insights and Log Analytics for Kubernetes logs and operational visibility.
* Azure Managed Prometheus and Azure Managed Grafana for Kubernetes metrics and workload monitoring.
* Application Insights integration using OpenTelemetry for application requests, dependencies and exceptions.
* Separate Grafana dashboards for AKS workload operations and ecommerce application performance.
* Prometheus-based Kubernetes alert rules and Azure Monitor alerts for application availability, latency and dependency failures.

The project was built and validated against deployed Azure infrastructure, including Kubernetes workload health, database connectivity, ingress routing, TLS certificate issuance, telemetry collection, dashboards and alert behavior.

**→ [View the Azure Kubernetes Platform repository](https://github.com/GreatOmotayo/azure-kubernetes-platform)**

---

### 📊 Full Observability Stack with SLO-Driven Alerting

**Application Insights · Log Analytics · Prometheus · Grafana · ArgoCD · Workload Identity · Terraform · KQL · PromQL**

A hybrid observability platform for the AKS Container Platform above — Application Insights and Log Analytics for application telemetry, Prometheus and Grafana for cluster telemetry — built around real Service Level Objectives and a genuine, timed incident response, not just dashboards.

The environment implements:

* Four Golden Signals dashboard, defined as code (Grafonnet, not a UI export), querying both Azure Monitor and Prometheus side by side through a single Grafana instance
* Two SLOs (99.5% availability, p95 latency under 300ms) with calculated 30-day error budgets
* Multi-window, multi-burn-rate alerting modeled on Google's published SRE methodology — a fast and slow window must both breach before paging, with a separate lower-urgency ticket tier, rather than a single static threshold
* Every identity authenticated through Workload Identity, including Grafana's own dedicated, least-privilege identity for querying Log Analytics and reading its admin credentials from Key Vault
* A real, self-induced incident: a deliberately injected partial failure, a fired alert, a timed runbook execution, and a written postmortem with real alert-to-acknowledgment and acknowledgment-to-mitigation intervals

Deploying this surfaced a long chain of genuinely distinct failures worth naming rather than smoothing over: a CSI volume source silently expecting a nested object instead of a boolean, ArgoCD reliably reporting "Synced" while specific nested CRD fields quietly failed to propagate, an Azure AD identity's client ID going stale after an infrastructure recreation with no loud failure anywhere to flag it, and — the one that took longest to isolate — Application Insights exposing two entirely different table schemas depending on which Azure resource a query is scoped to, with identical-looking KQL failing against one and succeeding against the other. Each is documented with its exact error text and root cause, not just the fix.

**→ [View the Observability Stack repository](https://github.com/GreatOmotayo/azure-aks-observability-platform)**

---

### 💰 Automated Azure Cost Governance & Waste Detection

**Azure Policy · Azure Resource Graph · Azure Functions · Cost Management · Managed Identity · Terraform · FinOps**

An automated cost-governance system designed around two complementary controls:

**Prevent:** enforce cost-accountability tags and monitor subscription budgets.

**Detect:** automatically identify waste that still gets through, including unattached managed disks, unassociated public IPs, and stopped-but-not-deallocated virtual machines.

The waste scanner queries Azure Resource Graph, prices findings using Azure's Retail Prices API, and produces recurring reports combining waste findings with Azure Cost Management data.

The project deliberately seeds waste resources so the detection system can be tested against known conditions.

**→ [View the FinOps repository](https://github.com/GreatOmotayo/azure-cost-governance-and-waste-detection)**

---

### ⚙️ Terraform + GitHub Actions CI/CD Pipeline

**Terraform · GitHub Actions · OIDC · Docker · Azure Container Registry · App Service · Managed Identity**

An end-to-end deployment pipeline that provisions Azure infrastructure, builds a container image, pushes it to a private Azure Container Registry, and deploys it to Azure App Service.

The pipeline includes:

* Terraform plan on pull requests
* Plan output posted directly to the PR
* Human review before production changes
* Terraform apply after merge
* Docker image builds tagged with Git commit SHA
* Private ACR with admin credentials disabled
* Managed Identity for App Service → ACR authentication
* OIDC for GitHub Actions → Azure authentication
* Remote Terraform state
* Manual rollback using a previously built image

The project deliberately uses App Service rather than AKS so the focus remains on **CI/CD, Infrastructure as Code, identity, security, and deployment mechanics**.

**→ [View the CI/CD repository](https://github.com/GreatOmotayo/azure-terraform-cicd-pipeline)**

---

## 🧠 How I Build

I try to treat portfolio infrastructure like real engineering work rather than a collection of tutorials.

Each major project focuses on:

**Architecture**

Why the environment is structured the way it is.

**Infrastructure as Code**

Terraform-managed infrastructure that can be reproduced and reviewed.

**Security**

Least privilege, managed identities, OIDC, RBAC and controlled access.

**Governance**

Policies, guardrails, budgets and environment-specific controls.

**Testing**

Deliberately testing controls against live infrastructure and documenting expected versus actual behavior.

**Troubleshooting**

Keeping a record of real failures, root causes and fixes — not just the parts that worked on the first try.

**Engineering Decisions**

Documenting alternatives, trade-offs and why a particular approach was chosen.

**Production Thinking**

Clearly identifying what is appropriate for a lab and what I would change for a production environment.

---

## 🎯 Engineering Focus

* Azure Cloud Infrastructure
* Cloud Governance
* Infrastructure as Code
* Terraform
* Azure Policy
* RBAC and Identity
* Zero-Trust Architecture
* CI/CD Automation
* Cloud Security
* FinOps and Cost Optimization
* Observability and Reliability
* Container Platforms
* Platform Engineering

---

## 🛠️ Technology

### Cloud

Azure · AWS · GCP

### Infrastructure as Code

Terraform · Bicep

### CI/CD

GitHub Actions · Azure DevOps

### Azure

Azure Management Groups · Azure Policy · RBAC · Entra ID · VNets · Azure Firewall · Azure Bastion · Private Endpoints · Private DNS · Key Vault · Azure Monitor · Log Analytics · Azure Resource Graph · Cost Management

### Containers

Docker · Kubernetes · AKS · Helm

### Development

Node.js · TypeScript · PHP · Laravel · Python · SQL

---

## 🚧 Currently Building

I'm continuing to expand the portfolio from individual infrastructure capabilities toward a complete Azure platform.

Upcoming work includes:

* 🚀 Highly Available and Auto-Scaling Application Platform
* 🛡️ Automated Cloud Security and Compliance
* 🌍 Disaster Recovery and Multi-Region Architecture

---

## 📚 Engineering Philosophy

> **Infrastructure that works once is a demo. Infrastructure that can be reproduced, tested, secured, monitored, and explained is engineering.**

I'm documenting the journey publicly through GitHub and LinkedIn, including the decisions that worked, the decisions that didn't, and what I would change if I were building each environment for production.

---

## 🔗 Connect

**LinkedIn:** [Connect with me](YOUR_LINKEDIN_URL)

**GitHub:** [GreatOmotayo](https://github.com/GreatOmotayo)
