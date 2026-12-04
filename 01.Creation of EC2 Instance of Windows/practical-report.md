# Practical 01: How to Create and Use a Windows Computer in the Cloud (AWS EC2)

---

## 1. What Is This Topic About? (Explained Simply)

### First, what is AWS?
Think about how you watch movies on YouTube or Netflix. You do not buy a giant movie library — you just open the app over the internet and watch.

**AWS (Amazon Web Services)** works the same way, but for **computers**. Instead of going to a shop and buying a brand-new physical computer, Amazon lets you **borrow (rent) a computer over the internet**.

### What is Amazon EC2?
**Amazon EC2** is the name of the AWS tool that lets you **turn on and use a rented computer over the internet**.

Here is the easiest way to understand it:
> Imagine you have a **MacBook**, and you need a **Windows** computer for your homework or project. Instead of buying a Windows PC, you go to Amazon's website, click a few buttons, and Amazon turns on a real Windows computer for you inside their office (data center). Then, you see that Windows screen right on your MacBook and control it with your mouse and keyboard!

### What is it used for in real life?
- **Using Windows on any device:** You can open and use a Windows computer from a MacBook, another laptop, or anywhere with internet.
- **Keeping websites running 24/7:** Companies use these cloud computers to keep their websites and apps online day and night, even when their personal laptops are turned off.
- **Practicing safely:** Students and beginners can practice and learn without worrying about breaking their own personal computer.
- **Saving money:** You can turn the computer off or delete it whenever you finish your work, so you do not pay for time you do not use.

### Easy Guide to the Words Used in This Lab

| Word You Will See | Simple Everyday Meaning |
| :--- | :--- |
| **EC2 Instance** | Your rented computer running on Amazon's side. |
| **AMI (Operating System)** | Picking which system you want on that computer — just like choosing **Windows** instead of **Linux** or **Mac**. |
| **Instance Type (`t3.micro`)** | Picking the **size** (speed and memory) of the computer. `t3.micro` is a small starter size that works with AWS's free practice tier. |
| **Key Pair (`.pem` file)** | Your **secret house key** file. Without this key file, you cannot unlock the Windows password. |
| **Security Group** | The **security guard / door lock** for your rented computer. It decides what connections are allowed to enter. |
| **RDP (Remote Desktop)** | The **remote-control screen** tool that shows the Windows desktop on your MacBook so you can click and type inside it. |

---

## 2. Quick Summary of What We Made in This Lab

| Item | What We Chose |
| :--- | :--- |
| **Location (AWS Region)** | Sydney, Australia (`ap-southeast-2`) |
| **Name of Our Computer** | `Sumitvm windows` |
| **Unique ID Number** | `i-0176427b1a5a61173` |
| **Operating System** | Microsoft Windows Server 2025 (Free tier eligible) |
| **Computer Size** | `t3.micro` (small starter size) |
| **Hard Drive Storage** | `30 GiB` |
| **Secret Key File** | `Sumitvmwindowsa.pem` |
| **Door Lock (Security Group)** | `launch-wizard-3` (allows Remote Desktop, HTTP, and HTTPS) |
| **Username to Log In** | `Administrator` |

---

## 3. Step-by-Step Guide (With Screenshots)

### Step 1: Log In to AWS and Search for EC2
1. Open the AWS website and log in to your account. We are in the **Asia Pacific (Sydney)** region (`ap-southeast-2`).

![1. AWS Console Home](./screenshots/01.aws-console-home.png)

2. Click the **Search** box at the top, type **`EC2`**, and click **EC2 — Virtual Servers in the Cloud**. This opens the page where we create our cloud computer.

![2. AWS Search Bar](./screenshots/02.aws-search-bar.png)

![3. Searching for EC2 in AWS Console](./screenshots/03.search-ec2-service.png)

---

### Step 2: Click "Launch Instance" to Start Making Your Computer
1. On the EC2 home page, look on the right side under **Launch a virtual server** and click the dark **Launch instance** button. ("Launch instance" simply means "create and turn on a new cloud computer.")

![4. EC2 Overview Page](./screenshots/04.ec2-overview-page.png)

