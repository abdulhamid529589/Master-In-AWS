# AWS Course Notes — S3 (Simple Storage Service)

> Format: Hands-on / practical-heavy section (AWS Management Console walkthroughs), continuing the AWS course series.
> Original session delivered in Hindi/Hinglish — notes below are in English for reference clarity.
> Topics covered: buckets & objects, uploading files, static website hosting, bucket policies, versioning, replication, storage classes, lifecycle rules, Snow Family, Storage Gateway.

---

## Table of Contents

1. [What Is S3?](#1-what-is-s3)
2. [Buckets & Objects — Core Concepts](#2-buckets--objects--core-concepts)
3. [Hands-On: Creating a Bucket & Uploading Files](#3-hands-on-creating-a-bucket--uploading-files)
4. [Key S3 Facts to Remember](#4-key-s3-facts-to-remember)
5. [Hands-On: Hosting a Static Website](#5-hands-on-hosting-a-static-website)
6. [Understanding Bucket Policies](#6-understanding-bucket-policies)
7. [S3 Versioning](#7-s3-versioning)
8. [S3 Replication](#8-s3-replication)
9. [S3 Storage Classes](#9-s3-storage-classes)
10. [S3 Bucket Lifecycle Rules](#10-s3-bucket-lifecycle-rules)
11. [AWS Snow Family](#11-aws-snow-family)
12. [AWS Storage Gateway](#12-aws-storage-gateway)
13. [Clean-Up](#13-clean-up)

---

## 1. What Is S3?

**S3 = Simple Storage Service** — a **cloud-based object storage service**.

> **Definition:** _"Allows you to store, manage, and retrieve large amounts of data"_ — whether that's images, videos, backups, etc.

**Key value proposition:** _"Provides highly reliable, scalable object storage, making your data accessible from anywhere, anytime, via the internet."_ — this is the core promise of cloud storage: access your files from anywhere using only an internet connection.

**Billing model:** You can store an **unlimited amount of data**; cost is based purely on **how much data/space you actually use**.

---

## 2. Buckets & Objects — Core Concepts

| Term       | Meaning                                                                                                        |
| ---------- | -------------------------------------------------------------------------------------------------------------- |
| **Bucket** | A **container** (like a bucket/bin) that holds your files. This is the new core term introduced in S3.         |
| **Object** | The actual **file/data** you store inside a bucket. Internally, AWS treats every uploaded file as an "object." |

**Bucket naming rule:** Must be **globally unique** — not just unique within your own account, but unique across **every bucket created by every AWS user, worldwide**. (Similar in spirit to needing a unique Gmail address.)

**Region-specific (but NOT AZ-specific):**

- A bucket is created within a specific **Region** (e.g., created in Stockholm → data lives in Stockholm).
- ⚠️ Important distinction from EBS: an S3 bucket is **not tied to a single Availability Zone**. If a region has multiple AZs (e.g., Mumbai has 3), your bucket's data is **automatically replicated across all AZs within that region**.
  - **Benefit:** if one AZ/data center in that region has an issue (natural disaster, power failure, etc.), your data remains safe, since S3 already replicated it across the other AZs in the same region.

### Objects Are Stored as Key-Value Pairs

| Part      | Meaning                                     |
| --------- | ------------------------------------------- |
| **Key**   | The **object's name** (e.g., a file's name) |
| **Value** | The actual **content** of that file         |

### Important S3 Facts (Sizing & Uploads)

| Fact                    | Detail                                                                                                                                                       |
| ----------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Maximum object size** | **5 TB** per single object — the hard limit for a single file in S3                                                                                          |
| **Multipart upload**    | **Recommended for objects larger than 5 GB** — S3 handles this internally/behind the scenes, using its own method to efficiently upload large files in parts |

---

## 3. Hands-On: Creating a Bucket & Uploading Files

**Steps:**

1. Search **"S3"** in the AWS Console → note the **Cost and Usage** widget (example shown: ~$0.06 for the month, roughly ₹2–₹10).
2. **Create Bucket**:
   - **Region:** whichever region you're working in (example: Stockholm).
   - **General Purpose** bucket type (left as default).
   - **Bucket name:** must be globally unique (e.g., `demo-bucket-abcd12345`-style naming).
   - Other settings left as default for this first walkthrough: **Object Ownership** default, **Public Access** disabled, **Versioning** not enabled yet.
   - Click **Create Bucket**.
3. **Uploading files:**
   - Open the bucket → **Upload**.
   - Three options available: select specific files, upload an entire folder, or **drag-and-drop**.
   - Example: uploaded 2 files from a local static website project — an image and `index.html`/`style.css`.
   - The upload screen (a kind of staging area) shows recognized **file names, types, and sizes**, plus the **total size** and **destination** — review before confirming, then click **Upload**.
   - Any failures during upload would also be shown here.
4. **Interacting with uploaded files:**
   - Click any file (e.g., `style.css`) → its **properties page** opens, offering options like **Download** and **Open**.
   - **Download** → saves the file locally.
   - **Open** → opens the file directly in a new browser tab/window (useful to preview text files like CSS, or view image files, without downloading first).

---

## 4. Key S3 Facts to Remember

| Fact                                                          | Explanation                                                         |
| ------------------------------------------------------------- | ------------------------------------------------------------------- |
| **Data stored as Objects**                                    | AWS internally treats and tracks every uploaded file as an "object" |
| **Globally unique bucket names**                              | Required across all of AWS, not just your account                   |
| **Region-specific**                                           | Bucket lives in whichever region you create it in                   |
| **Key-Value storage internally**                              | Each object = a Key (object name) + Value (object content)          |
| **Max object size = 5 TB**                                    | Hard limit per object                                               |
| **Multipart upload for >5 GB**                                | Recommended/automatically used for large files                      |
| **Not AZ-specific; auto-replicated across AZs in the region** | Protects against single-AZ failure within the chosen region         |

---

## 5. Hands-On: Hosting a Static Website

**Prerequisite:** You need an actual website to host — example used: a small local project with `index.html`, `style.css`, and some images.

**Step 1 — Preview locally, then upload:**

1. Verified the site rendered correctly by opening `index.html` locally in a browser.
2. Went to the S3 bucket → **Upload** → selected all 4 project files (HTML, CSS, 2 images) → **Upload**.
3. Opened the uploaded `index.html` object → clicked **Open** → confirmed the browser automatically renders it as a proper web page (not just raw text), since it recognized the `.html` format.

### Step 2 — Enable Static Website Hosting

1. Go to the bucket → **Properties** tab → scroll to the bottom → **Static website hosting** (disabled by default).
2. Click **Edit** → **Enable**.
3. Set the **Index document** (e.g., `index.html`).
4. Optionally configure an **Error document** (custom HTML page for errors).
5. Save.
6. Click the generated **static website endpoint URL** → **Result: "Access Denied."**
   - **Reason:** the website's _link/endpoint_ is enabled, but the **individual files themselves are not yet public**.

### Step 3 — Remove the "Block Public Access" Setting

1. Go to bucket → **Permissions** tab → **Block Public Access (bucket settings)** → **Edit**.
2. **Uncheck "Block all public access"** → **Save changes**.
3. AWS shows a **warning** about the risk of exposing data publicly — confirm by typing the required confirmation text (acknowledging you understand you're intentionally making this bucket public).
4. Re-tested the static website URL → **still "Access Denied"** at this point.

> ⚠️ **Important clarification the instructor makes:** Turning OFF "Block Public Access" does **not**, by itself, grant public access. It's better understood as **removing an additional safety layer that would otherwise prevent you from granting public permissions at all**. You must **still separately provide actual permission** via a **Bucket Policy** — this is the real mechanism that controls who can access what.

### Step 4 — Add a Bucket Policy to Grant Public Read Access

1. Go to **Permissions** tab → **Bucket Policy** → **Edit**.
2. Two ways to build the policy:
   - Write raw **JSON** directly (if you know the JSON format).
   - Use the **Policy Generator** (easier — used in this walkthrough).
3. In the **Policy Generator**:
   - **Select Policy Type:** S3 Bucket Policy.
   - **Effect:** **Allow** (since permission is currently denied and needs to be allowed).
   - **Principal:** `*` (a wildcard — since this is a **public website**, access should be granted to **everyone**, not a specific user/account/service).
   - **AWS Service:** S3.
   - **Actions:** **`GetObject`** (used to retrieve/download files from the bucket — this is the key permission needed for people to _view_ the site).
     - _(Contrast: `PutObject` would additionally allow **uploading** — not needed here, since visitors should only be able to view the site, not modify it.)_
   - **Amazon Resource Name (ARN):** copy your bucket's ARN (found under the bucket's Properties).
   - Click **Add Statement** → **Generate Policy**.
4. Copy the generated JSON → paste it into the bucket's **Bucket Policy** editor.
5. **Manual edit required after pasting:** append **`/*`** to the end of the bucket's ARN in the `Resource` field — this grants access to **everything inside** the bucket (all objects), not just the bucket container itself.
6. **Save changes**.
7. Re-test the static website URL → **Success!** The static website now loads correctly.

> 💡 **Tip:** For anyone confused about JSON policy syntax, AWS provides extensive official documentation with example policies for common use cases (e.g., preventing users from deleting objects, HTTP/HTTPS-specific rules, and a dedicated section specifically titled **"Hosting a website" → "Setting permissions for website access"**, which shows this exact `GetObject` + `Principal: *` + `Resource: <bucket-arn>/*` pattern).

---

## 6. Understanding Bucket Policies

- Bucket policies are written in **JSON format** and **attach directly to your S3 service/bucket**.
- They define:
  - **Who** can access the data (`Principal` — could be specific users, accounts, services, or `*` for everyone).
  - **What actions** they're allowed to perform (`Action` — e.g., `GetObject` for read/download, `PutObject` for upload).
- Two commonly used S3 actions:

| Action          | Meaning                                             |
| --------------- | --------------------------------------------------- |
| **`GetObject`** | Used to **retrieve/download** files from the bucket |
| **`PutObject`** | Used to **upload** files into the bucket            |

---

## 7. S3 Versioning

**Concept:** Whenever you re-upload a file, **multiple versions** of it are retained in the bucket (instead of the new upload silently overwriting/losing the old one).

### Demonstration

1. **Before enabling versioning:** Modified the local `index.html` (e.g., added text "New Ice Cream Brand — v1"), saved, and re-uploaded it via **Upload → Add files → index.html**.
2. Refreshed the live static website → confirmed the change appeared ("New Ice Cream Brand v1").
3. **Scenario:** What if, for some reason, you needed to revert to a **previous** version of the file? Without versioning enabled, this isn't directly possible — this is exactly the problem **Versioning** solves.

### Enabling Versioning

1. Bucket → **Properties** → **Bucket Versioning** (disabled by default) → **Edit** → **Enable** → **Save**.
   - ⚠️ Note shown by AWS: _"After enabling bucket versioning, you might need to update your lifecycle rules to manage previous versions of objects."_
   - ⚠️ **Important behavior:** Versioning only starts applying to files uploaded **after** it's enabled — files already present before enabling won't retroactively get version history.
2. Go to **Objects** tab → a new toggle appears: **"Show versions."**
   - Existing pre-versioning files show **Version ID = `null`**.

### Testing Versioning

1. Modified `index.html` locally again → re-uploaded via **Upload → Add files**.
2. Enabled **"Show versions"** → now shows **two entries** for `index.html`:
   - The newly uploaded file (latest version, with a real Version ID).
   - The old file (Version ID = `null`).
3. Modified the file once more (locally labeled "v2") → uploaded again.
4. **"Show versions"** now shows **three** entries: latest (v2, new ID), previous version (older ID), and the original `null`-ID version.
5. Refreshing the live website confirms it always serves the **latest** uploaded version.

### Restoring / Using a Previous Version (Data Protection Use Case)

- **Method 1:** **Delete the current (latest) version** → the site automatically falls back to serving the next most recent (previous) version.
  - Demonstrated: deleted the "v2" version → refreshed the live website → it now showed **"v1"** content again, since v2 was removed and v1 became the active version.
- **Method 2:** Open any older version's entry → **Download** it (or **Open** to preview/verify its content first) → manually restore/re-upload it as needed.

> **Takeaway:** S3 Versioning acts as a built-in **backup/rollback mechanism** for your objects.

---

## 8. S3 Replication

**Recap of a previously mentioned fact:** If you create an S3 bucket in, say, the **Mumbai** region, your data physically lives in Mumbai only (though replicated across Mumbai's AZs automatically, per §2).

**Two scenarios where Replication is useful:**

1. **Backup purposes** — you have sensitive/important data and want an additional backup copy in a **separate bucket**.
2. **Serving the same data from a different region** — e.g., your primary data is in Mumbai, but you also want to serve the **same data** to users in the **European region**.

**Two replication modes:**
| Mode | Description |
|---|---|
| **Same-Region Replication (SRR)** | Create another bucket **within the same region** (e.g., another Mumbai bucket) to act as a backup target |
| **Cross-Region Replication (CRR)** | Replicate to a bucket in a **different region entirely** |

**How it works:** Once you set up a replication **rule**, it's **automatic** — any new file uploaded to your **primary/source bucket** automatically gets replicated to the destination bucket going forward.

### Hands-On: Setting Up Replication

**Step 1 — Create the destination ("replica") bucket:**

1. **Create Bucket** → General Purpose.
2. Same region as the source (can also choose a different region for CRR — same steps apply either way).
3. **Name:** e.g., `demo-bucket-abcd-replica` (naming convention to identify its purpose).
4. **Enable Versioning** on this destination bucket too (so version history is understandable on both sides).
5. **Create Bucket**.

→ Now you have **2 buckets**: the original source bucket, and the new empty "replica" bucket (confirmed it shows "no objects" initially).

**Step 2 — Create the Replication Rule (on the source bucket):**

1. Go to the **original/source** bucket → **Management** tab → **Replication rules** → **Create replication rule**.
2. **Rule name:** e.g., `demo-bucket-replication-rule`.
3. **Status:** Enabled.
4. **Source bucket:** confirmed (the bucket you're managing this from).
5. **Scope — "Apply to all objects in the bucket"** vs. specific files: chosen **"Apply to all objects"** for this walkthrough (though limiting scope is useful in real scenarios to control storage costs).
6. **Destination:** _"Choose a bucket in this account"_ (or another account — both are supported) → **Browse S3** → selected the `-replica` bucket created in Step 1.
7. **IAM Role:** chosen **"Create a new role"**.
8. **Encryption:** left as default/OK.
9. **Save**.
10. **Prompt:** _"Do you want to replicate existing objects, or only new ones going forward?"_ → chose to **replicate existing objects too** ("do the existing files as well").
11. **Batch Operations job settings:**
    - **Job run option:** "Automatically run when the job is ready" (default, since this is an automated background process).
    - **Completion report:** optional — useful if this replication is business-critical and you want to monitor it over time; can also be disabled. If generating a report, you must specify a **destination path** for where the report gets saved. A **"Failed tasks only"** option is also available (useful for troubleshooting).
12. **Save** → the replication rule/job is created.

**Step 3 — Verify Replication**

1. Checked the **replica** bucket immediately → not yet populated (replication takes a moment to trigger).
2. Uploaded a **new file** (re-uploaded an existing image, e.g., "Candy Copy") to the **source** bucket → confirmed via **"Show versions"** that a new version was created there.
3. Rechecked the **replica** bucket → the newly uploaded file (and its version history) had now been **replicated automatically**.
4. **Verified version ID consistency:** Compared the **Version ID** of "Candy Copy" in the source bucket vs. the replica bucket → **exact same Version ID** appeared in both — confirming a true, exact replication (not just a copy with a new independent version history).

> **Note:** Both buckets in this demo were in the **same region**, but this is equally possible across different regions — cost applies either way based on the additional storage used, but AWS offers multiple storage class options (next section) to help manage/minimize that cost based on actual requirements.

---

## 9. S3 Storage Classes

**Purpose:** Different data has different access-frequency needs — e.g., frequently-accessed active data vs. rarely-touched archival/compliance data (like logs you must retain for 8–10 years "just in case," for audits). Paying premium rates for rarely-accessed data is wasteful — **Storage Classes** let you match cost to actual access patterns.

**Where to find it:** Open any object → scroll down → **Storage Class** field shows current setting (default: **Standard**). Click **Edit** to see the full comparison table of all available classes, including **minimum storage duration**, **retrieval fees**, and other cost factors.

| Storage Class                          | Use Case                                                                                             | Key Features                                                                                                            | Relative Cost                                                                               |
| -------------------------------------- | ---------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- |
| **S3 Standard**                        | Frequently accessed data (e.g., a static website accessed daily)                                     | High durability, high availability, low latency — the best all-around performance                                       | **Most expensive**                                                                          |
| **S3 Intelligent-Tiering**             | Usage pattern is unpredictable/variable                                                              | Automatically shifts objects between frequency tiers based on actual usage patterns — cost savings driven by real usage | Slightly higher than Standard baseline, but can save money if usage is genuinely infrequent |
| **S3 Standard-IA** (Infrequent Access) | Data accessed only occasionally                                                                      | Two sub-options:                                                                                                        | —                                                                                           |
| — **One Zone-IA**                      | Non-critical data you don't mind risking (e.g., logs you don't deeply care about)                    | Stored in only **one** AZ (not replicated across all AZs by default)                                                    | **Cheaper** than Standard-IA (since redundancy is reduced)                                  |
| **S3 Glacier**                         | Long-term archives                                                                                   | Low-cost, ideal for long-term archival storage                                                                          | Low cost                                                                                    |
| **S3 Glacier Deep Archive**            | Compliance / long-term retention (e.g., 10-year retention for audit purposes, rarely if ever opened) | —                                                                                                                       | **Cheapest storage class overall**                                                          |
| **S3 Outposts**                        | Local storage using AWS Outposts hardware                                                            | Depends on your Outposts infrastructure usage                                                                           | Varies                                                                                      |

**Minimum storage duration examples observed in the console:** 30 days, 90 days, 180 days, etc., depending on class (shorter-duration retrieval before that minimum may incur early-deletion fees — a general AWS storage-class pattern, worth checking the console/documentation for exact current values).

> **Instructor's guidance:** No need to go too deep into every technical nuance of each class — but maintain **awareness** of what each is for, since (a) real client/consulting work requires recommending the right class for a given requirement, and (b) this is a common **exam topic**.

---

## 10. S3 Bucket Lifecycle Rules

> **Definition:** _"Use lifecycle policies to control the movement of objects between different storage classes, and delete them entirely based on specific conditions like age and inactivity."_

**Motivation:** Since S3 is a paid service, leaving data sitting untouched forever with no management strategy means paying more than necessary long-term. If your **requirements are clear** (e.g., "this data is critical for month 1, less critical after that, and can be auto-deleted after 3 months"), Lifecycle Rules automate the class transitions and/or deletion for you.

### Hands-On: Creating a Lifecycle Rule

1. Go to bucket → **Management** tab → **Lifecycle rules** → **Create lifecycle rule**.
2. **Scope:** limit to one prefix/filter, or **apply to all objects** — chose **all objects** for this demo.
3. **Lifecycle rule actions** (multiple available):
   - **Transition current version of objects between storage classes:**
     - Example configured:
       - Stay in **Standard** for **30 days**.
       - After 30 days → transition to **Standard-IA**.
       - After **60 days** → transition to **One Zone-IA** (cheaper still).
       - After **90 days** → transition to **Glacier** (even cheaper).
     - This entire transition sequence runs **automatically behind the scenes** — you can verify it later by checking the object's storage class after the relevant number of days has passed.
   - **Expire current version of objects:**
     - Example configured: set an object's current version to **expire (permanently delete) after 30 days**.
     - This **permanently removes the object** once the threshold is hit.
4. Save the rule.

---

## 11. AWS Snow Family

**Motivating scenario:** Suppose a long-running organization already has a large existing dataset — e.g., **10 TB of data** — and now wants to move it into S3. Uploading 10 TB over the internet would take an **enormous amount of time**.

**Solution: AWS Snow Family** — **physical devices offered by AWS** for bulk data transfer:

1. AWS **ships a physical device** to your location.
2. You **transfer your data onto the device** locally.
3. You **ship the device back** to AWS.
4. AWS then uploads the entire dataset from the device directly onto their servers/S3.

**Three device types (useful to know for exams):**

| Device         | Scale                            | Description                                                                                                                  |
| -------------- | -------------------------------- | ---------------------------------------------------------------------------------------------------------------------------- |
| **Snowcone**   | A **few TB** of data             | Small and portable device — comparable to a portable hard drive                                                              |
| **Snowball**   | **Petabytes** of data            | Larger device for bigger transfers; can also be used for **edge computing**                                                  |
| **Snowmobile** | **Exabyte-scale / massive** data | A literal **shipping-container-sized truck** — used by **big companies** moving an entire server/data center's worth of data |

**Why use these instead of the internet:** Internet-based transfer of such large volumes is slow, insecure, and cost-inefficient at scale — internet speed/reliability becomes a genuine bottleneck/issue at this size.

**Additional use:** Snow Family devices also support the **reverse direction** — exporting/migrating data **out of** AWS (e.g., if you need to move large volumes of previously-stored AWS data back to your own infrastructure). You'd specify whether the job is an **Import into S3** or an **Export** job when ordering a device.

**Practical ordering details observed:** device configuration (e.g., **Snowball Edge storage options ranging from 1 TB to ~210+ TB**), **NFS-based network file transfer** support, shipping details, and advance payment for device usage.

---

## 12. AWS Storage Gateway

> **Definition:** A **hybrid cloud storage service**.

**"Hybrid" meaning:** Rather than running 100% pure cloud infrastructure, you might have an application running on **your own on-premises data center**, but still want to leverage a specific cloud capability (e.g., **data analytics**) for **part** of your workflow — without moving the entire application to the cloud.

**Example use case:** An on-premises application server needs to send certain data into **S3** (e.g., for data analytics purposes) — **Storage Gateway** provides the bridge/integration to do this.

**Modes/types offered (per the console):**
| Gateway Type | Basis |
|---|---|
| **File Gateway** | File-based access (e.g., NFS/SMB-style) — noted as potentially being **deprecated** going forward |
| **Volume Gateway** | Block-storage-style access |
| **Tape Gateway** | Tape-backup-style access |

---

## 13. Clean-Up

- Demonstrated cleaning up an object: select object(s) → **empty** the bucket first if needed → then **Delete** (permanent).
- **General reminder (consistent with earlier sections in this course):** Since S3 is billed based on stored data, remember to **remove buckets/objects/replication targets** you created purely for practice, to avoid ongoing charges.

---

## Key Takeaways — Section Summary

- **S3 = object storage** — unlimited capacity, billed by usage, accessible from anywhere via the internet.
- **Bucket** = container; **Object** = the file itself, stored as a Key (name) + Value (content) pair.
- Bucket names must be **globally unique**; buckets are **region-specific but NOT AZ-specific** (auto-replicated across the region's AZs).
- Max object size: **5 TB**; **multipart upload** recommended above **5 GB**.
- **Static website hosting** requires 3 things together: (1) enabling the Static Website Hosting property, (2) disabling "Block Public Access," and (3) an explicit **Bucket Policy** granting `GetObject` to `Principal: *` on `<bucket-arn>/*`.
- **Versioning** preserves every uploaded version of an object — acts as a rollback/backup mechanism; must be enabled _before_ the versions you want tracked are uploaded.
- **Replication** (same-region or cross-region) automatically copies new (and optionally existing) objects — including their version history — from a source bucket to a destination bucket, via an IAM-role-backed replication rule.
- **Storage Classes** (Standard → Intelligent-Tiering → Standard-IA/One Zone-IA → Glacier → Glacier Deep Archive) let you trade off cost vs. access-frequency/durability needs.
- **Lifecycle Rules** automate moving objects between storage classes over time, and/or auto-expiring (deleting) them — based on object age.
- **Snow Family** (Snowcone → Snowball → Snowmobile) = physical devices for bulk data import/export when internet transfer isn't practical.
- **Storage Gateway** = hybrid-cloud bridge for connecting on-premises applications to S3 (and other AWS storage) without a full cloud migration.
