# Project 2.0 — AWS Infrastructure with Terraform

This project builds and evolves AWS infrastructure from a basic EC2 deployment into a modular, load-balanced, observable application environment.

Each phase is kept as a separate snapshot so the infrastructure journey can be reviewed or deployed independently.

## Project Outcome

The final configuration provisions:

- A VPC with public and private subnets across Availability Zones.
- Internet and NAT gateways for public and private network routing.
- A public Application Load Balancer.
- A private EC2 Auto Scaling Group running a Dockerized application.
- S3 application storage and private S3 gateway endpoint access.
- SSM, CloudWatch, and Secrets Manager IAM integrations.
- Encrypted Terraform state stored in S3 with native state locking.
- CloudWatch logs, metrics, alarms, dashboard, and SNS email alerts.

## Final Architecture

The diagram below represents the completed Phase 5 design. It shows the application data plane separately from the bootstrap-managed Terraform state backend.

<div align="center">
  <img src="./README-Assets/architecture.svg" width="100%" alt="Project 2.0 final Phase 5 AWS architecture" />
</div>

## Phases

| Phase | What I Built |
|---|---|
| [Phase 1](phase-1.0/) | Created the first AWS foundation: VPC, public subnet, internet gateway, route table, EC2 instance, SSM role, and versioned S3 bucket. |
| [Phase 2](phase-2.0/) | Converted infrastructure into reusable modules and introduced remote-state management. |
| [Phase 3](phase-3.0/) | Added modular EC2 and Docker deployment using network, compute, IAM, and storage modules with a secure S3 backend. |
| [Phase 4](phase-4.0/) | Extended the EC2 design with Secrets Manager, restricted secret IAM access, CloudWatch Agent logs and host metrics, CPU alarms, SNS email notifications, and a dashboard. |
| [Phase 5](phase-5.0/) | Completed the segmented public/private architecture with NAT, ALB ingress, private EC2 autoscaling, IAM, secrets, storage, and CloudWatch monitoring. |

## Progression

```text
Phase 1  →  Basic EC2 and S3 foundation
   ↓
Phase 2  →  Reusable modules and remote state
   ↓
Phase 3  →  Modular Dockerized EC2 deployment
   ↓
Phase 4  →  Secrets and CloudWatch observability
   ↓
Phase 5  →  Load-balanced private Auto Scaling platform
```

## Final Module Responsibilities

- **Network:** VPC, public/private subnets, internet gateway, NAT gateways, route tables, security groups, and S3 endpoint.
- **Ingress:** Application Load Balancer, HTTP listener, target group, security groups, launch template, and Auto Scaling Group.
- **Roles:** EC2 trust role, instance profile, SSM access, CloudWatch permissions, and scoped Secrets Manager access.
- **Secret:** Application database URL and API key stored in AWS Secrets Manager.
- **Storage:** Versioned S3 application bucket and imported existing bucket support.
- **Observability:** CloudWatch log groups, Agent metrics/log collection, CPU alarm, SNS topic, email subscription, and dashboard.

## Remote State

Application environments use an S3 backend:

- State is encrypted and versioned.
- Native S3 state locking is enabled.
- Development state uses an environment-specific backend key.
- Bootstrap infrastructure is managed separately so it is not accidentally removed by an application environment.

## Prerequisites

- Terraform CLI
- AWS CLI
- An AWS account
- AWS credentials with permission to create the listed resources
- An email address for SNS alert confirmation

Verify AWS access:

```powershell
aws sts get-caller-identity
terraform version
```

## Deploying a Phase

For a phase containing a bootstrap directory, provision the backend first:

```powershell
cd phase-2.0\bootstrap
terraform init
terraform validate
terraform plan
terraform apply
```

Then deploy its development environment:

```powershell
cd ..\environments\dev
terraform init
terraform validate
terraform plan
terraform apply
```

For phases that only contain an environment root, run the deployment commands from that phase's `environments/dev` directory.

For Phase 5:

```powershell
cd project-2.0\phase-5.0\environments\dev
terraform init
terraform validate
terraform plan
terraform apply
```

## Validation

After deploying Phase 5:

- Confirm the ALB DNS name in Terraform outputs.
- Verify the target group reports healthy instances.
- Check private EC2 instances in the Auto Scaling Group.
- Confirm application and system log groups in CloudWatch.
- Check CPU/network metrics in the dashboard.
- Confirm the SNS email subscription.
- Verify the Secrets Manager secret and scoped EC2 role access.

## Security Practices

- Keep state and secret values out of Git.
- Enable S3 encryption and versioning.
- Block public access to Terraform state.
- Use HTTPS-only backend access.
- Restrict application traffic through ALB and EC2 security groups.
- Scope secret access to the required secret ARN.
- Use SSM instead of exposing SSH access.
- Protect Terraform state with native locking.
- Store the bootstrap state securely and keep it independent from application destruction.

## Cleanup

Destroy the application environment first:

```powershell
cd environments\dev
terraform destroy
```

Destroy the bootstrap backend only when intentionally decommissioning the complete project.
