# Exploring AWS Services Lab - Solution

**Student Name:** Julio Aldana 
**Date Completed:** 07/06/2026

---

## Exercise 1: Console Navigation

### Part A: Service Discovery

**EC2 (Compute):**
- Purpose: It is a platform for creating, managing and monitoring virtual servers in the cloud, like virtual machines.
- Screenshot: ![EC2 Dashboard](screenshots/console-navigation/ec2-dashboard.png)

**S3 (Storage):**
- Purpose: Object storage service for storing and retrieve any amount of data from anywhere
- Screenshot: ![S3 Dashboard](screenshots/console-navigation/s3-dashboard.png)

**RDS (Database):**
- Purpose: It is a platform for creating databases with custom configurations.
- Screenshot: ![RDS Dashboard](screenshots/console-navigation/rds-dashboard.png)

**VPC (Networking):**
- Purpose: Allow to manage the networking settings, shows the regions where to connect to the AWS Services
- Screenshot: ![VPC Dashboard](screenshots/console-navigation/vpc-dashboard.png)

**IAM (Security):**
- Purpose: It is a platform to manage the access to the AWS account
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
| Compute | EC2, Lambda, Elastic Beanstalk | Running applications and cloud services |
| Storage | S3, EBS, EFS | Storage data |
| Database | RDS, DynamoDB, ElastiCache| Managing data with custom configurations |
| Networking | VPC, CloudFront, Route 53 | Connection of resources |
| Security | IAM, KMS, CloudTrail | Identity and access management |
| Management | CloudWatch, CouldFormation, Systems Manager | Monitoring cloud services |

### Research Question Answers:

**1. What's the difference between EC2 and Lambda?**

Lambda does not use servers to run the applications, it is more focused on the application itself (code)

---

**2. When would you use S3 vs EBS?**

S3 is used more for applications that need durable storage and more size. EBS is used more as a block storage, ideal to increase performance but reducing the volume of storage. 

---

**3. What's the difference between RDS and DynamoDB?**

RDS can be used when the data is highly structured and has relationships. 
DynamoDB is used more for fast performance applications, when the data can be model without many relationships.

---

**4. Why do you need a VPC?**

To access to the cloud services from some server. It is important to have control on switching regions in case a server is overloaded.

---

**5. What does CloudWatch monitor?**

It monitors performance and operational metrics of AWS Services and applications.

---

## Exercise 3: AWS CLI

### CLI Version:
```
aws-cli/2.35.11 Python/3.14.5 Windows/11 exe/AMD64
```

### Configuration:
```
NAME       : VALUE                    : TYPE             : LOCATION
profile    : <not set>                : None             : None
access_key : ****************DG3T     : shared-credentials-file : 
secret_key : ****************tzwJ     : shared-credentials-file : 
region     : us-east-1                : config-file      : ~/.aws/config
```

### CLI Outputs:

See attached `cli-outputs.txt` file for all command outputs.

**Key findings:**
- My AWS Account ID: AIDA4COT7F5XWDL6SF5LE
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
- 100 GB monthly cost: $ 2,30 USD
- Free Tier: First 5 GB free for 12 months
- Cost per GB: $0,023 USD

**3. RDS db.t3.micro (MySQL):**
- Monthly cost: $ 24.8200 USD
- Storage (20 GB): $ 4.60 USD
- Total: $4.60 USD
- Free Tier eligible: Yes

**4. Data Transfer OUT:**
- 100 GB cost: $ 2
- First 100 GB free per month

### AWS Pricing Calculator Estimate:

![Pricing Calculator](screenshots/pricing-calculator.png)

**Estimate Link:** https://calculator.aws/#/createCalculator/ec2-enhancement

**Total Estimated Monthly Cost:** $16.492 ($2.3 with Free Trial)

---

## Exercise 5: Documentation Hunt

### EC2 Instance Types:
- Documentation URL: https://docs.aws.amazon.com/ec2/latest/instancetypes/instance-types.html
- t3.medium vCPUs: 2
- t3.medium memory: 4 GB

### S3 Storage Classes:
- Documentation URL: https://docs.aws.amazon.com/s3/
- All storage classes:
  1. S3 Standard or S3 Express One Zone
  2. S3 Standard-IA or S3 One Zone-IA
  3. S3 Glacier
- Cheapest for archive: S3 Glacier

### IAM Best Practices:
- Documentation URL: https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html?icmpid=docs_iam_console
- Three best practices:
  1. Require multi-factor authentication (MFA)
  2. Use conditions in IAM policies to further restrict access
  3. Use permissions boundaries to delegate permissions management within an account

### Free Tier Limits:
- Documentation URL: https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/billing-free-tier.html?icmpid=docs_billing_hp-freetier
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

A region is a part of the world where AWS services are located. Availability Zone shows which of the regions are available for the customer.

---

**Why does AWS have multiple regions?**

To provide an efficient and powerful infrastructure, as well as meeting the legal requirements for data storage.

---

**How many Availability Zones does each region typically have?**

6

---

**Can you deploy resources in multiple regions simultaneously?**

Yes, but it must be configurated.

---

### Region Selection Analysis:

| Scenario | Best Region | Reasoning |
|----------|-------------|-----------|
| Serving users primarily in Europe | eu-north-1 | Preserve data in Europe is legally required |
| Lowest cost for non-critical workloads | us-east-1 | It is the less expensive server |
| GDPR compliance required | ap-northeast-3 | Personal data remains in EU, Ireland is one of the oldest and widely used in Europe |
| Serving users in Asia-Pacific | ca-central-1 | Reduce latency and increase performance if region is close geographically |
| Need newest AWS services | us-east-1 | This region launches new services and features |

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

That you can split the resources which gives you the chance to increase perfomance if you done it cleverly.

---

**Which AWS service are you most excited to learn about?**

EC2 for running applications. 

---

**How comfortable do you feel navigating the AWS Console now?**

7-10, as a beginner I consider I have made a quick ramp-up, but there is still to many things to learn

---

## Checklist

- [X] All service dashboards visited and documented
- [X] All CLI commands executed successfully
- [X] All pricing research completed
- [X] All documentation URLs found
- [X] Region analysis completed
- [X] All screenshots captured
- [X] All questions answered
- [X] Work committed to Git
- [X] Pull request created

---

**Completed By:** Julio Aldana 
**Date:** 07/06/2026
