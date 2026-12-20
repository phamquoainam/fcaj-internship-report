---
title: "Self-evaluation"
date: 2026-12-20
weight: 6
chapter: false
pre: " <b> 6. </b> "
---

When I started my internship at AWS, I wanted to learn to read a company's infrastructure diagram and explain why its engineers chose that design. I also wanted to understand when to leave a system as it is, when to improve it and how each change might affect costs and the people using it.

In [my first week](../1-worklog/1.1-week1/), I still had to pause at each arrow in a website diagram to work out where a request came from and where it went next. By [week 8](../1-worklog/1.8-week8/), I was using the six pillars of the AWS Well-Architected Framework to review the architecture of an online shop. I started with a customer who had placed an order but still saw “Processing” on the screen.

By then I could distinguish the moment the system accepted the request from the moment it saved the order. I also knew which metrics could help me tell whether the order was waiting in a queue or the application was taking too long to process it. That exercise helped me see how the services I had studied separately worked together.

### My self-evaluation after 12 weeks

| Criterion | Rating | My assessment |
| --- | :---: | --- |
| **Technical knowledge** | Fair | I now start with the problem a business needs to solve when choosing an AWS service. In [a database exercise](../1-worklog/1.5-week5/), I considered an RDS Multi-AZ deployment with one standby to keep an online shop available if the primary failed. For a slow catalogue page under heavy read traffic, I considered a read replica and the effect of replication lag.<br>I rated myself Fair because I still need practice using operational data to compare the costs and benefits of each option. |
| **Independent learning and research** | Good | I combined AWS Skill Builder lessons with AWS Study Group lab videos and completed [12 Cloud Quest assignments](../1-worklog/1.3-week3/). After a lesson, I often changed one assumption to test my understanding.<br>For [an EC2 instance running just a few hours a week](../1-worklog/1.2-week2/), I explored which charges would continue after I stopped it. I discussed this with ChatGPT and checked the AWS documentation. I learned to account for EBS storage separately because it can still incur charges while the instance is stopped. |
| **Initiative** | Good | While preparing [my post on CloudFront and GTA VI](../3-blogsposted/3.1-blog1/), I wanted to check whether the 122 Tbps figure described downloads of that game alone. A closer reading of the AWS article showed that the figure covered both game downloads and video traffic.<br>I also sought out an analysis by RIPE Labs of the content delivery networks that players used. In my post, I explained what each figure covered to avoid misleading readers. |
| **Discipline and compliance** | Good | I attended 10 office sessions and kept up my independent study while working on the project. My [12-week worklog](../1-worklog/) records daily tasks, references and weekly results. I also saved check-in photos and wrote up [the three events I attended](../4-eventparticipated/).<br>I had to estimate a few lab dates when compiling the report and noted this in my worklog. Next time, I will include the date in each filename as soon as I save my results. |
| **Communication** | Good | When speaking with mentors and fellow students, I practised explaining what I had tried and where I was stuck. I also learned to make vague requirements more specific.<br>After [the session on Kiro](../4-eventparticipated/4.1-event1/), I started writing down what a user would do and what they should see before coding a feature for a university project. Having the same example to refer to made it easier for the team to agree on when a feature was complete. |
| **Teamwork** | Good | In [week 9](../1-worklog/1.9-week9/), Duy and I agreed on how to establish WebSocket connections. I issued tickets through the REST API, and Duy handled the connections.<br>In [week 12](../1-worklog/1.12-week12/), I prepared instructions for Nhật Anh and Trung Nam on creating, checking and removing test data. When Nhật Anh retried a failed message in the Portal, I checked the result against the server records. Together we confirmed that the status changed from `FAILED` to `SENT`, the message ID stayed the same and no duplicate appeared in the history. |
| **Problem-solving** | Good | In [a networking lab](../1-worklog/1.3-week3/), I practised narrowing down why a server might still be unreachable after I opened the port. I checked the machine's address, routing tables and network rules in both directions.<br>If the intended service returned a `403` response, I shifted my attention to identity and permissions. The exercise taught me to use each result to decide what to investigate next and avoid changing several settings at once. |
| **Contribution to the Workshop** | Good | I worked on message intake, storage and the REST API for OmniInbox. I [fixed a bug that cleared the unread count](../5-workshop/#gap-c) when a new message arrived while an agent was replying. After I added a conversation version check, the number of local tests passing rose from four out of five to all five.<br>In the [message recovery guide](../5-workshop/4-testing-demo/3-deduplication-retry-dlq/), I also explained how to compare message IDs before and after reprocessing so readers could verify the outcome themselves. |

### From understanding a design to recommending a change

[Vĩ's post on cost optimisation](../3-blogsposted/3.3-blog3/) taught me to look at individual costs to decide where to start. In [our team's estimate](../5-workshop/5-cost-optimization/), CloudFront and WAF accounted for $7.18 of the $8.45 monthly total. Switching plans looked attractive at first. Before recommending a change, though, I would need to check whether the new plan would support our protection rules and give us the log details we rely on for troubleshooting.

**After 12 weeks, I have reached the first part of my goal.** For systems similar in scale to the projects I have worked on, I can explain how the components work together, compare design options and identify areas for improvement. I still need experience using operational data to judge whether the benefits of a change justify the cost and risk to a business.

In my next university and personal projects, I plan to record the options I considered and why I chose one over the others. Once the application is running, I want to compare the results with my expectations and use what I learn in my next design.
