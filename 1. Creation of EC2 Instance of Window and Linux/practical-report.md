# How to Create an EC2 Instance (Linux and Windows) – Lab 01

---

## 1. What is EC2?

**Amazon Elastic Compute Cloud (Amazon EC2)** is the core Infrastructure-as-a-Service (IaaS) compute service provided by Amazon Web Services (AWS). It supplies secure, resizable virtualized compute capacity — known as *EC2 instances* — hosted across AWS global data centers. Rather than procuring, powering, and maintaining physical server hardware on-premises, organizations and practitioners can provision virtual servers over the internet on demand, configure their operating system, compute capacity, storage, and networking rules within minutes, and decommission them whenever workloads complete.

This unified laboratory combines two foundational cloud compute exercises:
- **Part A (Windows Server 2025):** Focuses on RSA key-pair credential decryption and Remote Desktop Protocol (RDP) administration.
- **Part B (Amazon Linux 2023):** Focuses on lightweight Linux provisioning, SSH firewall policy configuration, browser-based access via EC2 Instance Connect, and administrative privilege escalation via `sudo bash`.

### What is EC2 used for?
- **Hosting Web Applications and Backend Services:** Enterprises deploy scalable web servers, application backends, enterprise portals, and APIs on EC2 instances configured for continuous 24/7 availability independent of local client machines.
- **Cross-Platform Remote Workstations and Servers:** Practitioners can run either graphical Windows Server environments (via RDP) or lightweight headless Linux cloud servers (via SSH) from any local workstation.
- **Isolated Testing and Sandbox Environments:** Engineers and students utilize disposable virtual instances to experiment with operating system configuration, firewall policies, and software deployment without risking host machine stability.
- **Elastic Resource Utilization and Cost Optimization:** Compute capacity can be scaled horizontally or vertically on demand and stopped or terminated immediately after task completion under a pay-as-you-go billing model.

> **Dedicated Note: AWS Regions and Availability Zones**
>
> **AWS Region:** An AWS Region is a distinct, geographically isolated cluster of data center facilities located in a specific part of the world (for example, `ap-southeast-2` in Sydney, Australia, or `us-east-1` in Northern Virginia). Selecting an appropriate Region directly governs network latency for end users, regulatory data residency compliance, regional service availability, and resource pricing. Most EC2 resources — including instances, AMIs, key pairs, and VPCs — are strictly Region-scoped.
>
> **Availability Zone (AZ):** Each AWS Region consists of multiple physically separated, isolated data center locations known as Availability Zones (e.g., `ap-southeast-2a`, `ap-southeast-2b`, and `ap-southeast-2c`). Each AZ operates with independent power distribution, cooling infrastructure, and physical security while remaining interconnected via ultra-low-latency, high-bandwidth redundant fiber links. Deploying workloads across multiple AZs protects applications against single-facility failures. In this lab, both the Windows and Linux instances launched inside Region `ap-southeast-2` were scheduled into Availability Zone **`ap-southeast-2b`**.

---

## 2. Lab Configuration Summary

The table below compares the exact cloud infrastructure specifications provisioned and verified across both Part A (Windows) and Part B (Linux).

