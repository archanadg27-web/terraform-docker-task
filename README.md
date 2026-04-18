\# Task 3 - Infrastructure as Code (IaC) with Terraform



\## Objective

Provision a local Docker container (nginx) using Terraform.



\## Tools Used

\- Terraform v1.7.5

\- Docker v29.4.0

\- Docker Provider: kreuzwerker/docker v3.9.0



\## Files

\- `main.tf` - Terraform configuration

\- `execution.log` - Full terminal output logs



\## Steps Performed

1\. `terraform init` - Downloaded Docker provider

2\. `terraform plan` - Previewed 2 resources to be created

3\. `terraform apply` - Created nginx image + container on port 8081

4\. `terraform state list` - Verified state tracking

5\. `terraform show` - Inspected full resource state

6\. `terraform destroy` - Cleaned up all resources



\## What I Learned

\- IaC allows infrastructure to be defined and versioned as code

\- Terraform uses providers to interact with platforms like Docker

\- State file tracks real-world resources

\- plan previews changes before apply executes them

