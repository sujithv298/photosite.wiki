**<u>AWS S3 Bucket Creation -</u>** [https://www.youtube.com/watch?v=7FPGT5bM5is](https://www.youtube.com/watch?v=7FPGT5bM5is)

1. In AWS Management console, got to S3 under storage services.
2. Click on "Create bucket" and give a unique bucket name.

[[Assets/Images/4/1.png]]

3. Deselect "Block all public access" and click on create bucket.

[[Assets/Images/4/2.png]]

4. Click on "Upload"->"Add files" and select images on system to be uploaded.

[[Assets/Images/4/3.png]]

5. Go to bucket permissions tab and click on edit for Bucket policy.

[[Assets/Images/4/4.png]]

6. Click on policy generator and then choose "S3 bucket policy", * for principal ,get object,put object, give bucket arn (append /*) and then click on "Add Statement and "Generate Policy".

[[Assets/Images/4/5.png]]

[[Assets/Images/4/6.png]]

7. Copy json policy generated and paste in bucket policy page and save changes.

[[Assets/Images/4/7.png]]

[[Assets/Images/4/8.png]]

8. All objects became public now.

[[Assets/Images/4/9.png]]