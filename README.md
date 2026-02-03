# AWS EC2 Provisioning using Manual Method and Terraform

Provisioning AWS EC2 instances manually and using Terraform (Infrastructure as Code) with step-by-step documentation.

---

## Task Objective

Learn AWS core concepts and Terraform.  
Launch an EC2 instance manually in AWS.  
Provision an EC2 instance using Terraform.  
Document the entire process.

---

## 1️⃣ Manual EC2 Launch Steps

1. Log in to the AWS Console
2. Go to **EC2 → Instances → Launch Instance**
3. Select **Ubuntu Server 22.04 LTS (AMI)**
4. Choose **t3.micro** instance type (free tier eligible)
5. Configure network and default **VPC/Subnet**
6. Add a security group allowing:
   - SSH (port 22)
   - HTTP (port 80) if needed
7. Select an existing key pair or create a new one
8. Launch the instance

### Result

- EC2 instance manually created
- **Name:** manual-EC2
- **Instance Type:** t3.micro
- **AMI:** Ubuntu 22.04 LTS

---

## 2️⃣ Terraform Setup Steps

### Step 1: Install Terraform
- 1.Installed Terraform on Windows
- 2.Verified installation using:
```bash
terraform -version

Step 2: Create Project Folder

mkdir aws-ec2-terraform
cd aws-ec2-terraform

Step 3: provider.tf

hcl
terraform {
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 6.30.0"
    }
  }
  required_version = ">= 1.5.0"
}

provider "aws" {
  region = "ap-south-1" # Mumbai
}
Step 4: main.tf
hcl
resource "aws_instance" "terraform_ubuntu" {
  ami           = "ami-0f58b397bc5c1f2e8" # Ubuntu 22.04 LTS
  instance_type = "t3.micro"
  key_name      = "Manual-key"

  tags = {
    Name = "terraform-ubuntu-ec2"
  }
}
Step 5: Provision EC2 with Terraform

terraform init    # Initialize Terraform
terraform plan    # Review execution plan
terraform apply   # Create EC2 instance

Result

.Terraform successfully created a new EC2 instance

.Instance Name: terraform-ubuntu-ec2

Notes

.The manually created EC2 instance was destroyed in a previous run because it was not defined in main.tf

.Terraform manages only those resources which are defined in .tf files

Key Points / Lessons Learned

.Terraform is declarative and ensures infrastructure matches .tf configuration

.Resources not defined in Terraform files can be destroyed on terraform apply

.Terraform makes infrastructure reproducible and version-controlled

.AWS CLI and Terraform together allow manual and automated infrastructure management
Project Structure
aws-ec2-terraform/
├─ main.tf
├─ provider.tf
├─ AWS-EC2-Terraform.md
├─ screenshots/
│  ├─ manual_ec2.png
│  └─ terraform_ec2.png









