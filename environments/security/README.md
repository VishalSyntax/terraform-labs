[⬅️ Previous Project](../iam/) | [🏠 All Projects](../../README.md) | [Next Project ➡️](../DNS/)

# VPC Security Groups

Deploys VPC security groups allowing SSH (`22`), HTTP (`80`), HTTPS (`443`), and ICMP ingress from a configurable CIDR block along with all-outbound egress across `dev`, `qa`, `uat`, and `prod` using `modules/security`.

## Environments

- `dev`
- `qa`
- `uat`
- `prod`

## Resources Used

- **Modules**: `module.security` (`../../../../modules/security`)
- **AWS resources** (via `modules/security`):
  - `aws_security_group.this`
  - `aws_vpc_security_group_ingress_rule.ssh` (TCP `22`)
  - `aws_vpc_security_group_ingress_rule.http` (TCP `80`)
  - `aws_vpc_security_group_ingress_rule.https` (TCP `443`)
  - `aws_vpc_security_group_ingress_rule.icmp` (ICMP)
  - `aws_vpc_security_group_egress_rule.all_outbound` (all outbound)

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
