---
title: "Event 2"
date: 2026-10-31
weight: 2
chapter: false
pre: " <b> 4.2. </b> "
---

# FCAJ Community Day

| Event details | Information |
| --- | --- |
| Date and time | Saturday, 31 October 2026, 09:00–12:00 ICT |
| Venue | 26th floor, Bitexco Financial Tower, 2 Hai Trieu Street, Ho Chi Minh City |
| Format | In person |
| Role | Attendee |
| Programme | AWS First Cloud AI Journey (FCAJ) |

![My check-in photo at FCAJ Community Day](/images/4-EventParticipated/4.2-Event2/check-in.jpg)

*At the FCAJ Community Day venue on the 26th floor of Bitexco Financial Tower.*

### Event objectives

FCAJ Community Day brought students together with practitioners and interns who shared their experiences of building software on AWS. I had been studying CloudFront and DynamoDB that week. I wanted to understand how engineers decide where to handle each request when they combine several services into an application.

### Speakers and programme

The [event poster](https://images.lumacdn.com/uploads/9m/678b9d60-af26-4a8e-b1c4-79934f7821d7.png) lists **Thinh Nguyen** (STYL Solutions), **Henry Duc Bui** (CloudThinker), **Hung Tran** (NAB), **Dao Luong**, **Khang Duong** and **Tuan Tran** (FCAJ).

| Time | Session topics from the [Luma programme](https://luma.com/1izeyind) |
| --- | --- |
| 09:00–09:25 | Lessons from building software with AI at CloudThinker |
| 09:30–09:55 | Preparing students for careers in cloud computing |
| 10:00–10:25 | AWS Lambda Web Functions and serverless web architecture |
| 10:30–11:00 | Building asynchronous systems with Amazon SQS |
| 11:00–11:25 | A three-month AWS internship journey |
| 11:30–12:00 | Getting started with open source and contributing consistently |

### Highlights

#### What does the team review before coding?

Henry Duc Bui opened the morning with CloudThinker’s experience of using AI in software development. The detail I remember most from the *Talk first, code last* slide was a single HTML page.

![The Talk first, code last slide showing Talk, Decide, Ticket and Build](/images/4-EventParticipated/4.2-Event2/talk-first.jpg)

*The team discusses an idea with an AI agent, reviews a proposal on an HTML page and turns agreed decisions into tickets before implementation.*

At the previous event, I had learned about writing specifications with Kiro. This time I could picture how a whole team might review an idea together. If two people expect a feature to behave differently, it is much easier to point to the part they disagree on in a shared proposal than to reconstruct the discussion from a long conversation with an AI assistant.

#### How many requests can one Lambda environment handle?

The number **128** on the slide caught my attention. I was used to thinking of one Lambda environment handling one request at a time. The [Lambda Web Functions documentation](https://docs.aws.amazon.com/lambda/latest/dg/web-functions-revisions.html) helped me put that figure in context. It is the maximum configurable number of simultaneous HTTP requests in **one Web Function environment**. The default is 64.

![Slide on concurrent requests and CloudFront Origin Access Control](/images/4-EventParticipated/4.2-Event2/lambda.jpg)

*The presentation covered both concurrent request handling and access to the application origin.*

The **Origin Access Control (OAC)** discussion reminded me of the CloudFront and S3 lab from that week. I had a similar question about Lambda function URLs. Could a user bypass CloudFront and call the origin directly? To restrict access, the function URL needs IAM authentication, CloudFront needs to sign requests using OAC, and invocation permissions need to be scoped to the intended distribution.

#### Is a queued message already processed?

![Amazon SQS session on building asynchronous systems](/images/4-EventParticipated/4.2-Event2/sqs.jpg)

*The SQS session explored how to separate the sender from the component that processes the work.*

I pictured a shop sending a confirmation email after a customer places an order. The checkout page can confirm the order while the email request is still in SQS. If the email never arrives, checking the order alone tells me very little about where the process stopped.

I was curious about what happens if the worker sends the email and then stops before deleting the message. Once the *visibility timeout* expires, the message can become available again. A worker that sends an email every time it receives a message could send two confirmations for the same order. This helped me understand why the worker needs a way to recognise work it has already completed.

### What I learned

I used to focus on the service names in an architecture diagram. After the SQS session, I started pausing at each arrow to ask what the receiving component had actually completed, what was still pending and what could happen if the operation ran again. It made the responsibility of each component much clearer to me.

### Applying the lessons

I had already been applying spec-driven development to projects where I used AI. CloudThinker’s HTML example gave me an idea for discussing unclear requirements with teammates. For a screen, I could bring a simple mock-up. For an API, I could bring a sample request and response so we could agree on exactly what the response means.

Later, while working on the OmniInbox backend, I came across the same question about queues. A webhook response of `QUEUED` meant SQS had accepted the message. To verify that it reached the agent’s screen, I still had to match the message ID in the history with what appeared on the Portal.

### My experience at the event

![The Deck Builder screen from the card game developed by Khang Duong and her team](/images/4-EventParticipated/4.2-Event2/demo.jpg)

*Khang Duong demonstrating how players choose cards to build a deck.*

I was particularly impressed by the card game **Khang Duong and her team** built. The artwork on each card and the layout of the Deck Builder caught my eye during the demo. Her walkthrough of the system architecture helped me picture how the components worked together behind that screen.

What stayed with me most was how openly she talked about the parts of their original approach that had fallen short. Hearing where the team ran into trouble, why they changed direction and how they found a better solution helped me understand the decisions behind the architecture diagram.

![FCAJ Community Day registration confirmation for 31 October 2026](/images/4-EventParticipated/4.2-Event2/confirmation.webp)

*The FCAJ registration email confirming the time and venue.*

### References

- [FCAJ Community Day · Luma](https://luma.com/1izeyind)
- [Henry Duc Bui · Lessons Learned from Building Software Factories](https://vn.linkedin.com/posts/bmd1905_trong-su%E1%BB%91t-6-th%C3%A1ng-qua-team-cloudthinker-activity-7521451084012417024-iN26)
- [AWS Lambda · Web Functions](https://docs.aws.amazon.com/lambda/latest/dg/web-functions-env-lifecycle.html)
- [Amazon CloudFront · Origin Access Control for Lambda function URLs](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-restricting-access-to-lambda.html)
- [Amazon SQS · Visibility timeout](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-visibility-timeout.html)
- [AWS Lambda · Using Lambda with Amazon SQS](https://docs.aws.amazon.com/lambda/latest/dg/with-sqs.html)
