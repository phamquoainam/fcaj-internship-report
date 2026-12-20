---
title: "Self-evaluation"
date: 2026-12-20
weight: 6
chapter: false
pre: " <b> 6. </b> "
---

I spent my first eight weeks in First Cloud AI Journey studying AWS services through AWS Skill Builder, AWS Study Group videos and Cloud Quest labs. In [week 9](../1-worklog/1.9-week9/), I took responsibility for receiving and processing messages and building the REST API for the **OmniInbox** Portal.

One question stayed with me through the end of the internship. When the system returns `QUEUED`, how can I tell whether the message was stored and reached the agent's Portal? In [week 12](../1-worklog/1.12-week12/), our team matched all 20 message IDs in the conversation history to the 20 messages the Portal received in run R1810. The biggest change for me was learning how to find the evidence to answer that question.

### Self-evaluation as of 20 December 2026

| Criterion | Rating | My assessment |
| --- | :---: | --- |
| **Technical knowledge** | Fair | I can trace a message through API Gateway, Lambda, SQS and DynamoDB to identify which step to investigate. With an unfamiliar architecture, I still struggle to decide whether to adjust the configuration or switch services, especially when I need to weigh the costs. |
| **Independent learning and research** | Good | In [week 2](../1-worklog/1.2-week2/), I asked ChatGPT about costs after stopping an EC2 instance, then checked the answer against AWS documentation. I learned to account for EBS storage separately and check which volumes would be deleted on termination. |
| **Initiative** | Good | Before choosing the database keys, I considered what should happen when a message arrives late. I wanted to verify that it would appear in the conversation history while the Portal preview still showed the most recent message. |
| **Discipline and compliance** | Good | I tracked FCAJ milestones and compiled a [12-week worklog](../1-worklog/) with references. I marked the dates I had to estimate when reviewing my notes. Next time, I will include the date in each filename as soon as I save the evidence. |
| **Communication** | Good | When preparing tests, I shared the conversation ID, steps and expected results with my teammates. They could then repeat each test without waiting for me to walk them through it. |
| **Teamwork** | Good | Duy and I agreed on how to issue WebSocket tickets over REST, and I prepared test data with Trung Nam. In [MF-06](../5-workshop/4-testing-demo/1-message-flow/#mf-06-retry-only-a-confirmed-failure), Nhật Anh retried a failed message from the Portal. I checked the Portal, WebSocket event and DynamoDB summary to confirm that the status changed from `FAILED` to `SENT` while the message ID stayed the same. |
| **Problem-solving** | Good | In [HN-19 run 40e](../5-workshop/#hn-19), two requests with the same `requestId` both returned `SENT`. To check for duplicates, I retrieved the simulated WebChat history after each request. Both times it showed three messages, only one outbound. Both responses reported conversation version 11. |
| **Contribution to the Workshop** | Good | I was responsible for [DynamoDB and queues](../5-workshop/3-manual-deployment/2-dynamodb-sqs-dlq/), [Lambda and REST APIs](../5-workshop/3-manual-deployment/3-lambda-rest-api/) and [deduplication, retries and recovery](../5-workshop/4-testing-demo/3-deduplication-retry-dlq/). I explained how to compare message IDs before and after moving a message from the dead-letter queue back to the source queue. |

### Two things I want to improve

**Evaluating costs before recommending a change.** I was surprised that AWS WAF alone accounted for $7.01 of our [estimated monthly cost of $8.45](../2-proposal/). I could explain why we needed WAF, but I was unsure whether to recommend switching plans. I want to check whether the [CloudFront Free plan](../5-workshop/5-cost-optimization/) supports both of our WAF rules, then compare it with our current pay-as-you-go setup at today's request volume and at twice that volume.

**Finding out why some messages take longer.** In [run R1810](../5-workshop/4-testing-demo/4-performance-demo-video/), the two slowest messages coincided with cold starts of the Lambda function that processes messages. I still do not know how much of the delay those cold starts explain. In my next test, I want to simulate several customers sending messages at once and use each message ID to track time in SQS, Lambda execution time and arrival at the Portal.
