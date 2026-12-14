# Task 3 – Infrastructure as Code (IaC) with Terraform

## Project Overview
This project demonstrates Infrastructure as Code (IaC) using Terraform and Docker. The objective is to provision a local Nginx Docker container using Terraform.

## Tools Used
- Terraform v1.17.3
- Docker v29.6.2
- Docker Desktop
- Visual Studio Code
- macOS

## Project Implementation
1. Installed and configured Terraform and Docker.
2. Created a Terraform configuration file named `main.tf`.
3. Configured the Docker provider.
4. Created an Nginx Docker image resource.
5. Created a Docker container named `terraform-nginx`.
6. Exposed the container on port 8080.
7. Initialized Terraform using `terraform init`.
8. Reviewed infrastructure changes using `terraform plan`.
9. Provisioned infrastructure using `terraform apply`.
10. Verified the container using Docker and Terraform state commands.
11. Removed the infrastructure using `terraform destroy`.

## Access the Application
Open http://localhost:8080 in a browser while the container is running.

## Terraform Commands
```bash
terraform init
terraform plan
terraform apply
terraform state list
terraform state show docker_container.nginx
terraform destroy
```

## Outcome
Successfully demonstrated local Docker container provisioning using Terraform and Infrastructure as Code principles.

## Author
Hitesh Sonawane