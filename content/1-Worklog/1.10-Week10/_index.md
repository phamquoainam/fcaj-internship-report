---
title: "Week 10 Worklog"
date: 2026-11-30
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---

### Week 10 Objectives

- Design keys and indexes for the conversation list and message history.
- Account for late messages, repeated deliveries and writes concurrent with agent actions.

### Tasks to be carried out this week

| Day | Task | Start Date | Completion Date | Reference Material |
| :---: | --- | :---: | :---: | --- |
| Mon | - Separate conversation summaries from message history.<br>- Define primary keys and responsibilities for four DynamoDB tables. | 30/11/2026 | 30/11/2026 | [FCAJ · DynamoDB](https://000060.awsfcaj.com/)<br>[DynamoDB · Primary Key](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/HowItWorks.CoreComponents.html) |
| Tue | - Design an index for recently updated conversations.<br>&emsp;+ Review display order and pagination when a filter leaves an empty page. | 01/12/2026 | 01/12/2026 | [DynamoDB · GSI](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/GSI.html)<br>[DynamoDB · Query](https://docs.aws.amazon.com/amazondynamodb/latest/APIReference/API_Query.html)<br>[Pagination](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Query.Pagination.html)<br>[Read consistency](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/HowItWorks.ReadConsistency.html)<br>[Query · FilterExpression](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Query.FilterExpression.html) |
| Wed | - Review temporary deduplication keys, connection tickets and WebSocket records.<br>&emsp;+ Distinguish ticket expiry from physical deletion by DynamoDB. | 02/12/2026 | 02/12/2026 | [DynamoDB · TTL](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/TTL.html)<br>[WebSocket API](https://docs.aws.amazon.com/apigateway/latest/developerguide/apigateway-websocket-api-overview.html)<br>[Expired items](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/ttl-expired-items.html) |
| Thu | - Compare two easily confused cases.<br>&emsp;+ The same webhook is delivered again.<br>&emsp;+ Two Telegram chats contain the same message number. | 03/12/2026 | 03/12/2026 | [Telegram Bot API](https://core.telegram.org/bots/api#setwebhook)<br>[SQS Standard](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/standard-queues.html)<br>[DynamoDB · Conditions](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Expressions.ConditionExpressions.html) |
| Fri | - Review message and conversation writes in a transaction.<br>&emsp;+ Consider how to preserve the preview when an older message arrives later.<br>&emsp;+ Account for an agent reassigning the conversation at the same time. | 04/12/2026 | 04/12/2026 | [DynamoDB · Transactions](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/transaction-apis.html)<br>[Concurrency](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/BestPractices_ImplementingVersionControl.html)<br>[DynamoDB · Conditions](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Expressions.ConditionExpressions.html) |

### Week 10 Achievements

- **The tricky part was identifying the same message across webhook deliveries.** Two Telegram chats can both contain message 15. Comparing the number alone could discard a legitimate message. Using arrival time could cause a replay a few seconds later to be stored twice.

    - For Telegram I combined the channel, `chat.id` and `message_id`. For simulated WebChat, I also checked whether the customer and external message IDs remained stable across retries.

- I designed the keys for the [four DynamoDB tables](../../5-workshop/3-manual-deployment/2-dynamodb-sqs-dlq/) around the way the Portal reads and updates data.

    | Table | Key | Data held |
    | --- | --- | --- |
    | OmniConversations | conversationId | Status, assigned agent, latest message and unread count. |
    | OmniMessages | conversationId + messageId | Message history for each conversation. |
    | OmniIdempotency | messageKey | Deduplication keys and connection tickets with distinct prefixes. |
    | OmniWSConnections | connectionId | Temporary WebSocket connection details. |

- I defined two Portal reads. The list uses `gsi-all-by-time` to sort conversations by descending `lastMessageAt`. The detail view queries by `conversationId` and presents each page in chronological order.

    - Two details matter when tracing a missing conversation. The index can lag behind the base table, and a filtered page can be empty while still returning a `nextToken`. In that case I need to check the next page before concluding the result set is exhausted.

- A late message must preserve both history and the latest preview. I reviewed the transaction that stores the message and updates its conversation. If an agent has just reassigned it, the worker needs to read the latest version before recalculating the update to preserve the agent’s decision.

- For WebSocket tickets I separated validity from cleanup. Expired tickets must be rejected even when their records are still awaiting DynamoDB TTL deletion.
