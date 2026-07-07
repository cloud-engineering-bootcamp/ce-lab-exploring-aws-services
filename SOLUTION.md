# Exploring AWS Services Lab - Solution

**Student Name:** Hafiz Abdul Quddus
**Date Completed:** 07-07-2026

---

## Exercise 1: Console Navigation

### Part A: Service Discovery

**EC2 (Compute):**

- Purpose: Amazon EC2 (Elastic Compute Cloud) provides virtual servers (called instances) to run application and workloads.
- Screenshot: ![EC2 Dashboard](screenshots/console-navigation/ec2-dashboard.png)

**S3 (Storage):**

- Purpose: AWS S3 (Simple Storage Service) provides secure, scalable, and highly available storage for storing and retrieving data.
- Screenshot: ![S3 Dashboard](screenshots/console-navigation/s3-dashboard.png)

**RDS (Database):**

- Purpose: Amazon RDS (Relational Database Service) is a managed database service that makes it easier to create, operate, and scale relational databases.
- Screenshot: ![RDS Dashboard](screenshots/console-navigation/rds-dashboard.png)

**VPC (Networking):**

- Purpose: Amazon VPC (Virtual Private Cloud) allows users to create a private and secure network environment inside AWS.
- Screenshot: ![VPC Dashboard](screenshots/console-navigation/vpc-dashboard.png)

**IAM (Security):**

- Purpose: AWS IAM (Identity and Access Management) manages access, and security for the AWS users and resources.
- Screenshot: ![IAM Dashboard](screenshots/console-navigation/iam-dashboard.png)

### Part B: Console Features

**Lambda Category:** Compute Service (Serverless Computing)

**Pinned Services:**
![S3 Pinned](screenshots/console-navigation/s3-pinned.png)

**Recently Visited:**
![Recently Visited](screenshots/console-navigation/recently-visited.png)

**Region Selector:**
![Region Changed](screenshots/console-navigation/region-selector.png)

- Original region: Frankfurt  eu-central-1
- Changed to: N. Virginia   us-east-1
- Changed back: No

---

## Exercise 2: Service Categorization

### Completed Service Matrix:

| Category   | Services                                    | Primary Use Case                                        |
| ---------- | ------------------------------------------- | ------------------------------------------------------- |
| Compute    | EC2, Lambda, Elastic Beanstalk              | Hosting a website or web application                    |
| Storage    | S3, EBS, EFS, Glacier                       | Storing files, application data                        |
| Database   | RDS, DynamoDB, ElastiCache                  | Storing and managing the application information        |
| Networking | VPC, CloudFront, Route 53                   | Connecting applications and controlling network traffic |
| Security   | IAM, KMS, CloudTrail                        | Protecting AWS resources and data                       |
| Management | CloudWatch, CloudFormation, Systems Manager | Monitoring and automating the AWS resources             |

### Research Question Answers:

**1. What's the difference between EC2 and Lambda?**

EC2 is a virtual server in the cloud. You can install software, run applications, and manage the server yourself. It is useful for websites, applications, and workloads that need to run continuously. Lambda is a serverless compute service. You only upload your code, and AWS runs it when an event happens. You do not manage any server. It is useful for short tasks, automation, and event-based work.

**Analogy:** EC2 is like renting a full computer, while Lambda is like running only a small piece of code when needed.

---

**2. When would you use S3 vs EBS?**

S3 is used to store files such as images, videos, documents, backups, and logs. It is best when you want to store data independently and access it from anywhere through the internet or applications. EBS is used as disk storage for an EC2 instance. It works like a hard drive attached to a virtual server. It is best for operating systems, applications, and databases running on EC2.

**In simple words:** Use S3 for file storage, and use EBS as the hard disk of an EC2 server.

---

**3. What's the difference between RDS and DynamoDB?**

RDS is a managed relational database service. It stores data in tables with rows and columns and supports SQL. It is useful for structured data, such as customer records, orders, payments, and banking systems. DynamoDB is a NoSQL database service. It is designed for very fast performance and large-scale applications. It is useful when data does not need a fixed table structure, such as gaming scores, mobile app data, and real-time applications.

