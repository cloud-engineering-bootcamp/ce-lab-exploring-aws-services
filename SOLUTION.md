# Exploring AWS Services Lab - Solution

**Student Name:** [pragash]  
**Date Completed:** [07-07-26]

---

## Exercise 1: Console Navigation

### Part A: Service Discovery

**EC2 (Compute):**
- Purpose: [provides resizable compute capacity in the cloud]
- Screenshot: ![EC2 Dashboard](screenshots/console-navigation/ec2-dashboard.png)

**S3 (Storage):**
- Purpose: [is storage service]
- Screenshot: ![S3 Dashboard](screenshots/console-navigation/s3-dashboard.png)

**RDS (Database):**
- Purpose: [used for database in the cloud]
- Screenshot: ![RDS Dashboard](screenshots/console-navigation/rds-dashboard.png)

**VPC (Networking):**
- Purpose: [provides network isolation and security
   - Screenshot the VPC Dashboard]
- Screenshot: ![VPC Dashboard](screenshots/console-navigation/vpc-dashboard.png)

**IAM (Security):**
- Purpose: [It manages authentication and permissions]
- Screenshot: ![IAM Dashboard](screenshots/console-navigation/iam-dashboard.png)

### Part B: Console Features

**Lambda Category:** [compute category?]

**Pinned Services:**
![S3 Pinned](screenshots/console-navigation/s3-pinned.png)

**Recently Visited:**
![Recently Visited](screenshots/console-navigation/recently-visited.png)

**Region Selector:**
![Region Changed](screenshots/console-navigation/region-selector.png)
- Original region: [Europe paris]
- Changed to: [N.Virginia]
- Changed back: [Yes]

---

## Exercise 2: Service Categorization

### Completed Service Matrix:

| Category | Services | Primary Use Case |
|----------|----------|------------------|
| Compute | [List 3-5 services] | [Use cases] |
| Storage | [List 3-5 services] | [Use cases] |
| Database | [List 3-5 services] | [Use cases] |
| Networking | [List 3-5 services] | [Use cases] |
| Security | [List 3-5 services] | [Use cases] |
| Management | [List 3-5 services] | [Use cases] |

### Research Question Answers:

**1. What's the difference between EC2 and Lambda?**

[EC2 is a virtual server that I manage,Lambda is serverless code]

---

**2. When would you use S3 vs EBS?**

[Object storage for files, backups, and web content,block storage attached directly to an EC2 instance]

---

**3. What's the difference between RDS and DynamoDB?**

[Relational (SQL) database service for structured data, complex relationships, and transactions,Non-relational (NoSQL) service for high-performance, key-value data with flexible schemas.]

---

**4. Why do you need a VPC?**

[A VPC provides a logically isolated, private network environment where you control IP addressing, ]

---

**5. What does CloudWatch monitor?**

[CloudWatch monitors your entire AWS ecosystem by tracking performance metrics]

---

## Exercise 3: AWS CLI

### CLI Version:
```
[Paste output of: aws --version]
```

### Configuration:
```
[Paste output of: aws configure list]
```

### CLI Outputs:

See attached `cli-outputs.txt` file for all command outputs.

**Key findings:**
- My AWS Account ID: [aws-cli/2.35.9 Python/3.14.5 Windows/11 exe/AMD64]
- Default region: [eu-west-3]
- Number of regions available: [34]

---

## Exercise 4: Pricing Research

### Pricing Worksheet:

**1. EC2 t3.micro (Linux, us-east-1):**
- On-Demand: $0.0094 per hour
- Monthly (730 hours): $15,86
- Free Tier eligible: [Yes]
- Free Tier details: [750/month free]

**2. S3 Standard Storage:**
- 100 GB monthly cost: $11.30
- Free Tier: First 100 GB free for 12 months
- Cost per GB: $2,30

**3. RDS db.t3.micro (MySQL):**
- Monthly cost: $170,20
- Storage (20 GB): $0.115
- Total: $2.30
- Free Tier eligible: [Yes]

**4. Data Transfer OUT:**
- 100 GB cost: $9
- First 100 GB free per month

### AWS Pricing Calculator Estimate:

![Pricing Calculator](screenshots/pricing-calculator.png)

**Estimate Link:** [Paste your estimate link here]

**Total Estimated Monthly Cost:** $______

---

## Exercise 5: Documentation Hunt

### EC2 Instance Types:
- Documentation URL: [(https://eu-west-3.console.aws.amazon.com/console/home?nc2=h_si&src=header-signin&region=eu-west-3)]
- t3.medium vCPUs: 2
- t3.medium memory: 4 GB

### S3 Storage Classes:
- Documentation URL: [https://eu-west-3.console.aws.amazon.com/s3/get-started?region=eu-west-3]
- All storage classes:
  1. [S3 Intelligent-Tiering]
  2. [S3 Standard-Infrequent Access]
  3. [S3 One Zone-Infrequent Access]
  4. [S3 Glacier Instant Retrieval, S3 Glacier Flexible Retrieval, S3 Glacier Deep Archive]
- Cheapest for archive: [S3 Glacier Deep Archive]

### IAM Best Practices:
- Documentation URL: [(https://aws.amazon.com/iam/resources/best-practices/)]
- Three best practices:
  1. [MFA]
  2. [Principle of Least Privilege]
  3. [Use Temporary Credentials]

### Free Tier Limits:
- Documentation URL: https://aws.amazon.com/free/
- EC2 t2.micro hours/month:750 hours per month
- S3 storage free: 5 GB

---

## Exercise 6: Regions and Availability Zones

### Your Current Region:
- Region Name: [Europe,paris]
- Region Code: [eu-west-3]
- Number of AZs: "34"

### Concept Questions:

**What is the difference between a Region and an Availability Zone?**

[AWS Region is a physical, geographic location around the world and Availability Zone is a logical data center or a group of one or more physical data centers within that Region  ]

---

**Why does AWS have multiple regions?**

[They help meet regulatory and compliance requirements regarding data sovereignty and where data must be stored and allow you to place resources closer to your end users to reduce latency.]

---

**How many Availability Zones does each region typically have?**

[Each AWS Region consists of a minimum of three, isolated, and physically separate Availability Zones]

---

**Can you deploy resources in multiple regions simultaneously?**

[Yes, you can deploy resources in multiple regions simultaneously.]

---

### Region Selection Analysis:

| Scenario | Best Region | Reasoning |
|----------|-------------|-----------|
| Serving users primarily in Europe | [eu-west-1 (Ireland) or eu-central-1 (Frankfurt)] | [These regions offer the best balance of speed and availability for European users.] |
| Lowest cost for non-critical workloads | [us-east-1 (N. Virginia)] | [These regions are typically the cheapest for most AWS services] |
| GDPR compliance required | [Any EU Region] | [You can store customer data in any European region] |
| Serving users in Asia-Pacific | [ap-southeast-1 (Singapore) or ap-south-1 (Mumbai)] | [These are frequently recommended for providing efficient coverage for the Asia-Pacific region.] |
| Need newest AWS services | [us-east-1 (N. Virginia)] | [New AWS services are typically launched in this region first before being rolled out to other regions.] |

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

[the cost of the cloud usage]

---

**Which AWS service are you most excited to learn about?**

[Cost management]

---

**How comfortable do you feel navigating the AWS Console now?**

[Your answer: Scale 1-10 and why _ 5 and im very new to AWS]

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

**Completed By:** [Pragash KUMARAVEL]  
**Date:** [07-07-26]
