Step 1: Open Amazon EC2
1.Log in to AWS Console.
2.Search:
EC2
3.Open:
Amazon EC2

Step 2: Launch EC2 Instance
1.Click:
Launch instance
2.Configure Instance
Name
Example:
Apache-Web-Server
3.AMI
Select:
Amazon Linux 2023 AMI
4.Instance Type
Select:
t3.micro
5.Key Pair
Choose:
Proceed without key pair

Step 3: Configure Network Settings
1.Under:
Network settings
Click:
Edit
Allow Traffic
Tick:
Allow SSH traffic
Source:
My IP
Tick:
Allow HTTP traffic from the internet
This automatically opens:   
Port 80

Step 4: Launch Instance
1.Click:
Launch instance
2.Wait until:
Running
and:
2/2 checks passed

Step 5: Connect to EC2 Instance
1.Select instance.
2.Click:
Connect
3.Choose:
EC2 Instance Connect
4.Click:
Connect
Terminal opens successfully.

Step 6: Install Apache Web Server
Run:
sudo yum update -y
Then:
sudo yum install httpd -y

Step 7: Start and Enable Apache Service
Run:
sudo systemctl start httpd
Then:
sudo systemctl enable httpd

Step 8: Create Sample Webpage
Run:
echo "<h1>Welcome to AWS Apache Web Server</h1>" | sudo tee /var/www/html/index.html

Step 9: Configure Security Group for HTTP Access
(This was an important later fix because website initially did not open.)
1.Open:
Security Groups
2.Select instance security group.
3.Go to:
Inbound rules
4.Click:
Edit inbound rules
Verify Rules
Ensure these exist:
Type	Port	Source
SSH	22	My IP
HTTP	80	0.0.0.0/0
5.Click:
Save rules
This fixed the issue where webpage was not opening initially.

Step 10: Verify Web Server
1.Open EC2 instance.
2.Copy:
Public IPv4 address
Example:
54.xx.xx.xx
3.Open browser:
http://PUBLIC-IP
Example:
http://54.xx.xx.xx
Expected Output
Webpage displays:
Welcome to AWS Apache Web Server
This confirmed Apache server was working correctly.

Step 11: Resize Instance — Change Instance Type
1.Stop EC2 instance.
2.Open:
Actions → Instance settings → Change instance type
3.Change Type
You did not have:
t2.micro
So you selected:
t3.micro
(or another available Free Tier eligible type.)
4.Click:
Apply
5.Start instance again.

Step 12: Modify EBS Storage Volume
1.Open:
Elastic Block Store → Volumes
2.Select attached volume.
3.Click:
Actions → Modify volume

Modify Storage
Increase size.
Example:
8 GB → 10 GB
4.Click:
Modify
5.Confirm:
Yes
This completed EBS resizing.