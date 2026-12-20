---
title: "Week 8 Worklog"
date: 2026-11-16
weight: 8
chapter: false
pre: " <b> 1.8. </b> "
---

### Week 8 Objectives

- Learn to monitor a system, estimate cost and evaluate design choices.
- Explore migration strategies and infrastructure as code.
- Explain an architecture end to end and identify evidence for security, correct behaviour and recovery.

### Tasks to be carried out this week

| Day | Task | Start Date | Completion Date | Reference Material |
| :---: | --- | :---: | :---: | --- |
| Mon | - Review Module 10 on monitoring, compliance and governance.<br>&emsp;+ Select logs, metrics, dashboards, alarms and an SNS topic.<br>&emsp;+ Compare application signals with user-facing checks. | 16/11/2026 | 16/11/2026 | [AWS Skill Builder](https://skillbuilder.aws/learn/94T2BEN85A/aws-cloud-practitioner-essentials)<br>[FCAJ · CloudWatch](https://000008.awsfcaj.com/)<br>[CloudWatch Alarms](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/AlarmThatSendsEmail.html)<br>[CloudWatch Synthetics](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/CloudWatch_Synthetics_Canaries.html)<br>[DLQ alarms](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/dead-letter-queues-alarms-cloudwatch.html) |
| Tue | - Review Module 11 on pricing and support.<br>&emsp;+ Set AWS Pricing Calculator assumptions for Region, requests, storage and traffic.<br>&emsp;+ Identify support options and charges that may persist after a lab.<br>&emsp;+ Estimate token usage separately for on-demand summaries. | 17/11/2026 | 17/11/2026 | [AWS Skill Builder](https://skillbuilder.aws/learn/94T2BEN85A/aws-cloud-practitioner-essentials)<br>[AWS Pricing Calculator](https://calculator.aws/)<br>[AWS charges](https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/checklistforunwantedcharges.html)<br>[Emptying a bucket](https://docs.aws.amazon.com/AmazonS3/latest/userguide/empty-bucket.html)<br>[Bedrock pricing](https://aws.amazon.com/bedrock/pricing/) |
| Wed | - Review migration and Well-Architected concepts in Modules 12 and 13.<br>&emsp;+ Trace the data flows in an online shop diagram.<br>&emsp;+ Compare migration strategies, recovery objectives and failure points. | 18/11/2026 | 18/11/2026 | [AWS Migration Strategies](https://docs.aws.amazon.com/prescriptive-guidance/latest/large-migration-guide/migration-strategies.html)<br>[AWS CAF](https://aws.amazon.com/cloud-adoption-framework/)<br>[Migration tools](https://docs.aws.amazon.com/whitepapers/latest/aws-overview/migration-services.html)<br>[Six pillars](https://docs.aws.amazon.com/wellarchitected/latest/framework/definitions.html)<br>[AWS Architecture Icons](https://aws.amazon.com/architecture/icons/) |
| Thu | - Study CloudFormation, SAM and CDK.<br>&emsp;+ Compare infrastructure provisioning with application build, testing and deployment.<br>&emsp;+ Identify data that needs separate backup and a path back to a stable release. | 19/11/2026 | 19/11/2026 | [FCAJ · CloudFormation](https://000037.awsfcaj.com/)<br>[AWS SAM](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/what-is-sam.html)<br>[AWS CDK](https://docs.aws.amazon.com/cdk/v2/guide/home.html)<br>[RTO & RPO](https://docs.aws.amazon.com/wellarchitected/latest/reliability-pillar/rel_planning_for_recovery_objective_defined_recovery.html) |
| Fri | - Read a TypeScript CDK example and review proposed changes.<br>- Review FCAJ Workshop criteria using the six pillars.<br>&emsp;+ Identify test cases, demo evidence and cleanup order.<br>&emsp;+ Define review criteria for a model-generated summary. | 20/11/2026 | 20/11/2026 | [FCAJ · CDK](https://000038.awsfcaj.com/)<br>[CDK CLI](https://docs.aws.amazon.com/cdk/v2/guide/cli.html)<br>[AWS Well-Architected Tool](https://aws.amazon.com/well-architected-tool/)<br>[AWS Well-Architected](https://aws.amazon.com/architecture/well-architected/)<br>[FCAJ · Workshop](https://hcm-rules.awsfcaj.com/3-project/)<br>[Bedrock evaluations](https://docs.aws.amazon.com/bedrock/latest/userguide/evaluation.html) |

### Week 8 Achievements

- I revisited the online store diagram with a specific problem. The customer had placed an order but the page still showed **“Processing”**. I followed the request from the browser through CloudFront and the API to the order record. For queued work I marked when the system accepted the request and when it saved the order.

- I could choose metrics according to the operational question.

    | Service | Metric | Follow-up check |
    | --- | --- | --- |
    | EC2 | CPUUtilization | Is high CPU usage brief or sustained? |
    | Lambda | Errors, Duration | Which invocation failed or approached its timeout? |
    | SQS | ApproximateAgeOfOldestMessage | Are messages waiting because input rose or processing slowed? |

- I understood how to configure a CloudWatch alarm.

    - Choose the metric, period, threshold and required data points, then configure SNS notifications.
    - I distinguished OK, ALARM and INSUFFICIENT_DATA. Missing observations need investigation before I can call a system healthy.

- I used the **six AWS Well-Architected pillars** to review this order flow.

    - **Operational Excellence.** Can a request ID trace the order from the API to the write? Who responds to an alarm and which procedure should they follow?
    - **Security.** Only authorised users should see the order. Logs need enough context for diagnosis without sensitive payment details.
    - **Reliability.** If the customer retries after losing connectivity, the system should recognise the request and avoid a duplicate order.
    - **Performance Efficiency.** I would compare p95 API latency with query time to locate the slow step before adding capacity. The p95 is the time within which 95% of measured requests complete.
    - **Cost Optimization.** I would compare cost per successful order, including retries, log storage and data transfer.
    - **Sustainability.** Can the application reduce repeated work, bytes read and idle resources while meeting response time requirements?

- For an **AWS Pricing Calculator** example, I assumed 1,000 page views a day and three API calls per view. Over 30 days that makes **90,000 API calls**. If each invokes a 256 MB Lambda for 200 ms, the estimated compute usage is **4,500 GB-seconds**.

- To estimate the Amazon Bedrock cost of generating summaries, I separated requests for a summary from total page views. Each model call needs its own input and output token estimate.

- I could explain how the deployment tools fit together.

    - CloudFormation manages stacks. SAM simplifies serverless definitions. CDK uses constructs to generate CloudFormation templates.
    - In the TypeScript example, I identified where to inspect the generated template with `cdk synth` and review proposed changes with `cdk diff`.

- I used a hypothetical outage to distinguish **RTO and RPO**. If an outage starts at 10 a.m., service must return by 11 a.m. and at most 15 minutes of data may be lost, the RTO is 60 minutes and the RPO is 15 minutes. A latest recovery point of 9:30 a.m. misses the data objective. In a restore test, I would measure both elapsed recovery time and the latest data point recovered.
