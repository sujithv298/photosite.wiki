**<u>YouTube URL for creating EC2 Instance - </u>** [https://www.youtube.com/watch?v=7FPGT5bM5is](https://www.youtube.com/watch?v=7FPGT5bM5is)

1. Go to AWS Management Console. Under Services click on EC2.
2. Click "Launch Instances" click next until you reach selecting security group.

[[Assets/Images/2/1.png]]

Select "Amazon Linux 2 AMI" which is of free tier and choose instance type as t2.micro which is again free tier.

[[Assets/Images/2/2.png]]

[[Assets/Images/2/3.png]]

3. In security group create new one with inbound rules having SSH on port 22, HTTP on port 80 from anywhere.

[[Assets/Images/2/4.png]]

4. Click Review and launch and then "launch"

5. Click "Download a Key pair" which is of .pem file format and save it safely.

[[Assets/Images/2/5.png]]

6. Using puttygen, convert .pem file to .ppk file and store it safely as this will be used to login to EC2 instance.

[[Assets/Images/2/6.png]]