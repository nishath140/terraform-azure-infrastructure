# Terraform Azure Infrastructure

## Project Overview

This project demonstrates Infrastructure as Code (IaC) using Terraform to provision and manage infrastructure on Microsoft Azure.

The infrastructure was deployed using Terraform and includes a Linux virtual machine running Ubuntu with an Nginx web server.

## Azure Resources Created

- Resource Group
- Virtual Network (VNet)
- Subnet
- Network Security Group (NSG)
- Public IP Address
- Network Interface (NIC)
- Ubuntu Linux Virtual Machine
- Nginx Web Server

## Tools and Technologies

- Microsoft Azure
- Terraform
- Azure CLI
- Git and GitHub
- Ubuntu Linux
- Nginx
- Windows PowerShell

## Project Structure

```text
terraform-azure-infrastructure/
├── terraform/
│   ├── main.tf
│   ├── variables.tf
│   └── .terraform.lock.hcl
├── scripts/
├── README.md
└── .gitignore
```

## Terraform Commands

Initialize Terraform:

```powershell
terraform init
```

Format Terraform files:

```powershell
terraform fmt
```

Validate configuration:

```powershell
terraform validate
```

Preview infrastructure changes:

```powershell
terraform plan
```

Deploy infrastructure:

```powershell
terraform apply
```

## Deployment Result

- Azure Linux VM provisioned successfully.
- Ubuntu installed successfully.
- Nginx installed and running.
- HTTP access configured through the Network Security Group.
- Custom web page successfully hosted on the VM.

## Security

- Terraform state files are excluded from Git.
- Terraform variable files containing sensitive values are excluded from Git.
- SSH access should be restricted to trusted IP addresses.
- Never commit passwords, private keys, or credentials.

## Author

DevOps Learning Project

## Repository

GitHub: https://github.com/nishath140/terraform-azure-infrastructure
