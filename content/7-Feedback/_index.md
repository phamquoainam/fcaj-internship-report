---
title: "Sharing and Feedback"
date: 2026-12-20
weight: 7
chapter: false
pre: " <b> 7. </b> "
---

Three months at FCAJ helped me understand why I want to pursue a career in cloud infrastructure. I used to spend most of my time on university projects getting the features to work. Now, when I open an old project, I also think about what it would take to keep the application running reliably if customers depended on it every day.

I started thinking about this during a couple of [AWS Cloud Quest](../1-worklog/1.3-week3/) exercises. A surf conditions page needed little more than a place to store and serve a few static files. In an exercise about replacing a failed server, I had to consider how the system would detect the failure and direct users to another machine. I became curious about how large companies handle these decisions when moving a service that customers already rely on to AWS.

### What I took from industry talks into my own projects

Just before my internship, I attended [AWS Cloud and AI Day](../4-eventparticipated/4.1-event1/) and heard about Techcombank's transformation and how TCBS was bringing AI into software development. What stayed with me was the idea of keeping requirements, design decisions and unfinished work in one place so that someone else could pick up a task.

I imagined taking over an online shop partway through a move to AWS. Beyond the architecture diagram, I would need to know which components could move first while customers continued to place orders. I would also need to know how to spot problems affecting customers and when to switch back to the old system. Thinking about the possibility of running both systems for a while helped me understand why the migration plan and the cost estimate belong together.

One idea I could use straight away was the approach to writing specifications I saw in the Kiro session. I tried it first on a personal project and then on university assignments. Before writing code, I wrote down the requirement and an example of the expected result. When I came back a few days later, I could still remember why I had chosen that approach. In a group, we could all comment on the same example from the start.

### What I learned from talking to others

During my 10 sessions at the office, I talked with mentors and students from other universities about studying AWS and dividing up project work. When studying alone, I tend to spend a lot of time exploring the first approach that makes sense to me. Hearing how others approached the same problem helped me practise explaining why I had chosen a particular solution and when I would choose a different one.

After the SQS session at [FCAJ Community Day](../4-eventparticipated/4.2-event2/), I began pausing at each step in a diagram to ask what had finished and what was still pending. I also enjoyed hearing Khang describe the changes her team made to their card game. I would have missed that part of the story from the final diagram alone.

I remember a problem from [Cloud Mastery FPT](../4-eventparticipated/4.3-event3/). Four tasks, each capable of handling up to 100 requests per second, were serving 300 requests per second between them. If one stopped, the other three could just manage the load, but they had no capacity to spare. Now, when I see two Availability Zones on an AWS diagram, I want to know whether one could handle all the traffic at peak hours if the other went down.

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
