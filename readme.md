# 🖥️ Simple EC2 Web Server on AWS

This project demonstrates how to set up and host a simple web server using **Amazon EC2** within a **Virtual Private Cloud (VPC)**. It helps beginners understand the fundamentals of AWS networking, security groups, and server configuration.

---

## 🚀 Project Overview

The goal is to deploy a web server (Apache or Nginx) on an EC2 instance and make it accessible via the Internet.  
This setup introduces the basics of AWS compute and networking services, including **EC2, VPC, Internet Gateway**, and **Security Groups**.

![Alt Text](./img-2.png)
---

## 🧱 Architecture

1. **VPC (Virtual Private Cloud):** Isolated virtual network for your resources.  
2. **Subnet:** Logical section of the VPC for hosting EC2 instances.  
3. **Internet Gateway:** Connects your VPC to the public Internet.  
4. **Route Table:** Routes Internet traffic through the Internet Gateway.  
5. **Security Group:** Acts as a firewall to control inbound and outbound traffic.  
6. **EC2 Instance:** Virtual server where Apache or Nginx is installed.  
7. **Elastic IP (Optional):** Provides a static IP address to your instance.

---

## 🪜 Step-by-Step Setup

### 1. Create a VPC
- Go to **VPC Dashboard → Create VPC**  
- CIDR block: `10.0.0.0/16`  
- Name: `MyVPC`

### 2. Create a Subnet
- In **Subnets → Create subnet**  
- Select `MyVPC`  
- CIDR block: `10.0.1.0/24`  
- Availability Zone: `ap-south-1a`

### 3. Create and Attach an Internet Gateway
- Go to **Internet Gateways → Create Internet Gateway**  
- Name: `MyIGW`  
- Attach to your VPC

### 4. Create a Route Table
- Go to **Route Tables → Create Route Table**  
- Associate it with `MyVPC`  
- Add a route:
  - **Destination:** `0.0.0.0/0`
  - **Target:** `MyIGW`  
- Associate the subnet with this route table

### 5. Launch an EC2 Instance
- **AMI:** Amazon Linux 2 or Ubuntu  
- **Instance Type:** `t2.micro` (Free-tier eligible)  
- **Network:** `MyVPC`  
- **Subnet:** `MySubnet`  
- **Auto-assign Public IP:** Enabled  
- **Security Group:**  
  - Allow **HTTP (80)** from `0.0.0.0/0`  
  - Allow **SSH (22)** from your IP  
- Launch and download the **key pair**

### 6. Connect to EC2 Instance
Use the SSH command:
```bash
ssh -i "your-key.pem" ec2-user@<Public-IP>
```
### 7. Install a Web Server

For Amazon Linux:
```bash
sudo yum update -y
sudo yum install httpd -y
sudo systemctl start httpd
sudo systemctl enable httpd
```
### 8. Verify

Open your browser and go to:
```bash
http://<Public-IP>
```
![Alt Text](./img-1.png)


### 🧠 Key Learnings

- Setting up and managing an EC2 instance inside a VPC

- Configuring Internet Gateway, Route Tables, and Security Groups

- Hosting a basic web application

- Understanding traditional server management vs. serverless architecture