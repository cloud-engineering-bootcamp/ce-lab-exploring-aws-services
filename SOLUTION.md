# Exploring AWS Services Lab - Solution

**Student Name:** [Ahmet Erdogan]  
**Date Completed:** [02.02.2026]

---

## Exercise 1: Console Navigation

### Part A: Service Discovery

**EC2 (Compute):**
- Purpose: [EC2 provides servers, you are responsible for the OS. Whereas Lambda is "serverless". You upload the code, AWS handles the rest.]
- Screenshot: ![EC2 Dashboard](<img width="1600" height="571" alt="image" src="https://github.com/user-attachments/assets/50288dc2-b737-437f-a48a-869fc436579c" />
)

**S3 (Storage):**
- Purpose: [ I would use the S3 in case I wanted the files visible for all on web. EBS is offers higher speed and lower latency, although lacks the accessability.]
- Screenshot: ![S3 Dashboard](<img width="1257" height="666" alt="image" src="https://github.com/user-attachments/assets/d450229a-9b06-4bf4-8d2a-5f9e653e8b59" />
)

**RDS (Database):**
- Purpose: [RDS is for complex inqueries and data that requires stricht schema. DynamoDB is for massive scales of data processing and is unable to handle complex inqueries as good as RDS.]
- Screenshot: ![RDS Dashboard](<img width="1600" height="626" alt="image" src="https://github.com/user-attachments/assets/e7cbd2df-cb78-4ce9-b1d5-c264f3a2f490" />
)

**VPC (Networking):**
- Purpose: [Without a VPC the resources would be sitting on the internet. It acts as a private subnet and ensures for higher grades of security.]
- Screenshot: ![VPC Dashboard](<img width="1600" height="618" alt="image" src="https://github.com/user-attachments/assets/470a19ca-6a60-4359-8532-321b0b8e7c94" />
)

**IAM (Security):**
- Purpose: [It monitors metrics, logs and alarms.]
- Screenshot: ![IAM Dashboard](<img width="1600" height="694" alt="image" src="https://github.com/user-attachments/assets/2b8f0e65-a988-41a6-9b95-afc189f7525d" />
)

### Part B: Console Features

**Lambda Category:** [Compute]

**Pinned Services:**
![S3 Pinned](<img width="330" height="110" alt="image" src="https://github.com/user-attachments/assets/56d398bd-5762-4f39-b19d-e7b4d7e2a628" />
)

**Recently Visited:**
![Recently Visited](<img width="552" height="686" alt="image" src="https://github.com/user-attachments/assets/3af60e59-199f-43da-bdb3-3e97c230f4fc" />
)

**Region Selector:**
![Region Changed](<img width="578" height="708" alt="image" src="https://github.com/user-attachments/assets/ef1edaaf-b170-4864-92df-5fc49afa1046" />
)
- Original region: [us-east-1]
- Changed to: [us-west-2]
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

[EC2 provides servers, you are responsible for the OS. Whereas Lambda is "serverless". You upload the code, AWS handles the rest.]

---

**2. When would you use S3 vs EBS?**

[I would use the S3 in case I wanted the files visible for all on web. EBS is offers higher speed and lower latency, although lacks the accessability.]

---

**3. What's the difference between RDS and DynamoDB?**

[RDS is for complex inqueries and data that requires stricht schema. DynamoDB is for massive scales of data processing and is unable to handle complex inqueries as good as RDS.]

---

**4. Why do you need a VPC?**

[Without a VPC the resources would be sitting on the internet. It acts as a private subnet and ensures for higher grades of security.]

---

**5. What does CloudWatch monitor?**

[It monitors metrics, logs and alarms.]

---

## Exercise 3: AWS CLI

### CLI Version:
```
[<img width="1600" height="806" alt="image" src="https://github.com/user-attachments/assets/ffe8c331-683b-40eb-89b9-11608f0f2255" />
]
```

### Configuration:
```
[<img width="1600" height="806" alt="image" src="https://github.com/user-attachments/assets/3241d76e-b4c1-4c3b-913c-f42c85db44c7" />
]
```

### CLI Outputs:

See attached `cli-outputs.txt` file for all command outputs.

**Key findings:**
- My AWS Account ID: [<img width="1600" height="806" alt="image" src="https://github.com/user-attachments/assets/dc19668c-a55e-4c6e-938c-40dc720452ed" />
]
- Default region: [eu-west-2]
- Number of regions available: [<img width="1600" height="806" alt="image" src="https://github.com/user-attachments/assets/184c1475-7320-4d34-82dd-c44cfad41e5b" />
]

---

## Exercise 4: Pricing Research

### Pricing Worksheet:

**1. EC2 t3.micro (Linux, us-east-1):**
- On-Demand: $___0.011___ per hour
- Monthly (730 hours): $___1468.03___
- Free Tier eligible: [No]
- Free Tier details: [hours/month free]

**2. S3 Standard Storage:**
- 100 GB monthly cost: $_2.3_____
- Free Tier: First __30_ GB free for 12 months
- Cost per GB: $___0.08___

**3. RDS db.t3.micro (MySQL):**
- Monthly cost: $__59.46____
- Storage (20 GB): $______
- Total: $______
- Free Tier eligible: [Yes/No]

**4. Data Transfer OUT:**
- 100 GB cost: $__9____
- First __30_ GB free per month

### AWS Pricing Calculator Estimate:

![Pricing Calculator](screenshots/pricing-calculator.png)

**Estimate Link:** [Paste your estimate link here]

**Total Estimated Monthly Cost:** $______

---

## Exercise 5: Documentation Hunt

### EC2 Instance Types:
- Documentation URL: [URL]
- t3.medium vCPUs: ______
- t3.medium memory: ______ GB

### S3 Storage Classes:
- Documentation URL: [URL]
- All storage classes:
  1. [Class name]
  2. [Class name]
  3. [Class name]
  4. [Etc...]
- Cheapest for archive: [Class name]

### IAM Best Practices:
- Documentation URL: [URL]
- Three best practices:
  1. [Practice]
  2. [Practice]
  3. [Practice]

### Free Tier Limits:
- Documentation URL: [URL]
- EC2 t2.micro hours/month: ______
- S3 storage free: ______ GB

---

## Exercise 6: Regions and Availability Zones

### Your Current Region:
- Region Name: [e.g., US East (N. Virginia)]
- Region Code: [e.g., us-east-1]
- Number of AZs: _17_____

### Concept Questions:

**What is the difference between a Region and an Availability Zone?**

[AZ is a datacenter in a region]

---

**Why does AWS have multiple regions?**

[To ensure for the fastest speed and due to the compliance and data protection laws.]

---

**How many Availability Zones does each region typically have?**

[4-5]

---

**Can you deploy resources in multiple regions simultaneously?**

[Yes]

---

### Region Selection Analysis:

| Scenario | Best Region | Reasoning |
|----------|-------------|-----------|
| Serving users primarily in Europe | [region] | [Your reasoning] |
| Lowest cost for non-critical workloads | [region] | [Your reasoning] |
| GDPR compliance required | [region] | [Your reasoning] |
| Serving users in Asia-Pacific | [region] | [Your reasoning] |
| Need newest AWS services | [region] | [Your reasoning] |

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

**Completed By:** [Ahmet Erdogan]  
**Date:** [02.02.2026]
