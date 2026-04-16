# aws-ami-autoscaling-alb-project
AWS Project: Custom AMI + Auto Scaling Group + ALB

# 🚀 AWS Project: Custom AMI + Auto Scaling Group + ALB

## 📌 Overview
This project demonstrates how to:
- Create a custom AMI from an EC2 instance
- Build a Launch Template using that AMI
- Deploy an Auto Scaling Group (ASG)
- Place instances behind an Application Load Balancer (ALB)
- Implement dynamic scaling using CPU-based policies

---

## 🏗️ Architecture

- Custom VPC (10.0.0.0/16)
- 3 Public Subnets → ALB
- 3 Private Subnets → EC2 instances (ASG)
- Internet-facing Application Load Balancer
- Target Group → ASG instances

---

## ⚙️ Steps Performed

### 1. Created Custom AMI
- Source: Running EC2 instance
- Name: `WebServer`

---

### 2. Launch Template
- Name: `WebServerLT`
- AMI: Custom AMI
- Instance Profile: `OurSystemsManagerEC2Profile`
- Monitoring: Enabled
- Security Group:
  - Name: `AllowVpcHTTP`
  - Inbound Rule: HTTP (80) from `10.0.0.0/16`

---

### 3. Auto Scaling Group
- Name: `WebServer-asg`
- Subnets: 3 Private Subnets
- Desired Capacity: 1
- Min: 1
- Max: 3

---

### 4. Application Load Balancer
- Type: Internet-facing
- Subnets: 3 Public Subnets
- Security Group:
  - Name: `OurALBSecurityGroup`
  - Inbound: HTTP (0.0.0.0/0)

---

### 5. Target Group
- Connected to ASG
- Handles HTTP traffic

---

### 6. Scaling Policy
- Type: Target Tracking
- Metric: Average CPU Utilization
- Target: 50%

---

### 7. Testing Scaling
Connected using Session Manager:
```bash
sudo stress --cpu 2
