---
title: "Blog 4"
date: 2026-12-19
weight: 4
chapter: false
pre: " <b> 3.4. </b> "
---

# Moving recurring jobs from crontab on EC2 to EventBridge Scheduler and AWS Lambda

**Posted by** Duong Trung Nam · [Read the original post on Facebook](https://www.facebook.com/groups/awsstudygroupfcj/posts/2376039456494346/)

A store manager expects a sales report at **8 a.m. every day**. Yesterday one email arrived. This morning, after Auto Scaling added capacity for a promotion, three identical emails arrived. All three had the right sales figures. Where did the extra copies come from?

## When each instance owns a schedule

Suppose every EC2 instance starts from the same machine image and has this crontab entry. The hosts use Vietnam time, with no catch-up mechanism or shared lock.

```bash
0 8 * * * /opt/reports/send-daily-report
```

| State at 8 a.m. | Expected runs | Outcome if each run sends one email |
| --- | ---: | --- |
| One instance is running | 1 | The manager receives one copy. |
| The only instance is rebooting until 8:05 | 0 | The report is missed. |
| Three instances are running | 3 | All three send the report. |

Each machine followed its local schedule correctly. The number of sends now depends on the number of running hosts, while the store needs one report per business day.

## Schedule the job in the store’s time zone

In Trung Nam’s design, **Amazon EventBridge Scheduler** owns a shared schedule and invokes **AWS Lambda** to compile the report. At cutover, disable the old cron entry on existing instances and remove it from the configuration used to launch new ones. Otherwise both mechanisms can run together.

![Scheduler invokes Lambda through an IAM role. Failed target invocations go to an SQS DLQ. CloudWatch monitors failures and alerts operators through SNS.]({{< asset "images/3-BlogsPosted/so-do-eventbridge-lambda.png" >}})

*Figure 1. [Duong Trung Nam’s diagram](https://trungnam05.github.io/fcaj-workshop-report/3-blogsposted/3.4-blog4/). The SNS branch alerts operators. Lambda handles the report on the upper path. [Open the original image]({{< asset "images/3-BlogsPosted/so-do-eventbridge-lambda.png" >}}).*

| Setting | Example | Reason |
| --- | --- | --- |
| Schedule expression | `cron(0 8 * * ? *)` | Run daily at 8 a.m. using Scheduler syntax. |
| Time zone | `Asia/Ho_Chi_Minh` | Follow the store’s business day even when the resources are in Singapore, as shown above. |
| Flexible time window | `OFF` | Avoid spreading invocations over a wider window. |
| Target | Report Lambda function | For this step, the Scheduler execution role only needs permission to invoke the target function. |

The schedule gives the **start time**. If the report must reach the inbox by 8 a.m., measure compilation and email delivery time and start the job earlier.

## How one schedule can still produce two emails

Suppose the email service accepts a request and Lambda times out before saving the result. On the next attempt, the report still appears incomplete. Sending immediately can produce a second copy.

Because [Scheduler invokes Lambda asynchronously](https://docs.aws.amazon.com/lambda/latest/dg/with-eventbridge-scheduler.html), I would first identify which step failed.

| Symptom | Where to look | What to do |
| --- | --- | --- |
| Scheduler could not deliver the event to Lambda | Invocation permissions, retry policy and Scheduler DLQ | After retries are exhausted, inspect the event in SQS if a DLQ was configured. |
| Lambda accepted the event but the function timed out | Lambda logs and asynchronous error handling settings | Check the email provider’s record before requesting another send. |

The Scheduler DLQ covers failures to deliver the event to the target. An empty queue alone cannot confirm that the manager received the report.

## Identify the intended delivery

This example passes the [scheduled invocation time](https://docs.aws.amazon.com/scheduler/latest/UserGuide/managing-schedule-context-attributes.html) to Lambda in the target input.

```json
{
  "store": "shop-01",
  "report": "daily-sales",
  "recipient": "manager-01",
  "scheduledTime": "<aws.scheduler.scheduled-time>"
}
```

Suppose the job scheduled for 8 a.m. on 19 December 2026 covers **the previous day’s sales**. After converting the scheduled time to Vietnam time, the function builds the key `shop-01#daily-sales#2026-12-18#manager-01`.

- **Retry after midnight.** The original schedule still determines the reporting period, so the key stays the same.
- **Send to a second manager.** Change the recipient identifier to keep the two legitimate deliveries separate.
- **The first attempt has an unknown outcome.** If the provider supports idempotency keys, reuse the key within its retention window. Otherwise, record the unresolved status and check delivery history before deciding whether to send again.

## What I would apply to OmniInbox

In [HN-19 test 40e](../../5-workshop/#hn-19), I reused the same `requestId` for a WebChat reply. Both attempts returned `SENT`. I read the conversation history again to confirm that it still held **three messages, including one outbound message**. The conversation stayed at version 11 on replay.

For a daily report, I would also check the receiving end. In a test environment, I would stop the function after the email service accepts a request, replay the same reporting period and count the messages in the test inbox. I would then change the recipient to check that the key allows a legitimate second delivery. This is a proposed test inspired by Trung Nam’s post. Test 40e covered only the OmniInbox WebChat flow.

## References

- [Duong Trung Nam – Original article and diagram](https://trungnam05.github.io/fcaj-workshop-report/3-blogsposted/3.4-blog4/)
- [AWS – Schedule types and time zones in EventBridge Scheduler](https://docs.aws.amazon.com/scheduler/latest/UserGuide/schedule-types.html)
- [AWS – Configuring a schedule’s dead-letter queue](https://docs.aws.amazon.com/scheduler/latest/UserGuide/configuring-schedule-dlq.html)
- [AWS – How Lambda handles asynchronous invocation errors and retries](https://docs.aws.amazon.com/lambda/latest/dg/invocation-async-error-handling.html)
