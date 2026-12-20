---
title: "Week 1 Worklog"
date: 2026-10-01
weight: 1
chapter: false
pre: " <b> 1.1. </b> "
---

### Week 1 Objectives

- Get familiar with First Cloud AI Journey and the AWS Study Group labs.
- Learn to secure an account, find services and check costs before a lab.
- Read a small architecture diagram and explain how a user reaches the application.

### Tasks to be carried out this week

| Day | Task | Start Date | Completion Date | Reference Material |
| :---: | --- | :---: | :---: | --- |
| Thu | - Review the internship requirements, worklog format and AWS account setup guide.<br>- Study Compute & Networking in HCMUTE’s Head in the Cloud programme.<br>&emsp;+ Compare service models and management responsibilities.<br>&emsp;+ Read the AWS symbols on a sample diagram. | 01/10/2026 | 01/10/2026 | [First Cloud Journey Kick off 2024](https://www.youtube.com/watch?v=AQlsd0nWdZk&list=PLahN4TLWtox2a3vElknwzU_urND8hLn1i)<br>[Head in the Cloud · HCMUTE](https://docs.google.com/spreadsheets/d/1dEtP3sYTaaOk0xDScSW3qLZTFD5DSaxsFkm8utMNKKQ/edit?gid=0#gid=0)<br>[FCAJ · AWS account](https://000001.awsfcaj.com/)<br>[Cloud models](https://docs.aws.amazon.com/whitepapers/latest/aws-overview/types-of-cloud-computing.html)<br>[AWS Architecture Icons](https://aws.amazon.com/architecture/icons/) |
| Fri | - Explore the AWS Management Console and check the account and Region.<br>&emsp;+ Review MFA, credits, billing and budget alerts.<br>&emsp;+ Consider how resource tags help with post-lab checks.<br>- Explore Amazon Bedrock through a customer feedback summary example. | 02/10/2026 | 02/10/2026 | [Video · AWS tools](https://www.youtube.com/watch?v=2PQYqH_HkXw&list=PLahN4TLWtox2a3vElknwzU_urND8hLn1i&index=8)<br>[Video · MFA](https://www.youtube.com/watch?v=1dG5xutGbr4&list=PLahN4TLWtox2a3vElknwzU_urND8hLn1i&index=12)<br>[FCAJ · AWS Budgets](https://000007.awsfcaj.com/)<br>[Video · Cost & support](https://www.youtube.com/watch?v=IY61YlmXQe8&list=PLahN4TLWtox2a3vElknwzU_urND8hLn1i&index=9)<br>[Tag Editor](https://docs.aws.amazon.com/tag-editor/latest/userguide/tag-editor.html)<br>[Amazon Bedrock](https://docs.aws.amazon.com/bedrock/latest/userguide/what-is-bedrock.html) |

### Week 1 Achievements

- In the **1 October Compute & Networking session** at HCMUTE, I practised reading a website architecture diagram. I started with one question. Where does a request go between entering a URL and seeing the page?

- I traced the request from the browser to the entry point, the server and the data store.

    - I distinguish AWS Cloud, Region, VPC and Availability Zone boundaries from service icons. Each connection should indicate who initiates the request and what data moves.
    - When reading a draw.io diagram, I check the names against AWS Architecture Icons. A connection I cannot explain gives me a question for the next lab.

- I learned when to use the **root user** and when to use a **day-to-day identity**.

    - The root user is reserved for specific account operations. MFA adds a sign-in check.
    - For labs, I need an identity with permissions appropriate to the task.

- I could interpret the **Billing** console.

    - Credits show the balance available for eligible charges.
    - To see what a lab actually cost, I need the breakdown by service and billing period.

- Tags such as `Project` and `Environment` help with post-lab cleanup. AWS Resource Groups Tag Editor can locate supported resources by tag and Region. I still need to check individual services for anything untagged.

- I found it useful to follow an AWS Study Group video and lab, then change one assumption at a time with ChatGPT. For a site serving just HTML and images, I would consider static hosting before committing to an always-on server.
