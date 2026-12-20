---
title: "Self-evaluation"
date: 2026-12-20
weight: 6
chapter: false
pre: " <b> 6. </b> "
---

In [my first session at HCMUTE](../1-worklog/1.1-week1/), I practised reading a website architecture diagram. I followed each arrow from the moment someone typed in a web address until the page appeared in their browser. Whenever I couldn't explain a step, I wrote down a question to explore in the next lab.

Towards the end of the internship, I traced the path of a request again, this time for [a blog post on how CloudFront delivered GTA VI](../3-blogsposted/3.1-blog1/) that I shared with AWS Study Group VN. I had to explain what happens when thousands of people try to download the same part of a game while the cache is still empty. Some passages in the documentation seemed perfectly clear until I tried to put them into my own words. Then I knew which parts I needed to read again.

That is where I see the biggest change in myself over the past three months. I've learned to follow up on my own questions, test my understanding in a lab and share what I've learned with more confidence.

### How I rate my progress

| Criterion | Rating | My assessment |
| --- | :---: | --- |
| **Technical knowledge** | Fair | I've learned to choose services based on what an application needs to do. In [week 5](../1-worklog/1.5-week5/), I compared looking up an order with viewing a customer's recent activity to decide how to store the data. I still need practice estimating how costs change as the number of users grows. |
| **Independent learning and research** | Good | I usually started with a lesson on AWS Skill Builder, then followed an AWS Study Group lab video. When I got stuck, I asked ChatGPT follow-up questions and checked the answers against AWS documentation. I completed [all 12 AWS Cloud Quest – Cloud Practitioner assignments](../1-worklog/1.3-week3/). |
| **Initiative** | Good | While researching my blog post, I looked for figures from several sources. Checking what the chart covered helped me catch an important detail. The 122 Tbps figure included both video traffic and game downloads. Attributing it all to GTA VI would have misled readers. |
| **Discipline and compliance** | Good | I made time for independent study, attended all 10 office sessions and completed my [12-week worklog](../1-worklog/). I need to record my work closer to the time I do it. I had to estimate a few lab dates when I put my notes together. |
| **Communication** | Good | Talking with mentors and students from other universities helped me explain what I had tried, what I understood and where I was stuck. I found it easier to start a conversation when I had a specific example to discuss. |
| **Teamwork** | Good | Duy and I agreed on how to issue WebSocket tickets before we each worked on our part. When preparing tests with Nhật Anh and Trung Nam, I shared sample data, steps and expected results so they could check their work independently. |
| **Problem-solving** | Good | Asking [why a connection might fail even after I opened the port](../1-worklog/1.3-week3/) taught me to check the machine's address and trace traffic in both directions before deciding which setting to change. |
| **Contribution to the Workshop** | Good | I worked on message intake, storage and the REST API for OmniInbox. I also documented [how I found and fixed a bug that could cause agents to overlook new messages](../5-workshop/#gap-c) and included test results so readers could compare the behaviour before and after the fix. |

### What I want to keep working on

In [Vĩ's post on cost optimisation](../3-blogsposted/3.3-blog3/), I noticed how he compared the estimates one item at a time. It made me realise how easily I could spend hours trying to cut the cost of a service that accounts for very little of the total.

For my next project, I want to prepare an estimate before deployment, compare it with actual spending and write about where my assumptions fell short. I plan to keep blogging after the internship because writing helps me spot gaps in my understanding.
