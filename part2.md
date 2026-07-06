# AWS Course — Part 2: Introduction & Overview — Notes

> Compiled study notes from Part 2 of an AWS course (Hindi transcript) — covering what AWS is, its history, popular services, global infrastructure, market positioning, pricing/free tier, and career scope. Organized for quick revision.

---

## 📑 Index / Table of Contents

- [1. What Is AWS?](#1-what-is-aws)
- [2. Brief History](#2-brief-history)
- [3. Real-World Use Cases](#3-real-world-use-cases)
- [4. Why AWS Is Special — Four Key Pillars](#4-why-aws-is-special--four-key-pillars)
- [5. AWS in the Current Market](#5-aws-in-the-current-market)
- [6. Popular AWS Services](#6-popular-aws-services)
- [7. Exploring the AWS Console](#7-exploring-the-aws-console)
  - [7.1 Sign-Up & Regions](#71-sign-up--regions)
  - [7.2 Dashboard Overview](#72-dashboard-overview)
  - [7.3 Browsing Services by Category](#73-browsing-services-by-category)
- [8. AWS Global Infrastructure](#8-aws-global-infrastructure)
  - [8.1 Regions & Availability Zones](#81-regions--availability-zones)
  - [8.2 Local Zones](#82-local-zones)
- [9. Pricing & Free Tier](#9-pricing--free-tier)
  - [9.1 Pricing Calculator](#91-pricing-calculator)
  - [9.2 Free Tier](#92-free-tier)
- [10. Career Scope After Learning AWS](#10-career-scope-after-learning-aws)
- [11. Key Takeaways](#11-key-takeaways)

---

## 1. What Is AWS?

In simple terms, **AWS (Amazon Web Services)** is a **cloud computing / cloud service provider** — a company that provides cloud computing services, run by **Amazon**.

---

## 2. Brief History

- AWS was **first launched in 2006** as the **first cloud computing platform**.
- It started with **basic services** such as **S3** (storage) and **EC2** (compute).
- Today, AWS provides roughly **200 fully-featured services**, covering the latest technologies as well — AI, Machine Learning, IoT, and more.
- This shows that AWS continuously **upgrades and updates** its services in line with evolving technology, investing heavily in R&D.
- (Figure referenced from AWS's official website: ~200 AWS services provided.)

---

## 3. Real-World Use Cases

Well-known large organizations (e.g., **NASA**) use AWS and its various services. AWS's own documentation/resources include detailed **case studies** showing how big companies (including e-sports organizations and others) use AWS and which specific services they rely on — these are publicly available for reference on AWS's site.

---

## 4. Why AWS Is Special — Four Key Pillars

| Pillar           | Meaning                                                                                                                                  |
| ---------------- | ---------------------------------------------------------------------------------------------------------------------------------------- |
| **Scalability**  | If your application needs more (or fewer) resources, AWS is highly flexible for scaling up or down as needed.                            |
| **Global Reach** | If your application's target audience is spread across the world, this is possible because of AWS's globally distributed infrastructure. |
| **Reliability**  | AWS is one of the oldest and still one of the most popular cloud companies.                                                              |
| **Security**     | AWS invests heavily in security, reducing the burden on individual users/organizations to worry excessively about it themselves.         |

---

## 5. AWS in the Current Market

As per a **Synergy Research Group (SRG/CRA)**-style report, for **Q2 2024**, AWS's market share stood at roughly **32%**, compared to other cloud platforms at around **23%** and **12%** respectively. This confirms that AWS is still the **most popular and most widely used** cloud platform in the market.

---

## 6. Popular AWS Services

Although AWS offers 200+ services overall, some of the most popular/commonly referenced ones include:

| Service        | Purpose                      |
| -------------- | ---------------------------- |
| **EC2**        | Scalable computing capacity  |
| **S3**         | General-purpose storage      |
| **RDS**        | Managed relational databases |
| **Lambda**     | Serverless computing         |
| **CloudFront** | Content delivery (CDN)       |
| ...and more    |                              |

---

## 7. Exploring the AWS Console

### 7.1 Sign-Up & Regions

- Go to the official website: **aws.amazon.com**.
- In the top-right, you'll find **Sign In** / **Create an Account**.
- During setup, AWS lets you choose a **data center location** — e.g., Stockholm — referred to as a **Region**. This means you'll be working with that particular region/data center — but this can be changed at any time (e.g., if you need to deploy an application targeted at users in India, you can switch your working region accordingly).
- AWS's regional availability spans places like the **US**, **Asia Pacific** (e.g., Mumbai for India), and multiple locations across **Europe** — you can switch between these as needed.

### 7.2 Dashboard Overview

- The dashboard shows basic information, such as **recently used services**.
- AWS follows a **pay-as-you-go model** — the dashboard shows cost-related information for whatever services you're currently using (e.g., a running bill of $0.04, in the demo, which isn't significant, but it's worth keeping an eye on so costs don't unexpectedly add up).

### 7.3 Browsing Services by Category

- Under **Services**, AWS organizes its offerings into different **categories** based on use case — e.g., **Analytics**, **Compute** (which includes EC2), **Database** (which includes RDS), and so on.
- Within each category, you'll find a large number of available services to explore.

---

## 8. AWS Global Infrastructure

### 8.1 Regions & Availability Zones

- AWS currently operates **34 launched Regions** (i.e., 34 different geographic locations with data centers) and **108 Availability Zones**.
- On AWS's global infrastructure map: regions marked in **green** are already live/available, while those in **red** are "coming soon" (AWS is actively expanding).
- **Example — India:** hovering over India shows data centers in **Hyderabad and Mumbai**. Other examples include Sydney, Melbourne, Singapore, and multiple locations across Europe and the US.
- **Mumbai example:** launched in **2016**, with **3 Availability Zones**.
- **What is an Availability Zone (AZ)?** A city like Mumbai doesn't have just _one_ data center/server location — it has **multiple, physically separate locations** (in this case, 3). This is specifically to avoid a **single point of failure** — if one building has an issue (power failure, any other problem, natural disaster, etc.), at least the other data center(s) should remain operational/running.

### 8.2 Local Zones

- A newer AWS offering aimed at providing **low latency**.
- **Local Zones** act as an **extension of a Region** — e.g., AWS has extended its Mumbai presence this way, since that area has a higher population and higher user concentration/demand.
- This provides **ultra-low latency** — specifically, **single-digit millisecond latency**, meaning extremely fast service response times.
- Additional resources available alongside this: **official documentation** (for deeper reading) and a **pricing calculator**.

---

## 9. Pricing & Free Tier

### 9.1 Pricing Calculator

AWS provides a **Pricing Calculator** that lets you estimate costs **in advance**, before actually provisioning resources.

**Demo walkthrough:**

1. Go to **Create an estimate**.
2. Choose the service you want to use — e.g., **EC2**.
3. Click **Configure**, and specify what you need on the machine — operating system, CPU power, memory, and so on.
4. Based on the chosen configuration, the calculator shows an estimated cost — e.g., roughly **$1.5 per month** for one such instance in the demo.

This calculator gives you a clear overview of expected pricing based on your specific service configuration, and is primarily intended for **organizational/business planning purposes**.

### 9.2 Free Tier

For **learning purposes**, AWS provides a **Free Tier**, so there's no need to worry excessively about costs while getting started:

- When you first set up an account, you get access to **free-tier services** — basic services available for **testing/trial purposes**.
- Some services come with **12 months free** access (with certain limits on time or resource usage).
- **Example (EC2):** creating a basic instance (e.g., a `t3.micro` with 8 GB of storage) qualifies for the free tier, which provides **750 hours in the first year** — more than sufficient for learning purposes.

---

## 10. Career Scope After Learning AWS

Given AWS's dominant current market share, a very large number of companies are already using AWS — meaning **demand for AWS skills is correspondingly high** compared to other cloud platforms (though learning other platforms is also valuable — AWS simply offers more options/opportunities currently).

**Roles/domains where AWS knowledge is applicable:**

- Cloud Engineer
- Solutions Architect
- DevOps Engineer
- Cloud Developer
- Data Engineer
- Cloud Security Specialist
- Machine Learning Engineer
- Cloud Consultant
- AWS Support Engineer _(AWS-specific — you could work directly at/with Amazon on their own products)_
- Site Reliability Engineer (SRE)
- ...and more.

Once you learn AWS, it becomes a valuable **add-on skill** across virtually any domain/role you're already in — helping you grow in your current position, whether you're building a career or actively job-hunting.

---

## 11. Key Takeaways

- AWS launched in **2006** as the first cloud platform, starting with S3 and EC2, and has since grown to ~**200 services**, including cutting-edge AI/ML/IoT offerings.
- AWS's four key strengths: **Scalability, Global Reach, Reliability, Security**.
- As of **Q2 2024**, AWS holds roughly **32% market share** — the largest among cloud providers.
- The AWS Console lets you explore services by category (Compute, Storage, Database, Analytics, etc.), choose your working **Region**, and track your pay-as-you-go costs on the dashboard.
- AWS's global infrastructure consists of **Regions** (broad geographic areas) made up of multiple **Availability Zones** (physically separate data centers within a region, to avoid single points of failure), plus newer **Local Zones** for ultra-low-latency use cases in high-demand metro areas.
- The **Pricing Calculator** helps estimate costs in advance for business/organizational planning, while the **Free Tier** (including 750 free EC2 hours/month for the first 12 months on eligible instance types) makes AWS very accessible for learning without financial risk.
- Learning AWS opens up a wide range of career paths — Cloud Engineer, Solutions Architect, DevOps Engineer, Cloud Security Specialist, ML Engineer, SRE, and more — and serves as a valuable skill addition regardless of your current role.

---

_End of notes._
