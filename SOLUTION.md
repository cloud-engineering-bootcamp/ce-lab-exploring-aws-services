# Exploring AWS Services Lab - Solution

**Student Name:** Adnan Nooruddin 
**Date Completed:** 07.07.2026

---

## Exercise 1: Console Navigation

### Part A: Service Discovery

**EC2 (Compute):**
- Purpose: Amazon EC2 is an AWS service that lets you create and use virtual computer in the cloud.
- Screenshot: ![EC2 Dashboard](screenshots/console-navigation/ec2-dashboard.png)

**S3 (Storage):**
- Purpose: Amazon S3 is an AWS service use to store and manage files in the cloud
- Screenshot: ![S3 Dashboard](screenshots/console-navigation/s3-dashboard.png)

**RDS (Database):**
- Purpose: Amazon RDS is an AWS service used to store and manage structured data in a database
- Screenshot: ![RDS Dashboard](screenshots/console-navigation/rds-dashboard.png)

**VPC (Networking):**
- Purpose: Amazon VPC is an AWS service used to create own private network in the cloud
- Screenshot: ![VPC Dashboard](screenshots/console-navigation/vpc-dashboard.png)

**IAM (Security):**
- Purpose: AWS IAM is used to manage who can access your AWS account and what they are allowed to do
- Screenshot: ![IAM Dashboard](screenshots/console-navigation/iam-dashboard.png)

### Part B: Console Features

**Lambda Category:** Lamda belongs to the compute category

**Pinned Services:**
![S3 Pinned](screenshots/console-navigation/s3-pinned.png)

**Recently Visited:**
![Recently Visited](screenshots/console-navigation/recently-visited.png)

**Region Selector:**
![Region Changed](screenshots/console-navigation/region-selector.png)
- Original region: Europe - Stockholm eu-north-1
- Changed to: US - Oregon us-west-2
- Changed back: Yes

---

## Exercise 2: Service Categorization

### Completed Service Matrix:

| Category       | Services                                                                     | Primary Use Case                                                                                            |
| -------------- | ---------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- |
| **Compute**    | **EC2, Lambda, ECS, Elastic Beanstalk, Lightsail**                           | Run applications, host websites, execute code without servers, and manage containers.                       |
| **Storage**    | **S3, EBS, EFS, Glacier, FSx**                                               | Store files, backups, application data, databases, and long-term archived data.                             |
| **Database**   | **RDS, DynamoDB, Aurora, Redshift, ElastiCache**                             | Store structured data, NoSQL data, analytics data, and improve application performance with caching.        |
| **Networking** | **VPC, Route 53, CloudFront, API Gateway, Elastic Load Balancing**           | Create private networks, manage domains, deliver content faster, connect APIs, and distribute traffic.      |
| **Security**   | **IAM, Cognito, KMS, WAF, Shield**                                           | Manage user permissions, authenticate users, encrypt data, and protect applications from attacks.           |
| **Management** | **CloudWatch, CloudFormation, CloudTrail, Systems Manager, Trusted Advisor** | Monitor resources, automate infrastructure, track account activity, manage servers, and optimize AWS usage. |


### Research Question Answers:

**1. What's the difference between EC2 and Lambda?**
EC2 is used when you need a server that runs continously. Lamda is used when you want to run code automatically without managing a server
---

**2. When would you use S3 vs EBS?**
S3 is used for storing files and backups, EBS is use as the disk storage attached to an EC2 Server

---

**3. What's the difference between RDS and DynamoDB?**

RDS is a SQL database and DynamoDB is a NoSQL database

---

**4. Why do you need a VPC?**

VPC is a own private network in AWS that lets securely connect, organize and control access to cloud resources.

---

**5. What does CloudWatch monitor?**
CloudWatch is AWS's monitoring service that watches resources, collect data, detect problems and send alerts when something needs attention
---

## Exercise 3: AWS CLI

### CLI Version:
```
aws-cli/2.34.64 Python/3.14.5 Darwin/24.6.0 exe/arm64
```

### Configuration:
```
NAME       : VALUE                    : TYPE             : LOCATION
profile    : <not set>                : None             : None
access_key : ****************T5X7     : shared-credentials-file : 
secret_key : ****************Ya2V     : shared-credentials-file : 
region     : us-east-1                : config-file      : ~/.aws/config
```

### CLI Outputs:

See attached `cli-outputs.txt` file for all command outputs.

**Key findings:**
- My AWS Account ID: 128529977749
- Default region: us-east-1
- Number of regions available: 17

---

## Exercise 4: Pricing Research

### Pricing Worksheet:

