# AWS Course — Part 4: IAM (Identity & Access Management) — Notes

> Compiled study notes from Part 4 of an AWS course (Hindi transcript) — covering the first AWS service, IAM: users, groups, policies, roles, MFA, ways of accessing AWS (Console, CLI, SDK/API), and IAM best practices. Organized for quick revision.

---

## 📑 Index / Table of Contents

- [1. What Is IAM?](#1-what-is-iam)
- [2. Root User vs IAM Users](#2-root-user-vs-iam-users)
- [3. IAM Is Free & Global](#3-iam-is-free--global)
- [4. Users & Groups](#4-users--groups)
  - [4.1 Why Groups?](#41-why-groups)
  - [4.2 Creating a Group + User (Demo)](#42-creating-a-group--user-demo)
- [5. Policies (Permissions)](#5-policies-permissions)
  - [5.1 Understanding Policy JSON](#51-understanding-policy-json)
  - [5.2 Creating a Custom Policy](#52-creating-a-custom-policy)
- [6. Verifying User Access & Live Permission Changes](#6-verifying-user-access--live-permission-changes)
- [7. Roles & Federated Access](#7-roles--federated-access)
- [8. Multi-Factor Authentication (MFA)](#8-multi-factor-authentication-mfa)
- [9. Ways of Accessing AWS](#9-ways-of-accessing-aws)
  - [9.1 Management Console (GUI)](#91-management-console-gui)
  - [9.2 CloudShell](#92-cloudshell)
  - [9.3 AWS CLI](#93-aws-cli)
  - [9.4 SDK & API](#94-sdk--api)
- [10. Access Keys & CLI Configuration (Demo)](#10-access-keys--cli-configuration-demo)
- [11. IAM Best Practices](#11-iam-best-practices)
  - [11.1 Password Policy](#111-password-policy)
  - [11.2 Credential Reports & Access Analyzer](#112-credential-reports--access-analyzer)
- [12. Key Takeaways](#12-key-takeaways)

---

## 1. What Is IAM?

**IAM (Identity and Access Management)** is the **first AWS service** covered in this course. With IAM, you can **manage users** on your AWS account.

**Why this matters:** If you're working in an organization/team, multiple users need access to your AWS account — so you need to handle:

- Creating and managing those users.
- Deciding **what permissions** each user should have.

This entire section also covers:

- **CLI (Command Line Interface)** — the various ways you can access/use AWS services.
- How to make your account/users **more secure**, so access doesn't become a security risk (best practices).

**Short definition:** IAM is _"a service that helps you securely control access to AWS resources."_ In other words, it ensures your account, resources, and services remain **securely accessible** — and it lets you manage users (creating them, assigning permissions/access levels, etc.).

---

## 2. Root User vs IAM Users

When you initially created your AWS account (covered in the earlier signup section), you created a **root user** — the **highest-level account**, essentially the "owner" of the account, with **full access and full authority** over everything.

**Key point:** the **root account should not be used for regular/day-to-day work** — it's best practice to create a **separate (non-root) IAM user** and use that user's credentials to access AWS services instead, reserving the root account strictly for initial account setup.

---

## 3. IAM Is Free & Global

- **IAM is a free service** — there's **no additional cost** for using it (unlike most of AWS's ~200 pay-as-you-go services).
- **IAM is a Global service.** Notice that when you open the IAM dashboard, instead of showing a specific **Region**, it shows **"Global"**. This means:
  - IAM is **not region-specific**.
  - If you create an account/user in, say, the Europe region, it does **not** mean that user is restricted to Europe — the user/credentials work **globally**, across any region you're working in.

---

## 4. Users & Groups

### 4.1 Why Groups?

If you're a single user not working in a team/organization, you technically don't _need_ IAM users — you could just use the root account. But this is **not recommended**, since root access carries maximum risk if compromised (e.g., while browsing the internet). It's better to create a dedicated user and use _that_ user's credentials instead.

**Groups vs. individual permissions:** Suppose you have two teammates, **Paul** and **Alex**, both on the same team (e.g., Operations) needing the **same permissions**. Instead of assigning permissions to each user individually, you can:

1. Create a **Group** (e.g., "Operations").
2. Add both users to that group.
3. Assign permissions **to the group** — every member automatically inherits them.

This makes management **much simpler** — especially as the number of users grows (2 users vs. 10 or 20).

### 4.2 Creating a Group + User (Demo)

**Steps demonstrated:**

1. In IAM → **Users** (left sidebar) → **Create user**.
2. Enter a username (e.g., "Alex") → check **"Provide user access to the AWS Management Console"** → click **Create IAM user**.
3. Set a **console password** — choose **"Custom password"** (since this is a demo/custom setup). Note AWS's password rules (minimum length, mix of special characters/digits, etc.).
4. **Set permissions** — two options:
   - **Attach policies directly** — assign permissions straight to this one user.
   - **Add user to group** — recommended, since it's reusable/scalable.
5. Since no group exists yet, **create a group** on the spot:
   - Name it (e.g., "Admin").
   - Attach a pre-built policy — e.g., **AdministratorAccess** (one of AWS's ~956 pre-built managed policies), described as _"Provide full access to AWS services and resources."_
6. Skip tags (optional) → **Review and create** → **Create user**.
7. The user (Alex) is created, along with a **downloadable .csv file** containing the credentials (username + password) for safekeeping.
8. Back on the IAM dashboard, you'll now see the new **User Group** ("Admin") and the new **User** ("Alex") listed.

---

## 5. Policies (Permissions)

### 5.1 Understanding Policy JSON

Every IAM policy — including pre-built ones like **AdministratorAccess** — is defined in **JSON format**. You can view it via the **"{ } JSON"** tab on a policy.

**Example structure (AdministratorAccess-style):**

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "*",
      "Resource": "*"
    }
  ]
}
```

- `"Version"` — the policy language version.
- `"Effect": "Allow"` — this statement **allows** the specified actions.
- `"Action": "*"` — the **asterisk (`*`)** means **all actions** are allowed.
- `"Resource": "*"` — the asterisk here means **all resources** — i.e., this policy grants **every possible action on every possible resource**, which is why it provides full administrator access.

### 5.2 Creating a Custom Policy

AWS also lets you design **custom policies** if the ~956 pre-built ones don't fit your exact needs:

1. Go to **Policies → Create policy**.
2. Two authoring modes:
   - **JSON** — write the policy directly in JSON if you're comfortable with that format (you'll see the same `Effect`/`Action`/`Resource` structure).
   - **Visual editor** — a simpler, guided UI: choose a **Service** (e.g., **EC2**), choose which **Actions** to allow (e.g., "Allow all EC2 actions"), and choose which **Resources** to apply this to (e.g., "All").
3. Give the policy a **name and description**.
4. Reviewing the resulting JSON confirms it matches what you selected visually (e.g., `Effect: Allow`, `Action: ec2:*`, `Resource: *`).

> **Reassurance for beginners:** you don't need to worry about memorizing every service name or JSON syntax upfront — as you progress through more of the course and cover more services, you'll naturally become familiar with searching for and recognizing the relevant service/action names. AWS has made the visual policy builder quite beginner-friendly specifically for this reason.

---

## 6. Verifying User Access & Live Permission Changes

**Testing the newly created user (Alex):**

1. On the user's detail page, scroll to **Security credentials** → find the **"Console sign-in link"** → copy it.
2. Open this link in a **new browser/incognito window** — notice the **12-digit account number** is pre-filled automatically from the link.
3. Enter the username and the custom password → **Sign in** → confirms successful login as the new IAM user.

**Interesting permission boundary observed:** even though Alex was given **AdministratorAccess**, navigating to **"Cost and Usage"** on this account shows **"Access Denied."** This demonstrates that even a broad "administrator" policy doesn't necessarily expose _everything_ (billing-related data can have separate, higher-level restrictions), giving an extra layer of account safety.

**Live demonstration of dynamic permission changes:**

1. As Alex, confirm you _can_ access the IAM dashboard, Users, and Groups pages (since AdministratorAccess is attached via the group).
2. Switch back to the **root account**.
3. **Remove Alex from the "Admin" group.**
4. Switch back to Alex's session and **refresh** the page — access is now **immediately denied**, demonstrating how fast and effectively AWS enforces permission changes.
5. Re-add Alex to the group as root → refresh Alex's session again → access is **restored** immediately.

This illustrates how central, group-based permission management gives administrators fast, reliable control over what users can and cannot do.

---

## 7. Roles & Federated Access

Beyond creating users/groups/policies, IAM also supports:

- **Creating Roles** — useful for providing **temporary access** to resources **within** your account. Example: if you have an application and a database both inside your AWS account, and the application needs to access the database, this cross-resource access can be managed via an IAM **Role** (rather than a long-lived user credential).
- **Managing Federated Access** — IAM allows integrating with **external identity providers** (e.g., Active Directory) for **centralized user management**, useful for organizations that already rely on centralized systems like Active Directory and want to extend that into AWS.

---

## 8. Multi-Factor Authentication (MFA)

When you first open the IAM dashboard, you'll likely see a **security recommendation**: _"Add MFA for root user."_ This is an important warning worth addressing.

**What is MFA?** An extra layer of security requiring you to verify your identity using **two or more forms** of proof, rather than just a username + password.

**Without MFA:** login = username + password only.
**With MFA enabled:** login = username + password **plus** a **security code**, typically generated on a **personal device** (e.g., via an authenticator app on your mobile phone).

**Setting up MFA (demonstrated for the root user, since it's the most critical account to protect):**

1. From the IAM dashboard, follow the **"Add MFA"** recommendation.
2. Give the MFA device a **name** (any identifiable label, e.g., referencing your phone model).
3. Choose the MFA device type — options include: **Authenticator app**, **Security key**, **Hardware TOTP token**, and device-based options like fingerprint/face/screen-lock — supporting varying levels of security sensitivity. For this demo, an **Authenticator app** is used (sufficient for most needs).
4. **Set up device:** install any supported authenticator app (options provided, e.g., Google Authenticator or similar) on your phone, then **scan the QR code** shown.
5. Enter **two consecutive codes** from the app (waiting ~30 seconds between them, since codes rotate) to confirm setup.
6. MFA is now successfully added — visible on the dashboard as **"MFA: 1"**, along with the device name you assigned.

**Testing MFA:** Sign out and sign back in with the root user credentials — after entering username + password, you're now prompted for the **MFA code** from your phone's authenticator app. Entering the correct code completes login successfully.

**Why this matters:** even if your password is compromised/hacked, the attacker **still doesn't have your physical device**, making it much harder for them to actually gain access to your account.

---

## 9. Ways of Accessing AWS

### 9.1 Management Console (GUI)

The main dashboard/website interface — used for all the actions demonstrated so far (this is the standard, browser-based, point-and-click way to work with AWS).

### 9.2 CloudShell

Within the AWS Management Console, there's also a **PowerShell/terminal icon** (referred to as **CloudShell**) that gives you a **terminal directly in the browser**, letting you run AWS commands without leaving the console.

- No separate login/credential configuration is needed — CloudShell inherits your already-logged-in session.
- **Note:** for a brand-new account, CloudShell may take **up to 24–48 hours** to become available/enabled.

### 9.3 AWS CLI

The **AWS Command Line Interface** provides a **command-line scripting approach** to interacting with AWS — installed locally on your own machine (as opposed to the browser-based CloudShell).

**Why use the CLI instead of just the Console/CloudShell?**

- With the Management Console, you must be **manually present** to perform actions (e.g., if something needs to happen at 2 AM, you'd have to be there).
- The CLI lets you **automate repetitive and maintenance-related tasks** via scripts — this is its core value proposition.

### 9.4 SDK & API

- **AWS SDK** — used when you're **developing an application** (e.g., in Python) that needs to integrate with AWS services directly from your code, in whichever programming language you're using.
- **API-based approach** — the underlying method the SDK (and CLI) ultimately relies on to communicate with AWS services.
  > _(Noted as somewhat beyond the current scope of this introductory section, but the CLI will be covered in more depth.)_

---

## 10. Access Keys & CLI Configuration (Demo)

**Installing the AWS CLI:**

- **Windows:** download the installer from the AWS CLI page, run it with default settings (Next → Next → Accept terms), then verify via `aws --version` (or similar) in a terminal.
- **Mac:** install via Homebrew: `brew install awscli`.
- Verify installation by running any AWS CLI command and confirming it returns usage/output (confirming the CLI itself works, even before any credentials are configured).

**Generating Access Keys for a user (Alex):**

1. Go to the user's **Security credentials** tab → find **Access keys**.
2. Click **Create access key**.
3. Choose the **use case** — select **"Command Line Interface (CLI)"** since that's the intended use here.
4. AWS shows a warning suggesting alternative methods (since access keys carry some inherent risk if mishandled) — acknowledge/confirm you understand and proceed.
5. AWS generates an **Access Key ID** and a **Secret Access Key** — this is the credential pair.
6. **Important:** the secret key is shown **only once** — you cannot retrieve it again later. Either copy it immediately to a safe place, or download the **.csv file** provided, to preserve these credentials.

**Configuring the CLI to use these credentials:**

```bash
aws configure
```

- Prompts for: **AWS Access Key ID** (paste it), **AWS Secret Access Key** (paste it), **Default region** (e.g., if your console shows "Stockholm," the corresponding region code is something like `eu-north-1`), and **Default output format** (can leave as `None`/default).

**Testing the configured CLI:**

```bash
aws iam list-users
```

- This confirms the CLI is now correctly linked to the intended IAM user/account, returning a list of users (e.g., showing "Alex" along with the user's ID, creation date, and password-last-used information).
- **Note:** if you try `aws iam list-users` **before** running `aws configure`, you'll get an error like _"Unable to locate credentials"_ — since the CLI has no way of knowing which account/credentials to use until configured.

**CLI command structure observed:** AWS CLI commands generally follow the pattern:

```
aws <service> <action>
```

e.g., `aws iam list-users` → service = `iam`, action = `list-users`.

---

## 11. IAM Best Practices

### 11.1 Password Policy

Under **IAM → Account settings → Password policy**, you can customize password requirements for all IAM users on your account, including:

- Minimum character length (default is 8 characters).
- Requiring a mix of character types.
- **Turning off "password never expires"** (a default setting that's generally not considered a good security practice) — you can enable **password expiration** (e.g., every 90 or 180 days).
- **Prevent password reuse.**
- **Require admin reset** — preventing users from being able to reset their own password unilaterally.

### 11.2 Credential Reports & Access Analyzer

On the IAM dashboard's left sidebar, you'll find:

- **Credential Report** — a downloadable report giving a **single consolidated view** of all your users, including: whether a password is created/enabled, when it was last used/changed, next rotation info, whether **MFA is active**, whether **access keys** exist and when they were last rotated/used (and from which region), and more.
- **Access Analyzer** — an additional tool for auditing.
- **Per-user "Last accessed" tab** — e.g., for Alex, this shows how many services (out of the total available, e.g., "403 services allowed" due to AdministratorAccess) were actually accessed and when (e.g., "last accessed today").

**Why this matters:** if you're managing other users as the root/admin, you should **periodically audit** these reports — checking whether users have appropriate (not excessive) permissions, how much they're actually using, and making adjustments as needed.

---

## 12. Key Takeaways

- **IAM** is AWS's foundational, **free**, and **global** service for managing users and controlling secure access to AWS resources.
- **Never use the root account** for day-to-day work — reserve it strictly for account setup, and create dedicated IAM users instead.
- **Groups** simplify permission management at scale — assign policies to a group once, and every member inherits them automatically.
- **Policies** are written in **JSON** (`Effect`, `Action`, `Resource`), but AWS's **visual policy editor** makes it easy to build custom, scoped-down policies without needing to hand-write JSON.
- Permission changes (e.g., removing a user from a group) take effect **immediately** — demonstrated live by revoking and restoring Alex's group membership.
- **Roles** provide temporary, resource-to-resource access within an account; **federated access** lets you integrate external identity providers (e.g., Active Directory) for centralized user management.
- **MFA** adds a critical extra layer of security (username + password **plus** a time-based code from a personal device) — strongly recommended for the **root account** at minimum.
- AWS can be accessed via the **Management Console** (GUI), **CloudShell** (in-browser terminal), the **AWS CLI** (for scripting/automation — especially valuable for repetitive/maintenance tasks that shouldn't require manual presence), or the **SDK/API** (for integrating AWS into your own application code).
- **Access keys** (Access Key ID + Secret Access Key) are needed to authenticate the CLI/SDK — the secret key is shown **only once**, so save it immediately (download the .csv or copy it securely) — and **never share or accidentally commit access keys** to any repository or shared platform.
- Use the **Credential Report** and **Access Analyzer** to periodically **audit** user permissions, password/MFA status, and access-key usage as an ongoing security best practice.

---

_End of notes._
