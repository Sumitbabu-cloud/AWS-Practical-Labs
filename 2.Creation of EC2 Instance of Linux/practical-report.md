# Practical 02: How to Create and Use a Linux Computer in the Cloud (AWS EC2)

---

## 1. What Is This Topic About? (Explained Simply)

### First, what is Linux?
Just like Windows runs on PCs and macOS runs on MacBooks, **Linux** is another operating system for computers.

Think of it like this:
> **Windows** is like driving an automatic car with lots of screens and buttons on the dashboard. **Linux** is like a super-fast, lightweight engine that powers most websites, apps, and cloud servers in the world because it does not waste memory on heavy graphics and is free to use.

**Amazon Linux 2023** is Amazon's own version of Linux made specially to run fast and safely inside AWS.

### What is this Lab (Amazon EC2 Linux) used for?
- **Running websites and apps:** Almost every website, mobile app backend, and API on the internet runs on a Linux cloud computer.
- **Using less space and saving money:** A Windows cloud computer needed a `30 GiB` hard drive in Lab 01, while this Linux computer only needs **`8 GiB`**!
- **Practicing Linux commands in your web browser:** Even if you use a Mac or Windows laptop, you can open a real Linux computer right inside your browser in one click and practice Linux commands safely.
- **Turning off when finished:** Just like Lab 01, you can delete the computer when you finish so you do not pay for extra time.

### Easy Guide to the Words Used in This Lab

| Word You Will See | Simple Everyday Meaning |
| :--- | :--- |
| **EC2 Instance** | Your rented computer running inside Amazon's data center. |
| **Amazon Linux 2023 (AMI)** | The operating system we put on our rented computer (fast, free Linux from Amazon). |
| **Instance Type (`t3.micro`)** | The size (speed and memory) of the computer — `t3.micro` is a small starter size eligible for the Free Tier. |
| **Key Pair** | A security key file used for remote connections (like a house key). |
| **Security Group** | The **door lock / security guard** that allows safe connections (like SSH on Port 22) to reach the computer. |
| **SSH / Terminal** | A text screen where you control the Linux computer by typing short commands instead of clicking icons. |
| **EC2 Instance Connect** | An easy AWS button that opens the Linux command screen directly inside your web browser. |
| **`ec2-user` and `sudo bash`** | `ec2-user` is your normal user account; typing `sudo bash` switches you to **`root`** (full Administrator power). |
| **Terminate** | Permanently turning off and deleting the rented computer when your work is done. |

---

## 2. Quick Summary of What We Made in This Lab

| Item | What We Chose |
| :--- | :--- |
| **Location (AWS Region)** | Sydney, Australia (`ap-southeast-2`, Zone `ap-southeast-2b`) |
| **Name of Our Computer** | `Sumitvm linux` |
| **Unique ID Number** | `i-02bd4fc5ca3796bbe` |
| **Operating System (AMI)** | Amazon Linux 2023 kernel-6.18 AMI (`ami-07300d93018670078`, 64-bit x86, Free tier eligible) |
| **Computer Size** | `t3.micro` (small starter size) |
| **Hard Drive Storage** | `8 GiB` |
| **Door Lock (Security Group)** | `launch-wizard-5` (`sg-031e6dd1e9200a3ad`) — Allows SSH, HTTPS, and HTTP |
| **Public IP Address** | `16.179.154.155` (Private IP: `172.31.47.154`) |
| **Connection Method** | EC2 Instance Connect (directly in web browser) |
| **Default Username** | `ec2-user` (switched to `root` using `sudo bash`) |

---

## 3. Step-by-Step Guide (With Marked Screenshots)

### Step 1: Log In to AWS and Search for EC2
1. Open the AWS Management Console, click the **Search** bar at the top, type **`Ec2`**, and click **EC2 — Virtual Servers in the Cloud**.

![1. Searching for EC2 in AWS Console](./screenshots/01.search-ec2-service.png)

