[⬅️ Previous Project](../Compute/) | [🏠 All Projects](../../README.md) | [Next Project ➡️](../Networking/)

# Multi-AZ VPC Network

Deploys a 3-AZ AWS VPC (`10.0.0.0/16` in `ap-south-1`) for the `dev` environment using the modular `modules/network` stack, with public and private subnets, an Internet Gateway, a NAT Gateway with Elastic IP, and route table associations backed by S3 remote state.

## Environments

- `vpc/dev`

## Resources Used

- **Modules**: `module.aws_vpc` (`../../../../modules/network`), composed of submodules:
  - `aws_vpc.main` (`modules/network/vpc`)
  - `aws_subnet.public` & `aws_subnet.private` (`modules/network/subnets`)
  - `aws_internet_gateway.igw` (`modules/network/igw`)
  - `aws_eip.nat_eip` & `aws_nat_gateway.nat` (`modules/network/nat`)
  - `aws_route_table.public` & `aws_route_table.private` (`modules/network/rt`)
  - `aws_route_table_association.public_assoc` & `aws_route_table_association.private_assoc` (`modules/network/rt`)

## Terraform Commands Used

```bash
cd vpc/dev
terraform init
terraform fmt
terraform validate
terraform plan
terraform apply
terraform output
terraform destroy
```
