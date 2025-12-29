\# Assignment 2 – Multi-Tier Web Infrastructure using Terraform



\## Project Overview

This project implements a complete multi-tier web infrastructure on AWS using Terraform.

The architecture includes an Nginx reverse proxy acting as a load balancer and multiple

Apache backend web servers. Infrastructure is fully automated using Terraform modules.



The setup demonstrates:

\- Infrastructure as Code (IaC)

\- Modular Terraform design

\- Secure networking and access control

\- Load balancing with backup server

\- HTTPS with self-signed SSL certificate

\## Components Description



\### 1. Networking

\- Custom VPC

\- Public subnet

\- Internet Gateway

\- Route table with internet access



\### 2. Security

\- Nginx Security Group

&nbsp; - SSH (22) from personal IP only

&nbsp; - HTTP (80) and HTTPS (443) from anywhere

\- Backend Security Group

&nbsp; - SSH (22) from personal IP

&nbsp; - HTTP (80) only from Nginx security group



\### 3. Web Servers

\- 1 Nginx reverse proxy/load balancer

\- 3 Apache backend servers

&nbsp; - web-1 (Primary)

&nbsp; - web-2 (Primary)

&nbsp; - web-3 (Backup)



---



\## Prerequisites



\### Required Tools

\- Terraform (>= 1.x)

\- AWS CLI

\- Git

\- SSH client



\### AWS Credentials Setup

Configure AWS credentials using:

```bash

aws configure

eployment Instructions

Step 1: Configure Variables



Edit terraform.tfvars:



vpc\_cidr\_block    = "10.0.0.0/16"

subnet\_cidr\_block = "10.0.10.0/24"

availability\_zone = "us-west-2a"

env\_prefix        = "prod"

instance\_type     = "t3.micro"

public\_key        = "~/.ssh/lab12\_key.pub"

private\_key       = "~/.ssh/lab12\_key"



Step 2: Initialize Terraform

terraform init



Step 3: Validate Configuration

terraform validate



Step 4: Deploy Infrastructure

terraform apply -auto-approve



Configuration Guide

Updating Backend IPs in Nginx



After Terraform deployment, update backend IPs in Nginx:



SSH into Nginx server:



ssh -i ~/.ssh/lab12\_key ec2-user@<nginx-public-ip>





Edit Nginx config:



sudo nano /etc/nginx/nginx.conf





Update upstream block:



upstream backend\_servers {

&nbsp;   server <web-1-public-ip>:80;

&nbsp;   server <web-2-public-ip>:80;

&nbsp;   server <web-3-public-ip>:80 backup;

}





Reload Nginx:



sudo nginx -t

sudo systemctl reload nginx

Testing Procedures

Load Balancing Test



Open browser: https://<nginx-public-ip>



Accept self-signed certificate warning



Refresh page multiple times



Verify traffic alternates between web-1 and web-2



web-3 should only respond if primary servers are down



Health Check

curl -k https://<nginx-public-ip>/health



Architecture Details

Network Topology



Single public subnet



All servers have public IPs



Internet access via Internet Gateway



Load Balancing Strategy



Round-robin load balancing



web-1 and web-2 are active



web-3 configured as backup server



Troubleshooting

Common Issues



SSH Connection Timeout



Ensure your current public IP is allowed in security group



Verify correct SSH key path



Nginx Not Reloading



sudo nginx -t

sudo systemctl status nginx



Log Locations



Nginx access log: /var/log/nginx/access.log



Nginx error log: /var/log/nginx/error.log



Apache log: /var/log/httpd/access\_log



Infrastructure Cleanup



To destroy all resources:



terraform destroy -auto-approve

