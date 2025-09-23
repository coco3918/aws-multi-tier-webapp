# **AWS Multi-Tier Web Application**

## Project Overview
This project demonstrates a professional **AWS multi-tier web application**, designed for high availability, security, and scalability, and fault tolerance** in mind. It showcases core cloud engineering skills: infrastructure as code, automation, CI/CD readiness, and secure architecture design. Users can submit their name and email through a PHP form, which stores the data in a **MySQL RDS database**.

---
## 🚀 Features
- Static + dynamic web application hosted on **Amazon EC2 (Apache + PHP)** 
- **Amazon CloudFront** for global content delivery and caching
- **Amazon VPC** with public and private subnets for secure, isolated networking
- **NAT Gateway** for controlled outbound access  
- **Auto Scaling Group (ASG)** managing the EC2 fleet
- **Application Load Balancer (ALB)**
- **Amazon RDS (MySQL)** in Multi-AZ mode for high availability
- End-to-end **user interaction flow** (`createUser` API)
- Highly available across multiple Availability Zones (AZs)
- **Parameterized deployment scripts** for modular and reusable deployments

---
## Project Files

```
aws-multi-tier-webapp/
├── scripts/           # Deployment and setup scripts (VPC, subnets, NAT, AMI, ASG, ALB, CloudFront)
├── terraform/         # Terraform modules calling the scripts
├── webapp/            # PHP web application: createUser.html, insert.php
├── deployment_steps.md # Detailed deployment instructions
└── README.md

```

---
## Architecture Services Overview
**Three-Tier Architecture**:

1. **Presentation Layer**: `createUser.html` form `insert.php` (handles user submission to RDS), served via CloudFront + ALB
2. **Application Layer**: EC2 instances running PHP & Apache, Auto Scaling Group
3. **Database Layer**: RDS MySQL in private subnet, accessible only from web servers
4. **Scripts**: Parameterized shell scripts to provision **network, EC2, scaling, and CDN**
5. **Terraform**: Orchestrates all scripts and resources in a single deployment
---
## Architecture Overview

![AWS Webapp Architecture](images/architecture_diagram.png)

### Diagram (Text Representation)

```
Employee (User - Browser/Form)
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;v
 ┌───────────────────────────┐
 │ Amazon CloudFront         │
 │ - CDN for caching content │
 │ - Routes requests globally│
 └─────────────┬─────────────┘
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;v
 ┌───────────────────────────────────────────────┐
 │ Amazon VPC (Virtual Private Cloud)            │
 │                                               │
 │  Public Subnets (Multi-AZ)                    │
 │   ┌────────────────────┐   ┌────────────────────┐
 │   │ EC2 (Apache+PHP)   │   │ EC2 (Apache+PHP)   │
 │   │ in us-east-1a      │   │ in us-east-1b      │
 │   │ Runs:              │   │ Runs:              │
 │   │  - index.html      │   │  - insert.php      │
 │   │  - createUser API  │   │  - createUser API  │
 │   └────────────────────┘   └────────────────────┘
 │        ^                        ^
 │        |                        |
 │        └────────────┬───────────┘
 │                     |
 │        Managed by Auto Scaling Group (ASG)
 │        - Uses custom AMI
 │        - Scales in/out based on CPU/utilization
 │                                               │
 │  Private Subnets (Multi-AZ)
 │   ┌────────────────────┐   ┌────────────────────┐
 │   │ RDS (MySQL - AZ A) │   │ RDS (Standby - AZ B)│
 │   │ Primary DB         │   │ Synchronous replica │
 │   └────────────────────┘   └────────────────────┘
 │                                               │
 └───────────────────────────────────────────────┘
---
## 📡 User Interaction Flow

1. **Employee opens app** → Web UI (via CloudFront).
2. **Form/API call (`/createUser`)** → Request routed to EC2 instance running Apache + PHP.
3. **Backend logic (insert.php)** inserts record into **Amazon RDS MySQL**.
4. **Auto Scaling** ensures web tier can handle demand.
5. **Multi-AZ** setup provides fault tolerance across Availability Zones.

**Sample API Request (conceptual):**

```http
POST /createUser
Content-Type: application/json

{
  "name": "John Doe",
  "email": "john@example.com"
}
---
## Deployment Steps

See **deployment\_steps.md** for a **step-by-step guide**, including:

1. Network setup: VPC, subnets, NAT, IG, and route tables
2. EC2 instance setup and AMI creation
3. Auto Scaling Group configuration
4. Application Load Balancer creation
5. CloudFront distribution setup

All scripts and Terraform modules are **parameterized for reusable deployments**.

---

## Security Highlights

* Private subnets isolate backend servers
* NAT Gateway provides controlled outbound internet access
* Security groups restrict access to **HTTP/HTTPS** and **SSH**
* CloudFront provides **edge caching and DDoS protection**
* AMI ensures **immutable server images** for scaling

---

## Terraform Integration

* Terraform calls **all deployment scripts** via `null_resource`
* All key parameters (VPC ID, subnets, AMI, ASG, ALB, CloudFront) are configurable
* Allows **fully automated, multi-AZ, multi-tier deployment**

---

## Usage Notes

* Replace all placeholders (`<vpc_id>`, `<alb_dns>`, `<key_name>`, `<security_group_id>`) with actual values
* Web app logic remains **exactly as in your original project**
* Designed for **professional, scalable, secure deployments**