**In simple words:** Use RDS for structured SQL data, and use DynamoDB for fast NoSQL data at large scale.

---

**4. Why do you need a VPC?**

A VPC is needed to create a private and secure network inside AWS. It allows you to control how AWS resources communicate with each other and with the internet. With a VPC, you can place web servers in public subnets and databases in private subnets. This improves security because users can access the website, but they cannot directly access the database.

**In simple words:** VPC works like your own private network in AWS.

---

**5. What does CloudWatch monitor?**

CloudWatch monitors AWS resources and applications. It checks performance, logs, and system activity. It can monitor EC2 CPU usage, network traffic, Lambda performance, RDS database performance, application logs, and alarms. It helps administrators know when something is wrong.

**In simple words:** CloudWatch watches your AWS services and alerts you when there is a problem

---

## Exercise 3: AWS CLI

### CLI Version:

```
Paste output of: aws --version

aws-cli/2.35.11 Python/3.14.5 Linux/5.15.167.4-microsoft-standard-WSL2 exe/x86_64.ubuntu.24
```

### Configuration:

```
Paste output of: aws configure list


NAME       : VALUE                    : TYPE             : LOCATION
profile    : <not set>                : None             : None
access_key : ****************6I6U     : shared-credentials-file : 
secret_key : ****************Pfe1     : shared-credentials-file : 
region     : us-east-1                : config-file      : ~/.aws/config
```

### CLI Outputs:

See attached `cli-outputs.txt` file for all command outputs.

**Key findings:**

- My AWS Account ID: 203637464233
- Default region: N. Virginia  us-east-1
- Number of regions available: 17

---

## Exercise 4: Pricing Research

### Pricing Worksheet:

**1. EC2 t3.micro (Linux, us-east-1):**

- On-Demand: $0.0104 per hour
- Monthly (730 hours): $7.59
- Free Tier eligible: Yes
- Free Tier details: 750 hours/month free for eligible account

**2. S3 Standard Storage:**

- 100 GB monthly cost: $2.30
- Free Tier: First 5 GB free for 12 months
- Cost per GB: $0.023/GB-month

**3. RDS db.t3.micro (MySQL):**

- Monthly cost: $12.41
- Storage (20 GB): $2.30
- Total: $14.71
- Free Tier eligible: Yes

**4. Data Transfer OUT:**

- 100 GB cost: $0.00
- First 100 GB free per month

### AWS Pricing Calculator Estimate:

![Pricing Calculator](screenshots/console-navigation/pricing-calculator.png)

