# Terraform_Practice
practicing terraform from basics
Phase 1 — Terraform Foundations (Days 1–5)
Day 1 — Terraform Basics
Learn
What is IaC
Declarative vs Imperative
Terraform workflow
Providers
Resources
State file basics
Commands
terraform init
terraform plan
terraform apply
terraform destroy
terraform fmt
terraform validate
Hands-On

Provision:

Resource Group
Storage Account
Learn Syntax
provider "azurerm" {
  features {}
}

resource "azurerm_resource_group" "rg" {
  name     = "demo-rg"
  location = "Central India"
}
Practice
Change resource names
Re-run apply
Observe state changes
Interview Questions
What is Terraform?
Difference between Ansible and Terraform?
What is state file?
What happens during terraform plan?
Why is Terraform declarative?
Day 2 — Variables, Outputs, Locals
Learn
input variables
tfvars
outputs
locals
Hands-On

Create:

VNet
Subnet

using variables.

Learn
variable "location" {}
output "subnet_id" {}
locals {
  env = "dev"
}
Scenario Questions
How do you manage environment-specific configurations?
Difference between locals and variables?
Day 3 — State Management
Learn
terraform.tfstate
Remote state
State locking
State corruption
Backend
Hands-On

Create Azure Storage backend.

Configure Backend
terraform {
  backend "azurerm" {}
}
Learn Concepts
Why remote state?
Why locking matters?
Team collaboration
Interview Questions
What if two engineers run apply together?
How does state locking work?
How to recover corrupted state?
Day 4 — Terraform Lifecycle + Dependency
Learn
implicit dependency
explicit dependency
lifecycle block
taint
replace
Hands-On

Provision:

NSG
NIC
VM
Learn
depends_on = []
lifecycle {
  prevent_destroy = true
}
Scenario Questions
How to prevent accidental deletion?
Why would Terraform recreate resources?
Day 5 — Modules
Learn
reusable modules
module structure
module outputs
root module vs child module
Hands-On

Create reusable:

VNet module
VM module
Directory Structure
modules/
  vnet/
  vm/

envs/
  dev/
Interview Questions
Why use modules?
Difference between module and workspace?
How do enterprises structure Terraform repos?
Phase 2 — Azure Infrastructure Mastery (Days 6–12)
Day 6 — Azure Networking
Learn
VNets
Subnets
NSG
Route Tables
Peering
Hands-On Project

Build:

Hub-Spoke network
Concepts
CIDR planning
Subnet sizing
Interview Scenarios
Traffic not flowing between VNets
NSG debugging
Day 7 — Azure Virtual Machines
Learn
Linux VM
Managed Disks
Availability Sets
VMSS
Hands-On

Deploy:

Ubuntu VM
SSH key auth
Practice
Custom Data
Extensions
Scenario Questions
VM inaccessible after NSG changes
Boot diagnostics troubleshooting
Day 8 — Storage + Key Vault
Learn
Blob
File Share
Lifecycle Management
Key Vault
Hands-On
Create Key Vault
Store secrets
Use secrets in Terraform
Important

Never hardcode secrets.

Interview Questions
How do you secure Terraform secrets?
How does Key Vault integrate with Terraform?
Day 9 — Azure App Services
Learn
App Service Plan
Web Apps
Slots
Managed Identity
Hands-On

Deploy:

Linux App Service
Diagnostic logs
Scenario Questions
App failing after slot swap
Logs not reaching Storage Account
Day 10 — Azure SQL + Cosmos DB
Learn
Azure SQL
Firewall rules
Private endpoints
Cosmos DB basics
Hands-On

Deploy:

SQL Server
Database
Private endpoint
Interview Questions
Why use private endpoints?
SQL connectivity debugging steps?
Day 11 — AKS Basics
Learn
AKS architecture
Node pools
Networking
Ingress
Hands-On

Deploy AKS using Terraform.

Practice
kubectl access
Deploy nginx app
Interview Questions
AKS vs VM-based Kubernetes?
Why separate node pools?
Day 12 — Monitoring + Logging
Learn
Azure Monitor
Log Analytics
Diagnostic settings
Alerts
Hands-On

Enable monitoring for:

VM
App Service
AKS
Scenario Questions
Logs not appearing
High CPU alert troubleshooting
Phase 3 — Advanced Terraform (Days 13–20)
Day 13 — Workspaces + Environments
Learn
terraform workspace
dev/stage/prod strategy
Hands-On

Create:

multiple environments
Interview Questions
Workspace vs separate backend?
Enterprise environment strategy?
Day 14 — Dynamic Blocks + Loops
Learn
for_each
count
dynamic blocks
Hands-On

