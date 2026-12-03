# Terraform AWS infrastructure

This terraform configuration provisions a single, standalone AWS EC2 instance using a custom AMI, instance type, and root EBS volume configuration. It relies on your AWS account's default VPC and default security group, without creating custom networking rules or attaching an SSH key pair.

## Resources Provisioned

* **Compute & Storage:** 1x AWS EC2 instance with configured root EBS volume (size and type)

## Architecture

![alt text](<AWS EC2 Root Storage Architecture-2026-12-03-075912.png>)

## Prerequisites

* Terraform
* AWS CLI
* A **Default VPC** present in your target region

## Manifest (main.tf)

```hcl
terraform {
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "6.74.0"
    }
  }
}

provider "aws" {
  region = "ap-south-1"
}

resource "aws_instance" "web" {
  ami           = "PASTE THE AMI HERE"
  instance_type = "t3.micro"
  root_block_device {
    volume_size = 8
    volume_type = "gp3"
  }

  tags = {
    Name = "web-server"
  }
}
```

## Usage
1. **Initialize the working directory:**
    ```bash
    terraform init
    ```
2. **Preview the execution plan:**
    ```bash
    terraform plan
    ```
3. **Create the EC2 instance**
    ```bash
    terraform apply
    ```
4. **Destroy the instance when done**
    ```bash
    terraform destroy
    ```