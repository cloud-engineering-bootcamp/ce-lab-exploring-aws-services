# Exploring AWS Services Lab - Solution

**Student Name:** Mos
**Date Completed:** 20.04.2026

---

## Exercise 1: Console Navigation

### Part A: Service Discovery

**EC2 (Compute):**
- Purpose: Virtual servers in the cloud for running applications at any scale.
- Screenshot: ![EC2 Dashboard](screenshots/console-navigation/ec2-dashboard.png)

**S3 (Storage):**
- Purpose: Object storage for files, backups, and static assets with high durability.
- Screenshot: ![S3 Dashboard](screenshots/console-navigation/s3-dashboard.png)

**RDS (Database):**
- Purpose: Managed relational database service supporting for example MySQL, PostgreSQL.
- Screenshot: ![RDS Dashboard](screenshots/console-navigation/rds-dashboard.png)

**VPC (Networking):**
- Purpose: Isolated virtual network to securely connect and control AWS resources.
- Screenshot: ![VPC Dashboard](screenshots/console-navigation/vpc-dashboard.png)

**IAM (Security):**
- Purpose: Controls who can access which AWS services and resources via users, roles, and policies.
- Screenshot: ![IAM Dashboard](screenshots/console-navigation/iam-dashboard.png)

### Part B: Console Features

**Lambda Category:** Compute

**Pinned Services:**
![S3 Pinned](screenshots/console-navigation/s3-pinned.png)

**Recently Visited:**
![Recently Visited](screenshots/console-navigation/recently-visited.png)

**Region Selector:**
![Region Changed](screenshots/console-navigation/region-selector.png)
- Original region: us-east-1
- Changed to: us-west-2
- Changed back: Yes

---

## Exercise 2: Service Categorization

### Completed Service Matrix:

| Category | Services | Primary Use Case |
|----------|----------|------------------|
| Compute | EC2, Lambda, Elastic Beanstalk | Running applications, serverless functions, and web apps |
| Storage | S3, EFS, S3 Glacier | Object storage, file storage, and archiving |
| Database | Aurora and RDS, DynamoDB, ElastiCache | Relational, NoSQL, and in memory caching |
| Networking | VPC, CloudFront, Route 53 | Isolated cloud resources, content delivery, and DNS |
| Security | IAM, GuardDuty, Key Management Service | Access control, threat detection, and encryption |
| Management | CloudWatch, CloudTrail, CloudFormation | Monitoring, activity tracking, and infrastructure as code |

### Research Question Answers:

**1. What's the difference between EC2 and Lambda?**

EC2 provides virtual servers but we have to manage the infrastructure and it runs continuously. 

Lambda is serverless just upload the code and it runs only when triggered, with no server management.

---

**2. When would you use S3 vs EBS?**

S3 is used for storing files, images, backups and static assets that need to be accessed from anywhere. 

EBS on the other hand is a block storage attached directly to an EC2 instance, like an operating system drive.

---

**3. What's the difference between RDS and DynamoDB?**

RDS is a managed relational database, so SQL based, and it is best for structured data with relationships. 

DynamoDB is a NoSQL database and it is best for unstructured low latency data that needs to scale automatically.

---

**4. Why do you need a VPC?**

A VPC enables launching AWS resources in an isolated private network, giving full control over IP ranges, subnets, and security rules keeping your resources safe from public access.

---

**5. What does CloudWatch monitor?**

CloudWatch monitors AWS resources and applications by collecting metrics, logs, and events like CPU usage, memory, or application errors and can trigger alerts or even automated actions.

---

## Exercise 3: AWS CLI

### CLI Version:
```
aws-cli/2.32.24 Python/3.13.11 Darwin/24.6.0 source/arm64
```

### Configuration:
```
NAME       : VALUE                    : TYPE             : LOCATION
profile    : <not set>                : None             : None
access_key : ****************PHEO     : shared-credentials-file : 
secret_key : ****************14uX     : shared-credentials-file : 
region     : us-east-1                : config-file      : ~/.aws/config
```

### CLI Outputs:

See attached `cli-outputs.txt` file for all command outputs.

**Key findings:**
- My AWS Account ID: 120822896302
- Default region: us-east-1
- Number of regions available: 17

---

## Exercise 4: Pricing Research

### Pricing Worksheet:

**1. EC2 t3.micro (Linux, us-east-1):**
- On-Demand: $0.0104 per hour
- Monthly (730 hours): $7.592
- Free Tier eligible: Yes
- Free Tier details: 750 hours/month free

**2. S3 Standard Storage:**
- 100 GB monthly cost: $2.3
- Free Tier: First 5 GB free for 12 months
- Cost per GB: $0.023

**3. RDS db.t3.micro (MySQL):**
- Monthly cost: $24.82
- Storage (20 GB): $4.60
- Total: $29.42
- Free Tier eligible: Yes

**4. Data Transfer OUT:**
- 100 GB cost: $5 - $9 depends on the region
- First 100 GB free per month

