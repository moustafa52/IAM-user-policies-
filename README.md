# AWS IAM Users & Policies Lab

This lab demonstrates how to manage **IAM Users, Groups, and Policies** in AWS. It covers AWS Managed Policies, Customer Managed Policies, Inline Policies, permission inheritance through IAM Groups, and how an Explicit Deny policy overrides all Allow permissions.

---

# Objectives

In this lab, you will learn how to:

- Create and manage IAM Users.
- Assign permissions using IAM Groups.
- Explore AWS Managed Policies.
- Create Customer Managed Policies.
- Understand how IAM Policies are attached.
- Verify policy inheritance through Groups.
- Monitor policy usage using Last Accessed.
- Create an Explicit Deny policy.
- Test Explicit Deny behavior.
- Remove the policy and restore permissions.
- Create an Inline Policy.

---

# Prerequisites

- AWS Account
- IAM Administrator Access
- IAM User
- IAM Group
- AWS Management Console

---

# Project Structure

```
IAM users/
│
├── README.md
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

# Step 1 – Viewing User Permissions

The following screenshot shows the IAM user **admin-user1**.

The user has one permission policy attached:

- **AdministratorAccess**

Notice the **Attached via** column.

Instead of attaching the AdministratorAccess policy directly to the user, the permission is inherited from the IAM Group named **group-admin**.

This is considered an AWS best practice because permissions should generally be assigned to Groups instead of individual Users. This makes permission management easier when multiple users require the same level of access.

**Key Takeaways**

- User inherits permissions from IAM Groups.
- The policy is not attached directly to the user.
- Groups simplify permission management.

![User Permissions](images/Screenshot%202026-07-10%20071304.png)

---

# Step 2 – Exploring AWS Managed Policies (Job Function)

Open:

**IAM → Policies**

Filter the policies by:

**AWS Managed → Job Function**

The screenshot below displays AWS predefined policies that are designed for common organizational job roles.

Examples include:

- AdministratorAccess
- PowerUserAccess
- Billing
- DatabaseAdministrator
- NetworkAdministrator
- DataScientist
- ReadOnlyAccess
- SecurityAudit
- SupportUser

These policies are created and maintained by AWS.

You cannot modify them, but you can attach them to:

- IAM Users
- IAM Groups
- IAM Roles

This allows organizations to quickly assign permissions based on employee responsibilities.

**Key Takeaways**

- AWS creates and maintains these policies.
- They are reusable.
- They represent common job responsibilities.
- Recommended for standard permission assignments.

![AWS Managed Policies](images/Screenshot%202026-07-10%20071407.png)

---

# Step 3 – Viewing Customer Managed Policies

Next, change the filter to:

**Customer Managed**

Customer Managed Policies are policies created by the AWS account owner.

Unlike AWS Managed Policies, these policies can be:

- Created
- Modified
- Versioned
- Deleted

The screenshot below shows several custom policies created during the lab.

Examples include:

- cloudshellAccess
- deny-ec2
- lab-policy

These policies allow administrators to implement custom security requirements that are specific to their environment.

**Key Takeaways**

- Created by the AWS account owner.
- Fully customizable.
- Can be attached to multiple Users, Groups, or Roles.
- Recommended whenever custom permissions are required.

![Customer Managed Policies](images/Screenshot%202026-07-10%20071438.png)

---

# Step 4 – Viewing All IAM Policies

Finally, remove the filter and select:

**All Types**

This page displays every policy available inside the AWS account.

The list includes:

- AWS Managed Policies
- AWS Job Function Policies
- Customer Managed Policies

This view is useful when searching for a specific policy regardless of its type.

It also shows:

- Policy Type
- Description
- Usage
- Number of entities using each policy

**Key Takeaways**

- Displays every policy available.
- Useful for searching and managing policies.
- Provides an overview of policy usage.

![All Policies](images/Screenshot%202026-07-10%20071452.png)

---
# Step 5 – Viewing Attached Entities

To understand where a policy is being used, open the policy and select the **Attached entities** tab.

This page displays every IAM identity currently using the selected policy.

The screenshot below shows that the **AdministratorAccess** policy is attached to the IAM Group named **group-admin**.

This means that every IAM User inside this group automatically inherits the AdministratorAccess permissions.

This approach is much more efficient than attaching the same policy individually to every user.

### Why use Groups?

Instead of attaching one policy to ten different users:

```
AdministratorAccess
        │
        ▼
   group-admin
        │
 ┌──────┼──────┐
 │      │      │
