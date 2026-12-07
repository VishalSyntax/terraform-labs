[⬅️ Previous Project](../DNS/) | [🏠 All Projects](../../README.md) | [Next Project ➡️](https://github.com/VishalSyntax/terraform-labs/tree/day-12/environments/vpc-Peering)

# Automated EC2 Start/Stop Scheduler

Deploys scheduled EC2 start/stop automation across `dev`, `qa`, `uat`, and `prod` using Python 3.12 AWS Lambda functions, EventBridge (CloudWatch Events) cron rules, and scoped IAM permissions via `modules/ec2-start-stop`.

## Environments

- `dev`
- `qa`
- `uat`
- `prod`

## Resources Used

- **Modules**: `module.ec2_start_stop` (`../../../../modules/ec2-start-stop`)
- **Data sources & AWS resources** (via `modules/ec2-start-stop`):
  - `data.aws_iam_policy_document.lambda_assume` & `data.aws_iam_policy_document.ec2_start_stop`
  - `aws_iam_role.lambda` & `aws_iam_role_policy.ec2_start_stop`
  - `aws_lambda_function.start` & `aws_lambda_function.stop` (Python 3.12)
  - `aws_cloudwatch_event_rule.start` & `aws_cloudwatch_event_rule.stop` (cron schedule)
  - `aws_cloudwatch_event_target.start` & `aws_cloudwatch_event_target.stop`
  - `aws_lambda_permission.start` & `aws_lambda_permission.stop`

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
