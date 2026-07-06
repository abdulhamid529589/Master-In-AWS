# AWS Course Notes — Elastic Load Balancing (ELB) & Auto Scaling Group (ASG)

> Format: Hands-on / practical-heavy section (AWS Management Console walkthroughs), continuing the EC2 series (builds on the earlier **AMI** section — reused here to bake a website into a Launch Template).
> Original session delivered in Hindi/Hinglish — notes below are in English for reference clarity.

---

## Table of Contents

1. [Core Concepts: Scalability, High Availability, Elasticity](#1-core-concepts-scalability-high-availability-elasticity)
2. [How Load Balancing Works — Conceptual Overview](#2-how-load-balancing-works--conceptual-overview)
3. [Hands-On: Launching Two Web Server Instances (with User Data)](#3-hands-on-launching-two-web-server-instances-with-user-data)
4. [Hands-On: Creating an Application Load Balancer (ALB)](#4-hands-on-creating-an-application-load-balancer-alb)
5. [Troubleshooting: "Temporarily Unavailable" via Resource Map](#5-troubleshooting-temporarily-unavailable-via-resource-map)
6. [Verifying Load Distribution](#6-verifying-load-distribution)
7. [Verifying Fault Tolerance (Health Checks in Action)](#7-verifying-fault-tolerance-health-checks-in-action)
8. [ELB — Summary & Key Points](#8-elb--summary--key-points)
9. [Types of Load Balancers](#9-types-of-load-balancers)
10. [Auto Scaling Group (ASG) — Concept](#10-auto-scaling-group-asg--concept)
11. [ASG Core Functions](#11-asg-core-functions)
12. [ASG vs. Load Balancer — Key Distinction](#12-asg-vs-load-balancer--key-distinction)
13. [Hands-On: Creating an Auto Scaling Group](#13-hands-on-creating-an-auto-scaling-group)
14. [Verifying ASG Behavior](#14-verifying-asg-behavior)
15. [Clean-Up](#15-clean-up)

---

## 1. Core Concepts: Scalability, High Availability, Elasticity

### Scalability

**Use case:** A website deployed on a single EC2 instance suddenly receives a **huge spike in traffic/load**. AWS provides a facility to **scale** your resources/website to handle this heavy traffic.

Two types of scaling:

| Type                   | Also Called     | What It Does                                                          | Example                                                  |
| ---------------------- | --------------- | --------------------------------------------------------------------- | -------------------------------------------------------- |
| **Vertical Scaling**   | **Scaling Up**  | Increase the **compute power** of an existing resource (more CPU/RAM) | Changing an instance from `t2.micro` → `m5.large`        |
| **Horizontal Scaling** | **Scaling Out** | **Add more instances** to share the load, working as a team           | 1 instance → 4 instances, all handling requests together |

### High Availability (HA)

> **Definition:** _"Keeping your service up and running with minimal downtime, so it's always accessible to the user."_

**Use case:** If an AWS data center hosting your instance experiences a fault, your website could go down. **Solution:** Run resources across **multiple Availability Zones** — if one zone has a problem, another zone keeps your service running. This setup is called an **HA setup**.

### Elasticity

> **Definition:** _"Ability to automatically adjust resources"_ — i.e., when high traffic arrives, resources automatically **increase**; when traffic is normal, resources automatically **decrease**.

- The AWS mechanism for achieving elasticity is the **Auto Scaling Group (ASG)** (covered in §10 onward).

> **This whole section covers all of these concepts using ELB (Elastic Load Balancing) and ASG (Auto Scaling Group).**

---

## 2. How Load Balancing Works — Conceptual Overview

- Suppose you have **multiple EC2 instances**, each running the **same website** (replicated using an **AMI** — see the prior AMI section).
- **Question:** With multiple identical servers, which request should go to which server? **A Load Balancer decides this.**
- **What is a Load Balancer, conceptually?** It's essentially an **additional server** sitting in front of your instances, whose job is to:
  1. **Accept** incoming user requests.
  2. **Distribute** those requests across the different backend instances.
- Example: 3 users send requests → the load balancer routes **one request to each of 3 different instances** → no single instance is overloaded.

**Combining with Availability Zones:** Instead of putting all your instances in the same AZ, you can spread them across **different AZs** (e.g., Mumbai region → AZ A, B, C). This gives **two benefits simultaneously**:

1. **Load distribution** (via the load balancer).
2. **High Availability** — if one instance/AZ fails, the load balancer keeps routing traffic to the remaining healthy instances, so the website stays up and running.

---

## 3. Hands-On: Launching Two Web Server Instances (with User Data)

**Goal:** Set up **at least 2 EC2 instances** (minimum required to meaningfully demonstrate load distribution), each running a simple website via a web server.

**Steps:**

1. **EC2 Dashboard → Launch Instances**.
2. Name: **`My Web Server`**.
3. AMI: **Amazon Linux 2, Free Tier**.
4. Key pair: reused an existing key pair (optional — can also proceed without one, since browser-based EC2 Instance Connect will be used).
5. **Network Settings:** enable **HTTP** (since this is a website).
6. **Storage:** default 8 GB.
7. **Number of Instances:** set to **2** (creates both instances in a single launch operation).
8. **Advanced Details → User Data** — added a startup script to automate setup:
   - Updates the system.
   - Installs and enables the **HTTPD** web server.
   - Creates a simple web page.
   - ⚠️ **Key detail:** the script includes **`$HOSTNAME`**, so that each instance's web page displays its **own unique hostname** — this lets you visually verify **which server** actually served a given request later on.
9. Click **Launch Instance** → both instances are created and boot with the web server pre-installed via the script.
10. **Verify:** EC2 Dashboard → refresh → confirms multiple **"My Web Server"** instances running.
11. Checked **Availability Zones** of both instances — by default both landed in the **same AZ** (since AZ wasn't explicitly customized); the instructor notes you _can_ customize this (e.g., manually spreading instances across AZ "1" and AZ "2") for better distribution understanding.
12. **Manual testing:** Copied each instance's **Public IP** individually, opened each in a browser tab → confirmed **both websites are independently accessible**, each displaying "Welcome to Apache Web Server" tagged with its own distinguishing hostname info.

---

## 4. Hands-On: Creating an Application Load Balancer (ALB)

**Navigation:** EC2 Dashboard → left sidebar (bottom section) → **Load Balancing → Load Balancers → Create Load Balancer**.

**Load Balancer type selection:** Console shows options including a legacy **Classic Load Balancer** (previous generation) plus three modern types (see §9 for full comparison) — this walkthrough uses the **Application Load Balancer (ALB)**.

### Step-by-step configuration:

1. **Name:** `my-web-server-lb` (naming convention: `<app-name>` + `lb`, since this is the load balancer _for_ "My Web Server").
2. **Scheme:** **Internet-facing** (since it needs to be accessible from the internet).
3. **IP address type:** left as default/fine.
4. **Network Mapping:** Select which Availability Zones to cover.
   - ⚠️ Even though the demo instances currently sit in one AZ (e.g., "B"), the instructor selects **all three AZs (A, B, C)** here, so the setup is ready to cover instances in any zone going forward.
5. **Security Group — critical step:**
   - **Key insight:** Previously, users accessed the EC2 instance's website **directly**, and HTTP was already enabled on _that_ instance's security group. But now, with a load balancer in front, **user requests hit the load balancer first** — meaning **the load balancer itself** needs its own security group with **HTTP (port 80)** enabled.
   - Created a **new security group**:
     - **Inbound rule:** Add Rule → Type: **HTTP**, Port: **80**, Source: **Anywhere** (since the LB needs to be publicly reachable).
     - **Outbound rule:** left as default/fine.
     - **Name:** e.g., `my-web-server-lb-sg` ("security group for the LB of My Web Server").
   - Clicked **Create Security Group**, then selected it for the load balancer.
6. **Listeners and Routing:**
   - The load balancer will **listen on HTTP port 80**.
   - Now it needs to know: _once a request arrives, where should it be forwarded?_ → This requires a **Target Group**.
   - Clicked **Create Target Group**:
     - **Target type:** **Instances** (since we're targeting EC2 instances directly).
     - **Target group name:** e.g., `my-web-server-tg` ("LB's Target Group") — could also be named `lb-tg` generically.
     - **Protocol/Port:** HTTP / port 80 (matches how the EC2 instances themselves are listening).
     - **IP address type:** IPv4.
     - **Health check:** HTTP (default).
     - **Register targets step:** From the ~3 available instances, selected the **two "My Web Server" instances** to include as the load distribution targets.
     - Finished creating the Target Group.
   - Back in the LB wizard, refreshed and selected the newly created target group.
7. Clicked **Create Load Balancer**.
8. **Verify:** Status showed **green**; after a short wait and refresh, status changed to **Active** — meaning the load balancer is ready to use.

### Testing the Load Balancer

- Copied the load balancer's **DNS name** → pasted into browser.
- **Result (initially):** _"Temporarily Unavailable"_ error — see troubleshooting in §5.

---

## 5. Troubleshooting: "Temporarily Unavailable" via Resource Map

**Diagnosis path:** Load Balancer → **Listeners and Rules** tab → **Resource Map** (visualizes the overall traffic flow).

- Resource Map showed: HTTP:80 (listener) → routed to → Target Group → but the **Target Group showed 0 registered targets**, despite having selected 2 instances during creation.

**Fix:** Went directly into the **Target Group** itself → **Register Targets**:

1. Selected the **"My Web Server"** instances again explicitly.
2. Console asks for the **port** to use for the selected instances → confirmed **port 80**, included it, and clicked **"Register pending targets."**
3. **Verified:** Now showed **2 targets** registered successfully.

**Re-checked the Load Balancer's Resource Map:**

- Now showed **2 instances** listening on port 80, feeding into the flow correctly, and both instances marked **"Healthy."**

**Result:** Refreshed the browser tab with the LB's DNS name → website now **loads successfully**.

---

## 6. Verifying Load Distribution

**Test method:** Repeatedly **refresh** the browser tab pointed at the load balancer's DNS name, and observe the **hostname portion** displayed on the page (recall: baked in via `$HOSTNAME` in the user-data script).

**Observed result:** Each refresh alternated between different hostname values (example values seen: `...4143`, then `...33.5`, etc.) — **proving requests are being distributed** across the two backend instances rather than always hitting the same one.

---

## 7. Verifying Fault Tolerance (Health Checks in Action)

**Test:** Manually **stop** one of the two backend instances ("My Web Server 2") via **Instance State → Stop Instance**.

**Observation sequence:**

1. Immediately after stopping, repeatedly refreshing the LB's DNS URL → **only** the surviving instance's hostname (`...4143`) appeared consistently — the stopped instance was no longer receiving traffic.
2. Checked the Load Balancer's **Target Group** → status updated to show the stopped instance as **"Unhealthy" — "Health checks request timeout"** (i.e., the LB detected the instance stopped responding and marked it unhealthy).
3. **Restarted** the stopped instance (**Instance State → Start Instance**) → waited for it to reach **Running** state.
4. Rechecked the Load Balancer's **Resource Map** → the previously-unhealthy instance **automatically returned to "Healthy"** status once it came back online — **no manual reconfiguration needed**.
5. Re-tested by refreshing the LB URL repeatedly → traffic once again alternated between **both** instances' hostnames, confirming full recovery.

> ⚠️ **Timing note:** It takes some time for a restarted instance to fully boot and for the health check to re-validate it — the instructor paused/edited the recording to skip this wait time.

**What this demonstrates:**

- **Load distribution** — confirmed via alternating hostnames.
- **Fault tolerance** — when one instance goes down, the other keeps serving; when it recovers, the LB automatically re-includes it.

---

## 8. ELB — Summary & Key Points

| Property                           | Description                                                                                                                                          |
| ---------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Distributes traffic**            | Spreads incoming traffic across multiple instances so no single instance gets overloaded                                                             |
| **Improves availability**          | If one instance fails/stops, others continue serving the website (demonstrated in §7)                                                                |
| **Scales resources**               | Helps manage high demand by adding more servers during peak time — you can add additional instances into the same load balancer setup as needed      |
| **Single point of access exposed** | Previously, the raw EC2 instance was directly exposed to users; now, **only the Load Balancer** is exposed to the internet — instances sit behind it |
| **High availability across AZs**   | In this demo, instances happened to sit in the same AZ, but you can deploy across **different AZs** for even greater HA/fault tolerance              |

---

## 9. Types of Load Balancers

AWS offers 3 modern load balancer types (plus a legacy **Classic Load Balancer** from a previous generation, not detailed further here):

| Type                          | Abbreviation | OSI Layer                       | Best For                                                                                                                                                                                                                                                    |
| ----------------------------- | ------------ | ------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Application Load Balancer** | **ALB**      | **Layer 7** (Application layer) | **HTTP/HTTPS**-based websites and applications — _(used in this walkthrough)_                                                                                                                                                                               |
| **Network Load Balancer**     | **NLB**      | **Layer 4** (Transport layer)   | **TCP, UDP, TLS**-based applications; designed for **high performance and low latency** — ideal for **gaming** and **financial applications** where real-time responsiveness is critical                                                                    |
| **Gateway Load Balancer**     | **GWLB**     | —                               | Deploying & managing **third-party virtual appliances** — e.g., inserting a third-party **firewall** or **monitoring solution** in the traffic path between a client and server (both cloud-based), to inspect/monitor/filter the conversation between them |

### Steps Required to Build a Load Balancer Setup (recap, useful for interviews/exams)

1. Have your **EC2 instance(s)** ready.
2. Create a **Target Group**.
3. Create/attach a **Security Group** (with the appropriate port open, e.g., HTTP 80).
4. Create the **Load Balancer** itself, tying the above together.

---

## 10. Auto Scaling Group (ASG) — Concept

**Motivation:** In the load balancer demo above, scaling (adding more instances) was done **manually**. But manually monitoring traffic and reacting in real time isn't practical or scalable as a long-term strategy.

**Solution: ASG (Auto Scaling Group)**

> **Definition:** _"A service that automatically adds and removes EC2 instances based on demand, to ensure your application is always available."_

- Automatically **scales up** (adds instances) when more capacity is needed.
- Automatically **scales down** (removes instances) when load is normal/low — **saving cost**, since you're not paying for idle unnecessary instances (e.g., automatically reducing from 10 instances down to 4 when only 4 are actually needed).

---

## 11. ASG Core Functions

| Function                     | Description                                                                                                                                                                                                                                                                                                                                                            |
| ---------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Automatic Scaling**        | Scales the number of EC2 instances up and down automatically based on demand                                                                                                                                                                                                                                                                                           |
| **Maintain Instance Health** | **Automatically replaces unhealthy instances** to ensure reliability — e.g., if you require a **minimum of 2** instances and one develops a problem, ASG automatically launches a replacement so the minimum is always maintained (unlike a plain load balancer setup, where a failed instance simply isn't replaced — remaining instances just absorb the extra load) |
| **Scaling Policies**         | Define rules for scaling based on metrics — e.g., **CPU usage** or **request count**; you decide which metric(s) should drive scale up/down decisions                                                                                                                                                                                                                  |
| **Ensure Availability**      | Always keeps a **defined number of instances** running to meet application needs (the earlier "minimum" concept)                                                                                                                                                                                                                                                       |
| **Scheduled Scaling**        | Pre-configure scaling activities for **specific times** — e.g., if you know your website gets heavier traffic between 6 PM–12 AM, you can schedule instances/resources to increase automatically starting at 6 PM                                                                                                                                                      |
| **Distributed Deployment**   | Deploy across **multiple Availability Zones** for high availability                                                                                                                                                                                                                                                                                                    |
| **Integrates with ELB**      | Attach ASG-managed instances to an existing Load Balancer, so traffic is automatically balanced across all managed instances                                                                                                                                                                                                                                           |
| **Optimize Cost**            | Automatically scales down during low demand periods to save on infrastructure cost                                                                                                                                                                                                                                                                                     |

### Visual Model of Desired/Min/Max Capacity

When creating an ASG, you configure three capacity settings:
| Setting | Meaning |
|---|---|
| **Minimum size** | The absolute floor — this many instances must **always** be running, no matter what |
| **Desired capacity** | The "normal state" target — how many instances should run under typical/normal conditions |
| **Maximum size** | The ceiling — how far ASG is allowed to scale up if load increases |

---

## 12. ASG vs. Load Balancer — Key Distinction

> ⚠️ **Common point of confusion, clarified explicitly by the instructor:**

- **ASG's job:** manage the **number of instances** — i.e., decide when to add/remove instances based on demand (scaling logic only).
- **ASG does NOT handle load balancing/routing itself.** Distributing traffic across those instances is still the **Load Balancer's** job.
- **Conclusion:** You still need to use **ELB together with ASG** — ASG manages _how many_ instances exist; ELB manages _how traffic is spread_ across them. This walkthrough reuses the **same load balancer** created earlier in §4.

---

## 13. Hands-On: Creating an Auto Scaling Group

### Prerequisite: You need both an AMI and a Launch Template

> **Key insight:** ASG doesn't just need to "create an instance" — that instance also needs your **website already running on it**. This requires:
>
> 1. An **AMI** capturing your fully-configured web server (see the earlier **AMI** section of the course — strongly referenced here as a prerequisite topic).
> 2. A **Launch Template** built from that AMI.

**Step A — Create the AMI (recap, reusing skills from the AMI section):**

1. Go to **Instances** → select **"My Web Server 1"** (the source instance with the website already running).
2. **Actions → Image and Templates → Create Image**.
3. Name: `my-web-server-image`.
4. (Other options left optional/default.)
5. Verify: **Images → AMIs** → `my-web-server-image` appears.

**Step B — Create the Auto Scaling Group:**

1. EC2 Dashboard → left sidebar (last option) → **Auto Scaling → Auto Scaling Groups**.
2. _(Description shown: "It helps to maintain the availability of the application.")_
3. **Create Auto Scaling Group**.
4. **Name:** `my-web-server-asg`.
5. **Launch Template:** Since none exists yet, clicked **"Create a launch template"** inline:
   - **Template name:** `my-web-server-launch-template`.
   - **Description:** provided.
   - **AMI:** selected `my-web-server-image` (the one just created, owned by me).
   - **Instance type:** Free-tier-eligible.
   - **Network Settings — Security Group:** ⚠️ Since this new instance also needs HTTP enabled, either **create a new subnet/security group**, or (simpler, as done here) **reuse the existing Load Balancer's security group** (`my-web-server-lb-sg`, which already has HTTP enabled) — reusing it here for the new EC2 instances' own security.
   - Left other fields default → **Version 1**.
   - Created the launch template, then selected it back in the ASG wizard.
6. **Next → Instance type overrides / details:** confirmed `t3.micro`.
7. **Network:** VPC defaulted to the current region's default; then chose **which Availability Zones to cover** — selected **all of A, B, C**, so instances can be created across all zones.
8. **Next → Load Balancing:** _"Does your application need load balancing?"_ → **Yes** → **Attach to an existing load balancer** → selected the existing Target Group (`my-web-server-lb-tg`, HTTP).
9. **VPC Lattice integration:** skipped.
10. **Health Checks:** Recommended to use the **same health check as the Elastic Load Balancer** (since ELB was already performing health checks) — reused it. **Health check grace period:** e.g., 300 seconds (adjustable — controls how long ASG waits before evaluating a new instance's health).
11. **Next → Configure Group Sizing / Scaling:**
    - **Desired capacity:** **2**.
    - **Minimum desired capacity:** **1**.
    - **Maximum desired capacity:** **3**.
    - **Target tracking scaling policy (optional, added here):** e.g., **Average CPU Utilization: 50%** — meaning ASG will scale based on CPU usage crossing this threshold. Alternative metrics available include **ALB Request Count** (e.g., target value = 50 requests) — you can choose to scale based on **CPU utilization** and/or **incoming request count**.
    - _(For this walkthrough, no scaling policy was actively enforced — "No scaling policies" chosen to keep things simple.)_
12. **Next → skip notifications** (optional, though generally good practice to configure in real projects).
13. **Review** → confirmed all settings (health check config, etc.) → **Create Auto Scaling Group**.
14. Status showed **"Updating capacity"** → after a refresh, status became **"Ready to use."**

---

## 14. Verifying ASG Behavior

### Interesting Discovery: 4 Instances, Not 2

- After creating the ASG (which was configured with **Desired = 2**), checking the **Load Balancer's Resource Map** showed **4 target instances**, not 2.
- **Explanation:** ASG does **not** take over/manage instances that already existed **before** it was created. The **2 pre-existing** "My Web Server" instances (created manually in §3) were **left alone**; ASG launched its **own 2 new instances from scratch** (to satisfy its Desired Capacity = 2), independent of the pre-existing ones.
- Confirmed via **Auto Scaling Group → Instance Management** tab: exactly **2 instances** are shown as managed by the ASG, both `t3.micro`, in a **Healthy** state, spread across **different AZs** (e.g., one in AZ "A", one in AZ "B") — demonstrating both **scaling management** and **high availability**.

### Test 1 — Stopping the Manually-Created Instances Doesn't Affect ASG

1. Went to **Instances** → stopped the **original two manually-created** "My Web Server" instances (the ones from §3, _not_ managed by ASG).
2. Reloaded the Load Balancer's DNS URL → website **still works** — because the **ASG-managed instances** are still healthy and serving traffic (proving these are independent pools).

### Test 2 — ASG Auto-Replaces a Terminated Instance

1. Selected **one of the ASG-managed instances** → **Instance State → Terminate Instance**.
2. Immediately after, only **1** ASG-managed instance remained running.
3. Went to **Auto Scaling Group → Instance Management** → observed that ASG had **automatically launched a replacement instance** to restore the Desired Capacity of 2.
4. **Verification via logs:** ASG → **Activity** tab → showed log entries such as:
   - _"Connection draining in progress"_ (indicating the terminated instance was being gracefully drained/removed).
   - A subsequent entry showing a **new instance launched**, with timestamps — confirming ASG detected the instance count drop and **automatically launched a replacement**.
5. Re-checked the **Load Balancer's Resource Map** → again showed **2 healthy target groups/instances** under ASG management — confirming self-healing worked, and the website remained fully accessible throughout.

**Key conclusion demonstrated:** ASG maintains your **defined minimum/desired instance count** automatically — whether an instance is stopped, terminated, or otherwise fails, ASG detects the gap and launches replacements to restore the desired state, all while the Load Balancer keeps the website continuously accessible.

---

## 15. Clean-Up

⚠️ **Important reminder:** All resources created during this hands-on practice can accumulate **billing charges** if left running — always clean up after learning/practicing.

**Recommended clean-up order:**

1. **Do NOT start by deleting instances directly** — since ASG is actively managing some of them, it will simply **relaunch replacements**, undoing your cleanup attempt.
2. **Delete the Auto Scaling Group first:**
   - Go to **Auto Scaling Groups** → select it → **Actions → Delete** → confirm.
3. **Delete the Load Balancer:**
   - Go to **Load Balancers** → select it → **Actions → Delete** → confirm.
4. **Then clean up remaining EC2 Instances:**
   - Terminate/delete any leftover instances (both the originally manually-created ones and any ASG-created ones now safe to remove, since ASG itself has been deleted and won't relaunch them).
5. _(Implicitly, the AMI and Launch Template created during this exercise could also be cleaned up if no longer needed, though not explicitly re-confirmed in this closing step.)_

> **General practice recommended by the instructor:** At the end of every hands-on practice section, make it a habit to clean up **ASG → Load Balancer → Instances** (in that order) to avoid unnecessary ongoing costs.
