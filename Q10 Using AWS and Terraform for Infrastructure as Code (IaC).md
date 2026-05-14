Step 1: Install Terraform
1.Download Terraform from:
Terraform Download Page
2.Install Terraform on system.
3.Add Terraform to system PATH.

Step 2: Verify Terraform Installation
1.Open CMD/Terminal and run:
terraform -v
2.Expected output:
Terraform v1.x.x

Step 3: Create Working Directory
Create folder:
terraform-lab
Open VS Code or terminal inside this folder.

Step 4: Initialize Terraform
Run:
terraform init
Terraform initializes required provider plugins.

Step 5: Install AWS CLI
Download AWS CLI from:
AWS CLI Download
Install AWS CLI successfully.

Step 6: Create IAM User for Terraform
(This was required later because fresh AWS account had no IAM user.)
1.Open:
AWS Identity and Access Management
2.Go to:
Users
3.Click:
Create user

Configure User
1.User name:
terraform-user
2.Tick:
Provide user access to the AWS Management Console
3.Choose:
I want to create an IAM user

Step 7: Attach Permissions
1.Select:
Attach policies directly
2.Search:
AdministratorAccess
3.Tick:
AdministratorAccess
4.Click:
Create user

Step 8: Create Access Key
1.Open created user:
terraform-user
2.Open:
Security credentials
3.Scroll to:
Access keys
4.Click:
Create access key
5.Choose:
Command Line Interface (CLI)
6.Create access key.
AWS provides:
Access Key ID
Secret Access Key
7.IMPORTANT:
Copy both immediately because secret key is shown only once

Step 9: Configure AWS Credentials
1.Run:
aws configure
2.Enter:
Field	Value
AWS Access Key ID	Your Access Key
AWS Secret Access Key	Your Secret Key
Default region	us-east-1
Output format	json

Step 10: Create Terraform Configuration File
1.Create file:
main.tf
2.Paste:
provider "aws" {
  region = "us-east-1"
}

resource "aws_security_group" "allow_web_ssh" {
  name = "allow_web_ssh"

  ingress {
    from_port   = 22
    to_port     = 22
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }

  ingress {
    from_port   = 80
    to_port     = 80
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }

  egress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }
}

resource "aws_instance" "my_ec2" {
  ami           = "ami-0c02fb55956c7d316"
  instance_type = "t3.micro"

  vpc_security_group_ids = [
    aws_security_group.allow_web_ssh.id
  ]

  tags = {
    Name = "Terraform-Lab-Instance"
  }
}

Step 12: Preview Infrastructure Changes
Run:
terraform plan
Terraform displays resources to be created.

Step 13: Provision Resources
1.Run:
terraform apply
2.Type:
yes
3.Terraform creates:
EC2 instance
Security Group

Step 14: Verify EC2 Instance
1.Open:
Amazon EC2
2.Open:
Instances
3.Verify instance:
Terraform-Lab-Instance
Status:
Running

Step 15: Access Instance and Validate Deployment
(You used EC2 Instance Connect because no .pem key pair was created.)
1.Select instance.
2.Click:
Connect
3.Choose:
EC2 Instance Connect
4.Click:
Connect
Successful terminal access verified deployment.

Step 16: Terminate All Resources(To be done after Showing to Ma'am)
1.Run:
terraform destroy
2.Type:
yes
3.Terraform removes:
EC2 instance
Security Group
All created resources