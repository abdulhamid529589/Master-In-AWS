# AWS Course Notes — AMI (Amazon Machine Image)

> Format: Hands-on / practical-heavy section (AWS Management Console walkthroughs), continuing the EC2 series.
> Original session delivered in Hindi/Hinglish — notes below are in English for reference clarity.

---

## Table of Contents

1. [What Is an AMI?](#1-what-is-an-ami)
2. [What's Inside an AMI](#2-whats-inside-an-ami)
3. [Real-World Flow: Testing → Production Using an AMI](#3-real-world-flow-testing--production-using-an-ami)
4. [Hands-On: Creating an AMI from a Running Instance](#4-hands-on-creating-an-ami-from-a-running-instance)
5. [Hands-On: Launching a New Instance from the AMI (Production)](#5-hands-on-launching-a-new-instance-from-the-ami-production)
6. [Types of AMIs](#6-types-of-amis)
7. [Use Case: Paid / Marketplace AMI (LAMP Stack Example)](#7-use-case-paid--marketplace-ami-lamp-stack-example)
8. [Security Note: Clean-Up Before Promoting Testing → Production](#8-security-note-clean-up-before-promoting-testing--production)
9. [Create Image vs. Create Launch Template](#9-create-image-vs-create-launch-template)
10. [Hands-On: Creating & Using a Launch Template](#10-hands-on-creating--using-a-launch-template)
11. [Summary: What Exactly Does an AMI Capture?](#11-summary-what-exactly-does-an-ami-capture)
12. [EC2 Image Builder — Overview](#12-ec2-image-builder--overview)

---

## 1. What Is an AMI?

**AMI (Amazon Machine Image)** = a **pre-configured template** that provides the necessary information to launch an EC2 instance.

**Key distinction:** An AMI is **not just an operating system** — it is a full **image**, which can be thought of as a **template** or **blueprint**.

- The first time you boot an EC2 instance from an AMI, all of your **necessary packages, software, and configurations** are **already present** — saving setup time and ensuring **consistency** across instances.

---

## 2. What's Inside an AMI

An AMI bundles together:

- A **base Operating System** (which OS to use as the foundation)
- **Installed software/packages** (e.g., a web server)
- **Configuration settings** built on top of that software

**Demonstrated example setup (used throughout this walkthrough):**

1. Created a base EC2 instance.
2. Installed an **HTTPD** (Apache) web server on it.
3. Deployed a **custom static website** on top of that web server.

→ This entire "instance + web server + customized website" combination is what gets **captured** when an AMI is created from it.

---

## 3. Real-World Flow: Testing → Production Using an AMI

**Scenario:** Suppose you deploy an application/website first in a **testing environment**. Once testing is confirmed successful, you need to move it to a **production environment** — and production must have the **exact same OS, web server version, and configuration** as testing, for consistency.

**The AMI-based solution:**

1. Select the already-configured, tested EC2 instance.
2. **Actions → Image and Templates → Create Image**.
3. This produces a reusable AMI that captures the _entire_ verified setup.
4. Launch a **new production instance directly from this AMI** — guaranteeing it starts with an identical, consistent configuration to what was tested.

---

## 4. Hands-On: Creating an AMI from a Running Instance

**Steps performed in the console:**

1. Select the source EC2 instance (the tested "Testing" instance with HTTPD + custom website already configured).
2. **Actions → Image and Templates → Create Image**.
3. **Name the image** — best practice: use a meaningful, versioned name.
   - Example used: **`web-server-v1`** (the "v1" signals _version 1_, since future changes will likely require creating updated versions of this AMI later).
4. **Reboot Instance option:**
   - AWS **recommends rebooting** the instance during image creation, to **ensure data consistency** (so any in-memory/unflushed disk writes are properly committed before the snapshot is taken).
   - This can be **unchecked/removed** if you don't want the instance to reboot (demonstrated: the instructor chose to remove/skip this for the walkthrough).
5. **Instance Volume settings** — you can review/adjust the size of the volume(s) to be included in the image; you can also **add additional volumes** if needed.
6. **Tags** — optional.
7. Click **Create Image**.
8. **Verify:** Go to left sidebar → **Images → AMIs** → the new AMI (`web-server-v1`) now appears, ready for use.

> **Key takeaway:** This is a remarkably simple way to freeze a fully-tested configuration into a reusable, launchable template.

---

## 5. Hands-On: Launching a New Instance from the AMI (Production)

**Steps:**

1. Select the newly created AMI (`web-server-v1`) → **Launch Instance from AMI** ("the best thing we can do," per the instructor).
2. **Name** the new instance appropriately — example used: **`web-server-prod`** (signaling this is the **production** instance).
3. **Instance type:** Since this is production, you'd typically select a **higher-tier configuration** (e.g., moving from `t3.micro` up to a `large` type, depending on real production needs) — configured as appropriate.
4. **Key pair:** reused an existing key pair.
5. **Network settings:** Enabled **HTTP traffic** (since the goal is to access the website); HTTPS can also be enabled if needed.
6. Click **Launch Instance**.
   - ⚠️ **Possible transient error:** A launch attempt may initially **fail** if the source AMI is still in a **"pending"** state (i.e., still being processed/created) — simply **wait and retry** once the AMI finishes processing.
7. Once successful, refresh **Instances** → the new `web-server-prod` instance appears and reaches **Running** state.

**Verification — proving the clone worked identically:**

1. Select the new `web-server-prod` instance → copy its **Public IP**.
2. Open a new browser tab → paste the IP → refresh.
3. **Result:** The exact same custom static website loads successfully — **without needing to reinstall HTTPD, reconfigure the web server, or redeploy the website** manually. Everything was captured and reproduced in one shot via the AMI.

> **This demonstrates the core AMI value proposition:** _"You can launch a new EC2 instance with a consistent, pre-defined configuration"_ — i.e., whatever you validated in testing is exactly what you get in production.

---

## 6. Types of AMIs

AMIs fall into **three categories**, all viewable via: **EC2 Dashboard → Images (left sidebar) → AMI Catalog**.

| Type                       | Description                                                                                                                                                                                                                                                                                                                                                                                                                              |
| -------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Public AMI**             | Provided mostly by **AWS itself**, intended for a **"Quick Start."** These are typically **basic/plain operating systems** (analogous to a brand-new, out-of-the-box computer with just a plain OS installed). Shown under the **"Quick Start AMI"** section of the catalog. ⚠️ Not all public AMIs are Free-Tier-eligible — e.g., **macOS AMIs** are **not** free and carry additional charges, so **always check pricing** before use. |
| **Private AMI**            | An AMI created **by you** (e.g., the `web-server-v1` example above) — private to **your own account** by default. Found under **"My AMIs"** in the catalog. You **can share** a private AMI with specific team members if needed.                                                                                                                                                                                                        |
| **Paid / Marketplace AMI** | AMIs offered/sold by **third parties** — could be an institute, an individual, or an organization — via the **AWS Marketplace**.                                                                                                                                                                                                                                                                                                         |

---

## 7. Use Case: Paid / Marketplace AMI (LAMP Stack Example)

**Scenario:** Suppose you've built a **LAMP-stack-based application**.

- **LAMP** = **L**inux + **A**pache + **M**ySQL + **P**HP (analogous to the MEAN/MERN stack in the Node.js world).

**Manual approach (without Marketplace):** You would need to manually:

1. Create an EC2 instance.
2. Install Apache.
3. Install MySQL.
4. Install PHP.
5. Configure everything yourself from scratch.

**Marketplace approach (demonstrated):**

1. Go to **AWS Marketplace**.
2. Search for your requirement — example: searched **"LAMP."**
3. Multiple results appear — e.g., **"LAMP Stack"** images for different OS bases (e.g., CentOS 7, CentOS 8), bundled with specific named/certified packages.
4. **Product Details** for a given listing shows what's included out of the box — example details observed:
   - Latest release of **PHP**, **Apache**
   - Support for **MPM** (Multi-Processing Module)
   - The listing explicitly states: **"This image is configured for a production environment."**
5. **Benefit:** This eliminates most of the manual setup headache — the vendor has already applied **best practices** for you.
6. **Pricing & agreements:** Pricing details and support agreements are listed on the product page — you simply **subscribe** to start using the image.

> **Takeaway:** Paid/Marketplace AMIs are a fast path to production-ready, vendor-maintained stacks (LAMP, and many others) without manually assembling every component yourself.

---

## 8. Security Note: Clean-Up Before Promoting Testing → Production

**Important real-world caution (not just a technical step, but a security best practice):**

In the earlier testing → production example, the instructor points out that in **real projects, you should NOT simply clone testing directly into production** without review. Reasons:

- In a **testing environment**, admins tend to be **casual** — e.g., granting **multiple users access**, giving out **extra/unnecessary permissions**, etc.
- These same loose settings **must be cleaned up / removed** before promoting to **production**, since production requires tighter security discipline.

**Recommendation:** Maintain a **clean-up script** that strips out:

- Unnecessary user accounts
- Unnecessary/excess permissions
- Any other testing-only artifacts

...before an AMI derived from a testing instance is used to spin up production instances. _(The instructor shows an example clean-up script conceptually, as a best-practice reminder rather than a step-by-step tutorial.)_

---

## 9. Create Image vs. Create Launch Template

Both options are found under: select an instance → **Actions → Image and Templates**, which offers:

- **Create Image**
- **Create Template from Instance**

|                  | **Create Image**                                                                                                                          | **Create Launch Template**                                                                                                                                           |
| ---------------- | ----------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| What it captures | The **entire configured environment** — OS, installed applications, all configurations, deployed content (e.g., the actual website files) | Just the **EC2 instance specifications** (i.e., a reusable _launch configuration_: AMI reference, instance type, key pair, network settings, storage settings, etc.) |
| Best used when   | You need an **exact clone** of a fully set-up environment (apps + data + config)                                                          | You repeatedly launch instances with the **same specs** but don't necessarily need pre-installed application data baked in every time                                |

---

## 10. Hands-On: Creating & Using a Launch Template

**Steps:**

1. **Actions → Image and Templates → Create Template from Instance**.
2. **Name** the template — example used: **`my-template`**.
3. **AMI to reference:** selected the previously created `web-server-v1` AMI.
4. **Instance type** and **Key pair:** selected as needed.
5. **Network settings / Security Group:** left as **pre-referenced defaults** (inherited from the source instance's existing settings) — no need to reconfigure from scratch.
6. **EBS Volume** and other settings: also pre-referenced/defaulted.
7. Click **Create Launch Template**.
8. **Verify:** EC2 Dashboard → left sidebar → **Launch Templates** → the new template (`my-template`) appears.

**Launching an instance from the template:**

1. Select `my-template` → **Actions → Launch Instance from Template**.
2. Confirm the template is selected → **Launch Instance**.
3. Refresh **Instances** — a new instance appears (note: **name may look identical** to a prior instance, but the **Instance ID differs** — the instructor renamed this one to **`testing-1`** to keep things distinguishable).
4. **Verification:** copied the new instance's Public IP → opened in a new browser tab → confirmed the website loads and **"it works."**

### Why Use a Launch Template? (The Core Benefit)

- If you need to create **20, 30, 40, 50+ EC2 instances**, you'll likely notice that in roughly **~80% of cases**, the specifications (OS, instance type, etc.) remain **the same** every time.
- Instead of **re-configuring these same settings manually every single time**, you configure them **once** into a template (security group + rules, network settings, storage, etc.) — then simply **launch from the template** whenever needed.
- **Net effect:** significant **time savings** on repeated instance creation.

---

## 11. Summary: What Exactly Does an AMI Capture?

Beyond just "web server + static website" (the demo example), an AMI generally captures:

| Category               | Examples                                      |
| ---------------------- | --------------------------------------------- |
| Installed Applications | Any software installed on the source instance |
| Configuration Settings | App-level and system-level configs            |
| Environment Variables  | —                                             |
| Network Configuration  | —                                             |
| DNS Settings           | —                                             |
| Users                  | User accounts present on the instance         |
| Firewall Settings      | —                                             |

> **In short:** an AMI produces an **exact clone** of the original EC2 instance's environment — almost every aspect of what makes that environment what it is gets replicated.

---

## 12. EC2 Image Builder — Overview

**Location:** EC2 Dashboard → left sidebar → **Images → EC2 Image Builder**.

**What problem does it solve?** You can already create AMIs **manually** (as shown above) — so what does Image Builder add?

**Answer:** EC2 Image Builder **automates** the full lifecycle of AMI management:

> _"Automates the creation, testing, and distribution of AMIs."_

- **Creation** is easy to do manually — but **testing and distribution** are the parts that benefit most from automation.
- It works as a **pipeline**: **Build → Test → Distribute.**

**How the pipeline works:**

1. You provide a **base image**.
2. It performs **custom software installation / customization** on top of that base.
3. It applies **security** best practices/hardening.
4. It **validates** the result — testing to confirm everything is **properly working and running** (or not).
5. It **distributes** the final image — since you may operate across **multiple regions**, Image Builder can distribute the validated AMI to each of them.

**Additional capabilities:**

- Since it's pipeline-based, you can **schedule** image builds to run automatically (e.g., periodic rebuilds with patched/updated software).
- **Pricing:** The **Image Builder service itself is free of cost** — you only pay for the **underlying resources** you consume during the build/test/distribute process (e.g., EC2 instance time used during building/testing).

**Key benefit (per AWS's own stated use case):** You can catch and fix AMI-related errors **before** deploying directly to production — i.e., using Image Builder's built-in validation/testing stage as a safety net prior to real-world use.
