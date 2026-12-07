[⬅️ Previous Project](../database/nosql/dynmodn/) | [🏠 All Projects](../../README.md) | [Next Project ➡️](../security/)

# IAM Roles & Policies

Deploys service-assumable AWS IAM roles (for example, `ec2.amazonaws.com`), custom JSON IAM policies (such as S3 `GetObject`, `PutObject`, `ListBucket`), and role-policy attachments across `dev`, `qa`, `uat`, and `prod` using `modules/iam`.

## Environments

- `dev`
- `qa`
- `uat`
- `prod`

## Resources Used

- **Modules**: `module.iam` (`../../../../modules/iam`)
- **AWS resources** (via `modules/iam`):
  - `aws_iam_role.this`
  - `aws_iam_policy.this`
  - `aws_iam_role_policy_attachment.this`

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
