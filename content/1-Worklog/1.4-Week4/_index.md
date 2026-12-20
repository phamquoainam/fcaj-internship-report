---
title: "Week 4 Worklog"
date: 2026-10-19
weight: 4
chapter: false
pre: " <b> 1.4. </b> "
---

### Week 4 Objectives

- Compare compute options for an application with changing demand.
- Practise with Lambda and select storage according to the workload.
- Choose how to run a web application, scheduled task or batch job.

### Tasks to be carried out this week

| Day | Task | Start Date | Completion Date | Reference Material |
| :---: | --- | :---: | :---: | --- |
| Mon | - Continue module 2 on scaling.<br>&emsp;+ Review EC2 Auto Scaling and instance health checks.<br>&emsp;+ Explore traffic distribution with Elastic Load Balancing. | 19/10/2026 | 19/10/2026 | [AWS Skill Builder](https://skillbuilder.aws/learn/94T2BEN85A/aws-cloud-practitioner-essentials)<br>[Video · Auto Scaling](https://www.youtube.com/watch?v=bbLcPitXJSY&list=PLahN4TLWtox2a3vElknwzU_urND8hLn1i&index=79)<br>[ELB](https://docs.aws.amazon.com/elasticloadbalancing/latest/userguide/what-is-load-balancing.html) |
| Tue | - Study EC2, Lambda and containers in Module 3.<br>&emsp;+ Distinguish ECR, ECS, EKS and Fargate.<br>&emsp;+ Compare hosting a small site, deploying a web application and running batch jobs.<br>&emsp;+ Explore how Lambda could request a summary through the Converse API. | 20/10/2026 | 20/10/2026 | [AWS Skill Builder](https://skillbuilder.aws/learn/94T2BEN85A/aws-cloud-practitioner-essentials)<br>[Lambda basics](https://docs.aws.amazon.com/lambda/latest/dg/getting-started.html)<br>[AWS Containers](https://docs.aws.amazon.com/whitepapers/latest/aws-overview/containers.html)<br>[Lambda practices](https://docs.aws.amazon.com/lambda/latest/dg/best-practices.html)<br>[Converse API](https://docs.aws.amazon.com/bedrock/latest/userguide/conversation-inference.html) |
| Wed | - Practise starting and stopping EC2 with Lambda.<br>&emsp;+ Check tags, function permissions, logs and instance state.<br>&emsp;+ Review automated scheduling with EventBridge Scheduler. | 21/10/2026 | 21/10/2026 | [FCAJ · Lambda](https://000022.awsfcaj.com/)<br>[Video · Lambda role](https://www.youtube.com/watch?v=7_1A2Jxl7_c&list=PLahN4TLWtox2a3vElknwzU_urND8hLn1i&index=166)<br>[Video · Check result](https://www.youtube.com/watch?v=lwTy-DeCuBY&list=PLahN4TLWtox2a3vElknwzU_urND8hLn1i&index=169)<br>[EventBridge Scheduler](https://docs.aws.amazon.com/scheduler/latest/UserGuide/what-is-scheduler.html)<br>[S3 event notifications](https://docs.aws.amazon.com/AmazonS3/latest/userguide/notification-how-to-event-types-and-destinations.html) |
| Thu | - Study EBS, EFS, FSx and S3 in Module 6.<br>&emsp;+ Compare block, shared file and object storage.<br>&emsp;+ Distinguish hybrid storage access from moving a dataset to AWS. | 22/10/2026 | 22/10/2026 | [AWS Skill Builder](https://skillbuilder.aws/learn/94T2BEN85A/aws-cloud-practitioner-essentials)<br>[Video · Storage](https://www.youtube.com/watch?v=hsCfP0IxoaM&list=PLahN4TLWtox2a3vElknwzU_urND8hLn1i&index=103)<br>[Amazon EFS](https://aws.amazon.com/efs/)<br>[AWS DataSync](https://docs.aws.amazon.com/datasync/latest/userguide/what-is-datasync.html) |
| Fri | - Create an S3 bucket and upload files.<br>&emsp;+ Inspect object keys and versions.<br>&emsp;+ Review lifecycle rules and cleanup.<br>&emsp;+ Compare retrieval time and cost across storage classes. | 23/10/2026 | 23/10/2026 | [FCAJ · S3](https://000057.awsfcaj.com/)<br>[Video · S3 bucket](https://www.youtube.com/watch?v=YPqB11Jhu8g&list=PLahN4TLWtox2a3vElknwzU_urND8hLn1i&index=137)<br>[Video · Versioning](https://www.youtube.com/watch?v=85Q1Tgdey18&list=PLahN4TLWtox2a3vElknwzU_urND8hLn1i&index=146)<br>[S3 Lifecycle](https://docs.aws.amazon.com/AmazonS3/latest/userguide/object-lifecycle-mgmt.html) |

### Week 4 Achievements

- In the **Lambda lab for stopping EC2 instances**, I checked the result in two places.

    - Check the request ID, duration, memory use and errors in the log.
    - In the EC2 lab, I also had to confirm the intended instance ID and state. A completed invocation could still have selected the wrong target.

- The EC2 lab made me consider a classroom that only needs instances for a few hours each day. **EventBridge Scheduler** can invoke a function on a schedule. I would verify the time zone, tag filter and behaviour when a machine is already stopped. Shared instances needed after hours must be excluded.

- The Cloud Quest recovery exercise helped me distinguish load balancing from scaling.

    - A load balancer uses target health to direct requests.
    - Auto Scaling maintains desired capacity within minimum and maximum limits. Replacing a failed instance can leave the desired size unchanged.
    - An ALB supports HTTP path routing, an NLB handles transport connections and a Gateway Load Balancer supports virtual network appliances.

- I could choose a compute model based on what the application needs to control.

    | Model | When I would consider it |
    | --- | --- |
    | EC2 | The workload needs operating system control or custom software. |
    | Containers | The application and its dependencies need a consistent runtime across environments. |
    | Lambda | A bounded task runs on an event, such as stopping instances with a particular tag. |

- I sketched how **Lambda and Amazon Bedrock** could handle lengthy feedback. Lambda would send the relevant text through `Converse`. I wanted three short items covering the customer’s issue, action taken and outstanding work. Unresolved conversations should stay marked as unresolved.

    - If inference is slow, the agent still needs access to the original message. I would keep summarisation separate from the write that saves the message.

- I could choose storage for an application running on several servers.

    - EBS provides block storage, EFS provides shared files and S3 stores objects by bucket and key.
    - Considering an upload to server A followed by a read from server B showed me why both need access to the file.
    - For a versioned S3 bucket, I also need to include previous versions in the storage estimate.

- In the S3 lab I checked the object key and version of the uploaded file. During cleanup it is easy to overlook storage used by older versions of the same key if I only look at the current object list.
