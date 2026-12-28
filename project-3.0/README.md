# project-3.0 — image-service infrastructure

Terraform code for the **image-service** project: VPC networking, RDS
PostgreSQL, ECS Fargate compute, S3 storage, and the CI/CD wiring described in
[`docs/TASK.md`](docs/TASK.md).

## Architecture

<div align="center">
<img src="https://raw.githubusercontent.com/Alihassandev1/Terraform-projects/main/README-Assets/aws-platform-architecture.svg" width="100%" alt="AWS architecture diagram for the image processing platform"/>
</div>

### Flow in words

1. The **browser** reaches the app through the **ALB** (HTTPS 443), which
   routes to the **frontend** (Next.js :3000) and **backend** (NestJS :3001)
   Fargate services in the private subnets.
2. The **backend** talks to **RDS PostgreSQL** (5432), **S3** (via the AWS
   SDK), and reads credentials from **Secrets Manager**.
3. The **browser** uploads/downloads images directly with **presigned S3
   URLs** — objects land in `uploads/`.
4. An **S3 object-created event** triggers the **image-processor Lambda**,
   which reads from `uploads/`, writes the compressed result to `processed/`,
   and calls back to the backend (`POST /internal/images/events`) to mark the
   record `PROCESSED` / `FAILED`.
5. **GitHub Actions** authenticates to AWS via **OIDC** (no static keys),
   pushes images to **ECR**, and ECS pulls them to deploy.
6. **NAT gateways** give the private subnets outbound access (ECR pulls,
   Secrets Manager, AWS APIs), and containers ship logs to **CloudWatch**.
