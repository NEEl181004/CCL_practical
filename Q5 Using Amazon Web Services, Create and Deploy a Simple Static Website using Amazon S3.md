Step 1: Open Amazon S3
1.Log in to AWS Management Console.
2.Search:
S3
3.Open:
Amazon S3

Step 2: Create S3 Bucket
1.Click:
Create bucket

Configure Bucket
1.Bucket Name
Enter unique bucket name.
Example:
my-static-site-khyati-2026
2.AWS Region
Keep default region.
Example:
us-east-1
3.Object Ownership
Keep:
ACLs disabled (recommended)
4.Block Public Access
Uncheck:
Block all public access
Tick acknowledgement checkbox.
5.Create Bucket
Click:
Create bucket

Step 3: Enable Static Website Hosting
1.Open created bucket.
2.Go to:
Properties
3.Scroll down to:
Static website hosting
4.Click:
Edit

Configure Website Hosting
1.Select:
Enable
2.Hosting type:
Host a static website
3.Index document:
index.html
4.Click:
Save changes

Step 4: Create Website Files
Create index.html
1.Create a file named:
index.html
2.Paste this code:
<!DOCTYPE html>
<html>
<head>
    <title>My AWS Website</title>
</head>
<body>
    <h1>Welcome to my S3 Static Website</h1>
    <p>This website is hosted on Amazon S3.</p>

    <img src="my-image.jpg" width="300">
</body>
</html>
3.Save file.

Step 5: Prepare Image File
Rename your image exactly as:
my-image.jpg
IMPORTANT:
Same spelling
Same extension
Lowercase letters
This was required later because image was not loading initially.

Step 6: Upload Website Files
1.Open bucket.
2.Go to:
Objects
3.Click:
Upload
4.Click:
Add files
5.Select:
index.html
my-image.jpg
6.Click:
Upload
Wait until upload completes successfully.

Step 7: Apply Bucket Policy for Public Access
1.Open:
Permissions
2.Scroll to:
Bucket policy
3.Click:
Edit
Paste Bucket Policy
Replace:
YOUR-BUCKET-NAME
with actual bucket name.
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "PublicReadGetObject",
      "Effect": "Allow",
      "Principal": "*",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::YOUR-BUCKET-NAME/*"
    }
  ]
}
Example:
"Resource": "arn:aws:s3:::my-static-site-khyati-2026/*"
4.Click:
Save changes

Step 8: Verify Image Accessibility (Important Later Fix)
Because image was not loading initially:
1.Open uploaded image:
my-image.jpg
2.Copy:
Object URL
3.Open Object URL in browser.
If image opens:
✅ Public access working correctly.
If image does not open:
Re-upload image
Ensure filename matches:
my-image.jpg
exactly as used in HTML.

Step 9: Access Website using S3 Endpoint URL
1.Go to:
Properties
2.Scroll to:
Static website hosting
3.Copy:
Bucket website endpoint
Example:
http://my-static-site-khyati-2026.s3-website-us-east-1.amazonaws.com
4.Open URL in browser.

Step 10: Verify Website
Verify:
Website loads successfully ✅
Heading visible ✅
Image visible correctly ✅
Expected webpage output:
Welcome to my S3 Static Website
with uploaded image displayed.