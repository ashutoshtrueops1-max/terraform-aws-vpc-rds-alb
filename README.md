# Terraform AWS VPC + RDS + ALB

## 📌 Overview
This project provisions a **3-tier AWS architecture** using Terraform:
- VPC with public/private subnets
- Application Load Balancer (ALB)
- Auto Scaling Group (EC2 instances)
- RDS (MySQL, Multi-AZ)
- Security Groups + IAM roles

## 🚀 Tech Stack
- **Cloud**: AWS (VPC, EC2, RDS, ALB, IAM, Route53)
- **IaC**: Terraform
- **Automation**: Remote state using S3 + DynamoDB

## ⚡ How to Run
```bash
# Clone this repository
git clone https://github.com/ashutoshtrueops1-max/terraform-aws-vpc-rds-alb.git
cd terraform-aws-vpc-rds-alb

# Initialize Terraform
terraform init

# Review the execution plan
terraform plan

# Apply the configuration
terraform apply
