# AWS Two-Tier Web Architecture using CloudFormation

<p align="center">

<img src="https://img.shields.io/badge/AWS-CloudFormation-FF9900?style=for-the-badge&logo=amazonaws&logoColor=white"/>
<img src="https://img.shields.io/badge/AWS-VPC-232F3E?style=for-the-badge&logo=amazonaws&logoColor=white"/>
<img src="https://img.shields.io/badge/AWS-EC2-FF9900?style=for-the-badge&logo=amazonaws&logoColor=white"/>
<img src="https://img.shields.io/badge/AWS-Application_Load_Balancer-232F3E?style=for-the-badge&logo=amazonaws&logoColor=white"/>
<img src="https://img.shields.io/badge/AWS-NAT_Gateway-FF9900?style=for-the-badge&logo=amazonaws&logoColor=white"/>
<img src="https://img.shields.io/badge/Linux-Apache_DHTTPD-D22128?style=for-the-badge&logo=apache&logoColor=white"/>

</p>

<p align="center">
Production-ready AWS Two-Tier Web Architecture built using <b>AWS CloudFormation</b>. The infrastructure follows Infrastructure as Code (IaC) principles by provisioning a secure VPC, public and private subnets, an Application Load Balancer, a Bastion Host, a NAT Gateway, and an Apache web server running on a private EC2 instance.
</p>

---

# Overview

This project demonstrates a **production-style two-tier web architecture** that is fully automated using **AWS CloudFormation**.

Instead of manually creating AWS resources, the complete infrastructure is deployed from a **single CloudFormation template**, making the environment repeatable, scalable, and easy to manage.

The architecture follows AWS best practices by placing the web server inside a **private subnet**, exposing it only through an **Application Load Balancer**, while administrative access is provided securely through a **Bastion (Jump) Host**.

This project showcases practical skills in:

- Infrastructure as Code (IaC)
- AWS Networking
- Secure Cloud Architecture
- Linux Server Automation
- EC2 Bootstrapping with UserData
- Load Balancing
- Cloud Security

---

# Architecture

```text
                          Internet
                              │
                    ┌─────────▼─────────┐
                    │ Application Load  │
                    │     Balancer      │
                    └─────────┬─────────┘
                              │
      ┌───────────────────────┴────────────────────────┐
      │                                                │
 Public Subnet (AZ-1)                         Public Subnet (AZ-2)
      │
 ┌──────────────┐
 │ Bastion Host │
 └──────┬───────┘
        │ SSH
        ▼
 Private Subnet (AZ-1)
 ┌──────────────┐
 │ App Server   │
 │ Apache HTTPD │
 └──────┬───────┘
        │
   NAT Gateway
        │
    Internet
```

---

# Project Screenshots

## CloudFormation Stack

![CloudFormation Stack](screenshots/stack.png)

---

## Stack Events

![Stack Events](screenshots/stack-events.png)

---

## Stack Outputs

![Stack Outputs](screenshots/stack-outputs.png)

---

## Stack Resources (Part 1)

![Stack Resources 1](screenshots/stack-resources1.png)

---

## Stack Resources (Part 2)

![Stack Resources 2](screenshots/stack-resources2.png)

---

## Application Running

![Application](screenshots/application.png)

---

# Features

- Infrastructure fully automated using AWS CloudFormation
- Production-style two-tier AWS architecture
- Custom VPC with DNS support enabled
- Public and Private subnets across multiple Availability Zones
- Internet Gateway for public internet access
- NAT Gateway for secure outbound internet connectivity
- Internet-facing Application Load Balancer
- Private EC2 Application Server
- Bastion Host for secure SSH access
- Security Groups implementing least-privilege access
- Apache HTTP Server installed automatically using EC2 UserData
- Target Group health checks
- Easily reusable Infrastructure as Code template

---

# AWS Services Used

| AWS Service | Purpose |
|-------------|---------|
| Amazon VPC | Creates isolated networking environment |
| Amazon EC2 | Hosts Bastion Host and Application Server |
| Application Load Balancer | Distributes incoming HTTP traffic |
| Target Group | Performs health checks |
| Internet Gateway | Public internet connectivity |
| NAT Gateway | Outbound internet for private instances |
| Elastic IP | Required by NAT Gateway |
| Route Tables | Controls subnet routing |
| Security Groups | Firewall rules |
| AWS CloudFormation | Infrastructure provisioning |

---

# Infrastructure Components

| Component | Description |
|-----------|-------------|
| VPC | Custom VPC with DNS support |
| Public Subnets | Host ALB and Bastion Host |
| Private Subnets | Host Application Server |
| Internet Gateway | Internet access for public resources |
| NAT Gateway | Secure outbound internet for private resources |
| Bastion Host | Secure SSH gateway |
| Application Server | Apache web server inside private subnet |
| Application Load Balancer | Routes HTTP requests |
| Target Group | Monitors application health |

---

# Security Architecture

- Application Server has **no public IP address**
- Internet users access only the Application Load Balancer
- SSH access is allowed only to the Bastion Host
- Application Server accepts SSH only from the Bastion Host
- Application Server accepts HTTP traffic only from the Load Balancer
- Security Groups enforce least-privilege access
- Private instances access the internet only through the NAT Gateway

---

# Project Structure

```text
aws-two-tier-web-architecture-cloudformation/
│
├── screenshots/
│   ├── application.png
│   ├── stack.png
│   ├── stack-events.png
│   ├── stack-outputs.png
│   ├── stack-resources1.png
│   └── stack-resources2.png
│
├── two-tier-web-architecture.yaml
└── README.md
```

---

# CloudFormation Parameters

| Parameter | Default Value |
|-----------|---------------|
| AmiId | ami-0b519d86134871cb6 |
| KeyName | firstinstance |
| JumpServerInstanceType | t3.micro |
| AppServerInstanceType | t3.micro |
| SSHLocation | 0.0.0.0/0 *(Restrict to your IP in production)* |

---

# Troubleshooting

### ALB returns 502 or 503

- Verify Target Group health status.
- Ensure Apache HTTP Server is running.
- Confirm Security Group rules.
- Verify the Target Group health check path.

### UserData did not execute

Check the log file:

```bash
/var/log/user-data.log
```

### Private EC2 cannot access the internet

- Verify NAT Gateway is available.
- Check Private Route Table.
- Confirm subnet associations.
- Verify Security Group outbound rules.

---

# Learning Outcomes

This project demonstrates practical experience with:

- Infrastructure as Code (IaC)
- AWS CloudFormation
- Amazon VPC
- Public & Private Networking
- Security Groups
- NAT Gateway
- Internet Gateway
- Application Load Balancer
- Target Groups
- Linux Administration
- Apache HTTP Server
- EC2 UserData Automation
- Cloud Security Best Practices

---

# Future Enhancements

- Auto Scaling Group
- Amazon RDS (MySQL)
- HTTPS using AWS Certificate Manager (ACM)
- Route 53 custom domain
- AWS CloudWatch Monitoring
- AWS WAF integration
- GitHub Actions CI/CD Pipeline
- Terraform implementation
- Amazon S3 static content hosting

---

# Author

**Md Ayan Ahmed**

Cloud & DevOps Enthusiast

GitHub: https://github.com/iamayan17

LinkedIn: *(Add your LinkedIn profile here)*

---

# Repository Topics

`aws` `cloudformation` `devops` `infrastructure-as-code` `iac` `amazon-vpc` `amazon-ec2` `application-load-balancer` `alb` `nat-gateway` `bastion-host` `linux` `apache` `networking` `aws-project` `cloud`
