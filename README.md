# Tech Challenge 3 – Infrastructure as Code with Terraform & Ansible

## Overview

This project demonstrates provisioning AWS infrastructure using Terraform and configuring it using Ansible.

The solution includes:

- EC2 Instance
- S3 Bucket
- Security Group
- IAM Role and Instance Profile
- Nginx Web Server deployment
- Custom "Hello, World!" webpage

---

## Architecture

Terraform provisions:
- EC2 instance (Amazon Linux 2023)
- Custom security group (ports 22 & 80 open)
- S3 bucket
- IAM role with S3 read access
- IAM instance profile attached to EC2

Ansible:
- Connects to EC2 via SSH
- Installs Nginx
- Starts and enables the service
- Deploys a custom Hello World webpage

---

## Prerequisites

- AWS CLI configured
- Terraform installed
- Ansible installed
- SSH key pair created in AWS
- Proper IAM permissions

---

## Terraform Deployment Steps

Navigate to terraform directory:

```bash
cd terraform
terraform init
terraform plan
terraform apply