![2. Selecting EC2 Service](./screenshots/02.select-ec2-service.png)

---

### Step 2: Click "Launch Instance" to Start Creating Your Linux Computer
1. On the **Amazon EC2** home page, look on the right side under **Launch a virtual server** and click **Launch instance**.

![3. EC2 Overview Page](./screenshots/03.ec2-overview-page.png)

![4. Launch Instance Button](./screenshots/04.click-launch-instance.png)

2. On the **Getting started** page, click **Launch without a walkthrough** on the bottom right to go straight to the setup screen.

![5. Getting Started Screen](./screenshots/05.getting-started-page.png)

![6. Launch Without a Walkthrough Button](./screenshots/06.launch-without-walkthrough.png)

---

### Step 3: Name Your Linux Computer
1. On the **Launch an instance** screen, find the **Name** box under **Name and tags**.

![7. Launch an Instance Name Box](./screenshots/07.launch-instance-name-field.png)

2. Type a clear name for your computer. Here we typed **`Sumitvm linux`**.

![8. Naming the Instance Sumitvm linux](./screenshots/08.name-linux-instance.png)

---

### Step 4: Choose Amazon Linux as the Operating System
1. Under **Application and OS Images (Amazon Machine Image)**, keep **Amazon Linux** selected. It automatically chooses **Amazon Linux 2023 kernel-6.18 AMI** (`ami-07300d93018670078`), which is **Free tier eligible** and uses **`ec2-user`** as the username.

![9. Selecting Amazon Linux 2023 AMI](./screenshots/09.select-amazon-linux-2023-ami.png)

2. You can also click **Browse more AMIs** to view all available Linux systems, verify **Amazon Linux 2023 kernel-6.18 AMI** (`64-bit (x86)`), and click **Select**.

![10. Browse More AMIs Option](./screenshots/10.browse-more-amis-button.png)

![11. AMI Catalog Page](./screenshots/11.ami-catalog-list.png)

![12. Selecting Amazon Linux 2023 AMI from Catalog](./screenshots/12.confirm-amazon-linux-ami.png)

---

### Step 5: Key Pair and Firewall (Door Lock) Settings
1. Under **Key pair and AWS service access**, you can select an existing key pair or click **Create new key pair** if you want to connect from an external SSH app later.

![13. Key Pair Section](./screenshots/13.key-pair-configuration.png)

2. Under **Network settings**, leave **Auto-assign public IP** enabled so your Linux computer gets an internet address. Under **Firewall (security groups)**, create a new security group (`launch-wizard-5`) and tick:
   - **Allow SSH traffic from Anywhere (`0.0.0.0/0`)** — opens the door so you can connect to the Linux command screen.
   - **Allow HTTPS traffic** and **Allow HTTP traffic** — allows web traffic if you host a website later.

![14. Network and Security Group Settings](./screenshots/14.configure-security-group-ssh-http-https.png)

> **Good to know:** Allowing `0.0.0.0/0` lets any internet address connect, which is fine for short lab practice. In real-world projects, choose **My IP** instead of **Anywhere** for better safety.

---

### Step 6: Review Summary and Turn On the Computer
1. Check the **Summary** box (`1` instance, **Amazon Linux 2023 kernel-6.18**, **`t3.micro`**, new security group, **`8 GiB`** storage) and click **Launch instance**.

![15. Launch Summary Panel](./screenshots/15.review-summary-and-launch.png)

![16. Launch Instance Button](./screenshots/16.click-launch-instance-confirm.png)

2. A green **Success** message appears confirming your Linux computer **`i-02bd4fc5ca3796bbe`** has started launching!

![17. Launch Success Banner](./screenshots/17.instance-launch-success.png)

---

### Step 7: Wait for Linux to Start and Click "Connect"
1. Go to the **Instances** list and wait until **`Sumitvm linux`** (`i-02bd4fc5ca3796bbe`) shows **Running** and **3/3 checks passed** (this means it has finished starting and passed all health checks).

