---
title: "Week 9 Worklog"
date: 2026-11-23
weight: 9
chapter: false
pre: " <b> 1.9. </b> "
---

### Week 9 Objectives

- Define my backend responsibilities and identify where I need to coordinate with teammates.
- Trace a customer message from submission to its appearance in the staff Portal.

### Tasks to be carried out this week

| Day | Task | Start Date | Completion Date | Reference Material |
| :---: | --- | :---: | :---: | --- |
| Mon | - Discuss how OmniInbox brings several messaging channels into one inbox.<br>- Take responsibility for message intake, data processing and Portal APIs. | 23/11/2026 | 23/11/2026 | [AWS Serverless](https://aws.amazon.com/architecture/serverless/)<br>[AWS Architecture Center](https://aws.amazon.com/architecture/) |
| Tue | - Compare Telegram and simulated WebChat payloads.<br>&emsp;+ Identify which conversation ID, source message ID and content to retain during normalisation. | 24/11/2026 | 24/11/2026 | [Telegram Bot API](https://core.telegram.org/bots/api#setwebhook)<br>[Lambda Proxy Integration](https://docs.aws.amazon.com/apigateway/latest/developerguide/set-up-lambda-proxy-integrations.html) |
| Wed | - Review the architecture with the team.<br>&emsp;+ Separate queued writes from history reads.<br>&emsp;+ Identify what API responses, logs and stored records can each confirm. | 25/11/2026 | 25/11/2026 | [Video · draw.io](https://www.youtube.com/watch?v=l8isyDe-GwY&list=PLahN4TLWtox2a3vElknwzU_urND8hLn1i&index=2)<br>[AWS Architecture Icons](https://aws.amazon.com/architecture/icons/)<br>[App integration](https://docs.aws.amazon.com/whitepapers/latest/aws-overview/application-integration.html) |
| Thu | - Review Portal data needs with Nhật Anh and WebSocket events with Duy.<br>&emsp;+ Consider older messages and recovery after a disconnect. | 26/11/2026 | 26/11/2026 | [DynamoDB · Query](https://docs.aws.amazon.com/amazondynamodb/latest/APIReference/API_Query.html)<br>[Pagination](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Query.Pagination.html)<br>[WebSocket API](https://docs.aws.amazon.com/apigateway/latest/developerguide/apigateway-websocket-api-overview.html) |
| Fri | - Define integration scenarios.<br>&emsp;+ A message is delivered twice or arrives late.<br>&emsp;+ Two agents try to claim the same conversation. | 27/11/2026 | 27/11/2026 | [SQS · DLQ](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-dead-letter-queues.html)<br>[DynamoDB · Conditions](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Expressions.ConditionExpressions.html)<br>[Concurrency](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/BestPractices_ImplementingVersionControl.html) |

### Week 9 Achievements

- OmniInbox lets agents read and reply to messages from multiple channels on one screen. I traced **two data flows** in the team diagram that were directly relevant to my work.

    - When a customer sends a message, API Gateway invokes Ingest. The function checks the source, queues the message in SQS and acknowledges receipt. The Normalizer consumes it, converts it to the common format and writes to DynamoDB.
    - When an agent opens a conversation, the Portal fetches history through the REST API. WebSocket events signal changes. After a disconnect, the Portal can fetch the stored history again.

- **When can I say a message has been saved?** A `QUEUED` response confirms that SQS accepted it. I still need to find the message ID in the history and compare it with the Portal. If the history contains the message but the screen does not, I can focus on notification delivery and client synchronisation.

- Using the [team’s OmniInbox architecture](../../5-workshop/1-introduction/), I identified what I needed to agree on with each teammate.

    - For Vĩ, I listed the table, queue and configuration operations each function needed so that IAM permissions could be scoped accordingly.
    - With Duy, I distinguished the REST origin used to configure CloudFront from the public address used by the Portal and webhooks. My API issues connection tickets. Duy handles WebSocket connections and outbound delivery.
    - With Nhật Anh and Trung Nam, I identified the fields to check during testing, including message ID, status, unread count and the assigned agent.

- I translated the requirement to avoid lost or duplicate messages into observable results. Replaying one message should increment the unread count only once. A late message should appear in history while the preview retains the latest message. These criteria guided my key design in the following week.
