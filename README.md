# AWS Terraform Infrastructure Labs

a hands-on collection of reusable aws terraform modules, multi-environment infrastructure deployments (`dev`, `qa`, `uat`, `prod`), and foundational labs.  
covers core aws building blocks including vpc networking, ec2 compute, s3 storage, rds postgresql, dynamodb, iam, security groups, route 53 dns, and lambda-based ec2 scheduling.  
click 👁️ in the tables below to open each folder.

---

## modules

| # | title | module | what it does | view |
|---|-------|--------|--------------|------|
| 1 | EC2 Compute Module | `Compute` | reusable ec2 module layout for provisioning compute instances with configurable ami, instance type, and networking | [👁️](./modules/Compute/) |
| 2 | Modular VPC Network Stack | `network` | modular vpc networking stack composing vpc, public/private subnets, internet gateway, nat gateway, and route tables | [👁️](./modules/network/) |
| 3 | Standalone & Legacy VPC | `Networking` | standalone vpc module with configurable cidr and dns settings, plus a legacy multi-subnet vpc template in VPC-old | [👁️](./modules/Networking/) |
| 4 | S3 Bucket Storage | `Storage` | reusable s3 bucket module creating named buckets with environment and custom tags | [👁️](./modules/Storage/) |
| 5 | ALB, Auto Scaling & Launch Template | `aws-alb-asg-lt` | module scaffold for an application load balancer, auto scaling group, and launch template setup | [👁️](./modules/aws-alb-asg-lt/) |
| 6 | RDS PostgreSQL & DynamoDB | `database` | database modules for encrypted rds postgresql (subnet/parameter groups, sg, cloudwatch logs) and dynamodb tables | [👁️](./modules/database/) |
| 7 | IAM Roles & Policies | `iam` | reusable iam module creating an assumable service role, a custom json policy, and their policy attachment | [👁️](./modules/iam/) |
| 8 | VPC Security Groups | `security` | reusable vpc security group module allowing ssh, http, https, and icmp ingress with all outbound traffic | [👁️](./modules/security/) |
| 9 | Route 53 DNS Management | `DNS` | reusable route53 module creating a hosted zone and configurable dns records (record type, ttl, values) | [👁️](./modules/DNS/) |
| 10 | EC2 Start/Stop Scheduler | `ec2-start-stop` | automated ec2 scheduler using python 3.12 lambda functions, iam permissions, and eventbridge cron rules | [👁️](./modules/ec2-start-stop/) |
| 11 | VPC S3 Gateway Endpoints | `aws-vpc-s3-endpoints` | vpc module with s3 gateway endpoints for private s3 access without routing traffic over the internet | [👁️](https://github.com/VishalSyntax/terraform-labs/tree/day-12/modules/aws-vpc-s3-endpoints) |

---

## environments

| # | title | project | what it deploys | environments | view | arch |
|---|-------|---------|-----------------|--------------|------|------|
| 1 | Dev EC2 Compute Deployment | `Compute/EC2` | deploys dev ec2 instances with the compute module, remote-state vpc subnet lookup, and a tls/http/ssh/icmp security group | dev | [👁️](./environments/Compute/) | [🏗️](./modules/Compute/arch.png) |
| 2 | Multi-AZ VPC Network | `network/vpc` | deploys a 3-az dev vpc (`10.0.0.0/16`) with public and private subnets, internet gateway, nat gateway, and route tables | dev | [👁️](./environments/network/) | [🏗️](./modules/network/arch.png) |
| 3 | Networking VPC (S3 Module Wired) | `Networking/VPC` | deploys the dev networking/vpc environment configuration (currently wired to the s3 storage module) | dev | [👁️](./environments/Networking/) | [🏗️](./modules/Networking/arch.png) |
| 4 | Multi-Env S3 Buckets | `Storage/S3` | deploys environment-tagged amazon s3 buckets across dev, qa, uat, and prod using the storage module | dev, qa, uat, prod | [👁️](./environments/Storage/) | [🏗️](./modules/Storage/arch.png) |
| 5 | RDS PostgreSQL Database | `database/sql/postgracesql` | deploys encrypted rds postgresql instances with gp3 storage, kms encryption, remote-state vpc, and cloudwatch logs | dev, qa, uat, prod | [👁️](./environments/database/sql/postgracesql/) | [🏗️](./modules/database/arch.png) |
| 6 | DynamoDB NoSQL Table | `database/nosql/dynmodn` | deploys provisioned dynamodb tables with configurable hash and range keys across environments | dev, qa, uat, prod | [👁️](./environments/database/nosql/dynmodn/) | [🏗️](./modules/database/arch.png) |
| 7 | IAM Roles & Policies | `iam` | deploys service-assumable iam roles with custom s3-scoped policies and role-policy attachments | dev, qa, uat, prod | [👁️](./environments/iam/) | [🏗️](./modules/iam/arch.png) |
| 8 | VPC Security Groups | `security` | deploys vpc security groups permitting ssh, http, https, and icmp ingress for a configurable cidr | dev, qa, uat, prod | [👁️](./environments/security/) | [🏗️](./modules/security/arch.png) |
| 9 | Route 53 Hosted Zones & Records | `DNS` | deploys route53 hosted zones and dns `A` records for environment-specific subdomains | dev, qa, uat, prod | [👁️](./environments/DNS/) | [🏗️](./modules/DNS/arch.png) |
| 10 | Automated EC2 Start/Stop Scheduler | `ec2-start-stop` | deploys scheduled lambda + eventbridge cron rules to automatically start and stop target ec2 instances | dev, qa, uat, prod | [👁️](./environments/ec2-start-stop/) | [🏗️](./modules/aws-alb-asg-lt/arch.png) |
| 11 | Cross-VPC Peering | `vpc-Peering` | deploys vpc peering connections and route updates to enable private cross-vpc networking | dev, qa, uat, prod | [👁️](https://github.com/VishalSyntax/terraform-labs/tree/day-12/environments/vpc-Peering) | [🏗️](./modules/network/arch.png) |
| 12 | AWS VPC Endpoints Demo | `aws-vpc-endpoints-demo` | deploys gateway and interface vpc endpoints so private subnets can reach aws services without public internet | dev, qa, uat, prod | [👁️](https://github.com/VishalSyntax/terraform-labs/tree/day-12/environments/aws-vpc-endpoints-demo) | [🏗️](./modules/aws-vpc-s3-endpoints/arch.png) |

---

## daily sessions

### branch progress

| day/branch | what i learned | project |
|------------|----------------|---------|
| day-1 | aws provider, first ec2 with hardcoded values | [Compute/EC2](./environments/Compute/) |
| day-2 | variables, outputs, s3 remote backend, split files | [network/vpc](./environments/network/) |
| day-3 | alternate vpc/networking setup | [Networking/VPC](./environments/Networking/) |
| day-4 | s3 buckets, multi-env (dev/qa/uat/prod) | [Storage/S3](./environments/Storage/) |
| day-5 | rds postgresql, db subnet groups, parameter groups | [database/sql](./environments/database/sql/postgracesql/) |
| day-6 | dynamodb table, billing modes, gsi | [database/nosql](./environments/database/nosql/dynmodn/) |
| day-7 | database module pushed (sql + nosql) | [database module](./modules/database/) |
| day-8 | iam roles, policies, role-policy attachment | [iam](./environments/iam/) |
| day-9 | security groups (ssh/http/https/icmp), reusable sg module | [security](./environments/security/) |
| day-10 | route53 hosted zone, dns records (A/CNAME), multi-env | [DNS](./environments/DNS/) |
| day-11 | ec2 start/stop automation with lambda + eventbridge schedules | [ec2-start-stop](./environments/ec2-start-stop/) |

### foundational labs

| day | what i learned | view |
|-----|----------------|------|
| Day-1 | aws provider setup, first ec2 with hardcoded values | [👁️](./Day-1/) |
| Day-2 | variables, outputs, s3 remote backend, split files | [👁️](./Day-2/) |
| Day-3 | security groups (ssh/http/https/icmp), ec2 + nginx via user_data | [👁️](./Day-3/) |
| Day-4 | provisioners — file, local-exec, remote-exec over ssh | [👁️](./Day-4/) |
