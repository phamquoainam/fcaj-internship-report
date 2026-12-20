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
| **Technical knowledge** | Fair | I can explain how [two different database needs](../1-worklog/1.5-week5/) arise in an online shop. A standby helps restore service after a failure, while a read replica can share the load when many customers browse the catalogue. I still need practice estimating the cost of each option at scale. |
| **Independent learning and research** | Good | I studied on AWS Skill Builder, worked through AWS Study Group lab videos and completed [12 Cloud Quest assignments](../1-worklog/1.3-week3/). When I used ChatGPT to explore a question, I checked the answer against AWS documentation and changed one condition in the exercise to test my understanding. |
| **Initiative** | Good | While writing [my blog post on CloudFront and GTA VI](../3-blogsposted/3.1-blog1/), I looked for additional sources to check the figures. That helped me distinguish the combined traffic for gaming and video services from downloads of a single game. |
| **Discipline and compliance** | Good | I set aside time for independent study, attended 10 office sessions and completed my [12-week worklog](../1-worklog/). I had to estimate some lab dates when compiling my notes. I should record the date as soon as I save each result. |
| **Communication** | Good | When talking to mentors and fellow students, I practised explaining my understanding of a problem before asking a question. Writing for AWS Study Group VN also taught me to use familiar examples to explain technical concepts. |
| **Teamwork** | Good | Duy and I agreed on how to issue WebSocket tickets. When preparing tests with Nhật Anh and Trung Nam, I shared sample data, steps and expected results so they could run the checks independently. |
| **Problem-solving** | Good | Asking [why a connection might fail even after I opened the port](../1-worklog/1.3-week3/) taught me to check the machine's address and trace traffic in both directions before deciding which setting to change. |
| **Contribution to the Workshop** | Good | I worked on message intake, storage and the REST API for OmniInbox. I documented [how I fixed a bug that could cause agents to overlook new messages](../5-workshop/#gap-c) and included test results from before and after the fix. |

### From understanding a design to recommending a change

[Vĩ's post on cost optimisation](../3-blogsposted/3.3-blog3/) taught me to look at individual costs to decide where to start. In [our team's estimate](../5-workshop/5-cost-optimization/), CloudFront and WAF accounted for $7.18 of the $8.45 monthly total. Switching plans looked attractive at first. Before recommending a change, though, I would need to check whether the new plan would support our protection rules and give us the log details we rely on for troubleshooting.

**After 12 weeks, I have reached the first part of my goal.** For systems similar in scale to the projects I have worked on, I can explain how the components work together, compare design options and identify areas for improvement. I still need experience using operational data to judge whether the benefits of a change justify the cost and risk to a business.

In my next university and personal projects, I plan to record the options I considered and why I chose one over the others. Once the application is running, I want to compare the results with my expectations and use what I learn in my next design.
