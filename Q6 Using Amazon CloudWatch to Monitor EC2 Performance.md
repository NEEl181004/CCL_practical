Step 1: Launch EC2 Instance
1.Log in to AWS Console.
2.Search:
EC2
3.Open:
Amazon EC2
4.lick:
Launch instance

Q6 Using Amazon CloudWatch to Monitor EC2 Performance
Aim

To monitor the performance of an Amazon EC2 instance using Amazon CloudWatch and configure a CPU utilization alarm.

Step 1: Launch EC2 Instance
Log in to AWS Console.
Search:
EC2
Open:
Amazon EC2
Click:
Launch instance

Configure Instance
1.Name
Example:
CloudWatch-Test-Instance
2.AMI
Select:
Amazon Linux
3.Instance Type
Select:
t3.micro
(Free Tier)
4.Key Pair
Select:
Proceed without key pair
5.Network Settings
Keep default settings.
6.Launch Instance
Click:
Launch instance
7.Wait until instance state becomes:
Running

Step 2: Open Amazon CloudWatch
1.Search:
CloudWatch
2.Open:
Amazon CloudWatch

Step 3: Access EC2 Metrics
1.In left menu click:
Metrics
2.Click:
All metrics
3.Open:
EC2
4.Click:
Per-Instance Metrics
5.Select your EC2 instance.

Step 4: Monitor Key Metrics
Monitor the following metrics:
Metric	Description
CPUUtilization:	CPU usage percentage
DiskReadOps:	Disk read operations
NetworkIn:	Incoming network traffic
NetworkOut:	Outgoing network traffic
CloudWatch graphs for these metrics will be displayed.

Step 5: Create CloudWatch Alarm
1.In CloudWatch left menu click:
Alarms
2.Click:
Create alarm
3.Click:
Select metric
4.Navigate:
EC2 → Per-Instance Metrics
5.Tick ONLY:
CPUUtilization
for your EC2 instance.
6.In newer AWS interface:
Click:
Actions → Create alarm

Step 6: Configure Alarm Condition
Set the following:
Setting	Value
Threshold type:Static
Condition:	Greater
Threshold value:	70
This means the alarm triggers when CPU usage exceeds 70%.
Click:
Next

Step 7: Configure Notification Action
1.Under Notification:
Select:
In alarm
2.Select:
Create new topic
3.topic name:
Example:
CPU_Alert_Topic
4.Enter your email address.
5.Click:
Create topic
6.Open email inbox.
7.Click:
Confirm subscription
8.Alarm name:
Example:
High-CPU-Alarm
9.Click:
Create alarm
Alarm state initially shows:
ok

Step 8: Verify Alarm Functionality
Connect to EC2 Instance
1.Go to EC2.
2.Select instance.
3.Click:
Connect
4.Open:
EC2 Instance Connect
5.Click:
Connect

Step 9: Generate CPU Load
Initial CPU Load Command
Run:
sha1sum /dev/zero &
Wait 5–10 minutes.
If alarm does not trigger, use stronger CPU load commands.

Strong CPU Load Commands
Run:
yes > /dev/null &
yes > /dev/null &
yes > /dev/null &
yes > /dev/null &

Verify CPU Usage
Run:
top
High CPU usage will be displayed.
Press:
q
to exit.

Step 10: Verify Alarm Status
1.Go to:
CloudWatch → Alarms
2.Alarm state changes from:
OK
to:
In alarm
3.Email/SNS notification is received successfully.
This confirms alarm functionality.

Step 11: Stop CPU Load Processes
Run:
killall yes
killall sha1sum
CPU usage returns to normal.
Alarm eventually changes back to:
OK