| Parameter & Short Meaning | Part A: Windows EC2 Instance | Part B: Linux EC2 Instance |
| :--- | :--- | :--- |
| **Region & AZ**<br>_Geographic AWS location (Region) and isolated data center facility (Availability Zone)._ | Asia Pacific (Sydney) — `ap-southeast-2` (`ap-southeast-2b`) | Asia Pacific (Sydney) — `ap-southeast-2` (`ap-southeast-2b`) |
| **Instance Name & ID**<br>_Custom label (Name tag) and unique AWS resource identifier for each VM._ | `Sumitvm windows` (`i-0176427b1a5a61173`) | `Sumitvm linux` (`i-02bd4fc5ca3796bbe`) |
| **Amazon Machine Image (AMI)**<br>_Pre-configured OS template defining system software and boot configuration._ | Microsoft Windows Server 2025 Base (`ami-08d277b5a24a92e6f`, 64-bit x86, Free tier eligible) | Amazon Linux 2023 kernel-6.18 AMI (`ami-07300d93018670078`, 64-bit x86, Free tier eligible) |
| **Instance Type**<br>_Virtual hardware size defining allocated vCPU, RAM, and network performance._ | `t3.micro` (General-purpose, Free tier eligible) | `t3.micro` (General-purpose, Free tier eligible) |
| **Root Storage (EBS)**<br>_Persistent Elastic Block Store virtual hard disk holding the OS volume._ | `30 GiB` | `8 GiB` |
| **Authentication / Key Pair**<br>_Cryptographic key credentials used to decrypt passwords or authenticate SSH._ | `Sumitvmwindowsa` (`RSA`, `.pem` file for password decryption) | Managed temporary SSH keys via EC2 Instance Connect |
| **VPC & Subnet**<br>_Isolated Virtual Private Cloud network and IP subnet hosting the instance._ | `vpc-0fc8d1055061cd86d` • `subnet-0912b7ca420c377dd` | `vpc-0fc8d1055061cd86d` • `subnet-0912b7ca420c377dd` |
| **Firewall (Security Group)**<br>_Stateful virtual firewall controlling allowed inbound ports and protocols._ | `launch-wizard-3` (`sg-006afd4d8443bec77`) — RDP (`3389`), HTTPS (`443`), HTTP (`80`) | `launch-wizard-5` (`sg-031e6dd1e9200a3ad`) — SSH (`22`), HTTPS (`443`), HTTP (`80`) |
| **Network Addressing**<br>_Public endpoint (DNS/IP) for remote access and private internal VPC IP._ | Public DNS: `ec2-13-236-195-18.ap-southeast-2.compute.amazonaws.com` • Private IP: `172.31.39.177` | Public IP: `16.179.154.155` • Private IP: `172.31.47.154` |
| **Access Protocol & User**<br>_Remote management protocol (RDP GUI / SSH shell) and default login account._ | RDP via `Sumitvm windows.rdp` • User: `Administrator` | Browser SSH (EC2 Instance Connect) • User: `ec2-user` (escalated via `sudo bash` to `root`) |

---

## 3. Step-by-Step Lab

### Part A: Launching and Connecting to a Windows EC2 Instance (Figures 1–37)

#### Step 1: Accessing the AWS Management Console and EC2 Dashboard
The lab begins by logging into the AWS Management Console and choosing any desired AWS Region from the top-right navigation bar (in this practical, **Asia Pacific (Sydney) (`ap-southeast-2`)** is selected). From the console home screen, "EC2" is searched in the top search bar, and *EC2 — Virtual Servers in the Cloud* is selected to open the Amazon EC2 dashboard.

![Figure 1: AWS Management Console Home showing global search bar and Regional session in ap-southeast-2](./screenshots/01.aws-console-home.png)

![Figure 2: Querying EC2 from the AWS Management Console global navigation bar](./screenshots/02.aws-search-bar.png)

![Figure 3: Selecting EC2 (Virtual Servers in the Cloud) from AWS Services search results](./screenshots/03.search-ec2-service.png)


#### Step 2: Click "Launch Instance" to Start Making Your EC2 Instance
Within the Amazon EC2 overview dashboard, initiating deployment requires selecting **Launch instance** under the *Launch a virtual server* panel. Before configuring parameters, it is essential to understand both what an EC2 instance represents and the provisioning workflows AWS presents on entry.

> **Concept: What is an EC2 Instance?**
> An **EC2 Instance** is a software-defined virtual machine running atop physical server hardware inside an AWS data center via hypervisor virtualization (such as the AWS Nitro System). Rather than dedicating an entire physical server to a single user, virtualization partitions underlying CPU cores, RAM, storage bandwidth, and network interfaces into isolated virtual compute environments. Each EC2 instance acts as an independent server with its own operating system, network addresses, firewall policies, and storage volumes, managed entirely through AWS APIs or the web console.

![Figure 4: Amazon EC2 Service Overview page highlighting the Launch instance entry point](./screenshots/04.ec2-overview-page.png)

![Figure 5: Launch instance control under the Launch a virtual server panel](./screenshots/05.click-launch-instance.png)


Upon initiating launch, the AWS EC2 console may present an onboarding prompt offering two distinct configuration modes (shown in Figure 6):
- **Getting Started Walkthrough:** A guided, wizard-driven onboarding mode provided by AWS to simplify initial instance deployment for beginners. It presents structured tracks — *"Learn about EC2 and launch test instances"* (~3 minutes, provisioning an experimental server without backup or sensitive-data overhead) and *"Setup cost controls, secure and automatically backup your data"* (~5 minutes, configuring budgets, automated backups, and encryption defaults for production-ready servers).
- **Launch without a walkthrough:** A direct provisioning path that bypasses guided templates and opens the full EC2 *Launch an instance* parameter console immediately. This option provides explicit engineering control over the AMI, instance type, cryptographic key pair, VPC subnetting, and firewall rules, making it the preferred method for academic labs and custom infrastructure builds.

