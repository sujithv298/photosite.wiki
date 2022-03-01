**<u>What happens when an instance stops running</u>**

When instance stops, our website won't work and there is a loss of data where we have to create instances again. To overcome this we can create an image of the instance and view it under AMI. The AMI image can then be uploaded to the S3 Bucket and launch the AMI as an Instance. After this we can install the AWS CLI on an on-premises client and configure it with the AWS credentials generated for the VM import user. Create IAM role and then upload the image to the S3 bucket. By this way we can handle weird situations when instance stops running.

[[Assets/Images/7/1.png]]

[[Assets/Images/7/2.png]]

[[Assets/Images/7/3.png]]

[[Assets/Images/7/4.png]]

[[Assets/Images/7/5.png]]