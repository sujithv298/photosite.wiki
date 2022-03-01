**<u>Running PhotoSite Ruby on Rails Application on AWS -</u>** [https://www.youtube.com/watch?v=7FPGT5bM5is](https://www.youtube.com/watch?v=7FPGT5bM5is)

1. Firstly login to your EC2 instance using putty. Here, you will use .ppk file you have generated.
2. Open putty and go to 'Session', then give your instance's IPV4 public IP address in Host name, Port is 22, connection type is SSH. Next go to 'Data' under 'Connection' and give username as 'ec2-user'.
3. Then expand SSH->click on Auth and click on browse for private key for authentication and navigate to .ppk file location and choose it and click on open.

[[Assets/Images/9/1.png]]

4. Once login is successful give below commands in ec2 instance commandLine:

sudo yum update -y

sudo yum install docker -y

sudo service docker start

sudo docker run -it -p 3000:3000 yd8937/photosite:photositeapp

[[Assets/Images/9/2.png]]

5. Then open browser and paste IPV4 public address then you must able to see 'PhotoSite' Users List.

[[Assets/Images/9/3.png]]

[[Assets/Images/9/4.png]]

[[Assets/Images/9/5.png]]