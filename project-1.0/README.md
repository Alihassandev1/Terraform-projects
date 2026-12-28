# Project 1.0 — AWS EC2 Foundations

This Terraform project creates a small AWS lab environment for learning and testing cloud infrastructure. It provisions a VPC, a public subnet, internet access, a security group, three EC2 instances, and an S3 bucket.

## Architecture

<div align="center">
  <img src="./README-Assets/architecture.svg" width="100%" alt="Project 1.0 public EC2 architecture" />
</div>

## What gets created

- VPC: `10.1.0.0/16`
- Public subnet: `10.1.1.0/24`
- Internet Gateway and public route table
- Security group allowing:
  - SSH from a configured `/32` CIDR
  - HTTP from `0.0.0.0/0`
- Three EC2 instances created with `for_each`:
  - `tf_server`
  - `tf_server2`
  - `tf_server3`
- S3 bucket: `tf-bucket-2024.bucket.io`

## Prerequisites

Before running this project, ensure that:

- Terraform is installed.
- You have an AWS account.
- AWS credentials are configured locally.
- An EC2 key pair named `myacc` exists in the target region.

## Run it

From the `project-1.0` directory:

```bash
terraform init
terraform validate
terraform plan
terraform apply
```

To remove everything:

```bash
terraform destroy
```

## Important notes

- The SSH ingress CIDR is fixed in the current configuration. Replace it with your own public IP in CIDR notation before applying.
- HTTP is open to the internet; restrict it if the workload does not need public access.
- The instances are launched in a public subnet and receive public IP addresses.
- The S3 bucket is provisioned separately from the VPC; this configuration does not attach an EC2 role granting the instances access to that bucket.
- This is a learning lab, not a production-grade architecture.
