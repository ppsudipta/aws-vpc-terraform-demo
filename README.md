# AWS VPC & Network Foundation — Terraform Lab

A reusable Terraform demonstration of an AWS network foundation. The project focuses on subnet segmentation, route intent, security-group boundaries and repeatable infrastructure validation.

> **Project classification:** Independent technical lab. This repository demonstrates infrastructure-as-code design; it is not presented as a production environment operated for an employer.

## Engineering objectives

- Define a predictable VPC address space and subnet layout.
- Separate public ingress subnets from private application/data subnets.
- Make routing intent explicit through route tables and an Internet Gateway.
- Keep the network definition reviewable and repeatable through Terraform.
- Validate configuration before provisioning resources.

## Architecture

| Component | Configuration in this lab | Design intent |
|---|---|---|
| VPC | `10.20.0.0/16`; DNS support and hostnames enabled | Dedicated address space with room for additional subnet ranges |
| Public subnets | `10.20.1.0/24`, `10.20.2.0/24` | Internet Gateway route for public-facing resources |
| Private subnets | `10.20.11.0/24`, `10.20.12.0/24` | Separate application/data placement without direct public ingress |
| Internet Gateway | Attached to the VPC | Internet routing for the public subnet route table |
| Security group | HTTP 80 and HTTPS 443 ingress; outbound egress allowed | Baseline web ingress policy for this demonstration |

The subnet layout is intended to illustrate a multi-AZ network foundation. Review the actual Terraform variables and AWS account availability before applying it in a real account.

## Repository workflow

```bash
cp terraform.tfvars.example terraform.tfvars
terraform init
terraform fmt -check
terraform validate
terraform plan
```

Review the plan carefully before applying. To provision a disposable test environment, use `terraform apply` only after confirming the account, region, expected resources and cost implications.

To remove lab resources:

```bash
terraform destroy
```

## Engineering decisions and trade-offs

### Address planning
The VPC uses a `/16` range with `/24` subnet ranges. This leaves address space for additional tiers while keeping the initial layout easy to reason about. In a shared enterprise network, CIDRs must be checked against connected VPCs, VPNs and on-premises ranges before adoption.

### Public and private routing
Public and private subnet groups express different exposure requirements. A production design would additionally define controlled outbound paths for private workloads (for example, NAT or suitable VPC endpoints) based on service dependencies and cost.

### Security-group scope
The current baseline permits web ingress on ports 80 and 443 and allows outbound traffic. This is a demonstration baseline, not a least-privilege final policy. A production implementation should narrow ingress sources, scope egress to required destinations, and define separate security groups for edge, application and data tiers.

## Validation and troubleshooting

- Run `terraform fmt -check`, `terraform validate` and inspect `terraform plan` before applying.
- The project README records a subnet/AZ count mismatch encountered during development. The fix was to align the resource count with the configured subnet CIDR list and keep AZ selection parameterized, avoiding an index-out-of-range failure.
- The repository includes GitHub Actions validation. Treat a passing validation workflow as configuration feedback, not proof that resources have been deployed successfully in an AWS account.
- After provisioning, verify subnet associations and effective routes in AWS before attaching workloads.

## Operational considerations

- Keep account identifiers, credentials and environment-specific values out of version control.
- Use remote state with encryption, access control and state locking before team use.
- Use reviewed plans and controlled apply permissions for shared environments.
- Add explicit cost controls and teardown checks for temporary environments.

## Current scope and next engineering increments

This lab documents network primitives and validation. Potential extensions—not claims of existing implementation—include private-subnet egress design, VPC endpoints, tier-specific security groups, remote-state configuration, policy checks and automated plan review.

## Repository

https://github.com/ppsudipta/aws-vpc-terraform-demo
