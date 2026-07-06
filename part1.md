# AWS Course — Part 1: Cloud Computing Basics — Notes

> Compiled study notes from Part 1 of an AWS/Cloud Computing course (Hindi transcript) — covering the fundamentals of cloud computing, service models, and deployment models. Organized for quick revision.

---

## 📑 Index / Table of Contents

- [1. What Is Cloud Computing?](#1-what-is-cloud-computing)
- [2. Motivating Use Case: Raju's E-Commerce Website](#2-motivating-use-case-rajus-e-commerce-website)
- [3. Cloud Service Models (IaaS / PaaS / SaaS)](#3-cloud-service-models-iaas--paas--saas)
  - [3.1 IaaS — Infrastructure as a Service](#31-iaas--infrastructure-as-a-service)
  - [3.2 PaaS — Platform as a Service](#32-paas--platform-as-a-service)
  - [3.3 SaaS — Software as a Service](#33-saas--software-as-a-service)
- [4. Cloud Deployment Models](#4-cloud-deployment-models)
  - [4.1 Public Cloud](#41-public-cloud)
  - [4.2 Private Cloud](#42-private-cloud)
  - [4.3 Hybrid Cloud](#43-hybrid-cloud)
- [5. Commonly Offered Cloud Services](#5-commonly-offered-cloud-services)
- [6. Key Takeaways](#6-key-takeaways)

---

## 1. What Is Cloud Computing?

**One-line definition:** _On-demand delivery of IT resources over the internet with pay-as-you-go pricing._

In simple terms, cloud computing means using IT resources (servers, storage, databases, software, networking, etc.) via the internet, rather than owning and maintaining that hardware yourself. The specific resources used depend on the use case.

**Everyday example:** Using a service like **Google Photos/Drive** to store your files and photos over the internet is itself a basic form of a cloud service.

**The pricing angle:** In cloud computing, you effectively **rent** resources/storage — either through pay-as-you-go or subscription-based pricing — instead of buying and owning the underlying hardware outright.

**Cloud Service Providers (CSPs):** Companies that provide cloud computing platforms. Well-known examples include **AWS (Amazon Web Services)**, **Microsoft Azure**, and others. These providers maintain massive, fully-equipped data centers (servers, storage, networking devices — everything needed for IT computing) and use technologies like **virtualization** to serve multiple users, clients, and organizations simultaneously from the same underlying infrastructure.

> _Note: understanding virtualization in depth is covered in a separate video referenced in the original course._

---

## 2. Motivating Use Case: Raju's E-Commerce Website

To illustrate why cloud platforms are beneficial, the course uses an example: **Raju** wants to start a business and has built an e-commerce website that he needs to deploy/publish (make it "live").

**Challenges Raju faces if self-hosting on his own hardware:**

- The site needs to run **24/7** (constantly active).
- It needs to be **secure** over the network — since it's an e-commerce site, it will handle credit card details and user information.
- It needs to be **fast**, so users don't get frustrated.
- Data/information needs to be **backed up** in case of system failure.
- If traffic suddenly spikes (many users arriving at once), he'll need to hire/provision **additional resources** to handle the load.
- As the company **grows** over time, managing resources plus hardware becomes increasingly complicated.
- The **initial investment** required for all this hardware is often not feasible for an individual user or a small-scale organization.

**The better alternative: renting.** Analogy used in the course — if you need to go from point A to point B, you can either **buy a car outright** (showroom purchase) or simply **book a cab/rental** for that specific trip. Similarly, by using a cloud service provider's platform and resources (AWS, Azure, etc.), you can run and continue your business without owning the underlying infrastructure.

**Best part about this model:**

- All the challenges mentioned above (uptime, load balancing, backups, and so on) become the **cloud provider's responsibility** — you don't need to worry about or manage them yourself.
- You only **pay for what you actually use** — no need to pay extra for unused capacity.
- **Scaling is fast and flexible** — as your company grows and you need to add resources, this can typically be done **within minutes** on these platforms.
- Everything can be managed through a **simple browser-based dashboard**, making the whole process very easy.

---

## 3. Cloud Service Models (IaaS / PaaS / SaaS)

Cloud services are categorized based on **how much is provided for you** versus **how much you're responsible for managing** yourself. The course uses an **ice cream parlor** analogy throughout to make the differences intuitive.

### 3.1 IaaS — Infrastructure as a Service

**Concept:** You get a "blank computer" — essentially bare infrastructure. You choose and install the OS yourself, then choose and install the application, and you're responsible for how it's all used and configured. This is the **most basic/foundational level** of cloud service — maximum flexibility, but maximum responsibility.

**Ice cream parlor analogy:** You rent an **empty shop** in a mall. There's nothing in it — you have to do everything from scratch: paint the walls, build the furniture, bring in the ice cream machine, etc. This gives you full creative/design flexibility (you can design it exactly how you want), but it also means a lot more work falls on you.

### 3.2 PaaS — Platform as a Service

**Concept:** As the name suggests, a ready **platform/environment** is provided for you. If you want to deploy a piece of software, the full platform environment needed to run it is already set up — so you only need to **focus on your application** itself.

**Ice cream parlor analogy:** You get a store that already comes with the ice cream display tray, the ice cream machine, the furniture, and the refrigerator — everything is already there. All you need to bring is your **product** (your ice cream and your "secret ingredient" cream) and you can start selling from the very next day. This gives you an additional layer of convenience/facility compared to IaaS.

### 3.3 SaaS — Software as a Service

**Concept:** Also referred to as **SaaS-based applications**. These are software products that you can access and use directly **over the internet** — meaning you don't need to download or install anything. (The course references a familiar example of software people used to install locally that has since moved to a browser/internet-accessible model.)

**Ice cream parlor analogy:** A **vending machine**. Your only requirement was "I need to sell ice cream" — with a SaaS-based approach, you get a complete, ready-to-go ice cream vending machine. Anyone who wants ice cream simply puts in money and takes their ice cream — there's essentially **zero hassle** for you at all. This represents the highest level of convenience among the three models.

---

## 4. Cloud Deployment Models

This describes **how** an organization or user actually consumes/accesses cloud platform services.

### 4.1 Public Cloud

**Definition:** A **shared cloud environment** where multiple users can access services over the internet — e.g., AWS, Azure.

**Why "public":** As noted earlier, cloud providers operate very large, shared data centers, and that same infrastructure is accessed/shared by multiple users.

**Analogy:** Public transportation (e.g., a bus). You don't get the entire bus to yourself — but as long as you've bought a ticket, you're guaranteed a seat. You get "a seat," not "the whole vehicle."

- **Downside:** Less privacy.
- **Benefit:** Cheaper — it saves you money.

### 4.2 Private Cloud

**Definition:** A **dedicated cloud environment for a single organization**, offering more control and privacy. Organizations that can afford a bit more, and for whom security/privacy matters more, tend to choose this model.

**Analogy:** A **rental car service** (e.g., a car booked for a day, a couple of days, or a week). You pay only for that period, but the car is fully yours to use during that time — you drive it, take your family wherever you want.

- **Benefit:** You get privacy — it feels like your own vehicle, and your family also gets a sense of privacy, letting you enjoy more freely.
- **Downside:** More expensive — but you get more privacy and a greater sense of security in return.

### 4.3 Hybrid Cloud

**Definition:** A **mix of private and public cloud**, depending on the specific usage/needs. For example, if you have an important application, you might use some services from the public cloud while keeping the **core/most critical part** of your software or application on a private cloud.

**Analogy:** Traveling from point A to point C — you might travel part of the way by **public transport** and the remaining part by a **private car**. This combination is a good example of a hybrid cloud approach.

---

## 5. Commonly Offered Cloud Services

A common misconception is that cloud platforms only provide **computing power** (i.e., virtual machines, functioning "as a computer"). In reality, cloud computing offers a much broader range of services, including:

- **Storage devices** — for maintaining databases, keeping files safely stored, etc.
- **Networking services**
- **Container services**
- **Serverless computing**
- **Machine learning**
- **User management**
- **Monitoring and logging**
- ...and many more.

---

## 6. Key Takeaways

- Cloud computing = on-demand access to IT resources over the internet, with pay-as-you-go/subscription pricing — no need to own the underlying hardware.
- Major providers (AWS, Azure, etc.) run massive data centers and use virtualization to serve many customers from shared infrastructure.
- The "buy vs. rent" analogy (buying a car vs. booking a cab) captures the core value proposition — cloud lets you avoid huge upfront investment and ongoing infrastructure headaches (uptime, security, backups, scaling), which become the provider's responsibility instead of yours.
- **Service models** (how much is managed for you):
  - **IaaS** = bare infrastructure, you manage everything above it (empty shop).
  - **PaaS** = ready platform/environment, you focus only on your application (fully-equipped shop, just bring your product).
  - **SaaS** = fully ready-to-use software accessed over the internet (vending machine — zero hassle).
- **Deployment models** (how the infrastructure is shared/dedicated):
  - **Public cloud** = shared infrastructure, cheaper, less privacy (like public transport).
  - **Private cloud** = dedicated infrastructure for one organization, more control/privacy, costs more (like a rental car).
  - **Hybrid cloud** = a mix of both, chosen based on specific needs per component/application.
- Beyond raw compute, cloud providers offer a very wide service catalog: storage, networking, containers, serverless, ML, user management, monitoring/logging, and more.

---

_End of notes._
