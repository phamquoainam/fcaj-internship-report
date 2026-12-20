## Personal contribution by Pham Hoai Nam {#hoai-nam}

I was responsible for inbound message processing and the OmniInbox REST API in Sydney. A `QUEUED` webhook response told me that SQS had accepted the message. To verify that an agent saw it exactly once in the right conversation, I compared the message ID in DynamoDB with the API history and the conversation shown in the Portal.

### From webhook to conversation history

- **[Week 9](../1-worklog/1.9-week9/) and [Week 10](../1-worklog/1.10-week10/).** I mapped the Portal's read and write patterns and designed keys for [four DynamoDB tables](3-manual-deployment/2-dynamodb-sqs-dlq/). Two Telegram chats can both have a message numbered 15. I used `telegram#chatId#msgId` to distinguish the two messages and recognize a repeat delivery of either one.
- **[Week 11](../1-worklog/1.11-week11/).** I integrated [three Lambda functions](3-manual-deployment/3-lambda-rest-api/). `omni-webhook-ingest` authenticates and queues incoming messages, `omni-message-normalizer` normalizes and stores them, and `omni-api-handler` serves the Portal. When a record fails within a batch, I return its SQS `messageId` in `batchItemFailures`. The Telegram key still identifies duplicate messages.
- **[Week 12](../1-worklog/1.12-week12/).** When a UUID text search failed to find my logs, I filtered by the JSON field `requestId`. I found one log entry per request and compared [two paths to the same history endpoint](4-testing-demo/2-auth-access-security/). CloudFront returned `200`. A direct request to the API origin with the same credentials but without the origin verification header returned `403`.

### HN-19 · Two agents claiming one conversation {#hn-19}

On 17 December 2026, I tested what happens when two agents open the same conversation version. The Portal sends `expectedVersion` with each update. If another agent has already written a change, the API returns `409 Conflict` so the Portal can reload the latest state.

| Test | Result in Sydney |
| --- | --- |
| Two agents claimed a conversation at version 7 | One request returned `200` and the other returned `409`. The version advanced from 7 to 8. |
| Two status updates started at version 8 | One request returned `200` and the other returned `409`. The version advanced from 8 to 9. |
| The same reply was replayed in the integration test | Both attempts returned `SENT` with the same `messageId`. The version stayed at 11 on replay and the history still contained three messages. |

I checked both the version and the [conversation history](4-testing-demo/) after the replay. The `SENT` status alone could not tell me whether the system had created an extra message.

### HN-20 · Measuring Normalizer execution time {#hn-20}

On 14 December 2026, before deployment 39d, I invoked the Normalizer Lambda directly **five times with five records per call**. It stored **25 of 25 records**. The cold start had the longest execution time at **1,260.30 ms**. The other four calls took **390.31–450.25 ms**.

I used the Lambda report's `DurationMs` column. These direct calls bypassed SQS and the user interface. For latency from submission to Portal delivery, I used the team's [R1809 and R1810 WebChat measurements](4-testing-demo/4-performance-demo-video/).
