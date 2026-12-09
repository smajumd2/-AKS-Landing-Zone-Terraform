Day 1 Project: Enterprise AKS Landing Zone with Terraform
Project Objective

Build a production-style Azure Kubernetes platform using:

Azure
Terraform
Azure DevOps
Azure Container Registry (ACR)
AKS
Azure Key Vault

This project establishes the foundation for all future projects.
+++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
Business Use Case

A fintech company is moving from on-premises infrastructure to Azure and needs a standard Kubernetes platform for application teams.

Requirements:

Infrastructure as Code
Secure image repository
Standard networking
Automated deployments
Future-ready architecture
AZ-305 compliant design
==================================================================================
Problem Statement

Current state:

Engineers create resources manually.
No standardisation.
Deployments vary between environments.
Security isn't centrally managed.
Recovery is difficult.

The organisation needs a repeatable, automated, and secure platform.
=================================================================================
Solution Architecture

Azure Subscription
│
├── Resource Group
│
├── Virtual Network
│   ├── AKS Subnet
│   └── Future App Gateway Subnet
│
├── Azure Key Vault
│
├── Azure Container Registry
│
├── AKS Cluster
│
└── Azure DevOps
      ├── Repo
      ├── Terraform Pipeline
      └── Future Application Pipeline
=====================================================================================
Terraform Folder Structure

terraform/
│
├── main.tf
├── providers.tf
├── variables.tf
├── outputs.tf
│
├── modules/
│   ├── resource-group
│   ├── network
│   ├── aks
│   ├── acr
│   └── keyvault
│
└── environments/
    ├── dev
    ├── test
    └── prod
====================================================================================
Phase 1: Environment Setup

Install:

Azure CLI
az version
Terraform
terraform version
Kubectl
kubectl version --client
Docker
docker version
Phase 2: Create Azure Resources
Resource Group
az group create \
--name rg-aks-lab-dev \
--location centralindia
Create Service Principal
az ad sp create-for-rbac \
--name terraform-sp

Save to a file:
client_id
client_secret
tenant_id
subscription_id

Phase 3: Terraform Infrastructure
Deploy:

Resource Group
resource "azurerm_resource_group" "rg" {
  name     = "rg-aks-lab-dev"
  location = "Central India"
}
Virtual Network
resource "azurerm_virtual_network" "vnet" {
  name                = "vnet-aks-lab"
  resource_group_name = azurerm_resource_group.rg.name
}
AKS Subnet
resource "azurerm_subnet" "aks_subnet" {
  name                 = "snet-aks-dev"
  resource_group_name  = azurerm_resource_group.rg.name
  virtual_network_name = azurerm_virtual_network.vnet.name

  address_prefixes = ["10.0.1.0/24"]
}

ACR

resource "azurerm_container_registry" "acr" {

  name                = "acrakslabdev001"
  resource_group_name = azurerm_resource_group.rg.name
  location            = azurerm_resource_group.rg.location

  sku                 = "Premium"
  admin_enabled       = false

  tags = {
    Environment = "Dev"
    Owner       = "HomeLab"
  }
}
AKS Cluster ( User assigned Identity)
resource "azurerm_user_assigned_identity" "aks_identity" {

  name                = "id-aks-dev"

  location            = azurerm_resource_group.rg.location

  resource_group_name = azurerm_resource_group.rg.name
}

AKS Cluster
resource "azurerm_kubernetes_cluster" "aks" {

  name                = "aks-dev"

  location            = azurerm_resource_group.rg.location

  resource_group_name = azurerm_resource_group.rg.name

  dns_prefix          = "aksdev"

  kubernetes_version  = "1.30"

  default_node_pool {

    name           = "system"

    node_count     = 2

    vm_size        = "Standard_D2s_v5"

    vnet_subnet_id = azurerm_subnet.aks_subnet.id
  }

  identity {

    type         = "UserAssigned"

    identity_ids = [
      azurerm_user_assigned_identity.aks_identity.id
    ]
  }

  network_profile {

    network_plugin = "azure"

    network_policy = "azure"

    service_cidr   = "172.16.0.0/16"

    dns_service_ip = "172.16.0.10"
  }

  role_based_access_control_enabled = true

  oidc_issuer_enabled       = true

  workload_identity_enabled = true

  tags = {
    Environment = "Dev"
  }
}
Key Vault
data "azurerm_client_config" "current" {}
resource "azurerm_key_vault" "kv" {

  name                        = "kv-aks-lab-dev001"
  location                    = azurerm_resource_group.rg.location

  resource_group_name         = azurerm_resource_group.rg.name

  tenant_id                   = data.azurerm_client_config.current.tenant_id

  sku_name                    = "standard"

  soft_delete_retention_days  = 7
  purge_protection_enabled    = true

  enable_rbac_authorization   = true

  tags = {
    Environment = "Dev"
  }
}
Expected Output


AKS to ACR Integration
resource "azurerm_role_assignment" "acr_pull" {

  principal_id = azurerm_kubernetes_cluster.aks.kubelet_identity[0].object_id

  role_definition_name = "AcrPull"

  scope = azurerm_container_registry.acr.id
}

After deployment you should see:

rg-aks-lab-dev
vnet-aks-lab
snet-aks
aks-lab-dev
acrakslab
kvakslab
Azure DevOps Project

Create:

Project Name:
Enterprise-AKS-Lab

Repository:

terraform-aks-platform

Branches:

main
develop
feature/*
Azure DevOps Pipeline

Pipeline Stages:

Validate
    ↓
Terraform Plan
    ↓
Approval
    ↓
Terraform Apply
Production Support Scenario
Incident

Application team reports:

Unable to pull images from ACR.

Tasks:

Verify AKS-to-ACR integration.
Verify role assignments.
Verify managed identity.
Test image pull.
Change Request Scenario

Ticket:

CRQ001
Create a new subnet for future Application Gateway deployment.

Tasks:

Update Terraform.
Create PR.
Run Pipeline.
Get Approval.
Deploy.
RCA Exercise
Problem

Terraform deployment failed.

Error:

Subnet address overlap detected.

Questions:

Why did it fail?
How can overlapping CIDRs be prevented?
What Azure design principle applies here?
How would Terraform validation help?
Interview Questions
Why use AKS instead of Azure VM Scale Sets?
What is the purpose of ACR?
What is Terraform state?
Why store Terraform state remotely?
What is a Managed Identity?
Difference between Service Principal and Managed Identity?
What are AKS node pools?
Why use Azure Key Vault?
What is Infrastructure as Code?
How would you design this solution for DR?