![5. Launch Instance Button](./screenshots/05.click-launch-instance.png)

2. If AWS asks whether you want a guided tour, click **Launch without a walkthrough** on the bottom right so we can set it up directly.

![6. Getting Started Screen](./screenshots/06.launch-without-walkthrough.png)

---

### Step 3: Name Your Computer and Pick Windows
1. Under **Name**, type a simple name so you can recognize your computer later. Here we typed **`Sumitvm windows`**.

![7. Naming the Instance](./screenshots/07.name-windows-instance.png)

2. Scroll down to **Application and OS Images**. By default, Amazon selects Linux. Click **Windows** instead, and keep **Microsoft Windows Server 2025 Base** (it says **Free tier eligible**, and the login username is **`Administrator`**).

![8. Selecting Windows Server 2025 AMI](./screenshots/08.select-windows-server-2025-ami.png)

---

### Step 4: Make Your Secret Key File
1. Scroll to **Key pair** and click **Create new key pair**.

![9. Key Pair Section](./screenshots/09.create-new-key-pair-button.png)

2. In the popup box:
   - Type a name for the key: **`Sumitvmwindowsa`**
   - Keep **RSA** selected (Windows needs this type)
   - Keep **`.pem`** selected
   - Click **Create key pair**

![10. Create Key Pair Modal](./screenshots/10.create-rsa-pem-key-pair.png)

3. Your browser automatically downloads **`Sumitvmwindowsa.pem`** to your Mac. Do not delete this file — we will need it in Step 8 to unlock the Windows password!

![11. Browser Download of PEM File](./screenshots/11.pem-key-downloaded.png)

![12. Saved PEM File in Finder](./screenshots/12.pem-file-in-finder.png)

---

### Step 5: Allow Your Laptop to Connect (Firewall / Door Lock)
1. Under **Network settings**, leave the network and public IP enabled so the computer gets an internet address.
2. Under **Firewall (security groups)**, keep **Create security group** selected and tick:
   - **Allow RDP traffic from Anywhere (`0.0.0.0/0`)** — this opens the door so your Remote Desktop app can connect to Windows.
   - **Allow HTTPS traffic** and **Allow HTTP traffic** — allows normal web traffic if needed later.

![13. Network and Security Group Settings](./screenshots/13.configure-security-group-rdp-http-https.png)

> **Good to know:** Setting `0.0.0.0/0` lets any internet address try to connect, which is okay for a quick class test. For real work, you should choose **My IP** instead of **Anywhere** so only your own internet connection can reach it.

---

### Step 6: Check Everything and Turn On the Computer
1. Look at the **Summary** box on the right (`1` computer, **Microsoft Windows Server 2025**, **`t3.micro`**, **`30 GiB`** storage) and click **Launch instance**.

![14. Launch Summary](./screenshots/14.review-summary-and-launch.png)

2. A green **Success** box appears! It gives your new cloud computer its own ID: **`i-0176427b1a5a61173`**.

![15. Launch Success Banner](./screenshots/15.instance-launch-success.png)

---

### Step 7: Wait Until Windows Finishes Starting Up
1. On the EC2 **Resources** page, you can see **Instances (running): 1**, meaning your cloud computer is turned on.

![16. EC2 Resources Dashboard](./screenshots/16.ec2-resources-running-count.png)

2. Open **Instances** and wait a couple of minutes until **`Sumitvm windows`** shows **Running** and **3/3 checks passed** (this means Windows has finished booting up and is ready). Then select it and click **Connect** at the top.

![17. Running EC2 Instance](./screenshots/17.instance-running-status-checks-passed.png)

![18. Connect Button](./screenshots/18.click-connect-button.png)

---

### Step 8: Get the Remote Shortcut File and Unlock Your Password
1. On the **Connect to Windows instance** page, click the **RDP (Remote Desktop Protocol)** tab. Here you need two things: the **RDP shortcut file** and the **Windows password**.

![19. Connect to Windows Instance RDP Tab](./screenshots/19.connect-windows-rdp-tab.png)