![Figure 6: EC2 Getting started screen displaying Getting started walkthroughs and the Launch without a walkthrough option](./screenshots/06.launch-without-walkthrough.png)


#### Step 3: Name Your EC2 Instance and Pick Windows
In the *Name and tags* configuration panel, the instance is assigned the identifying tag `Name = Sumitvm windows` so it can be tracked reliably across dashboard views, billing reports, and termination workflows. Next, under *Application and OS Images (Amazon Machine Image)*, the default Amazon Linux image is replaced by choosing the **Windows** platform and selecting **Microsoft Windows Server 2025 Base** (`ami-08d277b5a24a92e6f`, 64-bit x86 architecture, Free tier eligible).

> **Concept: Amazon Machine Image (AMI) and Operating System (OS)**
>
> **Amazon Machine Image (AMI):** An AMI is an immutable, pre-configured master template stored within AWS that defines everything necessary to boot an EC2 instance. Specifically, an AMI encapsulates three core components: (1) a root volume template containing the operating system, application server, and baseline packages; (2) launch permissions governing which AWS accounts are authorized to instantiate the image; and (3) block device mappings specifying which Amazon EBS or instance-store volumes are attached upon launch. In this lab, AMI `ami-08d277b5a24a92e6f` supplies *Microsoft Windows Server 2025 Datacenter edition* with HVM virtualization, Elastic Network Adapter (ENA) support, and an EBS root volume.
>
> **Operating System (OS):** The Operating System is the foundational system software layer that manages virtualized hardware resources (CPU scheduling, memory allocation, disk file systems, and network interfaces) and exposes an execution environment for applications and user accounts. Choosing **Windows Server 2025** provides a complete graphical desktop environment, Microsoft server administration tooling, built-in `Administrator` privilege management, and native support for remote graphical administration over RDP.

![Figure 7: Assigning the Name tag (Sumitvm windows) in the Launch an instance console](./screenshots/07.name-windows-instance.png)

![Figure 8: Selecting the Microsoft Windows Server 2025 Base AMI (ami-08d277b5a24a92e6f, 64-bit x86, Free tier eligible)](./screenshots/08.select-windows-server-2025-ami.png)


#### Step 4: Generate and Configure a Cryptographic Key Pair
To establish secure access without relying on static default passwords hardcoded into public AMIs, EC2 relies on asymmetric cryptography. Navigating to the *Key pair (login)* panel and choosing **Create new key pair** allows generating a dedicated credential named `Sumitvmwindowsa` using the **RSA** algorithm and the **`.pem`** private key format.

> **Concept: Key Pairs, Purpose, Cryptographic Types, and File Formats**
>
> **What a Key Pair Is & Its Purpose:** An AWS EC2 Key Pair implements *public-key (asymmetric) cryptography* consisting of two mathematically linked keys: a **public key** stored by AWS inside the instance during launch, and a **private key** downloaded once and retained solely by the administrator. Its primary purpose is twofold: authenticating remote access without transmitting unencrypted passwords over the internet, and — specifically for Windows EC2 instances — encrypting the instance's randomly generated initial `Administrator` password using the public key so that only the holder of the matching private key can decrypt and read the password.
>
> **Types of Key Pairs (Algorithms):**
> - **RSA (Rivest–Shamir–Adleman):** Widely compatible asymmetric standard (2048-bit in EC2) supported across both Linux SSH authentication and Windows EC2 password decryption. Mandatory for Windows instances.
> - **ED25519:** Elliptic-curve signature algorithm offering compact keys and fast SSH verification for Linux/macOS instances; *not supported for Windows instances*.
>
> **Private Key File Formats (`.pem` vs. `.ppk`):**
> - **`.pem` (Privacy-Enhanced Mail):** Base64-encoded ASCII key format (`-----BEGIN RSA PRIVATE KEY-----`) used natively by OpenSSH (`ssh -i key.pem`) on macOS/Linux/Windows Terminal and uploaded to AWS's *Get Windows password* decryption utility.
> - **`.ppk` (PuTTY Private Key):** Proprietary key format required specifically by legacy Windows **PuTTY** and **PuTTYgen** SSH clients.

