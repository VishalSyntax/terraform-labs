[⬅️ Previous Project](../../sql/postgracesql/) | [🏠 All Projects](../../../../README.md) | [Next Project ➡️](../../../iam/)

# DynamoDB NoSQL Table

Deploys Amazon DynamoDB tables with configurable billing mode, read/write capacity units, and hash + range key attributes across `dev`, `qa`, `uat`, and `prod` using `modules/database/dynamodb` and S3 remote state.

## Environments

- `dev`
- `qa`
- `uat`
- `prod`

## Resources Used

- **Modules**: `module.dynmodb_module` (`../../../../../modules/database/dynamodb`)
- **AWS resources** (via `modules/database/dynamodb`):
  - `aws_dynamodb_table.basic_dynamodb_table`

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