**1. EC2 t3.micro (Linux, us-east-1):**
- On-Demand: $0.0104 per hour
- Monthly (730 hours): $ 7.59 per month
- Free Tier eligible: Yes
- Free Tier details: 750 instance hours/month free

**2. S3 Standard Storage:**
- 100 GB monthly cost: $ 2.30 per month
- Free Tier: First 5 GB free for 12 months
- Cost per GB: $0.023

**3. RDS db.t3.micro (MySQL):**
- Monthly cost: $ 21.90
- Storage (20 GB): $2.30
- Total: $24.20
- Free Tier eligible: Yes

**4. Data Transfer OUT:**
- 100 GB cost: $9.00
- First 100 GB free per month

### AWS Pricing Calculator Estimate:

![Pricing Calculator](screenshots/pricing-calculator.png)

**Estimate Link:** | Service                          | Monthly Cost     |
| -------------------------------- | ---------------- |
| EC2 t3.micro                     | $7.59            |
| S3 Standard Storage (100 GB)     | $2.30            |
| RDS db.t3.micro + 20 GB Storage  | $24.20           |
| Data Transfer OUT (100 GB)       | $9.00            |
| **Total Estimated Monthly Cost** | **$43.09/month** |


**Total Estimated Monthly Cost:** $43.09

---

## Exercise 5: Documentation Hunt

### EC2 Instance Types:
- Documentation URL: https://aws.amazon.com/ec2/instance-types
- t3.medium vCPUs: 2
- t3.medium memory: 4 GB

### S3 Storage Classes:
- Documentation URL: https://aws.amazon.com/s3/storage-classes/
- All storage classes:
  1. S3 standard
  2. S3 intelligent-tiering
  3. S3 standard-IA
  4. S3 one zone-IA
- Cheapest for archive: S3 Glacier Deep Archive

### IAM Best Practices:
- Documentation URL: (https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html)
- Three best practices:
  1. Enable MFA
  2. Give users and apps only permission they need to perform their task
  3. do not use the root user for daily tasks

### Free Tier Limits:
- Documentation URL: (https://aws.amazon.com/free)
- EC2 t2.micro hours/month: 750
- S3 storage free: 5 GB 

---

## Exercise 6: Regions and Availability Zones

### Your Current Region:
- Region Name: Europe Stockholm
- Region Code: eu-north-1
- Number of AZs: 3

### Concept Questions:

**What is the difference between a Region and an Availability Zone?**

A Region is a large geographical area, while an Availability Zone is a separate data center location inside that Region used to improve reliability and availability.

---

**Why does AWS have multiple regions?**

AWS has multiple Regions so businesses can run applications closer to users, improve reliability, meet legal requirements, and provide better performance worldwide.

---

**How many Availability Zones does each region typically have?**

3 or more AZs

---

**Can you deploy resources in multiple regions simultaneously?**

Yes, AWS lets you deploy resources across multiple Regions simultaneously, but each Region is managed independently.

---

### Region Selection Analysis:

| Scenario                                   | Best Region                                                  | Reasoning                                                                                          |
| ------------------------------------------ | ------------------------------------------------------------ | -------------------------------------------------------------------------------------------------- |
| **Serving users primarily in Europe**      | **Europe (Frankfurt) - `eu-central-1`**                      | Provides low latency for European users and is located close to the target audience.               |
| **Lowest cost for non-critical workloads** | **US East (N. Virginia) - `us-east-1`**                      | Usually one of the lowest-cost AWS Regions and often receives new pricing benefits first.          |
| **GDPR compliance required**               | **Europe (Frankfurt) - `eu-central-1`** or another EU Region | Keeps data within the European Union, helping organizations meet GDPR data residency requirements. |
| **Serving users in Asia-Pacific**          | **Asia Pacific (Singapore) - `ap-southeast-1`**              | Provides good connectivity and low latency for many Asia-Pacific users.                            |
| **Need newest AWS services**               | **US East (N. Virginia) - `us-east-1`**                      | AWS often launches new services and features in this Region first.                                 |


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

[Your answer]

---

**Which AWS service are you most excited to learn about?**

[Your answer]

---

**How comfortable do you feel navigating the AWS Console now?**

[Your answer: Scale 1-10 and why]

---

## Checklist

- [ ] All service dashboards visited and documented
- [ ] All CLI commands executed successfully
- [ ] All pricing research completed
- [ ] All documentation URLs found
- [ ] Region analysis completed
- [ ] All screenshots captured
- [ ] All questions answered
- [ ] Work committed to Git
- [ ] Pull request created

---

**Completed By:** Adnan Nooruddin  
**Date:** 07.07.2026
