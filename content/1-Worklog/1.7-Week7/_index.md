---
title: "Week 7 Worklog"
date: 2026-11-09
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
---

### Week 7 Objectives

- Understand asynchronous work, retries and how to isolate failed messages.
- Distinguish web notifications from streams used in analytics.
- Determine how failures should be handled and how to detect duplicate writes.
- Distinguish speech recognition, information retrieval and response generation.

### Tasks to be carried out this week

| Day | Task | Start Date | Completion Date | Reference Material |
| :---: | --- | :---: | :---: | --- |
| Mon | - Compare SQS, SNS, EventBridge and Step Functions in an order workflow.<br>&emsp;+ Distinguish customer email from service notifications. | 09/11/2026 | 09/11/2026 | [FCAJ · SQS & SNS](https://000077.awsfcaj.com/)<br>[Video · Events](https://www.youtube.com/watch?v=F3fvIgeetGw&list=PLahN4TLWtox2a3vElknwzU_urND8hLn1i&index=264)<br>[Amazon SNS](https://aws.amazon.com/sns/)<br>[EventBridge](https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-what-is.html)<br>[Amazon SES](https://docs.aws.amazon.com/ses/latest/dg/Welcome.html) |
| Tue | - Study Lambda batch processing with SQS Standard and FIFO.<br>&emsp;+ Review visibility timeout, receive limits and dead-letter queues.<br>&emsp;+ Consider duplicate writes during partial retries. | 10/11/2026 | 10/11/2026 | [Lambda & SQS](https://docs.aws.amazon.com/lambda/latest/dg/with-sqs.html)<br>[SQS · DLQ](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-dead-letter-queues.html)<br>[SQS · Partial batch response](https://docs.aws.amazon.com/lambda/latest/dg/services-sqs-errorhandling.html)<br>[SQS FIFO](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-fifo-queues.html)<br>[Retries & backoff](https://aws.amazon.com/builders-library/timeouts-retries-and-backoff-with-jitter/) |
| Wed | - Review REST APIs, HTTP APIs, stages, integrations, CORS and Cognito authorisation.<br>&emsp;+ Compare resource endpoints with a GraphQL query shaped around a screen.<br>&emsp;+ Compare intent-based conversations with multi-step tasks that call APIs. | 11/11/2026 | 11/11/2026 | [FCAJ · API Gateway](https://000066.awsfcaj.com/)<br>[Cognito Authorizer](https://docs.aws.amazon.com/apigateway/latest/developerguide/apigateway-enable-cognito-user-pool.html)<br>[REST API · CORS](https://docs.aws.amazon.com/apigateway/latest/developerguide/how-to-cors.html)<br>[AWS AppSync](https://docs.aws.amazon.com/appsync/latest/devguide/what-is-appsync.html)<br>[Amazon Lex](https://docs.aws.amazon.com/lexv2/latest/dg/what-is.html)<br>[Bedrock Agents](https://docs.aws.amazon.com/bedrock/latest/userguide/agents.html) |
| Thu | - Trace a WebSocket connection and server notifications.<br>&emsp;+ Compare this with receiving device data through MQTT topics. | 12/11/2026 | 12/11/2026 | [WebSocket API](https://docs.aws.amazon.com/apigateway/latest/developerguide/apigateway-websocket-api-overview.html)<br>[REST API](https://docs.aws.amazon.com/apigateway/latest/developerguide/apigateway-rest-api.html)<br>[AWS IoT Core](https://docs.aws.amazon.com/iot/latest/developerguide/what-is-aws-iot.html)<br>[IoT rules](https://docs.aws.amazon.com/iot/latest/developerguide/iot-rules.html) |
| Fri | - Review state recovery after reconnecting.<br>- Explore Module 8 through analytics and voice-based customer support examples. | 13/11/2026 | 13/11/2026 | [WebSocket connections](https://docs.aws.amazon.com/apigateway/latest/developerguide/apigateway-how-to-call-websocket-api-connections.html)<br>[WebSocket IAM](https://docs.aws.amazon.com/apigateway/latest/developerguide/apigateway-websocket-control-access-iam.html)<br>[Amazon Transcribe](https://docs.aws.amazon.com/transcribe/latest/dg/what-is.html)<br>[Amazon Polly](https://docs.aws.amazon.com/polly/latest/dg/what-is.html) |

### Week 7 Achievements

- I learned to separate two common messaging requirements.

    | Criterion | Amazon SQS | Amazon SNS |
    | --- | --- | --- |
    | Purpose | Buffer work for consumers. | Distribute notifications to subscribers. |
    | Delivery | Consumers retrieve messages. | A topic routes notifications to eligible subscriptions. |
    | Example | Queue an order for processing. | Notify several systems of an order change. |

- For order confirmation, I want an email outage to leave order creation available. One option is to queue the request in SQS and have a worker call **Amazon SES** and record the outcome. If both inventory and customer support need the event, SNS can deliver it to separate queues.

    - For an existing ActiveMQ or RabbitMQ application, **Amazon MQ** is worth evaluating against protocol compatibility and the effort of rewriting the application for SQS.

- I traced the lifecycle of a **standard SQS message**.

    - A message remains in the queue while invisible. It can be delivered again if processing does not finish.
    - Partial batch responses let a consumer report a failed item without retrying successful ones.
    - A message exceeding the receive threshold can move to a DLQ. Before redrive, I need to address the cause and check for duplicate writes.

- When a downstream service is slow, I would set a timeout and bound retries for transient failures. Exponential backoff with jitter spreads retries across clients. For order creation, a stable idempotency key lets the service recognise the same operation when the first response is lost.

- I used a customer calling about order status to distinguish the roles of several services.

    - **Amazon Transcribe** can turn a recording into text for an agent to review. **Amazon Polly** can read a response aloud. For a predictable exchange, **Amazon Lex** can identify the intent and ask for the order number.
    - I would consider **Amazon Bedrock** for summarising several points in a conversation. For tasks involving policy retrieval and an order lookup, I explored how Bedrock Agents can combine knowledge bases with action groups. The application would still need to authorise order changes and obtain user confirmation.

- An order detail screen can fetch data by ID through REST. A simpler API Gateway HTTP API is also an option when it meets authentication and routing needs. If multiple interfaces need different fields, **AWS AppSync** supports GraphQL so each can request the fields it displays.

- While studying with ChatGPT, I asked what would happen if a customer lost the connection just as the order status changed. WebSocket carries state changes while the screen is connected. After a disconnect the client reads the current record over REST. My proposed check was to disconnect just before an update and compare the reconnected screen with the stored record.
