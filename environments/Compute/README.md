⬅️ Previous Project | [🏠 All Projects](../../README.md) | [Next Project ➡️](../network/)

# Dev EC2 Compute Deployment

Deploys development EC2 compute instances using the `modules/Compute/EC2` module, retrieving the target VPC and public subnet IDs from remote S3 Terraform state and attaching a security group allowing HTTP, HTTPS, SSH, and ICMP traffic.

## Environments

- `EC2/dev`

## Resources Used

- **Data sources**: `data.terraform_remote_state.vpc_backend` (reads `vpc_id` and `public_subnet_01_id` from S3 remote state)
- **Modules**: `module.ec2_module` (`../../../../modules/Compute/EC2`)
- **AWS resources** (`EC2/dev/sg.tf`):
  - `aws_security_group.allow_tls`
  - `aws_vpc_security_group_ingress_rule.http_rule` (TCP `80`)
  - `aws_vpc_security_group_ingress_rule.https_rule` (TCP `443`)
  - `aws_vpc_security_group_ingress_rule.ssh_rule` (TCP `22`)
  - `aws_vpc_security_group_ingress_rule.icmp_rule` (ICMP)
  - `aws_vpc_security_group_egress_rule.outbound_traffic` (all outbound)

## Terraform Commands Used

```bash
cd EC2/dev
terraform init
terraform fmt
terraform validate
terraform plan
terraform apply
terraform output
terraform destroy
```
