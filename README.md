<<<<<<< HEAD
# Terraform Project README

This README provides Terraform-specific documentation for the AWS Session Manager and S3 gateway endpoint project. 

## Purpose

The configuration creates:

- A `10.0.0.0/16` VPC.
- Three private subnets.
- Three private EC2 instances.
- An EC2 IAM role and instance profile.
- SSM interface VPC endpoints.
- An S3 gateway VPC endpoint.

No internet gateway or NAT gateway is configured.

## Project Files

| File | Responsibility |
|---|---|
| `fe-vpc.tf` | VPC, private subnets, route tables, and route table associations |
| `fe-private-instances.tf` | AMI lookups and EC2 instances |
| `session-manager.tf` | IAM role, instance profile, security groups, and SSM endpoints |
| `s3-gateway-endpoint.tf` | S3 gateway endpoint |
| `variables.tf` | Terraform input variables |
| `outputs.tf` | Terraform outputs |
| `providers.tf` | AWS provider |
| `versions.tf` | Terraform and AWS provider constraints |
| [amis/README.md](./amis/README.md) | Original Packer AMI documentation |

The Packer-specific companion document is [amis/README.packer.md](./amis/README.packer.md).

## EC2 Instances

### Instance 01

`frontend_private_instance01` uses a fixed custom AMI in owner account `967622094243`. Its user-data script:

- Enables shell logging at `/var/log/user-data.log`.
- Downloads `amazon-ssm-agent.deb` from the regional SSM S3 bucket.
- Installs, enables, and starts the SSM Agent.

The download uses the S3 gateway endpoint because the instance has no direct internet route.

### Instance 02

`frontend_private_instance02` uses the latest Canonical Ubuntu 24.04 AMI. Its AMI already includes the SSM Agent.

### Instance 03

`frontend_private_instance03` uses the latest Amazon Linux 2 AMI. Its AMI already includes the SSM Agent.

## Deployment

```bash
terraform init
terraform fmt -check
terraform validate
terraform plan
terraform apply
```

Available variables and defaults are documented in [variables.tf](./variables.tf). The original overview and deployment notes remain in [README.md](./README.md).

## Session Manager

After deployment:

```bash
terraform output
terraform output -raw session_manager_commands
```

Start a session using the instance ID:

```bash
aws ssm start-session --target <INSTANCE_ID>
```

The AWS CLI command output and additional troubleshooting notes are retained in [README.md](./README.md).

## Cleanup

```bash
terraform destroy
```
=======
# aws-ssm-without-vpc-endpoint
>>>>>>> a814c616c1bcc62fc4f8007a3986f5b99d3bdbe4
