[⬅️ Previous Project](../security/) | [🏠 All Projects](../../README.md) | [Next Project ➡️](../ec2-start-stop/)

# Route 53 Hosted Zones & Records

Deploys Amazon Route 53 hosted zones and configurable DNS records (`A` records, TTL, and record values) for environment-specific subdomains across `dev`, `qa`, `uat`, and `prod` using `modules/DNS`.

## Environments

- `dev`
- `qa`
- `uat`
- `prod`

## Resources Used

- **Modules**: `module.dns` (`../../../../modules/DNS`)
- **AWS resources** (via `modules/DNS`):
  - `aws_route53_zone.this`
  - `aws_route53_record.this`

## Terraform Commands Used

```bash
cd dev   # or qa, uat, prod
terraform init
terraform fmt
terraform validate
terraform plan
terraform apply
terraform output
terraform destroy
```
