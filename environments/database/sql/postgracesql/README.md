[⬅️ Previous Project](../../../Storage/) | [🏠 All Projects](../../../../README.md) | [Next Project ➡️](../../nosql/dynmodn/)

# RDS PostgreSQL Database

Deploys KMS-encrypted Amazon RDS PostgreSQL instances (`gp3` storage, custom DB parameter & subnet groups, VPC security group rules, and CloudWatch log exports) across `dev`, `qa`, `uat`, and `prod`, sourcing VPC/subnets and KMS key details from remote S3 Terraform state.

## Environments

- `dev`
- `qa`
- `uat`
- `prod`

## Resources Used

- **Data sources** (`data.tf`):
  - `data.terraform_remote_state.network`
  - `data.terraform_remote_state.kms`
- **Modules**: `module.rds` (`../../../../../modules/database/rds`)
- **AWS resources** (via `modules/database/rds`):
  - `aws_db_instance.this`
  - `aws_db_subnet_group.this`
  - `aws_db_parameter_group.this`
  - `aws_security_group.this`
  - `aws_vpc_security_group_ingress_rule.postgres` & `aws_vpc_security_group_ingress_rule.vpc`
  - `aws_vpc_security_group_egress_rule.all`
  - `aws_cloudwatch_log_group.postgresql`
  - `aws_iam_role.monitoring` & `aws_iam_role_policy_attachment.monitoring`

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
