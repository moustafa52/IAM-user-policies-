# AWS IAM Users & Policies Lab

![AWS](https://img.shields.io/badge/AWS-IAM-orange?logo=amazonaws)
![Status](https://img.shields.io/badge/Status-Completed-success)
![License](https://img.shields.io/badge/License-MIT-blue)

## Overview

This lab demonstrates how to manage **AWS Identity and Access Management (IAM)** resources using the AWS Management Console.

The lab covers:

- Creating and managing IAM Users.
- Assigning permissions using IAM Groups.
- Exploring AWS Managed Policies.
- Creating Customer Managed Policies.
- Creating Inline Policies.
- Understanding policy inheritance.
- Monitoring policy usage.
- Testing Explicit Deny.
- Restoring permissions after removing restrictive policies.

By completing this lab, you will gain a solid understanding of how AWS IAM evaluates permissions and applies security best practices.

---

# Lab Objectives

After completing this lab you should be able to:

- Understand IAM Users.
- Understand IAM Groups.
- Understand IAM Policies.
- Understand AWS Managed Policies.
- Understand Customer Managed Policies.
- Understand Inline Policies.
- Attach Policies to Users or Groups.
- Verify inherited permissions.
- Create custom IAM Policies.
- Apply Explicit Deny.
- Monitor policy usage.
- Follow AWS IAM Best Practices.

---

# Prerequisites

Before starting this lab, ensure you have:

- AWS Account
- IAM Administrator permissions
- AWS Management Console access

---

# Project Structure

```
IAM-user-policies/
│
├── README.md
│
└── images/
    ├── Screenshot 2026-07-10 071304.png
    ├── Screenshot 2026-07-10 071407.png
    ├── Screenshot 2026-07-10 071438.png
    ├── Screenshot 2026-07-10 071452.png
    ├── Screenshot 2026-07-10 071523.png
    ├── Screenshot 2026-07-10 071549.png
    ├── Screenshot 2026-07-10 071842.png
    ├── Screenshot 2026-07-10 071905.png
    ├── Screenshot 2026-07-10 072134.png
    ├── Screenshot 2026-07-10 072311.png
    └── Screenshot 2026-07-10 072412.png
```

---

# AWS IAM Architecture

```
                AWS Account
                     │
      ┌──────────────┼──────────────┐
      │              │              │
    Users         Groups         Roles
      │              │              │
      └──────────────┼──────────────┘
                     │
                 Policies
                     │
             AWS Resources
```

IAM controls **who can access AWS resources** and **what actions they are allowed to perform**.

Permissions are granted through IAM Policies.

---

# Step 1 – Viewing User Permissions

Navigate to:

```
IAM
    → Users
        → admin-user1
```

The **Permissions** tab displays all permission policies attached to the selected IAM User.

In this lab, the user **admin-user1** has one permission policy:

- AdministratorAccess

However, notice the **Attached via** column.

Instead of being attached directly to the user, the policy is inherited through the IAM Group named **group-admin**.

This is considered an AWS Best Practice because administrators manage permissions at the Group level instead of assigning permissions individually to every user.

Benefits include:

- Easier administration
- Better scalability
- Reduced configuration errors
- Centralized permission management

### Screenshot

![Step 1](images/Screenshot%202026-07-10%20071304.png)

### Key Takeaways

- The user inherits permissions from the IAM Group.
- The policy is not directly attached to the user.
- IAM Groups simplify permission management.

---

# Step 2 – Exploring AWS Managed Policies

Navigate to:

```
IAM
    → Policies
```

AWS provides hundreds of predefined IAM Policies known as **AWS Managed Policies**.

These policies are created and maintained by AWS.

To filter only job-related policies:

```
Filter by Type
        ↓
AWS managed - job function
```

Examples include:

- AdministratorAccess
- ReadOnlyAccess
- Billing
- DatabaseAdministrator
- DataScientist
- PowerUserAccess
- SecurityAudit
- SupportUser

Each policy is designed for a specific job role.

For example:

### AdministratorAccess

Provides full administrative permissions across AWS services.

### ReadOnlyAccess

Allows viewing AWS resources without modifying them.

### PowerUserAccess

Allows working with AWS services but restricts IAM administration.

### Screenshot

![Step 2](images/Screenshot%202026-07-10%20071407.png)

### Key Takeaways

- AWS creates and maintains these policies.
- Policies are grouped according to job roles.
- They are production-ready and follow AWS best practices.

---

# Step 3 – Viewing Customer Managed Policies

Besides AWS Managed Policies, administrators can create their own custom policies.

These are called:

**Customer Managed Policies**

Navigate to:

```
IAM
    → Policies
```

Filter:

```
Customer Managed
```

These policies belong to your AWS Account.

Unlike AWS Managed Policies, they can be:

- Edited
- Updated
- Deleted
- Versioned

In this lab, several Customer Managed Policies already exist, including:

- cloudshellAccess
- deny-ec2
- lab-policy

These policies were created specifically for custom access requirements.

### Screenshot

![Step 3](images/Screenshot%202026-07-10%20071438.png)

### Key Takeaways

- Customer Managed Policies are created by AWS customers.
- They are fully customizable.
- They are commonly used in production environments.
- They can be attached to Users, Groups, and Roles.

---
# Step 4 – Viewing All IAM Policies

To display every policy available in the AWS account, navigate to:

```text
IAM
    → Policies
```

From the **Filter by Type** menu, select:

```text
All Types
```

This page displays all available IAM Policies regardless of their type.

The list includes:

- AWS Managed Policies
- Customer Managed Policies

This view is useful when searching for a specific policy without applying any filters.

For every policy, AWS displays useful information such as:

- Policy Name
- Policy Type
- Description
- Number of Attached Entities

### Screenshot

![Step 4](images/Screenshot%202026-07-10%20071452.png)

### Key Takeaways

- Displays every policy inside the AWS account.
- Useful when searching for policies.
- Shows both AWS Managed and Customer Managed policies.

---

# Step 5 – Viewing Attached Entities

Select the **AdministratorAccess** policy and open the **Attached entities** tab.

This page displays every IAM identity currently using this policy.

In this lab, the policy is attached to the IAM Group named:

**group-admin**

Every IAM User inside this group automatically inherits the AdministratorAccess permissions.

Instead of attaching the same policy individually to multiple users, AWS recommends attaching it to a Group.

This approach simplifies administration and reduces management overhead.

### Permission Flow

```text
AdministratorAccess
          │
          ▼
     group-admin
          │
 ┌────────┼────────┐
 │        │        │
User1   User2   User3
```

Every member of the group automatically receives the AdministratorAccess policy.

### Screenshot

![Step 5](images/Screenshot%202026-07-10%20071523.png)

### Key Takeaways

- Policies can be attached to Users, Groups, or Roles.
- Groups simplify permission management.
- All group members inherit the attached permissions.

---

# Step 6 – Monitoring Policy Usage (Last Accessed)

AWS IAM provides a feature called **Last Accessed**.

Open the **AdministratorAccess** policy, then navigate to:

```text
Last Accessed
```

This section displays information about AWS services that have been accessed using this policy.

For each service, AWS records:

- Service Name
- Last Access Time
- Tracking Period

This information helps administrators identify unused permissions and improve security.

It is also useful when implementing the **Principle of Least Privilege**, which recommends granting only the permissions that users actually need.

### Benefits

- Detect unused permissions.
- Improve IAM security.
- Reduce unnecessary access.
- Simplify permission audits.

### Screenshot

![Step 6](images/Screenshot%202026-07-10%20071549.png)

### Key Takeaways

- Helps identify unused permissions.
- Supports security audits.
- Encourages least privilege access.

---

# Step 7 – Creating a Customer Managed Policy

AWS allows administrators to create custom IAM Policies.

Navigate to:

```text
IAM
    → Policies
        → Create Policy
```

Choose the **Visual Editor**.

Configuration used in this lab:

- Service: EC2
- Effect: Deny
- Resources: All EC2 Resources

Policy Name:

```text
deny-ec2
```

The purpose of this policy is to deny every EC2 action for any IAM identity that receives it.

Unlike an Allow policy, this policy contains an **Explicit Deny** statement.

AWS always evaluates Explicit Deny before Allow.

Therefore, even if another attached policy grants AdministratorAccess, this policy still blocks access to EC2.

### Screenshot

![Step 7](images/Screenshot%202026-07-10%20071842.png)

### Key Takeaways

- Created using the Visual Editor.
- Applies to Amazon EC2.
- Uses Explicit Deny.
- Overrides any Allow permissions.

---

# Step 8 – Verifying the Customer Managed Policy

After creating the policy, return to:

```text
IAM
    → Policies
```

Search for:

```text
deny-ec2
```

The policy now appears in the policy list.

Notice that its **Policy Type** is:

**Customer Managed**

Unlike AWS Managed Policies, Customer Managed Policies belong to your AWS account and can be:

- Edited
- Updated
- Deleted
- Versioned
- Reused

### Screenshot

![Step 8](images/Screenshot%202026-07-10%20071905.png)

### Key Takeaways

- Successfully created a custom IAM policy.
- The policy belongs to the AWS account.
- Ready to be attached to Users, Groups, or Roles.

---
# Step 9 – Testing the Explicit Deny Policy

To verify that the custom IAM policy is working correctly, attach the **deny-ec2** policy to the **group-admin** IAM Group.

Since **admin-user1** inherits its permissions from this group, the Explicit Deny policy immediately becomes effective.

Now navigate to:

```text
Amazon EC2
    → Launch Instance
```

Attempt to launch a new EC2 instance.

AWS immediately blocks the request and returns an **Access Denied** error.

The error clearly indicates that the action is denied because an IAM policy contains an **Explicit Deny** statement.

This demonstrates one of the most important IAM evaluation rules:

> **Explicit Deny always overrides Allow.**

Even though the user is a member of a group with **AdministratorAccess**, the Explicit Deny policy prevents every EC2 action.

### Screenshot

![Step 9](images/Screenshot%202026-07-10%20072134.png)

### Key Takeaways

- Explicit Deny has the highest priority.
- AdministratorAccess cannot override Explicit Deny.
- IAM evaluates Deny before Allow.
- The custom policy is working correctly.

---

# Step 10 – Removing the Deny Policy

To restore access, detach the **deny-ec2** policy from the IAM Group.

Navigate to:

```text
IAM
    → Groups
        → group-admin
            → Permissions
                → Detach
```

Once the policy is detached, the Explicit Deny statement is removed.

The remaining attached policies become effective again.

Since **AdministratorAccess** is still attached to the group, users immediately regain full administrative access.

Launching EC2 instances now works successfully.

### Screenshot

![Step 10](images/Screenshot%202026-07-10%20072311.png)

### Key Takeaways

- Removing the policy removes the Explicit Deny.
- IAM permissions are evaluated dynamically.
- Remaining Allow policies become effective immediately.

---

# Step 11 – Creating an Inline Policy

AWS also supports **Inline Policies**.

Navigate to:

```text
IAM
    → Users
        → Select User
            → Add permissions
                → Create Inline Policy
```

The creation process is almost identical to creating a Customer Managed Policy.

You select:

- AWS Service
- Actions
- Resources
- Conditions
- Allow or Deny

The major difference is that an Inline Policy belongs to **only one IAM identity**.

Inline Policies:

- Cannot be shared.
- Cannot be attached to multiple Users.
- Do not appear in the IAM Policies list.
- Are automatically deleted when the associated identity is deleted.

Because of these limitations, AWS recommends using **Customer Managed Policies** whenever possible.

### Screenshot

![Step 11](images/Screenshot%202026-07-10%20072412.png)

### Key Takeaways

- Inline Policies are identity-specific.
- Best suited for special use cases.
- Customer Managed Policies are preferred in production.

---

# Policy Comparison

| Feature | AWS Managed | Customer Managed | Inline Policy |
|----------|-------------|------------------|---------------|
| Created By | AWS | Customer | Customer |
| Editable | No | Yes | Yes |
| Reusable | Yes | Yes | No |
| Versioning | AWS Managed | Yes | No |
| Appears in Policy List | Yes | Yes | No |
| Recommended | Yes | Yes | Only for special cases |

---

# IAM Best Practices

During this lab, the following AWS IAM best practices were demonstrated:

- Use IAM Groups to assign permissions instead of attaching policies directly to users.
- Apply the **Principle of Least Privilege** by granting only the permissions users require.
- Prefer **Customer Managed Policies** over Inline Policies for easier management and reusability.
- Review the **Last Accessed** tab regularly to identify unused permissions.
- Use **Explicit Deny** carefully, as it always overrides Allow permissions.
- Reuse AWS Managed Policies whenever possible.
- Use IAM Roles for AWS services instead of long-term access keys.

---

# Skills Demonstrated

By completing this lab, the following AWS IAM concepts were practiced:

- IAM Users
- IAM Groups
- AWS Managed Policies
- Customer Managed Policies
- Inline Policies
- Policy Inheritance
- Attached Entities
- Last Accessed
- Explicit Deny
- IAM Permission Evaluation
- IAM Security Best Practices

---

# Conclusion

This lab provided a comprehensive introduction to AWS Identity and Access Management (IAM).

Throughout the lab, we explored how permissions are assigned using IAM Users, Groups, and Policies. We examined the differences between AWS Managed Policies, Customer Managed Policies, and Inline Policies, and learned how IAM evaluates permissions when multiple policies are attached.

The lab also demonstrated how an Explicit Deny policy overrides all Allow permissions, making it one of the most important concepts in AWS security.

Understanding these IAM concepts is essential for designing secure, scalable, and manageable AWS environments.

---

# Author

**Moustafa Samy Sakr**

**DevOps Engineer | AWS | Docker | Kubernetes | Terraform**

GitHub:
https://github.com/moustafa52

---

⭐ If you found this repository helpful, consider giving it a **Star** on GitHub.