<div align="center">

# ☕ End-to-End AWS Cloud Architecture for a Café Web Application

**Static hosting · Dynamic LAMP application · Custom VPC · Auto Scaling · Serverless reporting**

![AWS](https://img.shields.io/badge/Amazon_AWS-232F3E?style=for-the-badge&logo=amazonwebservices&logoColor=white)
![Amazon S3](https://img.shields.io/badge/Amazon_S3-569A31?style=for-the-badge&logo=amazons3&logoColor=white)
![Amazon EC2](https://img.shields.io/badge/Amazon_EC2-FF9900?style=for-the-badge&logo=amazonec2&logoColor=white)
![AWS Lambda](https://img.shields.io/badge/AWS_Lambda-FF9900?style=for-the-badge&logo=awslambda&logoColor=white)
![Linux](https://img.shields.io/badge/LAMP_Stack-FCC624?style=for-the-badge&logo=linux&logoColor=black)

*AWS Academy Cloud Architecting · CLCT4010 Challenge Labs · George Brown College*

</div>

---

## 📌 Table of Contents

- [Overview](#-overview)
- [Architecture](#️-architecture)
- [Request & Reporting Flow](#-request--reporting-flow)
- [Architecture Components](#-architecture-components)
- [Challenge Labs Completed](#-challenge-labs-completed)
- [Security](#-security)
- [Key Features](#-key-features)
- [Screenshots](#-screenshots)
- [Skills Demonstrated](#-skills-demonstrated)
- [Contact](#-contact)

---

## 🧭 Overview

This project designs and builds a complete AWS architecture for a café's web presence. It grows in stages, the same way a real business would:

> 🌐 **static website** → 💻 **dynamic web app** → 🔒 **secure network** → ⚖️ **highly available and scalable** → ⚡ **serverless automation**

It was built through **five challenge labs** from the AWS Academy Cloud Architecting course, each simulating a real-world requirement for the café.

---

## 🏗️ Architecture

```mermaid
flowchart TB
    U[👤 Customers] --> S3[🪣 Amazon S3<br/>Static website<br/>Versioning · Lifecycle]
    S3 -. cross-region replication .-> S3R[🪣 S3 replica bucket<br/>second Region]
    U --> ELB[⚖️ Elastic Load Balancer]

    subgraph VPC[🌍 Custom VPC · Multi-AZ]
        subgraph PUB[Public subnets]
            NAT[NAT Gateway]
            BH[🛡️ Bastion Host]
        end
        subgraph PRIV[Private subnets]
            ASG[Auto Scaling Group<br/>EC2 LAMP instances<br/>from launch template + AMI]
            L1[λ DataExtractor]
        end
    end

    ELB --> ASG
    ASG -->|outbound updates| NAT
    ADMIN[👨‍💻 Admin] -->|SSH| BH -->|SSH passthrough| ASG

    EB[⏰ EventBridge<br/>daily schedule · planned] --> L2[λ SalesAnalysisReport]
    L2 --> L1
    L1 --> ASG
    L2 --> SNS[📣 Amazon SNS] --> MAIL[📧 Email report]
```

---

## 🔄 Request & Reporting Flow

| # | Step |
| --- | --- |
| 1 | Customers reach the café site through the **Elastic Load Balancer** |
| 2 | Traffic is spread across **EC2 instances** in an **Auto Scaling Group** across multiple Availability Zones |
| 3 | The application servers run in **private subnets**, never exposed directly to the internet |
| 4 | A **NAT Gateway** gives private instances secure outbound internet access |
| 5 | **Lambda** functions pull sales data and build a sales analysis report |
| 6 | **SNS** emails the report to subscribers |

---

## 🧱 Architecture Components

<table>
<tr>
<td valign="top" width="50%">

### 🌐 Static Website
- **Amazon S3** static website hosting
- **Bucket policy** for public read access
- **Versioning** enabled
- **Lifecycle policies** to manage old object versions
- **Cross-Region Replication** for durability

### 💻 Dynamic Application
- **Amazon EC2** running a **LAMP stack** (Linux, Apache, MySQL, PHP)
- Café application installed and tested
- **AMI** created for reusable infrastructure
- Second instance launched from the AMI

</td>
<td valign="top" width="50%">

### 🌍 Networking (VPC)
- **Custom VPC** with **public and private subnets**
- **NAT Gateway** for private-subnet outbound access
- **Bastion host** with **SSH passthrough**
- **Custom Network ACLs** for traffic control

### ⚖️ Scalability & Availability
- Network extended across **multiple Availability Zones**
- **Launch template** for consistent instances
- **Auto Scaling Group**
- **Elastic Load Balancer**, tested under load

### ⚡ Serverless
- **AWS Lambda**: `DataExtractor` (in the VPC) and `SalesAnalysisReport`
- **Amazon SNS** topic with an email subscription
- **Amazon EventBridge** daily schedule for the report (designed; the lab account blocked creating it)

</td>
</tr>
</table>

---

## 🧪 Challenge Labs Completed

| Module | Challenge Lab | What was built |
| --- | --- | --- |
| **4** | Creating a Static Website for the Café | S3 bucket, website hosting, public-read bucket policy, versioning, lifecycle policies, cross-Region replication |
| **5** | Creating a Dynamic Website for the Café | Analyzed the EC2 LAMP environment, installed and tested the café app, created an AMI, launched and verified a second instance |
| **7** | Creating a VPC Networking Environment | Public and private subnets, bastion host, NAT gateway, private EC2 instance, SSH passthrough, custom network ACL and testing |
| **10** | Creating a Scalable and Highly Available Environment | Multi-AZ network, launch template, Auto Scaling group, load balancer, load-balancing and auto-scaling tests |
| **14** | Implementing a Serverless Architecture | `DataExtractor` Lambda in the VPC, `SalesAnalysisReport` Lambda, SNS topic and email subscription, report testing; EventBridge daily trigger designed (blocked by lab permissions) |

> **Note:** In Module 14, the lab account didn't have permission to create the Amazon EventBridge schedule, so that step couldn't be completed and the lab scored 30/35. Every other task was completed successfully.

---

## 🔐 Security

- 🔒 **Private subnet isolation** for application servers
- 🛡️ **Bastion host** as the only SSH entry point, using SSH passthrough to private instances
- 🪪 **IAM roles** for EC2 and Lambda instead of stored credentials
- 🚧 **Restricted security groups** that allow only required ports and sources
- 📜 **Custom network ACL rules** as a second layer of subnet-level control

---

## 🚀 Key Features

- ✅ **Highly available**: Multi-AZ deployment behind a load balancer
- 📈 **Scalable**: Auto Scaling adds and removes instances with demand
- 🔁 **Repeatable**: AMIs and launch templates give identical instances every time
- 🤖 **Automated reporting**: Lambda + SNS deliver sales reports by email
- 🧱 **Secure by design**: layered network and access controls
- 💾 **Durable storage**: S3 versioning, lifecycle rules, and cross-Region replication

---

## 📸 Screenshots

Screenshots of every lab task, plus the **AWS Academy Grades** report for each module, are in the [`/screenshots`](./screenshots) folder.

---

## 🧠 Skills Demonstrated

`AWS Cloud Architecture` · `Amazon VPC` · `Public & Private Subnets` · `NAT Gateway` · `Bastion Host` · `Network ACLs` · `Security Groups` · `Amazon EC2` · `AMI` · `Launch Templates` · `Auto Scaling` · `Elastic Load Balancing` · `Multi-AZ High Availability` · `Amazon S3` · `S3 Versioning & Lifecycle` · `Cross-Region Replication` · `LAMP Stack` · `AWS Lambda` · `Amazon SNS` · `IAM Roles` · `Serverless Architecture`

---

## 📬 Contact

<div align="center">

Built by **[Hikmatullah Shinwari](https://github.com/shinwari27)**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/hikmatullah-shinwari-368826287)
[![GitHub](https://img.shields.io/badge/GitHub-shinwari27-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/shinwari27)

</div>
