---
title: "Blog 3"
date: 2026-12-16
weight: 3
chapter: false
pre: " <b> 3.3. </b> "
---

# A serverless backend handling 3 million requests a month – From USD 62.26 to USD 12.73

**Posted by** Nguyen Doan Truong Vi · [Read the original post on Facebook](https://www.facebook.com/groups/awsstudygroupfcj/permalink/2360273931404232/)

What would it cost if Lambda fetched a payment API key every time a shopper viewed a product? At 3 million requests a month, the API calls to retrieve that key alone would cost **USD 15** in our example. That is more than the entire Lambda estimate for the original configuration.

Our team used AWS Pricing Calculator to compare two configurations for an online store. We changed how the backend logs requests, retrieves the API key, runs Lambda functions, and routes requests through API Gateway. The estimated savings came to **USD 49.53 per month**, or **79.55%**. We have yet to compare these estimates with an actual bill.

## How we compared the two configurations

The store handles about 3 million requests a month. Traffic peaks around lunchtime and in the evening, with little activity between midnight and 6 a.m. We used the Singapore Region (`ap-southeast-1`) and prices before Free Tier discounts.

For both estimates, we assumed **250 ms per Lambda invocation** and **5 GB of DynamoDB storage**. We would need to measure the actual execution time again after changing the memory allocation and processor architecture.

| Item | Before (USD/month) | After (USD/month) | Change (USD) |
| --- | ---: | ---: | ---: |
| Amazon CloudWatch Logs | 17.61 | 2.11 | −15.50 |
| API key storage and retrieval | 15.40 | 0.00 | −15.40 |
| AWS Lambda | 13.10 | 3.10 | −10.00 |
| Amazon API Gateway | 12.75 | 3.75 | −9.00 |
| Amazon DynamoDB | 3.40 | 3.77 | +0.37 |
| **Total estimate** | **62.26** | **12.73** | **−49.53** |

![AWS Pricing Calculator showing the initial monthly estimate of USD 62.26]({{< asset "images/3-BlogsPosted/serverless-before.png" >}})

*Figure 1. The original configuration would cost an estimated USD 747.12 over 12 months. [Open original image]({{< asset "images/3-BlogsPosted/serverless-before.png" >}}).*

![AWS Pricing Calculator showing the revised monthly estimate of USD 12.73]({{< asset "images/3-BlogsPosted/serverless-after.png" >}})

*Figure 2. The revised configuration would cost an estimated USD 152.76 over 12 months. [Open original image]({{< asset "images/3-BlogsPosted/serverless-after.png" >}}).*

## Four changes that reduced the estimate

### 1. CloudWatch Logs – Reduce monthly log volume from 25 GB to 3 GB

Logging the full product record with every request can be convenient when debugging. Across 3 million requests, that repeated data made CloudWatch Logs the largest expense in the original estimate.

For the second configuration, we kept details that help trace errors, such as request IDs, status codes, processing times, and key events. At an estimated 3 GB of logs per month, this saved **USD 15.50 a month**.

We also proposed keeping logs for 7 to 14 days in the test environment. Both estimates account for roughly one month of storage, so most of the savings shown here come from sending less data to CloudWatch.

### 2. Payment API key – Count how often the application reads the key

In the first estimate, Lambda called AWS Secrets Manager on every request. Storing one secret cost USD 0.40 per month. The API calls cost **3,000,000 ÷ 10,000 × USD 0.05 = USD 15**. The repeated reads accounted for almost the entire amount.

For a key that rarely changes, we chose a standard `SecureString` parameter in AWS Systems Manager Parameter Store. Lambda can cache the value outside the handler and reuse it while the execution environment stays active. The cache needs a refresh interval so the function picks up key changes.

The **USD 0.00** entry covers Parameter Store at standard throughput. The screenshots do not include a separate estimate for AWS KMS decryption requests. If the application needs automatic credential rotation, we would consider keeping Secrets Manager and caching the secret.

### 3. Lambda – Reduce memory and try arm64

We switched from **1,024 MB on x86_64** to **256 MB on arm64**. At the same 250 ms per invocation, the monthly estimate fell from USD 13.10 to USD 3.10.

Before deploying this change, we would check that the dependencies support arm64 and run the same workload at several memory settings. If execution takes longer with less memory, the savings will change. AWS Lambda Power Tuning can help compare cost and execution time.

### 4. API Gateway – Choose an HTTP API for simple request routing

The API in this example only needs to validate JWTs and forward requests to Lambda. For 3 million requests, switching from a REST API to an HTTP API saved **USD 9 per month**. We would keep a REST API if we needed API keys for individual partners or direct AWS WAF integration with API Gateway.

## Why pay an extra USD 0.37 for DynamoDB?

The original provisioned configuration allocated 1 read capacity unit (RCU) and 2 write capacity units (WCUs), rising to 5 RCUs and 10 WCUs for 120 peak hours each month. For on-demand capacity, we estimated 3 million reads and 3 million writes per month.

These configurations differ in how much traffic they can handle. If promotions shift the busiest hours, on-demand capacity reduces the need to adjust capacity on a schedule. For steady, predictable traffic, we would compare it again with provisioned capacity and auto scaling.

For temporary data such as abandoned shopping carts, DynamoDB Time to Live (TTL) can clean up expired records. Deletion may take several days, so the application still needs to enforce expiration for time-sensitive data such as one-time passwords.

## What I learned

In the Singapore online store example, reducing log volume and API key lookups cut the estimate by **USD 30.90 per month**. To apply that approach to OmniInbox, I first ranked the costs by size.

In the [Sydney estimate](../../2-proposal/) for 6,000 messages per month, Lambda accounts for **USD 0.01** of **USD 8.45**. Even halving Lambda costs would save about half a cent per month using the rounded figures. WAF and CloudFront together account for **USD 7.18**, nearly 85% of the estimate.

I would therefore check the usage limits and supported WAF rules before recommending a CloudFront plan change. The **USD 1.27 per month** in [Workshop 5.5](../../5-workshop/5-cost-optimization/) is a projection if the switch succeeds. We have yet to observe that amount on an actual bill.

## References

- [AWS Pricing Calculator](https://calculator.aws/)
- [AWS Well-Architected – Logging ingestion and storage](https://docs.aws.amazon.com/wellarchitected/latest/serverless-applications-lens/logging-ingestion-and-storage.html)
- [AWS Well-Architected – Lambda cost and performance optimization](https://docs.aws.amazon.com/wellarchitected/latest/serverless-applications-lens/cost-and-performance-optimization.html)
- [Amazon API Gateway – Choosing between REST APIs and HTTP APIs](https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-vs-rest.html)
- Pricing for [AWS Secrets Manager](https://aws.amazon.com/secrets-manager/pricing/), [Parameter Store](https://aws.amazon.com/systems-manager/pricing/), and [AWS KMS](https://aws.amazon.com/kms/pricing/)
- [Amazon DynamoDB – How TTL handles expired items](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/TTL.html)
