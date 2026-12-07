[⬅️ Previous Project](../network/) | [🏠 All Projects](../../README.md) | [Next Project ➡️](../Storage/)

# Networking VPC (S3 Module Wired)

Development environment configuration under `VPC/dev` with S3 remote backend state (`backend.tf`) and Terraform version constraints (`versions.tf`). Currently references `modules/Storage/S3` in `VPC/dev/main.tf`.

## Environments

- `VPC/dev`

## Resources Used

- **Modules**: `module.s3_module` (`../../../../modules/Storage/S3`)
- **AWS resources** (via `modules/Storage/S3`):
  - `aws_s3_bucket.example`

## Terraform Commands Used

```bash
cd VPC/dev
terraform init
terraform fmt
terraform validate
terraform plan
terraform apply
terraform output
terraform destroy
```