User1 User2 User3
```

Every user inside the group automatically receives the permissions.

### Key Takeaways

- The **Attached entities** tab shows where the policy is currently attached.
- A policy can be attached to:
  - IAM User
  - IAM Group
  - IAM Role
- AWS recommends attaching permissions to Groups whenever possible.

![Attached Entities](images/Screenshot%202026-07-10%20071523.png)

---

# Step 6 – Monitoring Policy Usage (Last Accessed)

AWS IAM provides a very useful feature called **Last Accessed**.

Open any policy and select:

**Last Accessed**

This page displays the AWS services that have been accessed using this policy.

It also shows:

- Service Name
- Last Access Time
- Tracking Period

This information helps administrators determine whether permissions are still required or whether they can safely remove unused permissions.

Following the **Principle of Least Privilege**, users should only keep the permissions they actually need.

### Benefits of Last Accessed

- Detect unused permissions.
- Improve security.
- Reduce unnecessary access.
- Audit IAM policies.

### Key Takeaways

- Helps identify unused permissions.
- Useful during security reviews.
- Supports least privilege best practices.

![Last Accessed](images/Screenshot%202026-07-10%20071549.png)

---

# Step 7 – Creating a Customer Managed Policy

AWS allows administrators to create their own custom IAM Policies.

Navigate to:

```
IAM
    → Policies
        → Create Policy
```

In this lab, the policy was created using the **Visual Editor**.

Configuration:

- Service: EC2
- Effect: Deny
- Resources: All EC2 Resources

The policy was named:

**deny-ec2**

This policy explicitly denies access to Amazon EC2 resources.

Because it uses **Explicit Deny**, it overrides any Allow permission that may exist.

### Why Explicit Deny?

AWS always evaluates permissions using the following priority:

1. Explicit Deny
2. Allow
3. Implicit Deny

Therefore, even if another policy grants AdministratorAccess, the Explicit Deny still blocks the action.

### Key Takeaways

- Created using Visual Editor.
- Applies to Amazon EC2.
- Uses Explicit Deny.
- Overrides Allow permissions.

![Create Deny Policy](images/Screenshot%202026-07-10%20071842.png)

---

# Step 8 – Verifying the Customer Managed Policy

After creating the policy, return to:

```
IAM
    → Policies
```

Search for:

```
deny-ec2
```

The screenshot below confirms that the policy was successfully created.

Notice the **Policy Type**.

Unlike AWS predefined policies, this one is displayed as:

**Customer Managed**

This indicates that the policy belongs to your AWS account and can be edited, updated, versioned, or deleted whenever necessary.

### Key Takeaways

- Successfully created custom policy.
- Policy type is Customer Managed.
- Available for attachment to Users, Groups, or Roles.

![Customer Managed Policy](images/Screenshot%202026-07-10%20071905.png)

---
# Step 9 – Testing the Explicit Deny Policy

After attaching the **deny-ec2** Customer Managed Policy to the **group-admin** IAM Group, every user inside that group immediately inherits the Explicit Deny permission.

To verify the policy, navigate to:

```
EC2 → Launch Instance
```

When attempting to create a new EC2 instance, AWS blocks the request and returns an **Access Denied** error.

The error clearly indicates that the action is not authorized because an IAM policy contains an **Explicit Deny** statement.

This demonstrates one of the most important rules in AWS IAM:

> **An Explicit Deny always overrides any Allow permission.**

Even though the user is a member of a group with the **AdministratorAccess** policy, the Explicit Deny policy takes precedence and prevents access to EC2 resources.

### Key Takeaways

- The policy is working correctly.
- Explicit Deny has the highest priority during policy evaluation.
- AdministratorAccess cannot override an Explicit Deny.
- AWS evaluates Deny before Allow.

![Explicit Deny Error](images/Screenshot%202026-07-10%20072134.png)

---

# Step 10 – Removing the Deny Policy (Detach)

To restore access to EC2, remove the **deny-ec2** policy from the **group-admin** IAM Group.

Navigate to:

```
IAM
    → Groups
        → group-admin
            → Permissions
                → Detach