Create:

multiple NSGs dynamically
Practice
for_each = var.subnets
Day 15 — Terraform Functions
Learn
lookup
merge
concat
element
zipmap
Hands-On

Complex variable transformations.

Day 16 — Provisioners + Null Resource
Learn
local-exec
remote-exec
null_resource
Important

Understand why provisioners are discouraged.

Scenario Questions
Why should provisioners be avoided?
Day 17 — Terraform Import + Drift
Learn
terraform import
drift detection
Hands-On

Import manually created Azure resources.

Interview Questions
How do you onboard legacy infra?
Day 18 — CI/CD with Terraform
Learn
GitHub Actions
Azure DevOps
Plan approval workflow
Hands-On

Create CI/CD pipeline:

terraform fmt
validate
plan
manual approval
apply
Learn
Service Principals
OIDC authentication
Day 19 — Security + Governance
Learn
Azure Policy
RBAC
Least privilege
Sentinel basics
tfsec
Hands-On
Scan Terraform for vulnerabilities
Tools
tfsec
Checkov
Day 20 — Enterprise Terraform Architecture
Learn
mono repo vs multi repo
shared modules
versioning
branching strategy
Study

Enterprise folder structure:

modules/
platform/
environments/
pipelines/
Phase 4 — Real Enterprise Projects (Days 21–27)
Day 21–22 Project 1 — Secure 3-Tier Architecture
Build
VNet
Web subnet
App subnet
DB subnet
NSG
Linux VM
Azure SQL
Features
private networking
diagnostics
remote state
Day 23–24 Project 2 — Production AKS Platform
Build
AKS
Ingress controller
Managed Identity
Azure Monitor
Autoscaling
Add
Helm deployments
Day 25–26 Project 3 — Multi-Environment Platform
Build
dev/stage/prod
reusable modules
CI/CD
approvals
separate state files
Day 27 — Disaster Recovery Project
Build
Geo-redundant storage
Backup policies
Recovery vault
Multi-region deployment
Phase 5 — Capstone Project (Days 28–30)
Enterprise Azure Landing Zone Platform

This is your portfolio-level project.

Architecture
Core Infrastructure
Hub-spoke networking
Bastion
Firewall
Private DNS
Key Vault
AKS
App Service
SQL
Monitoring
Alerts
Terraform Features
reusable modules
remote state
workspaces
CI/CD
policy enforcement
secrets management
Security
RBAC
Managed identities
Private endpoints
Zero hardcoded secrets
CI/CD
GitHub Actions
PR validation
Plan approval
Apply automation
Expected Repo Structure
terraform-enterprise-platform/
│
├── modules/
├── environments/
│   ├── dev/
│   ├── stage/
│   └── prod/
├── pipelines/
├── scripts/
├── docs/
└── README.md
Advanced Interview Questions
Terraform
Difference between count and for_each?
How does Terraform dependency graph work?
What causes resource recreation?
Explain Terraform state internals.
How do you manage secrets?
How do you prevent drift?
What are data sources?
How do you structure enterprise modules?
What is lifecycle ignore_changes?
How do you migrate state?
Azure + Terraform Scenarios
Production apply failed midway. What will you do?
Terraform deleted production resources accidentally. Prevention?
App Service cannot access Key Vault.
AKS nodes not joining cluster.
Terraform state locked permanently.
Multiple teams using same backend.
NSG rules causing intermittent traffic drops.
How to deploy zero-downtime infra changes?
Migrating manual infra to Terraform.
Handling secrets in CI/CD pipelines.
Product-Based Company Expectations

Companies expect:

Strong debugging
Architecture understanding
GitOps workflows
Kubernetes integration
Security-first mindset
Reusable modular design
Cost optimization awareness
Best Resources
Terraform
HashiCorp Learn Terraform
Terraform Registry
Azure
Microsoft Learn Azure
Azure Architecture Center
AKS
AKS Documentation
GitHub Actions
GitHub Actions Docs
Daily Routine Recommendation
Every Day
2 hrs learning
2 hrs hands-on
1 hr troubleshooting
30 mins interview questions
Important

Never just watch videos.
Always:

provision
break
debug
recreate

That’s where interview confidence comes from.

Final Goal After 30 Days

You should confidently be able to:

Build enterprise Azure infra
Write production-grade Terraform
Clear senior DevOps interviews
Design reusable cloud platforms
Handle real production troubleshooting

You’ll also have:

4 major projects
1 enterprise capstone
Strong GitHub portfolio
Interview-ready scenario experience
