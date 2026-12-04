# AWS VPC & Network Foundation (Terraform Demo)

Reusable Terraform configuration that provisions a multi-AZ AWS VPC with public and private subnets, route tables, an Internet Gateway, and a baseline web security group, validated automatically via GitHub Actions.

## Architecture Overview
- **VPC (`10.20.0.0/16`)**: DNS hostnames and DNS support enabled.
- **Public Subnets (`10.20.1.0/24`, `10.20.2.0/24`)**: Mapped to an Internet Gateway via a public route table.
- **Private Subnets (`10.20.11.0/24`, `10.20.12.0/24`)**: Isolated from direct public ingress for application/database tiers.
- **Security Group**: Allows HTTP (`80`) and HTTPS (`443`) inbound traffic and unrestricted outbound egress.

## Usage
```bash
cp terraform.tfvars.example terraform.tfvars
terraform init
terraform validate
terraform plan
```

To tear down test resources:
```bash
terraform destroy
```

## Interview Talking Points & Troubleshooting
- **CIDR Planning**: Sized the VPC as `/16` with `/24` subnets so there is plenty of headroom for future subnets without overlapping ranges.
- **What Broke & How I Fixed It**: Initial subnet creation failed when AZ count did not match subnet CIDR count; aligning `count = length(...)` and keeping `azs` parameterized prevents index-out-of-range errors.
