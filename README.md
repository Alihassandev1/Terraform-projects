# Terraform AWS Projects

A hands-on Infrastructure as Code portfolio showing the progression from a basic public EC2 lab to modular AWS infrastructure and an event-driven container platform. All infrastructure is provisioned with **Terraform** and organized so each project can be explored independently.

## Project 1.0 — Public EC2 Foundations

A first AWS networking and compute lab: one VPC, one public subnet, internet routing, three EC2 instances, and an S3 bucket.

<div align="center">
  <img src="https://raw.githubusercontent.com/Alihassandev1/Terraform-projects/main/project-1.0/README-Assets/architecture.svg" width="100%" alt="Project 1.0 public EC2 architecture" />
</div>

**What it provisions**
- VPC `10.1.0.0/16`, public subnet `10.1.1.0/24`, Internet Gateway, and public route table.
- Security group with HTTP access and SSH restricted to a configured `/32` source CIDR.
- Three `t3.micro` EC2 instances created with `for_each`.
- An S3 bucket as a separate regional storage resource.

[Open Project 1.0 README](project-1.0/README.md) · [Browse Terraform](project-1.0/)

## Project 2.0 — Modular, Auto-Scaling AWS Platform

A five-phase infrastructure journey. It starts with a single EC2 foundation, introduces reusable Terraform modules and remote state, then adds Docker deployment, secrets, observability, and finally a load-balanced private Auto Scaling architecture.

<div align="center">
  <img src="https://raw.githubusercontent.com/Alihassandev1/Terraform-projects/main/project-2.0/README-Assets/architecture.svg" width="100%" alt="Project 2.0 final Phase 5 AWS architecture" />
</div>

The diagram shows the **final Phase 5 architecture**. Earlier phases remain available as separate snapshots:

| Phase | Infrastructure progression |
|---|---|
| [Phase 1](project-2.0/phase-1.0/) | VPC, public subnet, EC2, SSM IAM role, encrypted GP3 storage, and versioned S3. |
| [Phase 2](project-2.0/phase-2.0/) | Reusable network, compute, storage, and IAM modules; remote-state foundation. |
| [Phase 3](project-2.0/phase-3.0/) | Modular Dockerized EC2 deployment, cloud-init startup, SSM, and remote state. |
| [Phase 4](project-2.0/phase-4.0/) | Secrets Manager, scoped IAM access, CloudWatch Agent, CPU alarms, SNS, and dashboard. |
| [Phase 5](project-2.0/phase-5.0/) | Public ALB and NAT gateways, private EC2 Auto Scaling Group, S3 gateway endpoint, secrets, and observability. |

**Final platform capabilities**
- Public and private subnets across two Availability Zones.
- Internet-facing Application Load Balancer routing to private EC2 instances.
- Auto Scaling Group configured for 2–4 instances, with desired capacity 2.
- NAT egress, private S3 gateway endpoint, SSM access, and encrypted GP3 root volumes.
- Secrets Manager, CloudWatch logs/metrics/dashboard, CPU alarm, and SNS email alerts.
- Encrypted, versioned S3 remote state with native state locking, managed separately through bootstrap infrastructure.

[Open Project 2.0 README](project-2.0/README.md) · [Browse all phases](project-2.0/)

## Project 3.0 — Image Service Platform

A modular AWS deployment for an image application. The platform runs frontend and backend services on ECS Fargate, stores application data in PostgreSQL and S3, and processes uploaded images asynchronously with Lambda.

<div align="center">
  <img src="https://raw.githubusercontent.com/Alihassandev1/Terraform-projects/main/project-3.0/README-Assets/aws-platform-architecture.svg" width="100%" alt="Project 3.0 ECS Fargate image service architecture" />
</div>

**What it provisions**
- VPC networking with public and private subnets across two Availability Zones, NAT gateways, and an S3 gateway endpoint.
- Internet-facing ALB routing to private ECS Fargate frontend (`:3000`) and backend (`:3001`) services.
- Private PostgreSQL RDS instance with credentials managed through Secrets Manager. The development defaults use a single-AZ database.
- An imported S3 bucket for original and processed images, with browser CORS configuration and presigned upload/download flow.
- S3 `uploads/` object events invoke a container-image Lambda processor, which writes results under `processed/` and calls the backend status endpoint.
- Task IAM roles, CloudWatch log groups, and least-privilege access for application workloads.

**Image delivery boundary:** Terraform receives the frontend, backend, and Lambda ECR image URIs through input variables. The application repositories and their GitHub Actions/OIDC workflows are separate from these Terraform modules; the workflow tasks are documented in [project-3.0/docs/TASK.md](project-3.0/docs/TASK.md).

[Open Project 3.0 README](project-3.0/README.md) · [Browse Terraform](project-3.0/)

## Repository Layout

```text
Terraform-projects/
├── project-1.0/
├── project-2.0/
│   ├── phase-1.0/
│   ├── phase-2.0/
│   ├── phase-3.0/
│   ├── phase-4.0/
│   └── phase-5.0/
└── project-3.0/
```

## Prerequisites

- Terraform CLI
- AWS CLI
- An AWS account and credentials configured outside the repository
- IAM permissions for the resources in the selected project
- An EC2 key pair named `myacc` for configurations that use SSH key-pair attachment
- An email address for SNS alert confirmation in Project 2.0

Check the local toolchain and AWS identity:

```bash
terraform version
aws --version
aws sts get-caller-identity
```

## Deployment

Run each Terraform root independently. Review the project-specific README before applying.

**Project 1.0**

```bash
cd project-1.0
terraform init
terraform validate
terraform plan
terraform apply
```

**Project 2.0 — final Phase 5**

```bash
cd project-2.0/phase-5.0/environments/dev
terraform init
terraform validate
terraform plan
terraform apply
```

**Project 3.0**

```bash
cd project-3.0/environments/dev
terraform init
terraform validate
terraform plan
terraform apply
```

## Security Notes

- Never commit AWS credentials, secret values, Terraform state, or real `.tfvars` secrets.
- Review the configured SSH source CIDR in Project 1.0 before deployment.
- Keep application workloads in private subnets where the architecture provides them.
- Use IAM roles and SSM rather than long-lived access keys or exposed SSH where supported.
- Encrypt state and storage, keep S3 buckets private, and scope IAM permissions to the resources that need them.
- Confirm SNS email subscriptions before relying on alert delivery.
- Destroy application environments before removing shared bootstrap backend resources.

## Cleanup

Destroy the resources from the same Terraform root used to deploy them:

```bash
terraform destroy
```

For Project 2.0 phases with a separate bootstrap backend, destroy the application environment first. Keep the backend until its state is no longer needed.
