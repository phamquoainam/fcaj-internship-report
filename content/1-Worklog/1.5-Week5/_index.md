---
title: "Week 5 Worklog"
date: 2026-10-26
weight: 5
chapter: false
pre: " <b> 1.5. </b> "
---

### Week 5 Objectives

- Study content delivery through CloudFront and request filtering at the application layer.
- Select storage and query patterns for individual orders and aggregate reports.
- Identify which reads need the source of truth and which can tolerate propagation delay.

### Tasks to be carried out this week

| Day | Task | Start Date | Completion Date | Reference Material |
| :---: | --- | :---: | :---: | --- |
| Mon | - Study HTTPS, ACM certificates, CloudFront and private S3 origins.<br>&emsp;+ Compare CloudFront access with a direct S3 request.<br>&emsp;+ Review Amplify Hosting as a frontend deployment option. | 26/10/2026 | 26/10/2026 | [FCAJ · CloudFront](https://000094.awsfcaj.com/)<br>[Video · CloudFront](https://www.youtube.com/watch?v=n3uovWBqA88&list=PLahN4TLWtox2a3vElknwzU_urND8hLn1i&index=144)<br>[CloudFront OAC](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-restricting-access-to-s3.html)<br>[ACM & CloudFront](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/cnames-and-https-requirements.html)<br>[Amplify Hosting](https://docs.aws.amazon.com/amplify/latest/userguide/welcome.html) |
| Tue | - Study web ACLs, WAF rule order and CloudFront association.<br>&emsp;+ Distinguish WAF, Shield and S3 Block Public Access.<br>&emsp;+ Identify requests that should succeed or be blocked. | 27/10/2026 | 27/10/2026 | [FCAJ · WAF](https://000026.awsfcaj.com/)<br>[Web ACL](https://docs.aws.amazon.com/waf/latest/developerguide/web-acl-associating-aws-resource.html)<br>[Security & compliance](https://docs.aws.amazon.com/whitepapers/latest/aws-overview/security-services.html)<br>[S3 Block Public Access](https://docs.aws.amazon.com/AmazonS3/latest/userguide/access-control-block-public-access.html) |
| Wed | - Study Module 7 · Databases.<br>&emsp;+ Compare relational and NoSQL models.<br>&emsp;+ Follow the RDS application lab.<br>&emsp;+ Compare failover and read scaling. | 28/10/2026 | 28/10/2026 | [AWS Skill Builder](https://skillbuilder.aws/learn/94T2BEN85A/aws-cloud-practitioner-essentials)<br>[Video · RDS & Aurora](https://www.youtube.com/watch?v=qbrobQZrokY&list=PLahN4TLWtox2a3vElknwzU_urND8hLn1i&index=218)<br>[Video · RDS instance](https://www.youtube.com/watch?v=SlP-KdSs3IM&list=PLahN4TLWtox2a3vElknwzU_urND8hLn1i&index=225)<br>[RDS Multi-AZ](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Concepts.MultiAZ.html) |
| Thu | - Study DynamoDB keys and capacity modes.<br>&emsp;+ Compare key-based reads, caching and keyword search. | 29/10/2026 | 29/10/2026 | [FCAJ · DynamoDB](https://000060.awsfcaj.com/)<br>[Video · DynamoDB console](https://www.youtube.com/watch?v=_2vrHA0s-DY&list=PLahN4TLWtox2a3vElknwzU_urND8hLn1i&index=259)<br>[DynamoDB capacity](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/HowItWorks.ReadWriteCapacityMode.html)<br>[OpenSearch Service](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/what-is.html) |
| Fri | - Practise reads and updates, then compare GetItem, Query and Scan.<br>&emsp;+ Explore change capture with DynamoDB Streams.<br>- Relate Module 8 to sales reporting from S3.<br>&emsp;+ Explore answering questions from S3 documents with Bedrock Knowledge Bases. | 30/10/2026 | 30/10/2026 | [DynamoDB · Query](https://docs.aws.amazon.com/amazondynamodb/latest/APIReference/API_Query.html)<br>[DynamoDB · GSI](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/GSI.html)<br>[Video · Key design](https://www.youtube.com/watch?v=kTroCGJwA3g&list=PLahN4TLWtox2a3vElknwzU_urND8hLn1i&index=262)<br>[AWS Analytics](https://docs.aws.amazon.com/whitepapers/latest/aws-overview/analytics.html)<br>[DynamoDB Streams](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Streams.html)<br>[Knowledge Bases](https://docs.aws.amazon.com/bedrock/latest/userguide/knowledge-base.html) |

### Week 5 Achievements

- I compared the data needs of different features in the same online store.

    | Requirement | Option | Reason |
    | --- | --- | --- |
    | Order and product details | RDS or Aurora | The data has explicit relationships and queries need joins. |
    | Recent activity for one customer | DynamoDB | Records can be grouped by customer and sorted by time. |

- In the DynamoDB exercise, I chose the read operation based on the keys available to me.

    - GetItem requires the full primary key. Query selects a partition key and can constrain the sort key. Scan reads through the table or index.
    - A different access pattern may justify a GSI, with additional write costs.
    - On-demand suits unpredictable traffic. For stable traffic, I can compare provisioned capacity with auto scaling.

- I changed the request from “find this product ID” to “search for jackets and filter by price.” **Amazon OpenSearch Service** can index content for the latter. **DynamoDB Streams** can supply table changes to a Lambda consumer that updates the index. Checkout must still validate price and stock at the source if the index lags.

    - For document-based applications, Amazon DocumentDB is an option after checking MongoDB compatibility. Amazon Neptune suits questions that traverse several relationships between customers, products and purchases.

- I could follow a file request through **CloudFront**.

    - A valid edge copy can satisfy a request. When the object must be fetched, CloudFront contacts S3.
    - With OAC, I use an S3 bucket origin and scope read access to the distribution. S3 website endpoints do not support OAC.
    - I compare access to the same object through both paths and account for cached responses.

- I could distinguish **WAF** rules applied to viewer requests from **OAC** controls on access to the S3 origin. A blocked response needs to be traced to the layer that produced it.

- I reviewed the CloudFront and S3 diagram by asking how a viewer could download an image and what the bucket policy would allow at the direct S3 URL. For a private bucket I kept Block Public Access enabled and limited read access to the intended distribution through OAC.

- For the same shop, I asked **what happens if the primary database fails at checkout?**

    - In a Multi-AZ RDS deployment with one standby, the standby supports failover. For heavy catalogue reads, I would consider a read replica and account for replication lag.
    - ElastiCache can serve repeated catalogue requests. At checkout the application still needs current prices and stock from the source of truth because cached data can be stale.
    - An accidental deletion can also replicate. Recovery then depends on a backup or a suitable restore point before the deletion.
