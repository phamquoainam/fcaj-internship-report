---
title: "Sharing and Feedback"
date: 2026-12-20
weight: 7
chapter: false
pre: " <b> 7. </b> "
---

Two [AWS Cloud Quest](../1-worklog/1.3-week3/) exercises have stayed with me because they made me think about website design in very different ways. A surf conditions page needed little more than a place to store and serve a few static files. In an exercise about replacing a failed server, I had to consider how the system would detect the failure and where it would send users next.

Those small exercises often made me think about projects I had built at university. If real customers started relying on one of my applications tomorrow, what would I need to change? That question drew me to the stories of how large companies move their systems to AWS and run them there.

### What I took from industry talks into my own projects

Just before my internship, I attended [AWS Cloud and AI Day](../4-eventparticipated/4.1-event1/) and heard about Techcombank's transformation and how TCBS was bringing AI into software development. One detail reminded me of working on group assignments. When someone takes over a task, where can they find the original requirements, the decisions the team has made and the work still in progress?

I tried the approach to writing specifications that I saw in the Kiro session, first in a personal project and later in university assignments. Before writing code, I wrote down the requirement and an example of the expected result. When I came back a few days later, I could still remember why I had chosen that approach. In a group, we could all comment on the same example before starting implementation.

### What I learned from talking to others

During my 10 sessions at the office, I talked with mentors and students from other universities about studying AWS independently and dividing up project work. Those conversations made me reconsider how I plan my time. On my own, I might spend an entire afternoon exploring a service out of curiosity. In a team, I need to know who is waiting for my work so I can prioritise what they need.

After the SQS session at [FCAJ Community Day](../4-eventparticipated/4.2-event2/), I tried to explain why a customer might place an order successfully and still be waiting for a confirmation email. I began pausing at each step in a diagram to ask what had finished and what was still pending. I also enjoyed hearing Khang describe the changes her team made to their card game before settling on its final architecture.

I remember a short question from [Cloud Mastery FPT](../4-eventparticipated/4.3-event3/). Four tasks, each capable of handling up to 100 requests per second, are serving 300 requests per second between them. What happens if one stops? The remaining three can just manage the load, but they have no capacity to spare. Now, when I see two Availability Zones on an AWS diagram, I want to know whether one could handle all the traffic at peak hours if the other went down.

### How I feel about FCAJ and what I would improve

I am **very satisfied** with my internship at FCAJ. What I value most after these three months is having a way to keep learning about cloud infrastructure on my own. I can take a problem from a project, find relevant documentation, set up a small experiment and write about what I learned. While writing [my first post for the community](../3-blogsposted/3.1-blog1/), I discovered that some ideas I thought I understood well deserved a closer look.

If I could add one activity for future interns, I would suggest **a session with a mentor to review a company's architecture before and after migrating to AWS**. An anonymised case could describe the original problem, traffic volume and budget. I would like each group to propose a design first. Then the mentor could explain what the company chose, why it made that decision and how the results compared with its expectations.

I have three smaller suggestions based on my experience studying and preparing this report.

- **Pair lessons with practical exercises.** Each topic could include a reading, a lab showing when it was last updated and a question to help students check their understanding.
- **Put key dates on one calendar.** Teams could adjust their plans more easily if they could see changes to team formation dates and deadlines for the Proposal, Workshop and individual report in one place.
- **Show examples of what the report requires at orientation.** A daily worklog entry with references, an example of acceptable evidence of event attendance and guidance on individual and group work would help students decide what to keep from day one.

### Would I recommend FCAJ to friends?

**Yes.** I would recommend FCAJ to friends who have built applications at university and want to understand the infrastructure behind them. I would encourage them to bring along a diagram from an old project. After three months, open it again. What would you keep, what would you change and how would you know whether the new design was better?

Thank you to the organisers, mentors and fellow students who learned alongside me throughout the internship.
