# AWS Practical Labs

A hands-on, step-by-step collection of **Amazon Web Services (AWS)** practical labs documented with beginner-friendly explanations, sequentially numbered screenshots, Markdown guides, and downloadable PDF reports.

---

## Why This Repository Exists

Learning cloud engineering is much easier when every concept is backed by real, repeatable hands-on practice. I created this repository to:

- **Document every AWS practical step by step** with annotated screenshots so each lab can be reproduced without missing a single screen or setting.
- **Explain cloud concepts in simple, plain language** alongside technical AWS terms, making it useful both for quick revision and for beginners getting started with AWS.
- **Build a structured, growing portfolio of cloud labs** where every new practical lives cleanly in its own folder with both Markdown (`.md`) and PDF (`.pdf`) reports.
- **Reinforce good cloud habits**, including proper firewall/security group configuration and terminating lab resources afterward to avoid unexpected AWS charges.

---

## Core Definitions

### What is Cloud Computing?
**Cloud computing** is the on-demand delivery of IT resources—such as virtual servers, storage, databases, networking, and software—over the internet with pay-as-you-go pricing. Instead of buying, powering, and maintaining physical computers yourself, you rent only what you need, when you need it, from a cloud provider's data centers.

- **Key Benefits:** No upfront hardware cost, rapid provisioning in minutes, global reach, elastic scaling, and pay-only-for-what-you-use billing.
- **Common Service Models:**
  - **IaaS (Infrastructure as a Service):** Rent virtual machines, storage, and networks (e.g., **Amazon EC2**, **EBS**, **VPC**).
  - **PaaS (Platform as a Service):** Deploy code without managing underlying servers or OS updates (e.g., **AWS Elastic Beanstalk**, **AWS Amplify**).
  - **SaaS (Software as a Service):** Ready-to-use applications accessed over the web.

### What is AWS (Amazon Web Services)?
**AWS (Amazon Web Services)** is Amazon's cloud computing platform offering 200+ services across compute, storage, databases, networking, security, DevOps, and AI. Resources are hosted inside geographically isolated **AWS Regions** (for example, Asia Pacific Sydney `ap-southeast-2`) made up of multiple **Availability Zones** for reliability and fault tolerance.

### Quick Glossary of Common Terms Used in These Labs

| Term | Simple Meaning |
| :--- | :--- |
| **AWS Region** | The physical geographic location of Amazon's data centers where your resources run (e.g., `ap-southeast-2` for Sydney). |
| **Availability Zone (AZ)** | One or more isolated data centers inside an AWS Region (e.g., `ap-southeast-2b`). |
| **Amazon EC2** | Elastic Compute Cloud — the AWS service used to rent and manage virtual servers (Windows or Linux) in the cloud. |
| **EC2 Instance** | A single virtual computer created and running inside Amazon EC2. |
| **AMI (Amazon Machine Image)** | The operating system template used to launch an instance (e.g., Windows Server 2025 or Amazon Linux 2023). |
| **Instance Type** | The hardware size (CPU and memory) of your virtual server, such as `t3.micro` for Free Tier practice. |
| **Key Pair (`.pem`)** | Cryptographic login credentials used to decrypt a Windows Administrator password or authenticate via SSH on Linux. |
| **Security Group** | A virtual firewall controlling which network traffic (such as RDP `3389`, SSH `22`, HTTP `80`, HTTPS `443`) can reach your instance. |
| **RDP / SSH** | Remote connection protocols: **RDP** opens a graphical Windows desktop; **SSH** opens a Linux command-line terminal. |
| **Stop vs. Terminate** | **Stop** shuts down an instance so you can restart it later; **Terminate** permanently deletes the instance and stops compute billing. |

---

## Practical Labs Index

This table links every practical lab in this repository and will be updated as new labs are added:

| # | Practical Lab | Service / Area | Focus & Key Skills | Directory | Markdown Report | PDF Report | Screenshots |
| :---: | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **01** | Creation of EC2 Instance of Windows | Amazon EC2 (Compute) | Launch Windows Server 2025 (`t3.micro`), create `.pem` key pair, configure RDP/HTTP/HTTPS security group, decrypt password, connect via RDP, terminate instance | [01.Creation of EC2 Instance of Windows](./01.Creation%20of%20EC2%20Instance%20of%20Windows) | [practical-report.md](./01.Creation%20of%20EC2%20Instance%20of%20Windows/practical-report.md) | [practical-report.pdf](./01.Creation%20of%20EC2%20Instance%20of%20Windows/practical-report.pdf) | [37 Screenshots](./01.Creation%20of%20EC2%20Instance%20of%20Windows/screenshots) |
| **02** | Creation of EC2 Instance of Linux | Amazon EC2 (Compute) | Launch Amazon Linux 2023 (`t3.micro`, `8 GiB`), configure SSH/HTTP/HTTPS security group, connect in browser via EC2 Instance Connect, switch to `root` (`sudo bash`), terminate instance | [2.Creation of EC2 Instance of Linux](./2.Creation%20of%20EC2%20Instance%20of%20Linux) | [practical-report.md](./2.Creation%20of%20EC2%20Instance%20of%20Linux/practical-report.md) | [practical-report.pdf](./2.Creation%20of%20EC2%20Instance%20of%20Linux/practical-report.pdf) | [31 Screenshots](./2.Creation%20of%20EC2%20Instance%20of%20Linux/screenshots) |

---

## What Practicals Are Covered & Planned

As I continue learning AWS, labs in this repository will expand across core cloud domains:

- **Compute (EC2):** Launching, connecting to, configuring, and terminating Windows and Linux instances; hosting basic web servers; AMI snapshots and EBS volumes.
- **Identity & Access Management (IAM):** Creating IAM users, groups, roles, least-privilege policies, and MFA setup.
- **Storage (S3 & EBS):** Creating S3 buckets, managing object permissions, versioning, lifecycle rules, and static website hosting.
- **Networking (VPC):** Custom VPCs, public/private subnets, route tables, Internet Gateways, and Security Groups vs. Network ACLs.
- **Databases, Scaling & Monitoring:** Amazon RDS setup, Application Load Balancers (ALB), Auto Scaling Groups, CloudWatch alarms, and AWS Lambda basics.

---

## Repository Structure

Each lab lives in its own folder at the repository root and follows a consistent structure:

```text
AWS-Practical-Labs/
├── README.md
├── 01.Creation of EC2 Instance of Windows/
│   ├── practical-report.md
│   ├── practical-report.pdf
│   └── screenshots/
│       ├── 01.aws-console-home.png
│       ├── ...
│       └── 37.instance-state-terminated.png
└── 2.Creation of EC2 Instance of Linux/
    ├── practical-report.md
    ├── practical-report.pdf
    └── screenshots/
        ├── 01.search-ec2-service.png
        ├── ...
        └── 31.instance-state-terminated.png
```

---

## Cloud Safety & Cost Best Practices

- **Clean up after every lab:** Always **Stop** or **Terminate** practice EC2 instances when finished so Free Tier hours are not wasted and unwanted charges do not occur.
- **Protect secrets:** Never reuse lab `.pem` private keys or passwords for real workloads, and avoid committing active credentials publicly.
- **Restrict firewall rules in production:** Opening RDP (`3389`) or SSH (`22`) to `0.0.0.0/0` is shown only for temporary lab testing; always use **My IP** or secure bastion/SSM access for real environments.
