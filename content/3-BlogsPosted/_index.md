---
title: "Blogs Posted"
date: 2026-12-16
weight: 3
chapter: false
pre: " <b> 3. </b> "
---

Our OmniInbox team shared these four posts in AWS Study Group VN. In the first post, I explored how CloudFront handles thousands of requests for the same game chunk. That raised a related question for me while reviewing the OmniInbox backend. If SQS delivers a message twice, how can we make sure an agent sees it only once?

Khanh Duy and Truong Vi explore two other questions I use when reviewing a deployment. Does the API return the data the frontend expects? Which cost is worth optimizing first? In the fourth post, Trung Nam revisits duplicate delivery through a scheduled email report. I close each post by relating the example to a configuration or test result from our workshop.

### [Blog 1 – How does CloudFront reduce origin load during a game release like GTA VI?](3.1-blog1/)

When many players download a large game at once, does every download need to reach the origin? This post explains how CloudFront reuses data across cache layers and combines simultaneous requests for the same file.

**Posted by** Pham Hoai Nam · [Read the original post on Facebook](https://www.facebook.com/groups/awsstudygroupfcj/permalink/2348790899219202/)

### [Blog 2 – Why does the API return HTML when the frontend works?](3.2-blog2/)

A product request can return a web page with status 200 even though the API reported a 404. This post traces the response through CloudFront when Amazon S3 and API Gateway share a domain.

**Posted by** Khanh Duy · [Read the original post on Facebook](https://www.facebook.com/groups/awsstudygroupfcj/permalink/2364832274281731/)

### [Blog 3 – Optimizing a serverless backend for 3 million requests per month](3.3-blog3/)

For the same request volume, two configurations yielded monthly estimates of USD 62.26 and USD 12.73. The author explains the four largest savings and why DynamoDB costs increased slightly.

**Posted by** Nguyen Doan Truong Vi · [Read the original post on Facebook](https://www.facebook.com/groups/awsstudygroupfcj/permalink/2360273931404232/)

### [Blog 4 – Moving recurring jobs from crontab on EC2 to EventBridge Scheduler and AWS Lambda](3.4-blog4/)

A report scheduled for 8 a.m. arrives three times. This post shows how to move scheduling off EC2 and recognize a repeated send after a Lambda timeout.

**Posted by** Duong Trung Nam · [Read the original post on Facebook](https://www.facebook.com/groups/awsstudygroupfcj/posts/2376039456494346/)
