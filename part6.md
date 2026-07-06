# AWS Course Notes — Part 6: EC2 EBS (Elastic Block Store)

> Format: Hands-on / practical-heavy section (AWS Management Console walkthroughs), following on directly from the previous EC2 Instances section.
> Original session delivered in Hindi/Hinglish — notes below are in English for reference clarity.

---

## Table of Contents

1. [What Is EBS?](#1-what-is-ebs)
2. [Key Characteristics of EBS](#2-key-characteristics-of-ebs)
3. [EBS Volume Types](#3-ebs-volume-types)
4. [Encryption & Snapshots — Quick Preview](#4-encryption--snapshots--quick-preview)
5. [Hands-On: Creating an Instance & Inspecting Its Default EBS Volume](#5-hands-on-creating-an-instance--inspecting-its-default-ebs-volume)
6. ["Delete on Termination" Setting](#6-delete-on-termination-setting)
7. [Hands-On: Creating & Attaching an Additional EBS Volume](#7-hands-on-creating--attaching-an-additional-ebs-volume)
8. [Resizing (Modifying) an EBS Volume](#8-resizing-modifying-an-ebs-volume)
9. [Detaching & Deleting a Volume](#9-detaching--deleting-a-volume)
10. [EBS Snapshots](#10-ebs-snapshots)
11. [Hands-On: Creating a Snapshot & Restoring It in a Different Availability Zone](#11-hands-on-creating-a-snapshot--restoring-it-in-a-different-availability-zone)
12. [Hands-On: Mounting a Restored Volume on a New Instance](#12-hands-on-mounting-a-restored-volume-on-a-new-instance)
13. [Copying a Snapshot Across Regions](#13-copying-a-snapshot-across-regions)
14. [EBS Encryption — How It Works](#14-ebs-encryption--how-it-works)
15. [EBS Lifecycle Manager (DLM)](#15-ebs-lifecycle-manager-dlm)
16. [Quick Command Reference (Linux side, used for mounting)](#16-quick-command-reference-linux-side-used-for-mounting)

---

## 1. What Is EBS?

**EBS (Elastic Block Store)** = a **cloud-based storage service** that works together with EC2 instances.

**Analogy:** EBS works like a **virtual hard drive** — comparable to a portable hard drive or a pen drive in real life. Just as you can save work on a laptop, detach the portable drive, and continue working on a different laptop, EBS lets your **data persist independently of the EC2 instance's lifecycle**.

**Core behavior:**

- When you launch an EC2 instance, you configure storage for it (e.g., 8 GB General Purpose) — this storage is provisioned **in the form of an EBS volume**.
- If the EC2 instance (`e1`) is **terminated/destroyed**, the data stored on its attached EBS volume **still persists** in EBS.
- You can then **launch a new EC2 instance** and reattach/use that same EBS volume to resume access to the data.
- Just as a laptop can have multiple external hard drives attached, **one EC2 instance can have multiple EBS volumes attached** simultaneously.

**Example use case:** Hosting a database (MySQL, PostgreSQL, etc.) that requires **reliable, high-performance storage** — EBS is a good choice, and it also provides **data safety**: even if the EC2 instance crashes/terminates, the data on EBS remains intact. EBS also supports **backups** (via snapshots) and **data redundancy**.

---

## 2. Key Characteristics of EBS

### 2.1 Region & Availability Zone (AZ) Specific

- An EBS volume is **tied to a specific Region AND Availability Zone**.
- Example: If your EBS volume is created in **AZ "A"** of the Mumbai region, and you later launch an EC2 instance in **AZ "B"**, that instance **cannot use** the EBS volume created in AZ "A".
- ⚠️ **Rule to remember:** An EC2 instance and the EBS volume it uses **must be in the same Availability Zone**.

### 2.2 Built-in Redundancy (Within an AZ)

- Data on an EBS volume is **replicated within its Availability Zone** — if a single underlying storage block fails, your data remains safe due to this built-in redundancy.
- ⚠️ **However:** if the **entire AZ/zone fails**, your data **will** be lost (redundancy only protects against block-level failure, not zone-level failure). This is where **backups (snapshots)** become necessary — covered later.

### 2.3 Scalability (Resizing)

- EBS volumes are **flexible/resizable** — you can increase the size of a volume as needed (e.g., 8 GB → more).
- Two big advantages when resizing:
  1. **No data loss** occurs during resizing.
  2. **No need to restart** the EC2 instance — resizing can happen live.

### 2.4 Snapshot Support

- EBS supports taking **snapshots** for backup purposes.
- A snapshot can later be used to **create a new EBS volume** (e.g., in a different AZ or even a different Region).

### 2.5 Encryption Support

- EBS volumes can be **encrypted** for data security (covered in more detail in §14).
- In the EC2 launch wizard → **Configure Storage → Advanced** → you'll see an **"Encrypted"** option (defaults to **not encrypted**; can be toggled on).

---

## 3. EBS Volume Types

Just as physical drives historically came in HDD vs. SSD, EBS offers multiple volume **types** suited to different performance/cost needs:

| Type          | Full Meaning         | Best Suited For                                                                                                                   |
| ------------- | -------------------- | --------------------------------------------------------------------------------------------------------------------------------- |
| **gp2 / gp3** | General Purpose SSD  | Normal/general workloads (default choice seen in the console)                                                                     |
| **io1 / io2** | Provisioned IOPS SSD | **High-performance** workloads with heavy input/output (I/O) operations — e.g., large numbers of read/write operations per second |

**Rule of thumb:** Higher performance (e.g., io1/io2) → higher cost. Choose the type based on actual workload needs — gp2/gp3 is fine for normal operations; io1/io2 is ideal when I/O demand is very high.

_(In the EC2 console, this is set under Configure Storage, where the volume shows as e.g. "gp3" alongside its size.)_

---

## 4. Encryption & Snapshots — Quick Preview

- **Snapshots** = backups of an EBS volume's data. Once you have a snapshot, you can create a **new EBS volume from it** at any time.
- **Encryption** = secures your data. Covered in depth in §14.
- Both options are visible in the **EC2 launch wizard → Configure Storage → Advanced** section, alongside the "Encrypted" toggle and volume type selection.

---

## 5. Hands-On: Creating an Instance & Inspecting Its Default EBS Volume

**Steps performed in the console:**

1. Started with **zero running instances** in the current region.
2. Navigated: **EC2 Dashboard → left sidebar → Elastic Block Store → Volumes** → confirmed "You currently have no volumes in this region."
3. Launched a new EC2 instance (named **"My Web Server"**), keeping all other settings default (Storage: 8 GB, type gp3).
4. Clicked **Launch Instance** → instance created and moved into "Running" state.
5. Returned to **Volumes** (had to refresh) → a new EBS volume now appears, auto-created alongside the instance, showing:
   - Volume **ID**
   - **Type** (gp3)
   - **Size**
   - **IOPS** (input/output operations per second capacity)
   - **Throughput**
6. **Confirmed AZ-matching rule:** The example instance/region was **Stockholm**, and specifically **AZ `eu-north-1b`** — both the EC2 instance and its EBS volume were shown to be in the **same AZ (`1b`)**, proving the earlier rule that instance and volume must share the same AZ.

---

## 6. "Delete on Termination" Setting

**Where to find it:** Select the instance → **Storage** tab → EBS details → look for the **"Delete on Termination"** column/setting.

**Default behavior:** This setting is **ON (Yes)** by default.

- Meaning: **as soon as the EC2 instance is terminated/deleted, its attached EBS volume is automatically deleted too** — i.e., your data and storage disappear along with the instance.

**Demonstrated in the console:**

1. Terminated the earlier instance ("My Web Server") via **Instance State → Terminate Instance**.
2. Refreshed **Volumes** → the corresponding EBS volume had **also been deleted automatically** — confirming the default "Delete on Termination = Yes" behavior.

**How to change this behavior:**

1. When launching a **new** instance (example: named **"Test1"**), go to **Configure Storage → Advanced → expand the section**.
2. Find the **"Delete on Termination"** checkbox — it is **checked (ON)** by default.
3. **Uncheck it** if you want the EBS volume to **survive** even after the instance is terminated.
4. Launch the instance as usual.
5. **Verification:** After launch, go to the instance's **Storage** tab → the **"Delete on Termination"** column now shows **"No"** — meaning this time, if the instance is deleted, its EBS volume will **remain safe/intact**.

---

## 7. Hands-On: Creating & Attaching an Additional EBS Volume

**Goal of this practical task:** Manually create a **new, separate EBS volume** (not the one auto-created with an instance) and **attach** it to a running EC2 instance.

**Steps:**

1. **(Optional demo first)** Connected to the running instance via **EC2 Instance Connect** to open its terminal; ran `ls -l` / `df -h`-style checks to confirm the existing ~8 GB partition.
2. Navigate to **Volumes → Create Volume**.
3. Set size (example used: **5 GB**).
4. **Critical:** Set the **Availability Zone** to match the target instance's AZ (example: AZ `1b`, since the target instance "Test1" was created there).
5. Click **Create Volume** → new 5 GB volume appears in the Volumes list.
6. Select the new volume → **Actions → Attach Volume**.
7. Choose the target **instance** to attach to (must be in the same AZ — the console will only show compatible instances, e.g., "Test1").
8. Provide a **Device Name** (example used: `/dev/sdb` style naming — referred to generically as "sdb" in the walkthrough).
9. Click **Attach Volume**.
10. **Verification:** Go to the instance → **Storage** tab → now **two EBS volumes** are listed: the original ~8 GB root volume and the newly attached 5 GB volume.

> ⚠️ **Note:** Simply attaching a volume makes it visible to the OS, but to actually **use** it (read/write files), you must **mount** it — this requires a filesystem and mount point setup (Linux-side commands). This specific mounting step was **deferred** in this hands-on ("out of scope for this video" at that point), but IS demonstrated later in §12 when restoring from a snapshot.

**Key takeaway demonstrated:** Attaching additional storage to a running instance required **no restart** of the EC2 instance — proving the earlier claim about EBS's live-attach capability.

---

## 8. Resizing (Modifying) an EBS Volume

**Steps:**

1. Go to **Volumes** → select the volume to resize (example: the 5 GB volume from §7).
2. **Actions → Modify Volume**.
3. Volumes can **only be increased**, not decreased, in size.
4. Example: changed size from **5 GB → 6 GB** → clicked **Modify**.
5. Console may still show the old size (5 GB) briefly — **refresh** to see the updated size (6 GB).

**Verifying on the instance side (Linux):**

- Reconnected to the instance's terminal and re-checked disk size — **the OS-level view updated to reflect 6 GB almost immediately**, demonstrating how fast/seamless EBS resizing is.
- ⚠️ **Follow-up note from the instructor:** If you want to _use_ this newly expanded space at the filesystem level going forward (e.g., extend the partition/filesystem to actually make use of the extra GB), you may need tools like **LVM (Logical Volume Manager)** — mentioned as a topic covered in a **separate dedicated video**, not detailed further here.

---

## 9. Detaching & Deleting a Volume

**Steps:**

1. Select the volume → **Actions → Detach Volume** (only possible once it's not "in use").
2. Refresh → volume state changes to reflect it's detached/available.
3. Select the (now-detached) volume → **Actions → Delete Volume**.
4. AWS requires typing the word **"delete"** into a confirmation box before the action proceeds (since **deletion is permanent** — data cannot be recovered afterward).
5. After deletion, reconnecting to the instance and re-checking disk listings (`lsblk`-style) confirms the extra device/volume is **no longer visible**.

---

## 10. EBS Snapshots

**Purpose:** A **snapshot** is a **backup** of an EBS volume's data at a point in time.

**Primary use case:** If your EBS volume becomes **corrupted or is accidentally deleted**, you can restore/recreate a volume from your most recent snapshot.

**Secondary (very important / commonly asked in interviews & exams) use case:** **Copying data to a new Availability Zone or a new Region.**

**Conceptual flow (AZ-to-AZ example):**

> Scenario: You have an EBS volume in **Mumbai Region, AZ "A"**, and you want to launch an EC2 instance in **AZ "C"** using the **same underlying data**.
>
> 1. Take a **snapshot** of the existing EBS volume (in AZ "A") → this produces a **snapshot file**.
> 2. Use that snapshot to **create a new EBS volume**, but this time specify **AZ "C"** as the target zone.
> 3. Use this new volume (now in AZ "C") to launch/attach to your new EC2 instance.

---

## 11. Hands-On: Creating a Snapshot & Restoring It in a Different Availability Zone

**Step A — Generate some sample data to back up:**

1. Connected to the console/instance terminal.
2. `pwd` → confirmed home directory (`/home/ec2-user`), currently empty.
3. Created a test folder and file to represent "important data":
   ```bash
   mkdir my-folder
   ls
   cd my-folder
   touch my-file
   echo "Hello" > my-file
   cat my-file      # confirms "Hello" is written
   ```

**Step B — Take the snapshot:**

1. Go to **Volumes** → select the volume containing this data.
2. _(Instructor also checked the **Monitoring** tab briefly here, noting that recent read/write activity would appear there since we'd just written a file.)_
3. **Actions → Create Snapshot**.
4. Confirm **Availability Zone** (shown automatically, e.g., `1b` — AZ association is handled at this stage).
5. Add a **Description** (example: "Test Snapshot").
6. Click **Create Snapshot**.
7. Go to left sidebar → **Snapshots** → confirm the new snapshot appears, matching the description entered.
8. ⚠️ **Important check:** the snapshot's **Status** must show **"Completed"** (not "In progress") before proceeding — refresh if needed.

**Step C — Create a new volume from the snapshot, in a _different_ AZ:**

1. Select the completed snapshot → **Actions → Create Volume from Snapshot**.
2. Configure as usual (type: General Purpose, etc.) — but this time, **change the Availability Zone** to a **different** zone (example: from AZ "B" → AZ **"C"**).
3. Click **Create Volume**.
4. Go to **Volumes** → confirms a **new volume now exists in AZ "C"**, created from the original AZ "B" volume's backup/snapshot.

> **Key lesson demonstrated:** This is exactly how you move data across Availability Zones (or, as shown later in §13, across Regions) using the snapshot → new volume workflow.

---

## 12. Hands-On: Mounting a Restored Volume on a New Instance

**Goal:** Launch a new EC2 instance in the target AZ ("C"), attach the restored volume to it, and actually **access the old data** from inside the new instance.

**Steps:**

1. Go to **Instances → Launch Instance**, name it (example: **"EC2 Backup"**).
2. ⚠️ **Critical:** Under **Networking**, edit the **Subnet** setting to explicitly select **AZ "C"** (since instances are launched into subnets, and subnets map to specific AZs) — this ensures the new instance lands in the same AZ as the restored volume.
3. Keep other settings default (8 GB root storage, etc.) → **Launch Instance**.
4. Wait for the instance to reach **Running** state (verify via refresh).
5. **Connect** to the new instance (EC2 Instance Connect) → confirmed a **different hostname** than the original instance (example: new instance's internal hostname ends in `...252`, vs. the original instance's `...146` — a simple way to visually confirm you're on a _different_ machine).
6. Ran `ls` → confirmed the new instance starts **empty** (no pre-existing folders/files) — proving this is a fresh instance, not yet connected to the old data.

**Now attach the restored volume:**

1. Go to **Volumes** → select the volume created from the snapshot (confirm: status "available" = not yet in use; located in AZ "C").
2. **Actions → Attach Volume** → choose the instance (only instances in the matching AZ will be selectable — e.g., "EC2 Backup").
3. Set a **Device Name** (example used again: `sdb`-style naming, referred to as `/dev/sdb` conceptually — actual device name shown to the OS may differ, e.g., `nvme1n1`, depending on instance type).
4. Click **Attach Volume**.
5. On the instance terminal, run `lsblk` (referred to in the transcript as checking partitions) → confirms a **new disk device now appears** (e.g., `nvme1n1` alongside the original `nvme0n1`), sized 8 GB — this device holds the **old data**, just not yet accessible without mounting.

**Mounting the restored volume (Linux commands):**

```bash
# 1. Check filesystem type on the new device/partition
sudo file -s /dev/nvme1n1p1
# → confirms filesystem type, e.g., "XFS" — meaning a filesystem is already present (from the original volume)

# 2. Create a mount point directory
sudo mkdir /mnt
sudo mkdir /mnt/my-backup

# 3. Attempt to mount (first attempt — using a plain mount)
sudo mount /dev/nvme1n1p1 /mnt/my-backup
# → may throw an error like: wrong fs type / bad superblock

# 4. Retry using the noUUID option (avoids UUID clashes between volumes,
#    since the restored volume may share a UUID with another already-mounted volume)
sudo mount -o nouuid /dev/nvme1n1p1 /mnt/my-backup
# → succeeds this time

# 5. Verify the mount
df -h
# → shows /mnt/my-backup mounted, with ~6.4 GB (matching the earlier resized volume) available

# 6. Browse the restored data
cd /mnt/my-backup
ls
# → shows the original folder structure

cd home/ec2-user
ls
# → "my-folder" is present, exactly as created earlier

cd my-folder
ls
cat my-file
# → prints "Hello" — confirming the OLD DATA has been successfully recovered on the NEW instance
```

> **This completes the full backup/restore cycle:** original data → snapshot → new volume (different AZ) → new instance → attach → mount → data successfully accessed.

**Cleanup (unmounting & deleting, once the backup data is no longer needed):**

```bash
# Unmount
sudo umount /mnt/my-backup
# → may show "target is busy" if some process is still using it; retry, or force with:
sudo umount -l /mnt/my-backup

# Confirm it's unmounted
df -h
# → /mnt/my-backup no longer listed
```

Then in the console:

1. **Detach Volume** (from Volumes page) → wait for status to show "available."
2. **Delete Volume** (type "delete" to confirm) — since the data has already been copied/used elsewhere and is no longer needed.
3. Optionally, **terminate** any temporary instances created purely for this restore/test exercise (e.g., "Test1", "EC2 Backup") to avoid ongoing charges — confirmed via **Instance State → Terminate Instance**.

> 💡 **Tip called out by the instructor:** Rename your volumes with meaningful **names/tags** as you create them (e.g., distinguishing "backup" volumes from originals) to avoid confusion later — this is done via the **Name** column / **Tags** on the Volumes page.

---

## 13. Copying a Snapshot Across Regions

**Scenario:** You're operating in the **Stockholm** region but want to use the **same EBS data** in the **Mumbai** region (a different Region entirely, not just a different AZ).

**Steps:**

1. Go to **Snapshots** → select the existing snapshot → **Actions → Copy Snapshot**.
2. This opens **"Copy Snapshot from one Region to another."**
3. Set the **Destination Region** — example: selected **`ap-south-1`** (Mumbai).
4. Click **Copy Snapshot** → shows "Copying..." status.
5. **Verify:** Switch your AWS Console's active region to **Mumbai** → go to **Snapshots** → the copied snapshot now appears there.
6. **Negative-check verification:** Switching to a third, unrelated region (example: **Singapore**) → confirms **no snapshot appears there**, since the copy was only made to Mumbai — proving the copy operation is precisely targeted.
7. Once the snapshot exists in the new region, the rest of the workflow is identical to before: **create volume from snapshot → attach to an instance → mount** (see §11–12).

---

## 14. EBS Encryption — How It Works

**Purpose:** Adds an extra layer of **data security**.

**Key facts (per AWS documentation, summarized in the walkthrough):**

- Data is encrypted **at rest** — i.e., while stored on the volume.
- Data is encrypted **in transit** — i.e., while moving **between the volume and the EC2 instance**.
  - _(Reasoning given: EBS is a virtual/logical hard drive — it is not physically plugged into the EC2 instance; it's connected over the network. So this "network hop" between instance and storage is also encrypted.)_
- **Snapshots created from an encrypted volume are also encrypted.**
- **Volumes created from an encrypted snapshot are also encrypted** (encryption propagates through the backup/restore chain).
- **Encryption mechanism:** Uses **AES-256** data encryption.
- By default, AWS uses its own managed keys via **AWS KMS (Key Management Service)** for this encryption.
- For deeper details, refer to official **AWS documentation** (per-service encryption docs are available for each AWS service).

---

## 15. EBS Lifecycle Manager (DLM)

**Location:** Found within the EBS section of the EC2 console.

**Purpose (per its own description):** _"Automate the creation, retention, copying, and deletion of snapshots."_

**Why it matters (real-world use case):** For important/critical data, you may need **daily or weekly backups**. Manually creating snapshots on this schedule is tedious and error-prone — the **Lifecycle Manager automates it**.

**Pricing:** There is **no additional charge** for using this service itself — it's just a policy engine that automates snapshot actions (though the underlying snapshot storage itself does have its own normal pricing).

**Setting up a Custom Policy — walkthrough:**

1. Choose **Custom Policy** (vs. a simpler default option).
2. **Resource type:** e.g., **Volume**.
3. **Target selection via Tags:** The policy needs to know _which_ volume(s) it applies to — this is done via **tags**, not by picking a volume directly.
   - Example: went to **Volumes → select volume → Tags → Manage Tags → Add Tag**.
   - Added a tag: **Key = `env`**, **Value = `test`** (i.e., labeling this volume's environment as "test").
4. Back in the Lifecycle Manager policy wizard, specify the same tag (**`env` = `test`**) — the console **auto-recognizes** existing tag keys as you type.
5. Add a **Description** (example: "Policy for my test environment EBS").
6. Leave other settings default; policy can be **Enabled**.
7. **Configure Schedule** (e.g., "Schedule 1"):
   - **Frequency:** e.g., Daily — example configured as **"every 12 hours, starting at [a chosen time]."**
   - **Retention type:** choose between:
     - **Count-based** — keep the last _N_ snapshots.
     - **Age-based** — keep snapshots for a specific duration (days/weeks/months/years) before automatic expiration.
   - **Cross-region copy (optional):** Can enable **"Cross-Region Copy"** so snapshots are automatically copied to another region as they're created — note: this incurs **additional charges**, so choose target regions deliberately.
8. **Review Policy** step — shows a human-readable summary, e.g.: _"Schedule 1 — every 12 hours starting at [time], retention: expires 10 days after creation."_
9. Click **Create Policy** to finalize (the instructor demonstrated the flow up to this point without going further into actively running it).

### Recycle Bin for Snapshots

- AWS EBS also has a **Recycle Bin** concept: _"Protect your EBS snapshots from accidental deletion."_
- Functions similarly to a desktop Recycle Bin — if you accidentally delete a snapshot, it can be **recovered** from here (for a defined retention period).
- Comes with its own **retention rule** configuration (how long deleted snapshots/backups stay recoverable before permanent removal).
- Has its own **associated pricing** component (separate from standard snapshot storage costs).

---

## 16. Quick Command Reference (Linux side, used for mounting)

| Command                                          | Purpose                                                                                                       |
| ------------------------------------------------ | ------------------------------------------------------------------------------------------------------------- |
| `pwd`                                            | Print working directory                                                                                       |
| `ls` / `ls -l`                                   | List directory contents                                                                                       |
| `mkdir <name>`                                   | Create a directory                                                                                            |
| `touch <file>`                                   | Create an empty file                                                                                          |
| `echo "text" > file`                             | Write text into a file (overwrite)                                                                            |
| `cat <file>`                                     | Print file contents                                                                                           |
| `lsblk`                                          | List block devices/partitions attached to the instance                                                        |
| `sudo file -s /dev/<device>`                     | Check the filesystem type present on a device/partition                                                       |
| `sudo mkdir /mnt/<name>`                         | Create a mount point directory                                                                                |
| `sudo mount /dev/<device> /mnt/<name>`           | Mount a device to a directory                                                                                 |
| `sudo mount -o nouuid /dev/<device> /mnt/<name>` | Mount while ignoring UUID conflicts (needed when a restored volume shares a UUID with another mounted volume) |
| `df -h`                                          | Show mounted filesystems and their sizes/usage (human-readable)                                               |
| `sudo umount /mnt/<name>`                        | Unmount a mounted volume                                                                                      |
| `sudo umount -l /mnt/<name>`                     | Lazy-unmount (use if a normal unmount reports "target is busy")                                               |

---

## Key Takeaways — Section Summary

- EBS = persistent, network-attached **block storage** for EC2, independent of an instance's own lifecycle.
- **AZ-locked**: an EBS volume and the EC2 instance using it must be in the **same Availability Zone**.
- Redundant **within** an AZ, but **not** protected against a full AZ outage — that's what **snapshots** are for.
- **Resizing is fast, live, and non-destructive** — but only allows increasing size, and may require **LVM** to make full use of new space at the OS/filesystem level.
- **"Delete on Termination"** defaults to **ON** — disable it explicitly if you want your EBS volume to outlive the instance.
- **Snapshots** are the mechanism for backup, recovery, and **moving data across AZs or Regions** (create volume from snapshot → optionally in a different AZ/Region → attach to a new instance → mount).
- **Encryption** (AES-256, via AWS KMS by default) protects data at rest and in transit, and propagates automatically through the snapshot/volume creation chain.
- **EBS Lifecycle Manager (DLM)** automates snapshot creation/retention/cross-region-copy/deletion via tag-based policies — free to use (excluding normal storage/copy costs).
- A **Recycle Bin** feature protects against accidental snapshot deletion.