**Estimate Link:** [calculator.aws/#/estimate?utm_source=chatgpt.com&amp;id=0dd31ef660e06c95e47bdf5be35f59929685b3e5](https://calculator.aws/#/estimate?utm_source=chatgpt.com&id=0dd31ef660e06c95e47bdf5be35f59929685b3e5)

**Total Estimated Monthly Cost:** $24.60

---

## Exercise 5: Documentation Hunt

### EC2 Instance Types:

- Documentation URL: [URL][aws.amazon.com/ec2/instance-types](https://aws.amazon.com/ec2/instance-types/)
- t3.medium vCPUs: 2
- t3.medium memory: 4 GB

### S3 Storage Classes:

- Documentation URL: [URL][aws.amazon.com/s3/storage-classes](https://aws.amazon.com/s3/storage-classes/)
- All storage classes:

  1. S3 Standard
  2. S3 Intelligent-Tiering
  3. S3 Standard-Infrequent Access (S3 Standard-IA)
  4. S3 One Zone-Infrequent Access (S3 One Zone-IA)
  5. S3 Glacier Instant Retrieval
  6. S3 Glacier Flexible Retrieval
  7. S3 Glacier Deep Archive
  8. S3 Express One Zone
- Cheapest for archive:  S3 Glacier Deep Archive

### IAM Best Practices:

- Documentation URL: [URL][docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html)
- Three best practices:

  1. Enable Multi-Factor Authentication (MFA)
  2. Apply least privilege permissions
  3. Use IAM roles instead of sharing access keys

### Free Tier Limits:

- Documentation URL: [URL][aws.amazon.com/free](https://aws.amazon.com/free/)
- EC2 t2.micro hours/month:  750 hours/month
- S3 storage free:  5 GB Amazon S3 Standard Storage

---

## Exercise 6: Regions and Availability Zones

### Your Current Region:

- Region Name: N. Virginia
- Region Code: us-east-1
- Number of AZs: 6

### Concept Questions:

**What is the difference between a Region and an Availability Zone?**

A Region is a separate geographical location where AWS has data centers (example: us-east-1). An Availability Zone (AZ) is one or more isolated data centers inside a Region.

---

**Why does AWS have multiple regions?**

AWS has multiple regions to:

- Provide faster service by keeping resources closer to users
- Improve availability and reliability
- Support disaster recovery
- Meet data storage and legal requirements of different countries

---

**How many Availability Zones does each region typically have?**

Each AWS Region typically has 3 or more Availability Zones. Some large regions have more depending on infrastructure needs.

---

**Can you deploy resources in multiple regions simultaneously?**

Yes. AWS allows deploying resources across multiple regions at the same time.

This is useful for:

- Global applications
- Better performance
- High availability
- Disaster recovery

Example: An application can run in the US region and Europe region together.

---

### Region Selection Analysis:

| Scenario                               | Best Region                | Reasoning                                                                                        |
| -------------------------------------- | -------------------------- | ------------------------------------------------------------------------------------------------ |
| Serving users primarily in Europe      | eu-central-1 (Frankfurt)   | Located in Europe, provides low latency for European users and strong regional coverage          |
| Lowest cost for non-critical workloads | us-east-1 (N. Virginia)    | One of the oldest and largest AWS regions, often has lower pricing and wide service availability |
| GDPR compliance required               | eu-central-1 (Frankfurt)   | Data remains within the EU region, helping meet GDPR data residency and compliance requirements  |
| Serving users in Asia-Pacific          | ap-southeast-1 (Singapore) | Provides better performance and lower latency for many Asia-Pacific users                        |
| Need newest AWS services               | us-east-1 (N. Virginia)    | AWS usually launches new services and features first in this region                              |

---

## Bonus Challenges: NA

### Challenge 1: Cost Estimate: NA

**Architecture:**

- 1x t3.medium EC2 (24/7)
- 1x db.t3.micro RDS (24/7)
- 50 GB S3
- 100 GB data transfer

**Estimated Monthly Cost:** $______

**Calculator Link:** [URL]

---

### Challenge 2: Service Comparison: NA

| AWS    | Azure           | GCP           |
| ------ | --------------- | ------------- |
| EC2    | [Azure service] | [GCP service] |
| S3     | [Azure service] | [GCP service] |
| RDS    | [Azure service] | [GCP service] |
| Lambda | [Azure service] | [GCP service] |

---

### Challenge 3: CLI Advanced: NA

[Paste outputs of advanced commands here]

---

## Reflection

**What surprised you most about AWS services?**

I was surprised by how many different services AWS provides and how they work together. Services like EC2, S3, RDS, VPC, and IAM allow users to build complete cloud solutions without managing physical hardware.

---

**Which AWS service are you most excited to learn about?**

I am most excited to learn about AWS Lambda because it allows running code without managing servers. Serverless computing is interesting because it automatically scales and reduces infrastructure management work.

---

**How comfortable do you feel navigating the AWS Console now?**

8/10

I feel more comfortable using the AWS Console because I can find services, explore regions, check pricing, and understand basic AWS resources. I still need more practice with advanced configurations, permissions, and real-world deployments.

---

## Checklist

- [X] All service dashboards visited and documented
- [X] All CLI commands executed successfully
- [X] All pricing research completed
- [X] All documentation URLs found
- [X] Region analysis completed
- [X] All screenshots captured
- [X] All questions answered
- [ ] Work committed to Git
- [ ] Pull request created

---

**Completed By:** Hafiz Abdul Quddus
**Date:** 07-07-2026
