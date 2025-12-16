# EC2 Static Website Hosting Project
This project demonstrates how to host a static website on AWS EC2 using Apache Web Server.
An EC2 instance is launched, configured with security groups, and a static HTML page is deployed and accessed via a public IP.

🪜 Step-by-Step Implementation
1️⃣ Launch EC2 Instance

AMI: Amazon Linux 2

Instance Type: t2.micro

Security Group:

SSH (22) – My IP

HTTP (80) – Anywhere

# Connect to EC2 
ssh -i key.pem ec2-user@<Public-IP>
    or 
    Direct connect

# Install appache    
sudo yum update -y
sudo yum install httpd -y

# Start appache 
sudo systemctl start httpd
sudo systemctl enable httpd

# Deploy web
cd /var/www/html
sudo index.html

# index.html
<h1>EC2 Website Working Successfully</h1>
<p>Deployed by Nikita </p>

# Access web 
open browser

http://<EC2-Public-IP>


