# Azure CLI Cloud Lab
## What I Built
A complete Azure environment using only the Azure CLI — no portal.

## Resources Created
- Resource Group (azurecli-lab-rg in East US)
- Virtual Network (10.0.0.0/16) with Subnet (10.0.1.0/24)
- NSG with SSH (22) and HTTP (80) rules
- Ubuntu VM (Standard_B1s) with Nginx installed
- Storage Account with blob container
- Key Vault with secret & managed identity
- Cost Budget at $10/month with 80% alert

## Key Commands
az group create, az vm create, az network vnet create, az storage account create, az keyvault create

## What I Learned
- How to provision a full Azure environment from the CLI
- VNet + NSG = the network security foundation
- Key Vault + Managed Identity = zero-credential secret management
- Always delete resources after a lab to avoid charges
