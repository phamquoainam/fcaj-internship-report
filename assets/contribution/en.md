## Personal contribution by Pham Hoai Nam {#hoai-nam}

I was responsible for inbound message processing and the OmniInbox REST API in Sydney. A `QUEUED` webhook response told me that SQS had accepted the message. To verify that an agent saw it exactly once in the right conversation, I compared the message ID in DynamoDB with the API history and the conversation shown in the Portal.

### From webhook to conversation history

- **[Week 9](../1-worklog/1.9-week9/) and [Week 10](../1-worklog/1.10-week10/).** I mapped the Portal's read and write patterns and designed keys for [four DynamoDB tables](3-manual-deployment/2-dynamodb-sqs-dlq/). Two Telegram chats can both have a message numbered 15. I used `telegram#chatId#msgId` to distinguish the two messages and recognize a repeat delivery of either one.
- **[Week 11](../1-worklog/1.11-week11/).** I integrated [three Lambda functions](3-manual-deployment/3-lambda-rest-api/). `omni-webhook-ingest` authenticates and queues incoming messages, `omni-message-normalizer` normalizes and stores them, and `omni-api-handler` serves the Portal. When a record fails within a batch, I return its SQS `messageId` in `batchItemFailures`. The Telegram key still identifies duplicate messages.
- **[Week 12](../1-worklog/1.12-week12/).** When a UUID text search failed to find my logs, I filtered by the JSON field `requestId`. I found one log entry per request and compared [two paths to the same history endpoint](4-testing-demo/2-auth-access-security/). CloudFront returned `200`. A direct request to the API origin with the same credentials but without the origin verification header returned `403`.

### My code changes {#commits}

| Commit | My contribution |
| --- | --- |
| [`1b2dcd0`](https://github.com/YuuuuBin2k5/fcaj-omniinbox-backend/commit/1b2dcd03ce91ea965e3496e271cdc0c2fdde22a1) | Recovered my local conversation versioning changes and regression tests in Git. I checked that the API rejects a stale version even when the assigned agent has not changed. |
| [`ecda630`](https://github.com/YuuuuBin2k5/fcaj-omniinbox-backend/commit/ecda6307176342c9849370b8649087e6ee3ac3e1) | While integrating with Khanh Duy's Outbound component, I changed the write condition to preserve unread messages arriving during a reply. |
| [`e4a9401`](https://github.com/YuuuuBin2k5/fcaj-omniinbox-backend/commit/e4a94017e2b7dcbaae91ea94f8c4a66130ad0772) | Shared the DynamoDB transaction simulator and ZIP inspection helpers across tests and restricted where local diagnostics could write results. |

### HN-19 · Two agents claiming one conversation {#hn-19}

On 17 December 2026, I tested what happens when two agents open the same conversation version. The Portal sends `expectedVersion` with each update. If another agent has already written a change, the API returns `409 Conflict` so the Portal can reload the latest state.

| Test | Result in Sydney |
| --- | --- |
| Two agents claimed a conversation at version 7 | One request returned `200` and the other returned `409`. The version advanced from 7 to 8. |
| Two status updates started at version 8 | One request returned `200` and the other returned `409`. The version advanced from 8 to 9. |

#### Comparing the original reply with the replay

In simulated WebChat test **40e**, I reused the same `requestId`. Both POST requests returned `200 SENT`. To see whether a fourth message had been created, I read the conversation history after each request.

| Time on 17 December (UTC) | Version from POST | History check using GET |
| --- | --- | --- |
| Reply at 11:32:35 | 10 → 11 | 11:33:49 · 3 messages, 1 outbound |
| Replay at 11:39:35 | 11 → 11 | 11:40:46 · Same 3 messages in the same order, 1 outbound |

![Simulated WebChat test 40e showing seven passing checks, version 11 and three messages before and after replay](/images/5-Workshop/personal/hn19-40e.png)

*Figure 1. Acceptance results for 40e. Section III shows versions from POST responses. Section IV compares message counts before and after replay. [View results with identifiers removed](../evidence/hn-19-sydney.json).*

This replay created no additional history record. The test does not establish exactly-once delivery across external channels.

### GAP C · A message arrives while an agent is replying {#gap-c}

**Failure scenario.** Outbound reads the conversation before sending a reply. While it waits, Normalizer stores another customer message. If Outbound clears the unread count based on its earlier read, the agent can miss that message. Checking the preview alone would miss late arrivals that increase the unread count without changing the preview.

**My fix.** I allowed Outbound to clear the unread count only if the version still matched the original snapshot. If DynamoDB rejected the transaction, Outbound read the current state and preserved its unread count on retry. Only the database transaction was retried. The customer did not receive a second send attempt.

- **Local tests, 15 December.** I controlled the order of reads and writes in a [five-case reproduction suite](https://github.com/YuuuuBin2k5/fcaj-omniinbox-backend/blob/ceb1ff48cca2bf57d7a8d7014c8b706f1d4187aa/diagnostics/hn19-reproduction.test.mjs). GAP C was the only failure before the fix. The result improved from **4/5 to 5/5**.
- **DynamoDB in Sydney, 19 December.** The team injected a second message into a test conversation with WebSocket broadcasts disabled. After the claim, Outbound had version 2 and one unread message. Normalizer stored the new message, advancing the version to 3 and the count to 2. DynamoDB rejected the first Outbound transaction. After a fresh read and a successful write, the response showed **version 4 with both unread messages preserved**. [View the UTC transaction sequence](../evidence/5-4-gap-c-sydney-2026-12-19.csv).

### HN-20 · Measuring Normalizer execution time {#hn-20}

On 14 December 2026, before deployment 39d, I invoked the Normalizer Lambda directly **five times with five records per call**. It stored **25 of 25 records**. The cold start had the longest execution time at **1,260.30 ms**. The other four calls took **390.31–450.25 ms**.

I used the Lambda report's `DurationMs` column. These direct calls bypassed SQS and the user interface. For latency from submission to Portal delivery, I used the team's [R1809 and R1810 WebChat measurements](4-testing-demo/4-performance-demo-video/).

From the [five recorded samples](../evidence/5-4-3-manual-2026-12-14-lambda.csv), I calculated a mean of **420.42 ms** for the last four calls. The first call took nearly **three times** that mean and used **25.2%** of the 5,000 ms timeout. The last four calls are labelled `WARM_CANDIDATE`, so I cannot confirm that Lambda reused the same environment. Five samples are also insufficient to predict latency under concurrent batch load.

### Lessons and next steps {#lessons}

**What I learned.** When a conditional write fails, I need to know what changed. If the message was already stored, writing it again could increment the unread count twice. If a new arrival changed the conversation version, skipping the write could lose an update. I now check message identity for duplicate delivery and conversation version for concurrent updates.

**Two follow-up tests I would run**

1. Run the five HN-19 reproduction cases before packaging Lambda functions. For GAP C, assert both the unread count and the number of outbound sends to catch regressions even when the API returns `200`.
2. Repeat HN-20 through SQS at several load levels. Track a correlation ID from ingestion to Portal display to separate queue wait, processing time and delivery to the interface. Compare p50, p95 and duplicate counts at each load level.