2. Under **RDP shortcut file**, click **Download**. This saves **`Sumitvm windows.rdp`** to your Mac. Opening this file later will automatically know where your cloud computer lives on the internet.

![20. Download RDP Shortcut Link](./screenshots/20.download-rdp-shortcut.png)

![21. Downloaded RDP File Notification](./screenshots/21.rdp-file-downloaded.png)

3. Next, under **Password**, click **Get Windows password**.

![22. Get Windows Password Link](./screenshots/22.click-get-windows-password.png)

4. Click **Upload private key file** and choose the **`Sumitvmwindowsa.pem`** file you downloaded in Step 4.

![23. Get Windows Password Page](./screenshots/23.upload-private-key-button.png)

![24. Uploading Private Key File](./screenshots/24.select-pem-file-to-upload.png)

5. You will see the secret key text appear in the box. Click **Decrypt password** ("decrypt" simply means "unlock").

![25. Loaded Private Key and Decrypt Button](./screenshots/25.decrypt-windows-password.png)

6. AWS unlocks and shows your **Username (`Administrator`)** and your **Password**. Copy this password!

![26. Decrypted Windows Password Screen](./screenshots/26.windows-password-retrieved.png)

![27. Decrypted Password](./screenshots/27.copy-decrypted-password.png)

---

### Step 9: Open the Windows Screen on Your Mac
1. Open your downloads folder in Finder and double-click **`Sumitvm windows.rdp`**.

![28. Opening RDP File in Finder](./screenshots/28.open-rdp-file-in-finder.png)

2. A login window pops up asking for your password. Leave **Username** as **`Administrator`**, paste the password you copied in Step 8, and click **Continue**.

![29. Remote Desktop Credentials Prompt](./screenshots/29.enter-rdp-credentials.png)

3. A security message asks if you trust this new connection. Click **Continue**.

![30. RDP Certificate Confirmation](./screenshots/30.accept-rdp-certificate.png)

4. **Done!** The **Windows Server 2025 Desktop** opens right inside your Mac screen. You can now use this cloud Windows computer just like a normal PC!

![31. Connected Windows Server 2025 Desktop](./screenshots/31.connected-windows-server-desktop.png)

---

### Step 10: Turn Off and Delete (Terminate) Your Cloud Computer When Done
When you finish your practice, you should delete the rented computer so it does not waste your Free Tier hours or charge you money.

1. Go back to the AWS **Instances** page, tick the checkbox next to **`Sumitvm windows`**, and click the **Instance state** button at the top.

![32. Selecting Instance and Opening Instance State](./screenshots/32.select-instance-and-state-menu.png)

2. In the menu that drops down, click **Terminate (delete) instance**. ("Terminate" means permanently turning off and deleting the rented computer.)

![33. Instance State Menu](./screenshots/33.select-terminate-instance.png)

![34. Terminate Instance Option](./screenshots/34.click-terminate-instance.png)

3. A confirmation popup appears asking if you are sure (because deleting removes everything saved on that computer). Click the dark **Terminate (delete)** button.

![35. Confirm Terminate Modal](./screenshots/35.confirm-terminate-instance.png)

4. A green banner confirms **`Successfully initiated termination (deletion) of i-0176427b1a5a61173`**, and the table updates the **Instance state** to **Terminated**. Your lab is now completely finished and safe from extra charges!

![36. Termination Success Banner](./screenshots/36.termination-initiated-banner.png)

![37. Instance State Showing Terminated](./screenshots/37.instance-state-terminated.png)

---

## 4. Final Summary & Important Tips

You completed the full cloud computer lifecycle from start to finish:
1. Created a Windows Server 2025 computer on **Amazon EC2**.
2. Protected it with a **secret key file (`.pem`)** and **firewall (Security Group)**.
3. Unlocked its password and used it live on your Mac screen via **Remote Desktop (RDP)**.
4. Safely **terminated (deleted)** the computer when finished so you do not get charged.

### Important Reminder
- **Keep your password and `.pem` key secret:** Never share your `.pem` file or unedited screenshots showing your password (`26.windows-password-retrieved.png`, `27.copy-decrypted-password.png`, `25.decrypt-windows-password.png`) publicly online.