![18. Running Linux Instance in Table](./screenshots/18.instance-running-status-checks-passed.png)

2. Tick the checkbox next to **`Sumitvm linux`** (you can also see its Public IP `16.179.154.155` and Private IP `172.31.47.154` below) and click **Connect** at the top.

![19. Selecting Instance and Clicking Connect](./screenshots/19.select-instance-and-connect.png)

![20. Connect Button](./screenshots/20.click-connect-button.png)

---

### Step 8: Connect to Linux Inside Your Web Browser
1. On the **Connect to Linux instance** page:
   - Keep **In web browser** selected
   - Keep **EC2 Instance Connect** chosen (this connects right in your browser without needing extra software)
   - Keep **Username** as **`ec2-user`**
   - Click the dark **Connect** button on the bottom right

![21. Connect to Linux Instance Page](./screenshots/21.ec2-instance-connect-settings.png)

![22. Connect Button on Instance Connect](./screenshots/22.click-connect-browser-ssh.png)

2. Wait a couple of seconds while AWS shows **`Establishing connection...`** as it opens the link to your Linux server.

![23. Establishing Connection Screen](./screenshots/23.establishing-ssh-connection.png)

---

### Step 9: Run Commands Inside Your Live Linux Terminal
1. **Success!** The **Amazon Linux 2023** command screen opens right inside your browser showing `[ec2-user@ip-172-31-47-154 ~]$`. You are now logged in to your cloud Linux computer!

![24. Live Amazon Linux 2023 Terminal](./screenshots/24.connected-linux-terminal-ec2-user.png)

2. Type **`sudo bash`** and press Enter. Notice the prompt changes from `ec2-user` (`$`) to **`root`** (`#`) (`[root@ip-172-31-47-154 ec2-user]#`). This means you now have full Administrator control over the Linux computer!

![25. Switching to Root User with sudo bash](./screenshots/25.switch-to-root-sudo-bash.png)

---

### Step 10: Turn Off or Delete (Terminate) the Computer When Done
When you finish practicing, remember to stop or delete the instance so it does not waste your Free Tier hours or charge you money:
- **Stop instance** pauses the computer (like shutting down a laptop so you can turn it back on later).
- **Terminate (delete) instance** permanently deletes the computer when you no longer need it.

1. Go back to the **Instances** list, select **`Sumitvm linux`**, open the **Instance state** menu, and choose **Terminate (delete) instance**.

![26. Instance State Menu](./screenshots/26.open-instance-state-menu.png)

![27. Terminate Instance Option](./screenshots/27.select-terminate-instance.png)

![28. Stop Instance Option](./screenshots/28.stop-instance-option.png)

2. In the confirmation popup for **`i-02bd4fc5ca3796bbe (Sumitvm linux)`**, click the dark **Terminate (delete)** button.

![29. Confirm Terminate Modal](./screenshots/29.confirm-terminate-instance.png)

3. A green banner shows **`Successfully initiated termination (deletion) of i-02bd4fc5ca3796bbe`**, and the instance status changes to **`Terminated`**. Your Lab 02 is now completely done!

![30. Termination Success Banner](./screenshots/30.termination-initiated-banner.png)

![31. Instance State Showing Terminated](./screenshots/31.instance-state-terminated.png)

---

## 4. Final Summary & Key Takeaways

In **Practical 02**, you completed the full lifecycle of a cloud **Linux** computer:
1. Launched an **Amazon Linux 2023** (`t3.micro`, `8 GiB`) virtual server on **Amazon EC2**.
2. Configured its **Security Group** (`launch-wizard-5`) to allow **SSH**, **HTTP**, and **HTTPS**.
3. Connected directly in your web browser using **EC2 Instance Connect** as **`ec2-user`**.
4. Switched to **`root`** administrator mode using **`sudo bash`**.
5. Safely **terminated (deleted)** the instance when done so no unwanted AWS charges occur.
