---
title: "Week 11 Worklog"
date: 2026-12-07
weight: 11
chapter: false
pre: " <b> 1.11. </b> "
---

### Week 11 Objectives

- Connect webhook intake to DynamoDB and determine how to handle individual failed records.
- Complete the Portal APIs, review access controls and protect concurrent updates.

### Tasks to be carried out this week

| Day | Task | Start Date | Completion Date | Reference Material |
| :---: | --- | :---: | :---: | --- |
| Mon | - Compare the integration plan with the source queue and dead-letter queue (DLQ).<br>&emsp;+ Review visibility timeout, receive count and the SQS event source mapping. | 07/12/2026 | 07/12/2026 | [Lambda · SQS configuration](https://docs.aws.amazon.com/lambda/latest/dg/services-sqs-configure.html)<br>[SQS · DLQ](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-dead-letter-queues.html)<br>[SQS · DLQ Redrive](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-configure-dead-letter-queue-redrive.html) |
| Tue | - Handle webhooks in Ingest.<br>&emsp;+ Check the CloudFront origin guard and channel-specific intake rules.<br>&emsp;+ Acknowledge a message only after SQS accepts it. | 08/12/2026 | 08/12/2026 | [Lambda · Packaging](https://docs.aws.amazon.com/lambda/latest/dg/nodejs-package.html)<br>[CloudFront · Origin headers](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/add-origin-custom-headers.html)<br>[Telegram Bot API](https://core.telegram.org/bots/api#setwebhook) |
| Wed | - Review the Normalizer from payload conversion through persistence.<br>&emsp;+ Distinguish an already processed message from a version conflict.<br>&emsp;+ Check failed record responses against Lambda configuration. | 09/12/2026 | 09/12/2026 | [SQS · Partial batch response](https://docs.aws.amazon.com/lambda/latest/dg/services-sqs-errorhandling.html)<br>[DynamoDB · Transactions](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/transaction-apis.html)<br>[Concurrency](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/BestPractices_ImplementingVersionControl.html) |
| Thu | - Complete history, assignment and WebSocket ticket endpoints.<br>&emsp;+ Review the response when two agents act on the same previous assignment. | 10/12/2026 | 10/12/2026 | [DynamoDB · Query](https://docs.aws.amazon.com/amazondynamodb/latest/APIReference/API_Query.html)<br>[DynamoDB · Conditions](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Expressions.ConditionExpressions.html)<br>[WebSocket IAM](https://docs.aws.amazon.com/apigateway/latest/developerguide/apigateway-websocket-control-access-iam.html)<br>[Pagination](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Query.Pagination.html) |
| Fri | - Review the REST API on API Gateway.<br>&emsp;+ Check Cognito authorisation on staff endpoints, webhook verification and CORS on error responses.<br>&emsp;+ Prepare comparisons of the two access paths for the following week. | 11/12/2026 | 11/12/2026 | [Cognito Authorizer](https://docs.aws.amazon.com/apigateway/latest/developerguide/apigateway-enable-cognito-user-pool.html)<br>[REST API · CORS](https://docs.aws.amazon.com/apigateway/latest/developerguide/how-to-cors.html)<br>[Lambda Proxy Integration](https://docs.aws.amazon.com/apigateway/latest/developerguide/set-up-lambda-proxy-integrations.html)<br>[CloudFront · Origin headers](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/add-origin-custom-headers.html) |

### Week 11 Achievements

- While integrating the [three Lambda functions and REST API](../../5-workshop/3-manual-deployment/3-lambda-rest-api/), I mapped out what to check at each step if a message was missing from the Portal.

    | Function | Responsibility | Evidence to inspect |
    | --- | --- | --- |
    | `omni-webhook-ingest` | Validate the source and payload and enqueue the message. | Source channel and queue acknowledgement. |
    | `omni-message-normalizer` | Normalise data, prevent duplicates and update the conversation. | Source ID, stored message, unread count and failed batch items. |
    | `omni-api-handler` | Handle staff operations in the Portal. | History page, assigned agent, conversation version and connection ticket. |

- **One message has two IDs that are easy to confuse during error handling.** The source channel’s ID helps identify an already processed message. To report a partial batch failure, I need the corresponding SQS record’s `messageId`.

    - For example, if only B fails in a batch of A, B and C, the function returns B’s SQS ID in `batchItemFailures`. I also checked `ReportBatchItemFailures` on the event source mapping. A failed invocation can still cause other records to be delivered again, so duplicate protection remains necessary.

- I distinguished two reasons for a conditional write to fail. Reprocessing an already saved message could inflate the unread count. Discarding a message because an agent changed the conversation version could lose it. I checked the deduplication key and conversation version before deciding whether to reload the data.

- I defined the expected outcome for two agents who both see an unassigned conversation. Once the first claim succeeds, the stale request should return `409 Conflict` so the Portal can refresh the current assignment.

- I separated three security questions. Did the request pass through CloudFront? Is the webhook source valid? Has the staff member calling the API authenticated? CORS governs whether the browser can read a response. This distinction helped me prepare a comparison of the same request through CloudFront and directly at the origin.
