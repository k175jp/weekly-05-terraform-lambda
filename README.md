# weekly-05-terraform-lambda

A simple AWS Lambda project deployed using Terraform, configured to stay within the AWS Free Tier.

This project was created as part of my weekly development series.

## Features
 - Simple "Hello World" Lambda function in Python
 - Infrastructure managed by Terraform (IaC)
 - AWS resources (Lambda, IAM, CloudWatch Logs)
 - Cost-conscious configuration (7-day log retention)

## Tech Stack
 - Terraform
 - Python (AWS Lambda)
 - AWS Cloud (Lambda, IAM, CloudWatch)

## Prerequisites
 - AWS CLI installed and configured
 - Terraform installed

## Getting Started
### Initialize and Deploy
```bash
# Navigate to the project directory
cd weekly-05-terraform-lambda

# Initialize Terraform
terraform init

# Plan the deployment
terraform plan

# Deploy the infrastructure
terraform apply
```

### Cleanup
To destroy the infrastructure and avoid any potential future costs:
```bash
terraform destroy
```

## Purpose
The goal of this project is to practice:
 - IaC (Infrastructure as Code) using Terraform
 - Serverless architecture with AWS Lambda
 - AWS Free Tier resource management
 - Cost-conscious infrastructure configuration

## Notes

This is a small experimental project focused on learning and implementation rather than production readiness.