```

Once the policy is detached, the group no longer inherits the Explicit Deny permission.

As a result, users in the group regain access to EC2 according to the remaining attached policies, such as **AdministratorAccess**.

After detaching the policy, launching EC2 instances works normally again.

### Key Takeaways

- Detaching the policy immediately removes the Explicit Deny.
- Remaining Allow policies become effective again.
- IAM permissions are evaluated dynamically.

![Detach Policy](images/Screenshot%202026-07-10%20072311.png)

---

# Step 11 – Creating an Inline Policy

AWS also allows administrators to create **Inline Policies**.

Navigate to:

```
IAM
    → Users
        → Select User
            → Add permissions
                → Create Inline Policy
```

The process is almost identical to creating a Customer Managed Policy.

You select:

- AWS Service
- Actions
- Resources
- Conditions
- Allow or Deny

The major difference is that an Inline Policy belongs to **only one IAM identity**.

Unlike Customer Managed Policies, Inline Policies:

- Cannot be shared.
- Cannot be attached to multiple users.
- Do not appear in the IAM Policies list.
- Are automatically deleted when the associated identity is deleted.

Because of these limitations, AWS generally recommends using **Customer Managed Policies** instead of Inline Policies whenever possible.

### Customer Managed Policy vs Inline Policy

| Customer Managed Policy | Inline Policy |
|--------------------------|---------------|
| Reusable | Not reusable |
| Can be attached to multiple Users, Groups, and Roles | Attached to only one User, Group, or Role |
| Appears in the IAM Policies list | Does not appear in the IAM Policies list |
| Can be versioned | No version management |
| Recommended by AWS | Recommended only for special cases |

### Key Takeaways

- Inline Policies are identity-specific.
- Best suited for unique permission requirements.
- Customer Managed Policies are preferred in most production environments.

![Create Inline Policy](images/Screenshot%202026-07-10%20072412.png)

---

# IAM Best Practices

During this lab, several AWS IAM best practices were demonstrated:

- Assign permissions to **Groups** instead of individual Users whenever possible.
- Follow the **Principle of Least Privilege** by granting only the permissions required.
- Prefer **Customer Managed Policies** over Inline Policies for better reusability and management.
- Regularly review the **Last Accessed** tab to identify unused permissions.
- Use **Explicit Deny** carefully, as it always overrides Allow permissions.
- Reuse managed policies whenever possible to simplify administration.
- Use IAM Roles for AWS services instead of long-term access keys.

---

# Conclusion

In this lab, we explored the core concepts of AWS Identity and Access Management (IAM).

We learned how IAM Policies control access to AWS resources, how permissions can be inherited through IAM Groups, and how AWS Managed, Customer Managed, and Inline Policies differ from one another.

The lab also demonstrated the impact of an Explicit Deny policy and how AWS evaluates permissions when multiple policies are attached.

By completing this lab, you should now be able to:

- Manage IAM Users and Groups.
- Explore and attach AWS Managed Policies.
- Create and manage Customer Managed Policies.
- Create Inline Policies.
- Understand Explicit Deny behavior.
- Monitor policy usage using Last Accessed.
- Apply IAM security best practices in AWS environments.

---

## Author

**Moustafa Samy Sakr**

DevOps Engineer | AWS | Docker | Kubernetes | Terraform

---
#   I A M - u s e r - p o l i c i e s -  
 