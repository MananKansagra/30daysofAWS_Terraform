# Day 1 – How Terraform Works | Introduction to Infrastructure as Code (IaC)

Welcome to **Day 1** of my **#30daysofawsterraform** journey.

Today I learned the fundamentals of **Infrastructure as Code (IaC)** and how tools like **Terraform** help us provision cloud infrastructure in a faster, consistent, and repeatable way.

Instead of manually creating resources using the AWS console (clicking, configuring, and repeating the same steps), Terraform allows us to define infrastructure using code and manage it in an automated workflow.

---

## What I Learned Today

### 1) What is Infrastructure as Code (IaC)?
Infrastructure as Code means provisioning and managing cloud infrastructure through code instead of manual steps.

This makes infrastructure:
- repeatable
- consistent across environments
- easy to version-control and maintain
- less error-prone compared to manual provisioning

---

### 2) Terraform is Declarative
Terraform follows a **declarative** approach.

That means we define:
- **what we want (desired state)**

Terraform decides:
- **how to reach that state**

We don’t manually write step-by-step instructions. We define the final result, and Terraform takes care of the execution.

---

### 3) Desired State vs Current State
Terraform works by comparing:

- **Desired state** → what is written in Terraform configuration files (`.tf`)
- **Current state** → what actually exists in the cloud environment

Terraform identifies the difference and plans the necessary actions to match the desired state.

---

### 4) The Terraform State File (Key Concept)
Terraform maintains a **state file** that acts like a mapping between:
- the infrastructure defined in code
- and the real resources created in the cloud

This state file helps Terraform understand:
- what resources already exist
- what needs to change
- what needs to be removed

---

## Terraform Workflow (Core Commands)

### `terraform init`
Initializes the Terraform project:
- downloads required provider plugins
- prepares the working directory

### `terraform plan`
Creates a preview of changes:
- shows what Terraform will create/update/delete
- does not make any real changes yet

### `terraform apply`
Applies the planned changes:
- creates or updates resources in the cloud

### `terraform destroy`
Deletes the infrastructure created by Terraform:
- useful for saving cost when resources are not needed

---

## Why IaC Tools Like Terraform and Pulumi are Useful

- Automates infrastructure provisioning
- Faster deployments and updates
- Consistent environments (Dev/Test/Prod)
- Reduces manual errors and misconfigurations
- Infrastructure can be managed like software
- Easy collaboration using Git and version control
- Supports scaling by updating code
- Improves disaster recovery by rebuilding quickly
- Helps optimize cost by destroying unused resources

---

## Reference
Video watched for Day 1:
- Day 1/30 - How Does Terraform Work | Intro to IAC
  https://youtu.be/s5fwSG_00P8
- written a blog:
  https://medium.com/@250840123023manan/infrastructure-as-code-manual-to-automation-21182305b247

---

## Day 1 Summary
Today was focused on understanding how Terraform works internally and why Infrastructure as Code is a powerful approach for cloud provisioning.

Next, I will move forward with setting up Terraform locally and writing my first AWS Terraform configuration.

✅ Day 1 Completed