![Figure 9: Key pair section within the instance launch wizard](./screenshots/09.create-new-key-pair-button.png)

![Figure 10: Create key pair modal configuring RSA key type and .pem format (noting ED25519 is unsupported for Windows)](./screenshots/10.create-rsa-pem-key-pair.png)


Upon clicking **Create key pair**, the browser automatically downloads `Sumitvmwindowsa.pem` (1,678 bytes) to local storage. Because AWS never stores a copy of private keys after creation, preserving this local file is mandatory for decrypting the instance credentials in Step 8.

![Figure 11: Browser download confirmation for Sumitvmwindowsa.pem (browser tabs and toolbar obscured for privacy)](./screenshots/11.pem-key-downloaded.png)

![Figure 12: Verification of the saved Sumitvmwindowsa.pem certificate file in local storage (unrelated files obscured for privacy)](./screenshots/12.pem-file-in-finder.png)


#### Step 5: Allow Your Laptop to Connect (Firewall / Security Group Configuration)
Under *Network settings*, the instance is placed in the default Virtual Private Cloud (`vpc-0fc8d1055061cd86d`) with *Auto-assign public IP* enabled so the virtual server receives a publicly routable IPv4 endpoint. Under *Firewall (security groups)*, a new security group named `launch-wizard-3` (`sg-006afd4d8443bec77`) is created to permit inbound **RDP (TCP Port 3389)** from `0.0.0.0/0` along with optional **HTTPS (Port 443)** and **HTTP (Port 80)** traffic.

> **Concept: What is a Firewall and How Does It Relate to AWS Security Groups?**
>
> **Firewall Definition:** A **firewall** is a fundamental network security barrier — implemented in software, hardware, or cloud infrastructure — that monitors, filters, and controls incoming (inbound) and outgoing (outbound) network packets against explicit security rules defined by IP address ranges (CIDR blocks), network protocols (TCP, UDP, ICMP), and port numbers.
>
> **Relationship to AWS Security Groups:** An **AWS Security Group** operates as a virtual, **stateful instance-level firewall** attached directly to an EC2 instance's Elastic Network Interface (ENI). By default, a newly created Security Group enforces an implicit *deny-all* policy on inbound traffic; connections can reach the instance only if an explicit inbound *allow* rule matches the port and source CIDR. Because Security Groups are *stateful*, any legitimate inbound request permitted on Port 3389 automatically has its corresponding outbound response packets allowed back to the client without requiring separate outbound rules.

![Figure 13: Network settings and launch-wizard-3 firewall rules enabling inbound RDP (0.0.0.0/0), HTTPS, and HTTP](./screenshots/13.configure-security-group-rdp-http-https.png)


> **Security Best Practice Notice:** Using CIDR source `0.0.0.0/0` permits RDP connection attempts from any IPv4 address globally, which is acceptable solely for short-lived educational lab verification. In production deployments, access to administrative ports (RDP `3389` / SSH `22`) should be restricted via **My IP** (`/32`), a corporate VPN gateway, or AWS Systems Manager Session Manager.