### AWS Pricing Calculator Estimate:

![Pricing Calculator](screenshots/pricing-calculator.png)

**Estimate Link:** https://us-east-1.console.aws.amazon.com/costmanagement/home#/pricing-calculator/saved-estimates/workload-estimate/547dd023-dc74-45ea-819f-9928938de2d9/s3-workload

**Total Estimated Monthly Cost:** $0,47 for a simple object data storage with 20 Gb and 1000 requests per month  

---

## Exercise 5: Documentation Hunt

### EC2 Instance Types:
- Documentation URL: https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/instance-types.html
- t3.medium vCPUs: 2
- t3.medium memory: 4 GB

### S3 Storage Classes:
- Documentation URL: https://aws.amazon.com/s3/storage-classes/
- All storage classes:
  1. S3 Standard
  2. S3 Intelligent-Tiering
  3. S3 Express One Zone
  4. S3 Standard-Infrequent Access (S3 Standard-IA)
  5. S3 One Zone-Infrequent Access (S3 One Zone-IA)
  6. S3 Glacier Instant Retrieval
  7. S3 Glacier Flexible Retrieval (formerly S3 Glacier)
  8. S3 Glacier Deep Archive
- Cheapest for archive: S3 Glacier Deep Archive

### IAM Best Practices:
- Documentation URL: https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html
- Three best practices:
  1. Require multi-factor authentication (MFA), add an extra layer of security.
  2. Apply least-privilege permissions, only grant the minimum permissions needed to perform a task.
  3. Regularly review and remove unused users, roles, permissions, policies, and credentials to reduce risk.

### Free Tier Limits:
- Documentation URL: https://aws.amazon.com/free/
- EC2 t2.micro hours/month: 750
- S3 storage free: 5 GB

---

## Exercise 6: Regions and Availability Zones

### Your Current Region:
- Region Name: US East (N. Virginia)
- Region Code: us-east-1
- Number of AZs: 6

### Concept Questions:

**What is the difference between a Region and an Availability Zone?**

A Region is a geographic area (e.g. Frankfurt - N. Virginia) that contains multiple 
Availability Zones. An Availability Zone is one or more physical data centers within 
that region, each with independent power, cooling, and networking.

---

**Why does AWS have multiple regions?**

To allow users to deploy applications closer to their end users for lower latency, 
meet data residency and compliance requirements for example. GDPR in Europe, and provide 
geographic disaster recovery options.

---

**How many Availability Zones does each region typically have?**

Most regions have 3 Availability Zones, though some larger regions like US East 
(N. Virginia) have up to 6. AWS requires a minimum of 3 AZs per region.

---

**Can you deploy resources in multiple regions simultaneously?**

Yes. AWS allows you to deploy resources across multiple regions at the same time. 

This is commonly used for high availability, disaster recovery, and serving users 
globally. 

---

### Region Selection Analysis:

| Scenario | Best Region | Reasoning |
|----------|-------------|-----------|
| Serving users primarily in Europe | eu-west-1 (Ireland) | Central location, low latency for European users |
| Lowest cost for non-critical workloads | us-east-1 (N. Virginia) | Largest AWS region, historically lowest pricing |
| GDPR compliance required | eu-central-1 (Frankfurt) | Data stays within EU borders, meets GDPR requirements |
| Serving users in Asia-Pacific | ap-northeast-1 (Tokyo) | Major AWS hub with broad coverage across Asia-Pacific |
| Need newest AWS services | us-east-1 (N. Virginia) | New services always launch here first |

---

## Bonus Challenges

### Challenge 1: Cost Estimate

**Architecture:**
- 1x t3.medium EC2 (24/7)
- 1x db.t3.micro RDS (24/7)
- 50 GB S3
- 100 GB data transfer

**Estimated Monthly Cost:** $______

**Calculator Link:** [URL]

---

### Challenge 2: Service Comparison

| AWS | Azure | GCP |
|-----|-------|-----|
| EC2 | [Azure service] | [GCP service] |
| S3 | [Azure service] | [GCP service] |
| RDS | [Azure service] | [GCP service] |
| Lambda | [Azure service] | [GCP service] |

---

### Challenge 3: CLI Advanced

[Paste outputs of advanced commands here]

---

## Reflection

**What surprised you most about AWS services?**

AWS gets very granular, with multiple storage classes, database types, and networking options for different needs.

---

**Which AWS service are you most excited to learn about?**

Lambda and DynamoDB, they at cost efficient. 

---

**How comfortable do you feel navigating the AWS Console now?**

8/10, still feel that some features are hidden and not very obvisous at first. 

---

## Checklist

- [x] All service dashboards visited and documented
- [x] All CLI commands executed successfully
- [x] All pricing research completed
- [x] All documentation URLs found
- [x] Region analysis completed
- [x] All screenshots captured
- [x] All questions answered
- [x] Work committed to Git
- [x] Pull request created

---

**Completed By:** Mos
**Date:** 20.04.2026
