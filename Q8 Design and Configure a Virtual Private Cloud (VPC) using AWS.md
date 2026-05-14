Step 1: Open Amazon VPC
1.Log in to AWS Console.
2.Search:
VPC
3.Open:
Amazon VPC

Step 2: Create Custom VPC
1.Click:
Create VPC
2.Configure VPC
Select:
VPC and more
(This automatically creates subnets, route tables, gateways, etc.)
VPC Configuration

Setting	Value
Name tag:	CCL-Custom-VPC
IPv4 CIDR:	10.0.0.0/16
Number of Availability Zones:	2
Public Subnets:	2
Private Subnets:	2
NAT Gateway:	1 per AZ

3.Click:
Create VPC
Wait until VPC creation completes successfully.

Step 3: Verify Public and Private Subnets
1.In left menu open:
Subnets
2.Verify:
2 Public Subnets
2 Private Subnets
across different Availability Zones.
Example:
us-east-1a
us-east-1b
This completed creation of additional subnets in another Availability Zone.

Step 4: Verify Internet Gateway and NAT Gateway
Internet Gateway
1.Open:
Internet Gateways
2.Verify gateway attached to:
CCL-Custom-VPC
3.NAT Gateway
Open:
NAT Gateways
4.Verify NAT Gateway status:
Available
This allows private subnet internet access.

Step 5: Verify Route Tables and Associations
1.Open:
Route Tables
2.Verify:
Public Route Table
Contains route:
Destination	Target
0.0.0.0/0	Internet Gateway
Private Route Table
Contains route:
Destination	Target
0.0.0.0/0	NAT Gateway
3.Verify subnet associations:
Public subnets attached to public route table
Private subnets attached to private route table
This completed subnet association and routing configuration.

Step 6: Create Security Group for HTTP Access
1.Open:
Security Groups
2.Click:
Create security group
3.Configure Security Group
Setting	Value
Name	Web-Server-SG
VPC	CCL-Custom-VPC
4.Add Inbound Rules
Type	Port	Source
HTTP	80	0.0.0.0/0
SSH	22	My IP
5.Click:
Create security group

Step 7: Launch EC2 Instance in Public Subnet
1.Open:
Amazon EC2
2.Click:
Launch instance
Configure EC2 Instance
Setting	Value
Name:	VPC-Web-Server
AMI:	Amazon Linux 2023
Instance Type:	t3.micro
3.Network Settings
Click:
Edit
Configure:
Setting	Value
VPC:	CCL-Custom-VPC
Subnet:	Public Subnet
Auto-assign Public IP:	Enable
Security Group:	Web-Server-SG

Step 8: Configure Web Server using User Data Script
1.Scroll to:
Advanced details
2.Paste in:

User data
#!/bin/bash
yum update -y
yum install -y httpd
systemctl start httpd
systemctl enable httpd

echo "<h1>Success! Web Server launched in Custom VPC</h1>" > /var/www/html/index.html

3.This automatically:
Installs Apache
Starts Apache
Creates webpage
during instance launch.

Step 9: Launch EC2 Instance
1.Click:
Launch instance
2.Wait until:
Running
and:
2/2 checks passed

Step 10: Verify Web Server Accessibility
1.Open EC2 instance.
2.Copy:
Public IPv4 DNS
Example:
ec2-xx-xx-xx.compute-1.amazonaws.com
3.Open browser:
http://PUBLIC-DNS
Example:
http://ec2-xx-xx-xx.compute-1.amazonaws.com
4.Expected Output
Webpage displays:
Success! Web Server launched in Custom VPC
This confirms successful VPC and web server configuration.