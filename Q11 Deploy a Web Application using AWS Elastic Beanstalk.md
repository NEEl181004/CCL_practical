Step 1: Open AWS Elastic Beanstalk
1.Log in to AWS Console.
2.Search:
Elastic Beanstalk
3.Open:
AWS Elastic Beanstalk

Step 2: Create Elastic Beanstalk Application
1.Click:
Create application

Step 3: Configure Application
1.Application Name
Example:
CCL-Beanstalk-App
2.Environment Type
Select:
Web server environment

Step 4: Select Platform
1.Choose:
Python
2.Platform branch:
Python 3.x
Keep default platform version.

Step 5: Upload Application Code
1.Under:
Application code
2.Choose:
Sample application


Step 6: Configure Presets
1.Choose:
Single instance (free tier eligible)

Step 7: Configure Environment Settings
(This required additional IAM role creation later in your practical.)
1.Service Role
Beside:
Service role
2.Click:
Create role
AWS opens IAM configuration.
3.Keep default Elastic Beanstalk role settings.
4.Click:
Create role
5.Return to Elastic Beanstalk page.
6.Refresh and select:
aws-elasticbeanstalk-service-role
7.EC2 Instance Profile
Beside:
EC2 instance profile
8.Click:
Create role
9.Keep default settings.
10.Click:
Create role
11.Return to Elastic Beanstalk page.
12.Refresh and select:
aws-elasticbeanstalk-ec2-role

Step 8: Configure Remaining Settings
Setting	Value
Instance Type	t3.micro
Key Pair	None
Auto Scaling	Default

Step 9: Deploy Application
1.Click:
Create application
2.Wait:
5–10 minutes
AWS automatically:
Creates EC2 instance
Configures environment
Deploys sample application

Step 10: Access Application using Generated URL
1.After deployment:
Environment health becomes:
OK
2.Copy generated URL.
Example:
http://ccl-beanstalk-app.us-east-1.elasticbeanstalk.com
3.Open URL in browser.
Sample application page opens successfully.

Step 11: Monitor Application Health and Performance
(This was verified later using Elastic Beanstalk dashboard metrics.)
1.Inside dashboard verify:
CPU Utilization graphs
Network In/Out graphs
Health monitoring
Health should show:
Green / OK
This confirmed application monitoring was working.

Step 12: Manage Environment(To be Done after Showing )
1.From:
Actions
2.you can:
Restart App Server
Rebuild Environment
Terminate Environment
3.For cleanup:
Click:
Terminate environment
Confirm environment name.
AWS removes all created resources