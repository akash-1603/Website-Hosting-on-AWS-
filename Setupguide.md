Step-by-Step Implementation
=
Step1.
First we should have the AWS account created or with IAM User you can login
=
<img width="1920" height="949" alt="Screenshot (11)" src="https://github.com/user-attachments/assets/dfe93707-7e5e-41b6-ab3d-b2fb8dc86903" />

Step2.Create a Private S3 Bucket for Static Files 
=
1. Navigate to S3 → Create Bucket 

    o Name: my-lab-private-static-files1 

    o Region: (Choose the same region as your EC2 instances) 

2. Permissions 

    o Keep Block all public access =✅ON    
 
3. Upload Files 

    o Upload: 

    ON 

   ▪ logo.png 
    
   ▪ style.css 
<img width="1898" height="917" alt="Screenshot 2025-09-22 143350" src="https://github.com/user-attachments/assets/3b5887f1-224d-4751-84bb-d95b7d6cc42b" />
<img width="1903" height="909" alt="Screenshot 2025-09-22 143417" src="https://github.com/user-attachments/assets/28074b30-dacd-48b1-b9aa-b4853e08f3f1" />

Step3. Create an IAM Role for EC2 to Access S3 
=
1. Go to IAM → Roles → Create Role 

2. Trusted Entity: AWS Service → EC2 

3. Permissions: Attach a custom policy: 

Custom S3 Read-Only Policy (Least Privilege) 

{ 

"Version": "2012-10-17", 

"Statement": [ 

{ 

} 

] 

} 

"Effect": "Allow", 


"Action": ["s3:GetObject"], 

"Resource": "arn:aws:s3:::my-lab-private-static-files1/*" 

4. Role Name: EC2-S3-readrole10

5. Review and Create
<img width="1892" height="917" alt="image" src="https://github.com/user-attachments/assets/691f662f-803b-497a-b312-52e0ca254137" />

Step4.Launch Two EC2 Instances with IAM Role 
=
1. Go to EC2 → Launch Instance 

2. AMI: Amazon Linux 2 (or latest Amazon Linux) 

3. Instance Type: t2.micro (Free tier eligible) 

4. IAM Role: Select EC2-S3-readrole10 

5. Security Group: Allow: 

   o Port 80 (HTTP) 
  
   o Port 22 (SSH) 

6. User Data Script: (Automates Nginx + file fetch + index setup)
   #!/bin/bash 

   yum update -y 

   yum install -y nginx awscli 

   systemctl enable --now nginx 

   mkdir -p /usr/share/nginx/html 

   aws s3 cp s3://my-lab-private-static-files1/logo.png /usr/share/nginx/html/ 

   aws s3 cp s3://my-lab-private-static-files1/style.css /usr/share/nginx/html/ 

   cat <<EOF > /usr/share/nginx/html/index.html 

   <!doctype html> 

   <html> 
   
     <head> 
    
       <title>EC2 + S3 + IAM Lab</title> 

   <link rel="stylesheet" href="style.css"> 
   
   </head> 
 
  <body> 

    <h1>Hello from \$(hostname)</h1> 

<img src="logo.png" width="200"> 

<p>Static files securely served from S3 using IAM Role</p> 

</body> 

</html> 

EOF
<img width="1895" height="348" alt="image" src="https://github.com/user-attachments/assets/6fbb0802-4840-43a3-8fea-854340348d64" />

Step5. Create an Application Load Balancer (ALB) 
=
1. Go to EC2 → Load Balancers → Create Load Balancer 

2. Select Application Load Balancer 

   o Name: myalb10
  
   o Scheme: Internet-facing 
  
   o Listener: Port 80 (HTTP)

3. Availability Zones: Select the AZs where your EC2 instances are running 

4. Create Target Group 

  o Target Type: Instance 
  
  o Protocol: HTTP 
  
  o Port: 80 

5. Register Targets: Add both EC2 instances 

6. Create Load Balancer
<img width="1897" height="918" alt="image" src="https://github.com/user-attachments/assets/4e8a8ed5-ed67-4da5-987a-627504095ff7" />
<img width="1897" height="917" alt="image" src="https://github.com/user-attachments/assets/2f7e71df-f470-4011-a1d0-43e7b7c828ee" />

Step6. Testing the Setup 
=
  • Go to EC2 → Load Balancers 
  
  • Copy the DNS name of your ALB (e.g., myalb10-123456.elb.amazonaws.com) 

  • Open it in your browser. 

✅Expected Output:
=
• Page displays: 

o “Hello from ip-xxx-xx-xx-xx” (hostname varies between EC2-1 and EC2-2) 

o Logo image (from S3, served securely) 

o Styled by style.css

• Refresh the page a few times to observe load balancing 
<img width="802" height="98" alt="image" src="https://github.com/user-attachments/assets/a6044bca-b1d5-4bd8-bb14-2aefdca2499c" />




