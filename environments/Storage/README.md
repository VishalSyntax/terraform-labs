[⬅️ Previous Project](../Networking/) | [🏠 All Projects](../../README.md) | [Next Project ➡️](../database/sql/postgracesql/)

# Multi-Env S3 Buckets

Deploys environment-tagged Amazon S3 buckets across `dev`, `qa`, `uat`, and `prod` using the reusable `modules/Storage/S3` module, with separate S3 remote state backends and `.tfvars` per environment.

## Environments

- `S3/dev`
- `S3/qa`
- `S3/uat`
- `S3/prod`

## Resources Used

- **Modules**: `module.s3_module` (`../../../../modules/Storage/S3`)
- **AWS resources** (via `modules/Storage/S3`):
  - `aws_s3_bucket.example`

## Terraform Commands Used

```bash
cd S3/dev   # or qa, uat, prod
terraform init
terraform fmt
terraform validate
terraform plan
terraform apply
terraform output
terraform destroy
```
