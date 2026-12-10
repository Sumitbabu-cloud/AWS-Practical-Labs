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
- **Key Benefits:** No upfront hardware cost, rapid provisioning in minutes, global reach, elastic scaling, and pay-only-for-what-you-use billing.
- **Common Service Models:**
  - **IaaS (Infrastructure as a Service):** Rent virtual machines, storage, and networks (e.g., **Amazon EC2**, **EBS**, **VPC**).
  - **PaaS (Platform as a Service):** Deploy code without managing underlying servers or OS updates (e.g., **AWS Elastic Beanstalk**, **AWS Amplify**).
  - **SaaS (Software as a Service):** Ready-to-use applications accessed over the web.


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
| **AWS IAM** | Identity and Access Management — AWS's global service for creating users/roles and controlling who can access which services. |
| **IAM User & ARN** | A non-root identity created inside AWS for daily tasks, uniquely identified by an **ARN** (Amazon Resource Name). |
| **IAM Policy** | A permission rule document (e.g., `AmazonEC2FullAccess`) attached to a user/group/role defining allowed or denied AWS actions. |

---

## Practical Labs Index

This table links every practical lab in this repository and will be updated as new labs are added:

| # | Practical Lab | Service / Area | Focus & Key Skills | Directory | Markdown Report | PDF Report | Screenshots |
| :---: | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **01** | How to Create an EC2 Instance (Linux and Windows) – Lab 01 | Amazon EC2 (Compute) | **Part A — Windows Server 2025 (`t3.micro`, `30 GiB`, Figs 1–37):** RSA `.pem` key pair, stateful RDP/HTTP/HTTPS security group, password decryption, RDP session & termination.<br>**Part B — Amazon Linux 2023 (`t3.micro`, `8 GiB`, Figs 38–68):** AMI catalog, SSH/HTTP/HTTPS security group, browser SSH via EC2 Instance Connect, `sudo bash` root access & termination. | [1. Creation of EC2 Instance of Window and Linux](./1.%20Creation%20of%20EC2%20Instance%20of%20Window%20and%20Linux) | [practical-report.md](./1.%20Creation%20of%20EC2%20Instance%20of%20Window%20and%20Linux/practical-report.md) | [practical-report.pdf](./1.%20Creation%20of%20EC2%20Instance%20of%20Window%20and%20Linux/practical-report.pdf) | [68 Screenshots](./1.%20Creation%20of%20EC2%20Instance%20of%20Window%20and%20Linux/screenshots) |
| **02** | How to Create IAM Policy – Lab 02 | AWS IAM (Security & Access) | Creating an IAM user (`Sumit`), attaching `AmazonEC2FullAccess` directly, downloading `Sumit_credentials.csv`, verifying EC2 allowed vs. IAM/Billing `Access denied` in a Private Window, detaching policy for instant revocation & deleting test user cleanly (37 annotated screenshots with simple-English explanations). | [2. How to create IAM policy](./2.%20How%20to%20create%20IAM%20policy) | [practical-report.md](./2.%20How%20to%20create%20IAM%20policy/practical-report.md) | [practical-report.pdf](./2.%20How%20to%20create%20IAM%20policy/practical-report.pdf) | [37 Screenshots](./2.%20How%20to%20create%20IAM%20policy/screenshots) |

---

## What Practicals Are Covered & Planned

As I continue learning AWS, labs in this repository will expand across core cloud domains:

- **Compute (EC2) — Lab 01 Completed:** Launching, connecting to, configuring, and terminating Windows (`RDP`) and Amazon Linux (`EC2 Instance Connect` / `sudo bash`) instances; future labs on web servers, AMI snapshots, and EBS volumes.
- **Identity & Access Management (IAM) — Lab 02 Completed:** Creating IAM users, attaching AWS managed policies (`AmazonEC2FullAccess`), testing access boundaries (`EC2` allowed vs. `IAM` denied), instant policy revocation, and cleanup; future labs on IAM groups, roles, custom JSON policies, and MFA setup.
- **Storage (S3 & EBS):** Creating S3 buckets, managing object permissions, versioning, lifecycle rules, and static website hosting.
- **Networking (VPC):** Custom VPCs, public/private subnets, route tables, Internet Gateways, and Security Groups vs. Network ACLs.
- **Databases, Scaling & Monitoring:** Amazon RDS setup, Application Load Balancers (ALB), Auto Scaling Groups, CloudWatch alarms, and AWS Lambda basics.

---

## Repository Structure

Each lab lives in its own folder at the repository root and follows a consistent structure:

```text
AWS-Practical-Labs/
├── README.md
├── 1. Creation of EC2 Instance of Window and Linux/
│   ├── practical-report.md
│   ├── practical-report.pdf
│   └── screenshots/
│       ├── 01.aws-console-home.png
│       ├── ...
│       └── 68.instance-state-terminated.png
└── 2. How to create IAM policy/
    ├── practical-report.md
    ├── practical-report.pdf
    └── screenshots/
        ├── 01.aws-console-home.png
        ├── ...
        └── 37.iam-user-deleted-confirmation.png
```

---

## Cloud Safety & Cost Best Practices

- **Clean up after every lab:** Always **Stop** or **Terminate** practice EC2 instances — and detach policies or delete temporary IAM test users — when finished so Free Tier hours are not wasted, unexpected charges do not occur, and no stale credentials remain.
- **Protect secrets:** Never reuse lab `.pem` private keys, `.csv` credential exports, or passwords for real workloads, and avoid committing active credentials publicly.
- **Restrict firewall rules in production:** Opening RDP (`3389`) or SSH (`22`) to `0.0.0.0/0` is shown only for temporary lab testing; always use **My IP** or secure bastion/SSM access for real environments.