#### Step 6: Review Provisioning Summary and Launch the Windows Instance
Before final instantiation, the right-hand *Summary* pane consolidates all selected parameters: quantity `1` instance, **Microsoft Windows Server 2025 Base** (`ami-08d277b5a24a92e6f`), virtual server type **`t3.micro`**, new Security Group, and `1` root EBS volume sized at **`30 GiB`** (matching Windows Server's baseline disk requirements under Free Tier limits). Submitting **Launch instance** dispatches the provisioning API call and returns the unique instance identifier **`i-0176427b1a5a61173`**.

![Figure 14: Final configuration Summary panel prior to submitting Launch instance](./screenshots/14.review-summary-and-launch.png)

![Figure 15: AWS confirmation banner reporting successful launch initiation for instance i-0176427b1a5a61173](./screenshots/15.instance-launch-success.png)


#### Step 7: Verify Instance Initialization and System Status Checks
Following launch initiation, AWS provisions the underlying hypervisor slice, attaches the 30 GiB EBS root volume, boots Windows Server 2025, runs automated EC2 Sysprep initialization, and encrypts the generated administrator password. Monitoring the *Instances* dashboard confirms when the instance transitions to **Running** within Availability Zone `ap-southeast-2b` and clears **3/3 status checks** (verifying underlying AWS host health, instance reachability, and attached volume checks). Once checks pass, the instance is selected and **Connect** is opened.

![Figure 16: EC2 Resources overview reflecting 1 active running instance](./screenshots/16.ec2-resources-running-count.png)

![Figure 17: Instance Sumitvm windows showing Running state, 3/3 checks passed, and Availability Zone ap-southeast-2b](./screenshots/17.instance-running-status-checks-passed.png)

![Figure 18: Selecting Connect from the EC2 instance management toolbar](./screenshots/18.click-connect-button.png)


#### Step 8: Download RDP Profile and Decrypt Windows Administrator Credentials
Inside the *Connect to Windows instance* interface, switching to the **RDP (Remote Desktop Protocol)** tab exposes two prerequisites for remote graphical access:
1. **RDP Shortcut Profile (`Sumitvm windows.rdp`):** Downloading this pre-populated configuration file embeds the instance's public DNS target (`ec2-13-236-195-18.ap-southeast-2.compute.amazonaws.com`) and default username (`Administrator`) for rapid handoff to a local RDP client.
2. **Cryptographic Password Decryption:** Selecting **Get Windows password**, uploading the private key file `Sumitvmwindowsa.pem` saved in Step 4, and invoking **Decrypt password** enables the browser to decrypt the RSA-encrypted administrator credential locally and reveal the initial login password alongside Private IP `172.31.39.177`.

![Figure 19: Connect to Windows instance RDP tab displaying VPC, Subnet, Security Group, Public DNS, and credential actions](./screenshots/19.connect-windows-rdp-tab.png)

![Figure 20: Download control for the instance-specific .rdp connection profile](./screenshots/20.download-rdp-shortcut.png)

![Figure 21: Completed download of Sumitvm windows.rdp client shortcut file](./screenshots/21.rdp-file-downloaded.png)

![Figure 22: Navigating to Get Windows password under the Password section](./screenshots/22.click-get-windows-password.png)

![Figure 23: Get Windows password interface prompting for private key upload](./screenshots/23.upload-private-key-button.png)

![Figure 24: Selecting Sumitvmwindowsa.pem from local file storage for key-based decryption (unrelated files obscured for privacy)](./screenshots/24.select-pem-file-to-upload.png)

![Figure 25: Loaded RSA private key contents ready for Decrypt password execution](./screenshots/25.decrypt-windows-password.png)

![Figure 26: Decrypted Windows Administrator login credentials alongside Instance ID and Private IP](./screenshots/26.windows-password-retrieved.png)

![Figure 27: Copying the decrypted Administrator password for RDP authentication](./screenshots/27.copy-decrypted-password.png)


#### Step 9: Establish Remote Desktop (RDP) Session from Client Workstation
Opening `Sumitvm windows.rdp` on the macOS client launches the Remote Desktop client targeting `ec2-13-236-195-18.ap-southeast-2.compute.amazonaws.com` over TCP Port 3389. After entering username `Administrator` and the decrypted password, and accepting the server's self-signed TLS/RDP identity certificate, an interactive **Microsoft Windows Server 2025** graphical desktop session renders directly on the client screen.

![Figure 28: Opening Sumitvm windows.rdp in macOS Finder to initiate the remote session (unrelated files obscured for privacy)](./screenshots/28.open-rdp-file-in-finder.png)

![Figure 29: Remote Desktop authentication prompt pre-filled with Username Administrator](./screenshots/29.enter-rdp-credentials.png)

![Figure 30: Accepting the self-signed RDP host certificate to establish the encrypted tunnel](./screenshots/30.accept-rdp-certificate.png)

![Figure 31: Active Microsoft Windows Server 2025 Desktop session running remotely on Amazon EC2](./screenshots/31.connected-windows-server-desktop.png)


#### Step 10: Turn Off and Delete (Terminate) Your EC2 Instance When Done
Proper cloud lifecycle governance requires cleanly decommissioning temporary laboratory resources once experimentation concludes. In AWS EC2, **Stopping** an instance merely halts virtual compute billing while retaining the attached 30 GiB EBS volume (which continues consuming storage allocation), whereas **Terminating** permanently destroys the EC2 instance, releases its ephemeral public IPv4 address, and deletes the default root EBS volume marked for delete-on-termination.

Selecting `Sumitvm windows` in the EC2 console, choosing **Instance state → Terminate (delete) instance**, and confirming deletion inside the warning dialog transitions `i-0176427b1a5a61173` to the **Terminated** state, eliminating any ongoing runtime or storage charges.

![Figure 32: Selecting instance Sumitvm windows and opening the Instance state dropdown menu](./screenshots/32.select-instance-and-state-menu.png)

![Figure 33: Instance state menu showing Stop, Reboot, and Terminate (delete) instance actions](./screenshots/33.select-terminate-instance.png)

![Figure 34: Selecting Terminate (delete) instance](./screenshots/34.click-terminate-instance.png)

![Figure 35: Termination confirmation modal warning that the root EBS volume will be deleted permanently](./screenshots/35.confirm-terminate-instance.png)

![Figure 36: AWS confirmation banner verifying termination initiation for i-0176427b1a5a61173](./screenshots/36.termination-initiated-banner.png)

![Figure 37: EC2 Instances console confirming final state as Terminated](./screenshots/37.instance-state-terminated.png)


---

### Part B: Provisioning and Connecting to a Linux EC2 Instance (Figures 38–68)

#### Step 11: Navigate to EC2 from the AWS Management Console
For the second half of the laboratory, the same AWS Management Console session in **Asia Pacific (Sydney) (`ap-southeast-2`)** is used. Typing `Ec2` into the top console search bar locates *EC2 — Virtual Servers in the Cloud* under Services, opening the EC2 management portal for deploying a Linux-based virtual server.

![Figure 38: Searching for EC2 in the AWS Management Console Services search menu](./screenshots/38.search-ec2-service.png)

![Figure 39: Selecting EC2 — Virtual Servers in the Cloud](./screenshots/39.select-ec2-service.png)


#### Step 12: Initiate Launch and Bypass the Guided Walkthrough
From the Amazon EC2 overview page, selecting **Launch instance** opens the onboarding prompt. Just as in Part A, choosing **Launch without a walkthrough** skips the 3-minute and 5-minute guided walkthrough cards and opens the manual instance configuration console directly for full parameter control.

![Figure 40: Amazon EC2 overview console showing the Launch instance entry point](./screenshots/40.ec2-overview-page.png)

![Figure 41: Selecting Launch instance under Launch a virtual server](./screenshots/41.click-launch-instance.png)

![Figure 42: EC2 Getting started page displaying guided walkthrough options](./screenshots/42.getting-started-page.png)

![Figure 43: Clicking Launch without a walkthrough for direct configuration](./screenshots/43.launch-without-walkthrough.png)


#### Step 13: Assign the Linux Instance Name Tag
Under *Name and tags* in the *Launch an instance* wizard, the server is labeled **`Sumitvm linux`**. Assigning descriptive tags clearly distinguishes concurrent Windows and Linux workloads inside the EC2 console, billing breakdowns, and automation filters.

![Figure 44: Locating the Name field under Name and tags in Launch an instance](./screenshots/44.launch-instance-name-field.png)

![Figure 45: Assigning the Name tag Sumitvm linux](./screenshots/45.name-linux-instance.png)


#### Step 14: Select the Amazon Linux 2023 AMI and Inspect the AMI Catalog
Under *Application and OS Images (Amazon Machine Image)*, the default **Amazon Linux** Quick Start selection provides **Amazon Linux 2023 kernel-6.18 AMI** (`ami-07300d93018670078` for 64-bit x86, Free tier eligible, verified provider, default SSH login user `ec2-user`). Opening **Browse more AMIs** demonstrates how the full AWS AMI catalog allows searching across Amazon-maintained, AWS Marketplace, and community operating system images before confirming selection.

> **Comparison: Amazon Linux 2023 vs. Windows Server 2025 AMIs**
> Unlike **Windows Server 2025** (which runs a full graphical desktop subsystem and requires a minimum `30 GiB` EBS root volume), **Amazon Linux 2023** is an AWS-optimized, headless server operating system designed for high performance, low memory footprint, and command-line administration. Consequently, its default root EBS volume requires only **`8 GiB`**, reducing Free Tier storage consumption while powering modern web, container, and API workloads.

![Figure 46: Selecting Amazon Linux 2023 kernel-6.18 AMI (ami-07300d93018670078, 64-bit x86, Free tier eligible)](./screenshots/46.select-amazon-linux-2023-ami.png)

![Figure 47: Browse more AMIs control for inspecting the full image catalog](./screenshots/47.browse-more-amis-button.png)

![Figure 48: AWS AMI Catalog listing Quick Start and community images](./screenshots/48.ami-catalog-list.png)

![Figure 49: Confirming selection of Amazon Linux 2023 kernel-6.18 AMI](./screenshots/49.confirm-amazon-linux-ami.png)


#### Step 15: Configure Key Pair Access and Linux Firewall (Security Group) Rules
In *Key pair and AWS service access*, an existing or newly created cryptographic key pair can be attached for external desktop SSH clients (using `.pem` for OpenSSH or `.ppk` for PuTTY). Because this lab connects via browser-based **EC2 Instance Connect** (which provisions ephemeral, single-use AWS-managed SSH keys on demand), key-pair management is complemented by configuring network firewall access.

Under *Network settings* and *Firewall (security groups)* within default VPC `vpc-0fc8d1055061cd86d`, a new stateful security group named **`launch-wizard-5`** (`sg-031e6dd1e9200a3ad`) is created enabling inbound **SSH (TCP Port 22)** from `0.0.0.0/0` alongside **HTTPS (Port 443)** and **HTTP (Port 80)** traffic. As with RDP Port 3389, allowing `0.0.0.0/0` on SSH Port 22 is strictly for short-term classroom verification; production workloads should restrict ingress to **My IP** (`/32`) or adopt keyless IAM access via AWS Systems Manager Session Manager.

![Figure 50: Key pair and AWS service access configuration panel](./screenshots/50.key-pair-configuration.png)

![Figure 51: Network settings creating security group launch-wizard-5 with SSH (22), HTTPS (443), and HTTP (80) rules](./screenshots/51.configure-security-group-ssh-http-https.png)


#### Step 16: Review Provisioning Summary and Launch the Linux Instance
The final *Summary* panel confirms `1` instance running **Amazon Linux 2023 kernel-6.18 AMI** (`ami-07300d93018670078`), virtual server type **`t3.micro`**, new Security Group, and `1` EBS root volume sized at **`8 GiB`**. Clicking **Launch instance** provisions instance **`i-02bd4fc5ca3796bbe`**.

![Figure 52: Launch Summary verifying Amazon Linux 2023, t3.micro, and 8 GiB EBS root storage](./screenshots/52.review-summary-and-launch.png)

![Figure 53: Submitting Launch instance from the summary footer](./screenshots/53.click-launch-instance-confirm.png)

![Figure 54: AWS confirmation banner reporting successful launch initiation for i-02bd4fc5ca3796bbe](./screenshots/54.instance-launch-success.png)


#### Step 17: Verify Running Status, Health Checks, and IP Addressing
Returning to the EC2 *Instances* table confirms that `Sumitvm linux` (`i-02bd4fc5ca3796bbe`) initializes rapidly to the **Running** state within Availability Zone `ap-southeast-2b` and clears **3/3 checks passed**. Inspecting instance details verifies its assigned Public IPv4 address (`16.179.154.155`) and Private IPv4 address (`172.31.47.154`) prior to clicking **Connect**.

![Figure 55: Instances dashboard showing Sumitvm linux in Running state with 3/3 checks passed](./screenshots/55.instance-running-status-checks-passed.png)

![Figure 56: Selecting Sumitvm linux and inspecting network details prior to connection](./screenshots/56.select-instance-and-connect.png)

![Figure 57: Clicking Connect on the EC2 toolbar](./screenshots/57.click-connect-button.png)


#### Step 18: Connect via Browser-Based SSH (EC2 Instance Connect)
On the *Connect to Linux instance* screen, AWS offers multiple connection mechanisms: browser-based **EC2 Instance Connect**, private-subnet *EC2 Instance Connect Endpoint*, IAM-authenticated *SSM Session Manager*, and *EC2 Serial Console*. Keeping **In web browser → EC2 Instance Connect** selected with public IPv4 `16.179.154.155` and default AMI username **`ec2-user`** instructs AWS to inject a short-lived cryptographic SSH public key into the running instance and launch an encrypted SSH terminal session directly inside the browser.

![Figure 58: Connect to Linux instance screen configured for EC2 Instance Connect with Username ec2-user](./screenshots/58.ec2-instance-connect-settings.png)

![Figure 59: Initiating the browser SSH session via the Connect button](./screenshots/59.click-connect-browser-ssh.png)

![Figure 60: AWS establishing the temporary-key SSH tunnel to i-02bd4fc5ca3796bbe](./screenshots/60.establishing-ssh-connection.png)


#### Step 19: Operate the Linux Shell and Escalate to Root Privileges
Once connected, the browser renders the live **Amazon Linux 2023** bash shell prompt: `[ec2-user@ip-172-31-47-154 ~]$`. Here, `ec2-user` operates as a standard non-privileged user account (indicated by the `$` prompt). Executing **`sudo bash`** invokes privilege escalation, transitioning the active shell context to **`[root@ip-172-31-47-154 ec2-user]#`** (indicated by the `#` superuser prompt), granting full administrative permissions over system packages, services, and configuration files.

![Figure 61: Active Amazon Linux 2023 terminal session logged in as ec2-user](./screenshots/61.connected-linux-terminal-ec2-user.png)

![Figure 62: Executing sudo bash to elevate session privileges from ec2-user ($) to root (#)](./screenshots/62.switch-to-root-sudo-bash.png)


#### Step 20: Turn Off or Delete (Terminate) the Linux EC2 Instance
Upon completing command-line testing, returning to the *Instances* dashboard, selecting `Sumitvm linux`, and inspecting the *Instance state* menu highlights the lifecycle distinction between **Stop instance** (halting compute while preserving the `8 GiB` EBS disk) and **Terminate (delete) instance** (permanently destroying the instance and its attached root volume). Choosing **Terminate (delete) instance** and confirming termination initiates cleanup of `i-02bd4fc5ca3796bbe` and updates its final state to **Terminated**.

![Figure 63: Opening the Instance state lifecycle menu for Sumitvm linux](./screenshots/63.open-instance-state-menu.png)

![Figure 64: Selecting Terminate (delete) instance from Instance state](./screenshots/64.select-terminate-instance.png)

![Figure 65: Highlighting Stop instance vs. Terminate lifecycle controls](./screenshots/65.stop-instance-option.png)

![Figure 66: Confirmation modal warning of permanent root EBS deletion for i-02bd4fc5ca3796bbe](./screenshots/66.confirm-terminate-instance.png)

![Figure 67: Green confirmation banner verifying termination of i-02bd4fc5ca3796bbe](./screenshots/67.termination-initiated-banner.png)

![Figure 68: Instances table confirming final state of Sumitvm linux as Terminated](./screenshots/68.instance-state-terminated.png)


---

## 4. Final Summary

This laboratory exercise successfully demonstrated the complete end-to-end provisioning, security configuration, remote administration, and controlled decommissioning of both **Microsoft Windows Server 2025** (`i-0176427b1a5a61173`) and **Amazon Linux 2023** (`i-02bd4fc5ca3796bbe`) virtual servers on **Amazon Elastic Compute Cloud (EC2)** within Asia Pacific (Sydney) (`ap-southeast-2`, Availability Zone `ap-southeast-2b`).

Comparing both platforms highlights foundational cloud engineering trade-offs: Windows Server requires larger baseline storage (`30 GiB` EBS), RSA key-pair decryption (`.pem`) of the `Administrator` password, and graphical **RDP (Port 3389)** access; conversely, Amazon Linux 2023 operates efficiently on an `8 GiB` EBS volume, supports keyless browser-based **SSH (Port 22)** via EC2 Instance Connect as `ec2-user`, and uses `sudo bash` for controlled superuser escalation. In both deployments, stateful AWS Security Groups (`launch-wizard-3` and `launch-wizard-5`) enforced inbound protocol filtering, and cleanly transitioning each instance to **Terminated** preserved Free Tier eligibility and prevented ongoing billing.

### Key Technical Takeaways & Operational Best Practices
- **Cryptographic Hygiene:** Private `.pem` files and decrypted administrator credentials represent full host control and must never be committed to public repositories or shared in unmasked screenshots (e.g., `25.decrypt-windows-password.png`–`27.copy-decrypted-password.png` must remain strictly confidential outside controlled grading submissions).
- **Principle of Least Privilege:** Replace permissive `0.0.0.0/0` ingress rules on RDP (`3389`) and SSH (`22`) with specific trusted IP CIDRs (`/32`), VPN gateways, or AWS Systems Manager Session Manager before running persistent workloads.
- **Lifecycle Cost Control:** Always verify instance state reaches `Terminated` (rather than merely `Stopped`) after temporary lab work when persistent EBS storage retention is unnecessary.
