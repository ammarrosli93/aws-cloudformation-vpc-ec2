# AWS Infrastructure Automation with AWS Cloudformation

## Overview

This project is a part of AWS re/Start Program's Lab Challenge where we need to configure AWS template using AWS Cloudformation. The code is written in YAML and it is a part of hands-on practice on Infrastructure as Code (IaC) modules rather than configure all the resources using AWS Management Console.

## Architecture

This template is created using as per Lab's Instruction below:

- **Amazon VPC** — an isolated virtual network for all resources
- **Internet Gateway** — attached to the VPC to allow outbound internet access
- **Security Group** — configured to allow SSH (port 22) access
- **Private Subnet** — a subnet within the VPC with no direct public route
- **Amazon EC2 Instance (t3.micro)** — deployed inside the private subnet

## Notes

- The EC2 instance is deployed in a **private subnet** by design — it is
  not intended to be accessed directly via SSH or RDP for this lab.
- All resources are created and destroyed as a single CloudFormation
  stack, ensuring consistent, repeatable deployments.

## Tech Stack

`AWS CloudFormation` `YAML` `Amazon VPC` `Amazon EC2`

## Prerequisites

Before deploying this template please make sure to have:

- A code editor eg. VSCode and with a YAML/Cloudformation linter installed.
- An **AWS Account** that have permission to deploy this template. You may check with your administrator for your IAM permissions.

## Deployment Instructions

There are two ways to deploy this template which are through AWS Management Console and AWS CLI

### 1. Using AWS Management Console

1. Log into **AWS Management Console** and use the search bar and look for **Cloudformation** and select it.
2. For the **Prerequisite - Prepare template** select **Choose an existing template**.
3. Then, for **Prerequisite - Prepare template** select **Upload a template file** then **Choose File** for your `template.yaml`
4. Name the stack (e.g., `ec2-vpc-template`) and click **Next**.
5. Proceed through the options and click **Submit**. Wait for the status to show `CREATE_COMPLETE`.

### 2. Using AWS CLI

### Option 2: Via AWS CLI

Run the following command in your terminal:

```bash
aws cloudformation create-stack \
  --stack-name ec2-vpc-template \
  --template-body file://template.yaml \
  --capabilities CAPABILITY_IAM
```

## Author

Muhammad Ammar Bin Rosli
[LinkedIn](https://www.linkedin.com/in/muhammad-ammarosli93/) | [GitHub](https://github.com/ammarrosli93)
