# AWS Course — Part 5: EC2 (Elastic Cloud Compute) — Notes

> Compiled study notes from Part 5 of an AWS course (Hindi transcript) — covering the EC2 service: launching instances, key pairs, security groups, remote access (EC2 Instance Connect, SSH/PuTTY), instance types, and purchasing options. Organized for quick revision.

---

## 📑 Index / Table of Contents

- [1. What Is EC2?](#1-what-is-ec2)
- [2. Motivating Use Case](#2-motivating-use-case)
- [3. Launching an EC2 Instance (Demo)](#3-launching-an-ec2-instance-demo)
  - [3.1 Naming & OS Image](#31-naming--os-image)
  - [3.2 Instance Type](#32-instance-type)
  - [3.3 Key Pair](#33-key-pair)
  - [3.4 Network Settings](#34-network-settings)
  - [3.5 Storage](#35-storage)
  - [3.6 Advanced Details: User Data (Bootstrap Script)](#36-advanced-details-user-data-bootstrap-script)
  - [3.7 Launching & Verifying](#37-launching--verifying)
- [4. Security Groups](#4-security-groups)
  - [4.1 What Security Groups Do](#41-what-security-groups-do)
  - [4.2 Inbound vs Outbound Rules](#42-inbound-vs-outbound-rules)
  - [4.3 Editing Rules Live (Demo)](#43-editing-rules-live-demo)
  - [4.4 Key Properties of Security Groups](#44-key-properties-of-security-groups)
  - [4.5 Creating Custom Security Groups](#45-creating-custom-security-groups)
- [5. Remote Access to Your Instance](#5-remote-access-to-your-instance)
  - [5.1 EC2 Instance Connect (Browser-Based)](#51-ec2-instance-connect-browser-based)
  - [5.2 SSH via PuTTY (Windows)](#52-ssh-via-putty-windows)
  - [5.3 SSH (Mac/Linux)](#53-sshmaclinux)
- [6. Region-Specific Nature & Global View](#6-region-specific-nature--global-view)
- [7. Instance Lifecycle Management & Cost Awareness](#7-instance-lifecycle-management--cost-awareness)
- [8. Instance Types (Deeper Look)](#8-instance-types-deeper-look)
- [9. Purchasing Options](#9-purchasing-options)
- [10. Key Takeaways](#10-key-takeaways)

---

## 1. What Is EC2?

**EC2 (Elastic Compute Cloud)** — a **cloud service that provides resizable virtual servers**, referred to as **instances**.

**Concept:** Think of it as a computer/server — called "virtual" because it's not physically in front of you; you access and use it entirely **over the internet**. You can manage/control these servers just like your own personal computer, and host whatever applications/websites you want on them.

---

## 2. Motivating Use Case

**Scenario:** You're running a business and need a server to host your website/application.

- **Option 1:** Buy your own **physical server** — but this is costly, and managing it yourself is hectic.
- **Option 2 (better): Rent a virtual server in the cloud** via EC2 — you get a computer "on rent," and you pay based on how much you actually use it (no large upfront cost).

**Flexibility offered by EC2 ("Elastic" Cloud Compute):** since a server/computer has many configurable aspects, you can customize things like:

- Which **operating system** to use.
- **Network/firewall** settings and permissions.
- How much access the server should have, and how it should be accessed.

**Common configuration terms you'll encounter:**

- **Instance type** — CPU and memory configuration.
- **AMI (Amazon Machine Image)** — the OS image.
- **Key pair** — for secure access.
- ...and more.

---

## 3. Launching an EC2 Instance (Demo)

Navigate: AWS Console → Search **"EC2"** → **"Virtual Servers in the Cloud"** → EC2 Dashboard → **Launch Instance**.

> **Important note before starting:** EC2 is a **region-specific service**. Whatever instance you create will be created in — and will only be visible/accessible from — the currently selected region's data center (e.g., if your region is set to Stockholm, your instance lives in Stockholm's data center). If you log in later with a different region selected (e.g., US or Mumbai), you won't see that instance. AWS provides a **"Global View"** feature specifically to let you see instances across all regions at once.

### 3.1 Naming & OS Image

- Give the instance a **name** (e.g., "My Web Server").
- Choose an **Application and OS Image** — e.g., an Amazon Linux image. If you're in the learning phase, staying within **free-tier eligible** options avoids unnecessary cost.

### 3.2 Instance Type

- Determines **hardware capacity** — CPU and memory.
- Example classes: **`t3.micro`** — instance families are typically labeled like "micro," "mini," "large," etc., depending on the resources they provide.
- The console shows a quick summary (e.g., "2 vCPUs," "1 GiB of memory" for `t3.micro`).
- **Free-tier note:** the default/free-tier-eligible selection during the learning phase is what's shown initially — if you pick a different type, you may not get free-tier coverage and could incur charges.

### 3.3 Key Pair

Since this is a virtual computer (not physically in front of you), you need a way to **securely connect** to it — this is done via a **key pair**.

- Click **Create key pair**, give it a memorable name (e.g., "My Web Server key" or `RSA`-based), and create it.
- AWS **automatically downloads a file** for you — a `.pem` file (e.g., `MyWebServer-key.pem`) — this is your private key, needed later for SSH access.

### 3.4 Network Settings

Controls which services/traffic are allowed to reach your server — this maps to **security group** rules (see Section 4). AWS provides sensible defaults:

- **"Allow SSH traffic from anywhere"** — lets you access the server via SSH from any source IP.
- Since servers are commonly used to host websites, you'll also want to allow **HTTP traffic** — checked in this demo, since a web server will be installed on this instance.
- **Security warning noted by AWS:** allowing traffic from "anywhere" is somewhat riskier than restricting it to a specific IP — AWS explicitly flags this as something to be mindful of.

### 3.5 Storage

- Default: **8 GB**, with the **free tier** covering up to **30 GB** of **EBS General Purpose SSD** storage — 8 GB is sufficient for this demo.
- **Additional details:** e.g., **Number of instances** (can launch multiple at once — one is sufficient here).

### 3.6 Advanced Details: User Data (Bootstrap Script)

A very useful feature: you can supply a script to be **automatically executed when the instance first launches** — automating setup tasks so you don't have to do them manually afterward.

**Example demonstrated (a simple Bash script):**

```bash
#!/bin/bash
yum update -y
yum install -y httpd
```

- Line 1: update the whole system.
- Line 2: install the **Apache web server (`httpd`)**.

This means: as soon as the server is created, a web server gets installed automatically, and (combined with writing a file) a small static website becomes immediately accessible.

> **Note:** for this to work externally, the server needs a **public IP** — under Network Settings, **"Auto-assign public IP"** should be enabled (it is, by default, in this walkthrough).

### 3.7 Launching & Verifying

- Review the summary → click **Launch Instance** — very fast (the demo notes it completes "within a second").
- An **Instance ID** is generated; clicking it (or navigating to the EC2 dashboard) shows the instance in the **"Running"** state.
- Click the instance for more details: **Public IP**, **Private IP** (used for internal purposes), and more.
- **Verify the bootstrap script worked:** copy the **public IP**, paste it into a new browser tab — the demo shows a page saying _"Welcome to Apache web server on Amazon Linux"_ confirming the script executed successfully during startup.

---

## 4. Security Groups

### 4.1 What Security Groups Do

A **Security Group** acts like a **network/firewall rule** — it controls the **inbound and outbound traffic** for your EC2 instance. Since the instance is your server (your responsibility), you decide exactly which services should be allowed to reach it — and this is managed via Security Groups.

### 4.2 Inbound vs Outbound Rules

Navigate: select the instance → scroll to **Security** tab → click the Security Group ID → **Inbound rules** / **Outbound rules**.

- **Inbound rules** — control incoming traffic (e.g., a browser request coming _into_ your server to view the hosted website).
- **Outbound rules** — control traffic going _out_ from your server (e.g., the server reaching out to the internet to download/install packages).

**Default rules observed in the demo:**
| Port | Purpose |
|---|---|
| **80** | HTTP — allows web traffic to reach the hosted website |
| **22** | SSH — allows remote terminal access |

### 4.3 Editing Rules Live (Demo)

1. Confirm the hosted website is working (refresh the page — it loads fine, since port 80 is currently allowed).
2. Go to the instance's Security Group → **Edit inbound rules** → **delete** the HTTP rule → **Save rules**.
3. Refresh the website — it now **fails to load** (access is blocked), demonstrating the _immediate_ effect of removing this rule.
4. **Add the rule back:** click **Add rule** → choose **HTTP** from the common-services dropdown (port 80 auto-fills) → set **Source** to **"Anywhere"** (shown in CIDR format as `0.0.0.0/0`) → **Save rules**.
5. Refresh the website again — it works again, showing how quickly Security Group changes take effect.

### 4.4 Key Properties of Security Groups

- **Region-specific:** a Security Group created in one region (e.g., Stockholm) can only be used/applied within that same region.
- **"Allow" only, no "Deny":** Security Groups can only specify what's **allowed** — you cannot use them to explicitly block/deny something.
- **Default behavior:** **all inbound traffic is blocked by default**, while **all outbound traffic is allowed by default**.
  - _Why is outbound allowed by default?_ Example: installing the `httpd` web server package requires reaching out to the internet to download it — this requires outbound access to be permitted.
- **What you can control:**
  - **Protocols** — HTTP, HTTPS, SSH, etc. (can be enabled as needed).
  - **Port numbers** — specific ports can be allowed (e.g., port 80 for HTTP is a common default, but fully customizable).
  - **IP addresses and ranges** — restrict traffic to only be allowed from a **specific IP or IP range**, rather than "anywhere."
- **Common ports for reference:** HTTP, HTTPS, SSH, FTP, and DNS are examples of commonly used services/ports you may need to work with.

### 4.5 Creating Custom Security Groups

- When you launch an instance, a Security Group is **automatically created and attached** (visible under Security → Security Groups, with an auto-generated name, e.g., "launch-wizard-4").
- You can also create **your own custom Security Groups**: navigate to **EC2 Dashboard → Security → Network & Security → Security Groups → Create security group**, give it a name/description, and define your own inbound/outbound rules the same way.
- **Reusability:** when creating a **new** instance, you can attach a **previously created** Security Group instead of only relying on the auto-generated default — demonstrated via **Instance → Actions → Security → Change security groups**, where you can select an existing custom group (e.g., "My-SG") to add, alongside or instead of the default one.

---

## 5. Remote Access to Your Instance

Since your EC2 instance is essentially a remote computer, you may need to log in to perform tasks (install new applications, make changes, etc.). Two main methods are demonstrated:

### 5.1 EC2 Instance Connect (Browser-Based)

1. Select your instance in the EC2 dashboard → click **Connect** → choose **"EC2 Instance Connect."**
2. The username is pre-filled (e.g., `ec2-user`) → click **Connect**.
3. A new browser window opens with a **terminal directly into your instance** — very fast and simple, no additional software needed.
4. **Demonstrated task:** editing the hosted HTML file directly via the terminal (e.g., using a text editor to update the welcome page's content, then saving) — refreshing the website in the browser shows the updated content, confirming the change took effect.
5. Other useful commands shown: checking the **OS release** info (confirms details like the Amazon Linux version in use).

### 5.2 SSH via PuTTY (Windows)

For a more traditional SSH-based remote access on Windows:

1. **Download PuTTY** (a popular, free SSH client) — search "download PuTTY."
2. PuTTY comes bundled with **PuTTYgen** (PuTTY Key Generator), needed because your downloaded `.pem` key file must be **converted** to PuTTY's `.ppk` format:
   - Open **PuTTYgen** → **Load** an existing private key → browse to your downloaded `.pem` file (you may need to switch the file-type filter to **"All Files"** to see it) → load it.
   - Click **"Save private key"** → confirm **Yes** (to save without a passphrase, for this demo) → save it with a `.ppk` extension (e.g., "My Web Server key.ppk").
3. Open **PuTTY** (the main SSH client/terminal):
   - **Host Name (or IP address):** paste your instance's **public IP** (visible via the "Connect" → "EC2 Instance Connect" tab, or the instance details page).
   - **Port:** `22` (default SSH port, and already enabled via the Security Group).
   - Navigate to **Connection → SSH → Auth → Credentials** → browse to and select your converted **`.ppk`** file for authentication.
   - (Optional) Go back to **Session**, give this configuration a memorable name (e.g., "My Web Server"), and click **Save** — so you can reopen this exact connection profile next time without reconfiguring everything.
4. Click **Open** to connect:
   - Accept the security prompt the first time (confirming the host's authenticity).
   - Enter the **username** (e.g., `ec2-user`) when prompted — **no password is required**, since this uses **key-based authentication**.
5. You're now connected to the same instance, in the same environment as before.
6. **Tip for skipping the username prompt on future connections:** in PuTTY, load your saved session, and in the **Host Name** field, prefix it as `username@host` (e.g., `ec2-user@<public-ip>`) before re-saving the session — this way, reopening the saved session logs in directly without asking for the username again.

### 5.3 SSH (Mac/Linux)

Simpler — just use the built-in terminal:

1. Navigate to the folder containing your downloaded key file (e.g., `Downloads`), confirmed via `ls -ltr`.
2. **Change the key file's permissions** (a required step for SSH to accept the key) — using `chmod` (e.g., `chmod 400 MyWebServer-key.pem`).
3. Run the SSH command provided by AWS's "Connect" → "SSH client" tab (typically in the form):
   ```bash
   ssh -i "MyWebServer-key.pem" ec2-user@<public-ip>
   ```
4. Accept the connection prompt (type `yes` when asked about host authenticity) — you're now connected, very simply.

---

## 6. Region-Specific Nature & Global View

- As emphasized earlier, EC2 instances are tied to the region they were created in. Switching your console's selected region (e.g., from Stockholm to US) shows **"Running Instances: 0"** for that region, even though your instance is still running fine in Stockholm — it's simply not visible from a different region's view.
- Rather than manually checking each region one by one, use **EC2 Global View** — this gives an overall summary/monitoring status showing how many instances exist across all regions at once (e.g., confirming "1 instance in `eu-north-1`" or similar).

---

## 7. Instance Lifecycle Management & Cost Awareness

- The EC2 dashboard provides an overview of everything you've created: running instances, key pairs, security groups, etc.
- **Free tier limitation:** e.g., 750 hours — while this demo's usage is minimal, it's still **strongly recommended** to **terminate instances you're done testing with**, rather than leaving them running indefinitely (it's easy to lose track of resources you've created, which could unexpectedly lead to a bill).
- **Instance State options** (via **Instance state** menu): **Reboot**, **Stop** (like a shutdown — the instance can be started again later), and **Terminate** (permanently **deletes** the instance and its associated resources — cannot be undone/recovered).
- **Demonstrated:** selecting the instance → Instance State → **Terminate** → confirms the instance begins shutting down and will be fully removed shortly after.

**Checking costs:**

- Search **"Billing and Cost Management"** in the console to access a dedicated cost dashboard.
- Shows **"Month-to-date cost"** and a **forecast** based on current usage (e.g., $0.03 in the demo — very minimal) — still worth periodically checking to avoid accidental/unexpected billing.

---

## 8. Instance Types (Deeper Look)

AWS's EC2 Instance Types documentation groups instances by **purpose**:

| Category                  | Purpose                                                                         | Example Families                                                                         |
| ------------------------- | ------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- |
| **General Purpose**       | Balanced compute/memory for typical workloads                                   | `t3` (e.g., `t3.nano`, `t3.micro`, `t3.small`)                                           |
| **Compute Optimized**     | CPU-intensive workloads                                                         | —                                                                                        |
| **Memory Optimized**      | Memory-intensive workloads (e.g., real-time analytics/in-memory databases)      | `r4`, `r6g`                                                                              |
| **Accelerated Computing** | GPU-based, high compute/performance workloads (e.g., video rendering/streaming) | `g5` series (e.g., `g5.12xlarge`, `g5.24xlarge` — includes NVIDIA A10G Tensor Core GPUs) |

**Comparing specs example:** a `2xlarge` instance might offer **32 GB RAM** and **8 vCPUs** — the documentation lets you compare vCPU count, memory, EBS-only status, etc., across sizes to plan capacity properly for real business use cases.

**Illustrative use-case mapping (as discussed in the course):**
| Use Case | Suitable Type | Why |
|---|---|---|
| Small website/blog (simple, low traffic, static) | `t3.micro`/`t3` family (General Purpose) | Lightweight, low-load workload |
| E-commerce application | `m5.xlarge`/`large` (still General Purpose category) | Higher traffic, but fairly standard operations (cart, checkout) |
| Real-time video rendering/streaming | `g5` series (Accelerated Computing) | Needs strong GPU-based compute/performance |
| In-memory database for real-time analytics | `r6g` (Memory Optimized) | Needs high memory capacity |

---

## 9. Purchasing Options

Since not every user/organization has unlimited budget, AWS offers different **purchasing options** based on your usage pattern:

| Option                                    | Best For                                                                  | Cost                                | Commitment                       |
| ----------------------------------------- | ------------------------------------------------------------------------- | ----------------------------------- | -------------------------------- |
| **On-Demand**                             | Short-term, unpredictable workloads (e.g., our testing/learning use case) | High                                | None — fully flexible            |
| **Reserved Instances**                    | Long-term, steady/predictable workloads                                   | Medium-to-low (up to ~75% discount) | 1- or 3-year commitment required |
| **Spot Instances**                        | (mentioned) — flexible, interruption-tolerant workloads at lower cost     | Lower                               | Variable                         |
| **Savings Plans**                         | (mentioned) — flexible commitment-based discounting                       | Lower                               | Commitment-based                 |
| **Dedicated Hosts / Dedicated Instances** | Workloads requiring **complete hardware control**                         | High                                | 1- to 3-year, medium flexibility |

**Analogy used:** Reserved Instances are compared to a **gym membership** — committing to a longer term (e.g., 1 year) gets you a bigger discount, in exchange for giving up short-term flexibility.

> For business planning purposes, you can also directly consult with AWS sales/support, who can recommend the most cost-effective purchasing option based on your specific workload.

---

## 10. Key Takeaways

- **EC2** provides resizable virtual servers ("instances") that you rent and pay for based on usage, avoiding the high upfront cost and management overhead of physical servers.
- Launching an instance involves choosing a **name, OS image, instance type** (CPU/memory), a **key pair** (for secure SSH access), **network settings** (which map to Security Group rules), **storage**, and optionally a **User Data bootstrap script** to automate setup tasks on first boot.
- **Security Groups** act as a firewall controlling **inbound/outbound traffic** — they are **region-specific**, support **"Allow" rules only** (no explicit "Deny"), **block all inbound traffic by default** while **allowing all outbound traffic by default**, and changes take effect **immediately**.
- Instances can be remotely accessed via the browser-based **EC2 Instance Connect**, or via traditional **SSH** (using PuTTY + a converted `.ppk` key on Windows, or the native terminal + `chmod`/`ssh` on Mac/Linux) — all relying on **key-based authentication** rather than passwords.
- EC2 is **region-specific**; use **Global View** to monitor instances across all regions from one place.
- Always **terminate** instances you no longer need (rather than leaving them running) to avoid resource sprawl and unexpected costs, and periodically check the **Billing and Cost Management** dashboard.
- **Instance types** are organized by purpose (General Purpose, Compute Optimized, Memory Optimized, Accelerated Computing, etc.) — choosing the right type/family depends on your specific workload (e.g., a simple blog vs. an e-commerce app vs. real-time video streaming vs. in-memory analytics).
- **Purchasing options** (On-Demand, Reserved, Spot, Savings Plans, Dedicated Hosts/Instances) let you balance cost, flexibility, and commitment based on how predictable and long-term your workload is.

---

_End of notes._
