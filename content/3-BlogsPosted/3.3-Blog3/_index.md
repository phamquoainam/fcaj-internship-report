---
title: "Blog 3"
date: 2026-12-16
weight: 3
chapter: false
pre: " <b> 3.3. </b> "
---

## Optimizing a serverless backend for 3 million requests per month

**Posted by** Nguyen Doan Truong Vi · [Read the original post on Facebook](https://www.facebook.com/groups/awsstudygroupfcj/permalink/2360273931404232/)

I used AWS Pricing Calculator to estimate costs for an online store in Singapore (ap-southeast-1). The store handles about **3 million requests per month**, with peaks at lunchtime and in the evening. Both scenarios assume 250 ms per Lambda invocation and exclude Free Tier discounts.

### Comparing the two configurations

| Cost item | Before (USD/month) | After (USD/month) |
| --- | ---: | ---: |
| Amazon CloudWatch Logs | 17.61 | 2.11 |
| API key storage and retrieval | 15.40 | 0.00 |
| AWS Lambda | 13.10 | 3.10 |
| Amazon API Gateway | 12.75 | 3.75 |
| Amazon DynamoDB | 3.40 | 3.77 |
| **Estimated total** | **62.26** | **12.73** |

The estimated monthly cost fell by **USD 49.53**, or **79.6%**. Reducing log volume and repeated API key lookups accounts for USD 30.90 of the monthly savings.

### Four changes that reduced the estimate

1. **CloudWatch Logs.** Keep errors and important events instead of recording every request in full. The estimated monthly log volume falls from 25 GB to 3 GB.
2. **API key retrieval.** The original configuration called Secrets Manager on all 3 million requests. For an infrequently changed key, I chose a SecureString parameter in the Standard tier of Parameter Store and reused the retrieved value within each Lambda execution environment.
3. **Lambda.** Switch from 1,024 MB on x86_64 to 256 MB on arm64. The calculation assumes a constant duration of 250 ms, so execution time and library compatibility need testing before deployment.
4. **API Gateway.** After reviewing the application’s requirements, I selected an HTTP API to forward requests to Lambda and validate JWTs.

### Why did DynamoDB cost more?

For 5 GB of data, the On-Demand estimate assumes 3 million reads and 3 million writes per month. This adds **USD 0.37 per month** compared with the Provisioned configuration in the example. The two options handle peaks differently, so I also need to consider whether the selected capacity can serve the busiest hours.

### AWS Pricing Calculator estimates

**Before optimization · USD 62.26 per month**

![Initial estimate for five services in Singapore](/images/3-BlogsPosted/serverless-before.png)

**After optimization · USD 12.73 per month**

![Revised estimate with four services incurring charges in Singapore](/images/3-BlogsPosted/serverless-after.png)

Both screenshots show estimates based on the assumptions above. Actual charges depend on traffic, execution time, and log volume.
