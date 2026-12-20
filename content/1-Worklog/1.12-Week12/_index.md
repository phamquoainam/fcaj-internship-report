---
title: "Week 12 Worklog"
date: 2026-12-14
weight: 12
chapter: false
pre: " <b> 1.12. </b> "
---

### Week 12 Objectives

- Verify failed-message recovery, duplicate prevention and concurrent updates.
- Correlate API, CloudWatch, DynamoDB and Portal evidence for the QA handover.
- Finalise demo data and cleanup documentation and review operating costs with the team.

### Tasks to be carried out this week

| Day | Task | Start Date | Completion Date | Reference Material |
| :---: | --- | :---: | :---: | --- |
| Mon | - Review two runs covering retries, dead-lettering and redrive after addressing the cause.<br>&emsp;+ Check the alarm named in the SNS email with Trung Nam. | 14/12/2026 | 14/12/2026 | [SQS · DLQ](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-dead-letter-queues.html)<br>[SQS · DLQ Redrive](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-configure-dead-letter-queue-redrive.html)<br>[CloudWatch Alarms](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/AlarmThatSendsEmail.html)<br>[OmniInbox · 5.4.3](../../5-workshop/4-testing-demo/3-deduplication-retry-dlq/) |
| Tue | - Prepare the HN-19 integration checks.<br>&emsp;+ Identify the request for the CloudFront and origin comparison and the access log fields needed. | 15/12/2026 | 15/12/2026 | [CloudFront · Origin headers](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/add-origin-custom-headers.html)<br>[Cognito Authorizer](https://docs.aws.amazon.com/apigateway/latest/developerguide/apigateway-enable-cognito-user-pool.html)<br>[API Gateway · Access logs](https://docs.aws.amazon.com/apigateway/latest/developerguide/set-up-logging.html) |
| Wed | - Compare the deployed REST API’s CORS configuration.<br>&emsp;+ Investigate why two exports of the same deployment produced different verification results.<br>- Review the AWS WAF share of the initial estimate with the team. | 16/12/2026 | 16/12/2026 | [REST API export](https://docs.aws.amazon.com/apigateway/latest/developerguide/api-gateway-export-api.html)<br>[REST API · CORS](https://docs.aws.amazon.com/apigateway/latest/developerguide/how-to-cors.html)<br>[Lambda Proxy Integration](https://docs.aws.amazon.com/apigateway/latest/developerguide/set-up-lambda-proxy-integrations.html)<br>[Calculator · Pay-as-you-go](https://calculator.aws/#/estimate?id=2ec318ee48e87a4d9bcf951d3d545e9e7c58b79f)<br>[AWS WAF pricing](https://aws.amazon.com/waf/pricing/) |
| Thu | - Match requests using the requestId log field.<br>- Run HN-19 on simulated WebChat.<br>&emsp;+ Check history, assignment, replay and restored configuration. | 17/12/2026 | 17/12/2026 | [CloudWatch · JSON filters](https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/FilterAndPatternSyntax.html)<br>[API Gateway · Access logs](https://docs.aws.amazon.com/apigateway/latest/developerguide/set-up-logging.html)<br>[DynamoDB · Conditions](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Expressions.ConditionExpressions.html)<br>[Concurrency](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/BestPractices_ImplementingVersionControl.html)<br>[OmniInbox · 5.4.4](../../5-workshop/4-testing-demo/4-performance-demo-video/) |
| Fri | - Review demo data and backend test results.<br>&emsp;+ Prepare test data setup, verification and removal instructions for Trung Nam and Nhật Anh.<br>&emsp;+ Check the backend inventory against the post-demo cleanup sequence. | 18/12/2026 | 18/12/2026 | [SQS metrics](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-available-cloudwatch-metrics.html)<br>[SQS · Partial batch response](https://docs.aws.amazon.com/lambda/latest/dg/services-sqs-errorhandling.html)<br>[DynamoDB · Transactions](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/transaction-apis.html)<br>[OmniInbox · 5.6](../../5-workshop/6-manual-cleanup/)<br>[AWS charges](https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/checklistforunwantedcharges.html) |
| Sat | - Review the MF-06 results from Nhật Anh and the team’s WebChat measurements.<br>&emsp;+ Check states, record counts, latency and conclusions requiring further evidence. | 19/12/2026 | 19/12/2026 | [WebSocket API](https://docs.aws.amazon.com/apigateway/latest/developerguide/apigateway-websocket-api-overview.html)<br>[DynamoDB · Conditions](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Expressions.ConditionExpressions.html)<br>[DLQ alarms](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/dead-letter-queues-alarms-cloudwatch.html)<br>[OmniInbox · 5.4](../../5-workshop/4-testing-demo/) |
| Sun | - Review the demo, Workshop documentation and CloudFront Free estimate with the team.<br>&emsp;+ Finalise my personal contribution and record the conditions for the proposed saving. | 20/12/2026 | 20/12/2026 | [AWS Well-Architected](https://aws.amazon.com/architecture/well-architected/)<br>[CloudWatch Logs](https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/WhatIsCloudWatchLogs.html)<br>[OmniInbox · 5.5](../../5-workshop/5-cost-optimization/)<br>[CloudFront pricing](https://aws.amazon.com/cloudfront/pricing/)<br>[Calculator · CloudFront Free](https://calculator.aws/#/estimate?id=b619df39bfe60958c523bab4a49ce7bba362bd23) |

### Week 12 Achievements

- **Demo and data.** We completed the demo and Workshop guide. The Portal received all 20 messages in each of the [two WebChat runs](../../5-workshop/4-testing-demo/4-performance-demo-video/), R1809 and R1810. In R1810 the team also retrieved all 20 message IDs through REST history. That answered my week 9 question about what to check after a `QUEUED` response.

- **Tracing requests.** On 17 December I had both API responses but my initial UUID search returned no logs. Filtering on the JSON field `requestId` located one record per request. In this [API access check](../../5-workshop/4-testing-demo/2-auth-access-security/), the request through CloudFront returned 200 and the direct call to the origin returned 403.

- **Replay and retry.** Replaying a reply during HN-19 left the history at three messages. In MF-06, Nhật Anh retried a failed message once. I compared the WebSocket event, Portal history and DynamoDB verification summary. The message changed from `FAILED` to `SENT` with its original ID. After reloading the Portal, the conversation still contained two messages, only one of them outbound. The conversation version was 3 and the unread count was 0. The [R1812 results](../../5-workshop/4-testing-demo/) show **17/17 Playwright tests passed** across 11 messaging scenarios.

- **Handover.** I shared the test data setup and removal steps with QA. In the [cleanup guide](../../5-workshop/6-manual-cleanup/) I documented why we need to stop incoming traffic and check both the main queue and the DLQ before removing the Normalizer Lambda function.

- **Operating costs.** Reviewing the [team estimate](../../5-workshop/5-cost-optimization/) for two agents handling 6,000 messages per month in Sydney, I noticed the fixed fees for the web ACL and two rules. AWS WAF alone accounted for **USD 7.01 of USD 8.45 per month**, about 83%. That made it a higher priority than the Lambda duration and DynamoDB operations I usually focus on.

    - OmniInbox already used CloudFront with AWS WAF. We compared separate pay-as-you-go charges with the [CloudFront Free flat-rate plan](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/flat-rate-pricing-plan.html). At USD 0 per month, this plan covers the web ACL associated with the distribution, supported rules and request inspection fees.

    | Item (USD/month) | Original estimate · Pay-as-you-go | Proposed · CloudFront Free |
    | --- | ---: | ---: |
    | AWS WAF | 7.01 | Included in the plan |
    | Amazon CloudFront | 0.17 | 0.00 |
    | Ten other services | 1.27 | 1.27 |
    | **Estimated total** | **8.45** | **1.27** |

    - Both estimates exclude Amazon Bedrock, taxes, AWS credits and 0.18 GB of direct data transfer outside CloudFront.
    - The estimates differ by **USD 7.18 per month**, or about **85%**. If the [CloudFront pay-as-you-go free allowance](https://aws.amazon.com/cloudfront/pricing/pay-as-you-go/) already covers the entire USD 0.17, the potential saving comes to **USD 7.01 per month** from WAF.

- **As of 20 December, the switch remained a proposal.** The projected 22,000 requests and 1.12 GB per month fit the allowance of 1 million requests and 100 GB. The two rules fit the five-rule limit. We still need to check rule compatibility and assess the impact of losing detailed CloudFront and WAF request logs.
