---
title: "Week 2 Worklog"
date: 2026-10-05
weight: 2
chapter: false
pre: " <b> 1.2. </b> "
---

### Week 2 Objectives

- Understand the benefits of cloud computing and shared responsibility.
- Track costs, manage permissions and practise launching EC2 instances.
- Distinguish administrator access from the permissions an application needs on EC2.

### Tasks to be carried out this week

| Day | Task | Start Date | Completion Date | Reference Material |
| :---: | --- | :---: | :---: | --- |
| Mon | - Start AWS Cloud Practitioner Essentials on Skill Builder.<br>&emsp;+ Module 1 · Introduction to the Cloud.<br>&emsp;+ Cloud benefits and customer responsibilities.<br>- Identify the training assessment topics. | 05/10/2026 | 05/10/2026 | [AWS Skill Builder](https://skillbuilder.aws/learn/94T2BEN85A/aws-cloud-practitioner-essentials)<br>[Cloud advantages](https://docs.aws.amazon.com/whitepapers/latest/aws-overview/six-advantages-of-cloud-computing.html)<br>[Shared Responsibility Model](https://aws.amazon.com/compliance/shared-responsibility-model/)<br>[AWS Support](https://docs.aws.amazon.com/awssupport/latest/user/aws-support-plans.html) |
| Tue | - Study Billing & Cost Management with Head in the Cloud.<br>&emsp;+ Practise setting a budget threshold with email notification.<br>&emsp;+ Review spending anomalies and support options for incidents. | 06/10/2026 | 06/10/2026 | [Head in the Cloud · HCMUTE](https://docs.google.com/spreadsheets/d/1dEtP3sYTaaOk0xDScSW3qLZTFD5DSaxsFkm8utMNKKQ/edit?gid=0#gid=0)<br>[FCAJ · AWS Budgets](https://000007.awsfcaj.com/)<br>[Video · Cost budget](https://www.youtube.com/watch?v=sd_KCcZOou0&list=PLahN4TLWtox2a3vElknwzU_urND8hLn1i&index=16)<br>[AWS Cost Explorer](https://aws.amazon.com/aws-cost-management/aws-cost-explorer/)<br>[Cost Anomaly Detection](https://docs.aws.amazon.com/cost-management/latest/userguide/manage-ad.html) |
| Wed | - Study IAM users, groups, roles and policies.<br>&emsp;+ Read a policy by action, resource, condition and effect.<br>&emsp;+ Explore how an application gets temporary credentials through a role.<br>&emsp;+ Consider permissions for an application calling a Bedrock model. | 07/10/2026 | 07/10/2026 | [FCAJ · IAM](https://000002.awsfcaj.com/)<br>[Video · Check permissions](https://www.youtube.com/watch?v=b3K5T69ZddE&list=PLahN4TLWtox2a3vElknwzU_urND8hLn1i&index=204)<br>[IAM · Least Privilege](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html)<br>[IAM evaluation](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_evaluation-logic.html)<br>[AWS STS](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_temp.html)<br>[Bedrock IAM](https://docs.aws.amazon.com/bedrock/latest/userguide/security-iam.html) |
| Thu | - Study Module 2 · Compute in the Cloud.<br>&emsp;+ Choose an AMI and an EC2 instance type.<br>&emsp;+ Compare on-demand pricing, commitments and Spot.<br>&emsp;+ Identify which data may be lost when the instance stops. | 08/10/2026 | 08/10/2026 | [AWS Skill Builder](https://skillbuilder.aws/learn/94T2BEN85A/aws-cloud-practitioner-essentials)<br>[Video · EC2 types](https://www.youtube.com/watch?v=e7XeKdOVq40&list=PLahN4TLWtox2a3vElknwzU_urND8hLn1i&index=73)<br>[EC2 pricing](https://aws.amazon.com/ec2/pricing/)<br>[Video · Instance store](https://www.youtube.com/watch?v=6IHNDJ85aoQ&list=PLahN4TLWtox2a3vElknwzU_urND8hLn1i&index=76) |
| Fri | - Follow the EC2 lab using a key pair, security group, SSH, EBS and an IAM role.<br>&emsp;+ Compare stopping with terminating an instance.<br>&emsp;+ Explore Session Manager as an administrative access option. | 09/10/2026 | 09/10/2026 | [FCAJ · EC2](https://000004.awsfcaj.com/)<br>[FCAJ · IAM Role for EC2](https://000048.awsfcaj.com/)<br>[Video · EBS](https://www.youtube.com/watch?v=hKr_TfGP7NY&list=PLahN4TLWtox2a3vElknwzU_urND8hLn1i&index=75)<br>[Session Manager](https://docs.aws.amazon.com/systems-manager/latest/userguide/session-manager.html) |

### Week 2 Achievements

- I started reviewing **modules 1–7, 9 and 11** for the training assessment. I varied one requirement in a practice question at a time and explained whether it changed my answer.

- On 6 October I set up an email alert in **AWS Budgets**. I learned why a budget threshold can be misleading. The alert I configured tells me when to check my spending. It does not stop running resources.

- For an unexpected increase in lab costs, I would use **Cost Explorer** to identify the service and Region. **AWS Budgets** tracks my chosen thresholds. **AWS Cost Anomaly Detection** looks for spending that departs from historical patterns even if the total is still within budget.

- Exploring a server used for only a few hours a week with ChatGPT helped me separate compute hours from storage duration. EBS can still incur charges after a stop. On termination, the outcome depends on each volume’s deletion setting.

- My question about **IAM roles** was how an EC2 application could read S3 images without storing personal keys on the instance.

    - A trust policy determines who can assume the role. Permission policies define its allowed actions. An instance profile associates the role with EC2, and the SDK can use temporary credentials issued by AWS STS.
    - For an application reading images from one prefix, I would scope `s3:GetObject` to those objects. Deleting images or administering the bucket is outside that task.

- For an `AccessDenied` response, I would check the caller, action, resource and conditions. An applicable explicit deny overrides an allow. That gives me a way to narrow down the issue before requesting more permissions.

- I could translate an application’s needs into EC2 settings.

    - The AMI supplies the initial system image, the instance type determines CPU and memory, and EBS provides block storage. I would favour compute-optimised instances for CPU-heavy work and memory-optimised instances for large in-memory datasets.
    - AWS operates the underlying infrastructure. On EC2, I still manage the guest operating system, software updates and network access.

- For SSH, I check the port and allowed source. With **Systems Manager Session Manager** configured, administrators can open an IAM-authorised session without exposing SSH to the internet. I would verify the SSM Agent, instance permissions and connectivity to the service endpoints.

- My choice of pricing model depends on how much of the load is predictable.

    - On-Demand suits a short lab. Spot suits work that tolerates interruptions. For steady baseline usage, I would compare a Savings Plans spending commitment with the coverage of Reserved Instances.
    - Instance store data can be lost when an instance stops. I would copy any results I need to durable storage first.
