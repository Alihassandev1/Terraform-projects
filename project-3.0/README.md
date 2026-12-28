# Project 3.0 — Image Service Infrastructure

Terraform code for the **image-service** platform: VPC networking, private PostgreSQL RDS, ECS Fargate compute, S3 image storage, and an event-driven Lambda image processor.

## Architecture

<div align="center">
  <img src="./README-Assets/aws-platform-architecture.svg" width="100%" alt="Project 3.0 ECS Fargate image service architecture" />
</div>

The diagram distinguishes resources managed by this Terraform stack from the external image-delivery workflow. The frontend, backend, and Lambda ECR image URIs are supplied through Terraform input variables; ECR repositories and GitHub Actions/OIDC workflows are documented separately in [docs/TASK.md](docs/TASK.md).

## Application Flow

1. The browser reaches the public Application Load Balancer. HTTP uses port `80`; an HTTPS listener can be configured when an ACM certificate and domain are supplied.
2. The ALB routes the default frontend path to the **Next.js frontend** on port `3000`, and `/api/*` requests to the **NestJS backend** on port `3001`.
3. Both ECS Fargate services run in private subnets without public IP assignment.
4. The backend connects to private PostgreSQL RDS and issues presigned S3 URLs. The browser uploads and downloads images directly from S3 using those URLs.
5. New objects under `uploads/` trigger the image-processor Lambda. It reads the original, writes the compressed result under `processed/`, and calls the backend status endpoint.
6. NAT gateways provide private-subnet outbound access, while an S3 gateway endpoint provides a private route to S3. CloudWatch receives application and Lambda logs.

## Infrastructure Components

| Area | Resources |
|---|---|
| Network | VPC, two public subnets, two private subnets, internet gateway, NAT gateways, route tables, security groups, S3 gateway endpoint |
| Ingress | Internet-facing Application Load Balancer, frontend/backend target groups, path-based routing, health checks |
| Compute | ECS cluster, Fargate frontend and backend services, task definitions, execution/task IAM roles |
| Database | Private PostgreSQL RDS instance and DB subnet group; master credentials managed by Secrets Manager |
| Object storage | Imported S3 bucket, CORS configuration, `uploads/` and `processed/` object prefixes |
| Processing | Container-image Lambda, S3 object-created notification, scoped S3 read/write IAM permissions |
| Observability | CloudWatch log groups for frontend, backend, and Lambda |

## Important Configuration Notes

- The development database defaults to **single-AZ**; this is not a Multi-AZ high-availability database configuration.
- The ALB listener can be configured for HTTPS when certificate inputs are provided. The current ALB security group includes HTTP ingress on port `80`; add the matching inbound `443` rule before enabling public HTTPS.
- The Terraform stack consumes ECR image URIs through `frontend_image`, `backend_image`, and `lambda_image`. The external build/push workflows are tracked in [docs/TASK.md](docs/TASK.md), not provisioned by these modules.
- S3 bucket access should remain private; browser access is intended to use presigned URLs issued by the backend.

## Deployment

From `project-3.0/environments/dev`:

```bash
terraform init
terraform validate
terraform plan
terraform apply
```

Review the variable values before applying, especially the image URIs, ALB certificate/domain settings, and application secret configuration.

## Cleanup

From the same environment root:

```bash
terraform destroy
```
