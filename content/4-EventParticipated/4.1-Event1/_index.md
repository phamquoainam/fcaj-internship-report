---
title: "Event 1"
date: 2026-09-29
weight: 1
chapter: false
pre: " <b> 4.1. </b> "
---

# AWS Cloud and AI Day Hanoi – Ho Chi Minh City Watch Party

| Event details | Information |
| --- | --- |
| Date and time | Tuesday, 29 September 2026, 08:00–17:00 ICT |
| Venue | Amazon Web Services Vietnam, 26th floor, 2 Hai Trieu Street, District 1, Ho Chi Minh City |
| Format | I attended in person at the AWS office in Ho Chi Minh City and watched sessions streamed live from Hanoi. |
| Role | Attendee |
| Organiser | Amazon Web Services (AWS) |

![Checking in with my Nam Pham attendee badge at the Ho Chi Minh City Watch Party](/images/4-EventParticipated/4.1-Event1/check-in.jpg)

*My check-in photo with my AWS Cloud and AI Day Hanoi badge at the Ho Chi Minh City venue.*

### Event objectives

I wanted to understand how a team reviews AI-generated changes to a system that people already depend on. At the Watch Party, I heard from companies changing the way they work and from engineers responsible for the changes that reach production.

### Speakers and programme

Three speakers on the AWS keynote programme stood out to me. They were **Dr Jens Lottner** (CEO, Techcombank), **Mai Le** (Director of Product Management, Katalon) and **Dr Werner Vogels** (CTO, Amazon).

The keynote began at 09:00. The [official AWS agenda](https://aws.amazon.com/events/cloud-day-hanoi/agenda/) lists **Building software like never before with agentic AI** at 11:00 under **DVT205** for the Ho Chi Minh City Watch Party. The afternoon sessions resumed at 13:10 and 15:20.

![The Ho Chi Minh City Watch Party room during the introduction of Mai Le from Katalon](/images/4-EventParticipated/4.1-Event1/watch-party.jpg)

*The screen at the AWS office in Ho Chi Minh City as the programme introduced Mai Le.*

### Highlights

#### How Techcombank and TCBS brought AI into their work

The keynote story that stayed with me was **Techcombank’s** transformation. When studying with ChatGPT, I usually focused on one AWS question or a piece of code I was stuck on. Listening to the bank’s experience made me wonder how people using AI on the same system could agree on what a correct result should look like.

The session on **Techcom Securities (TCBS)** and its move from sprints towards AI-native delivery gave me a concrete example. I wrote down *one standard workspace for every task*. For me, the benefit is that someone taking over a task can find the requirements, design decisions and unfinished work without reconstructing a long conversation with an AI assistant.

[Amazon’s account of the TCBS rollout](https://www.aboutamazon.sg/news/aws/vietnam-is-transforming-its-ai-ambitions-into-business-impact) reports that more than 460 employees used Kiro. At that scale, I can see why a consistent way of describing work matters.

#### From requirements to tests with Kiro

![Slide comparing the traditional software development lifecycle with AI-DLC](/images/4-EventParticipated/4.1-Event1/ai-dlc.jpg)

*A slide I photographed during the technical session on the move from SDLC to AI-DLC.*

What interested me about **AI-DLC** was where engineers still need to make decisions. The approach I most wanted to try was **spec-driven development** in Kiro. I came away with three questions for a new feature.

| Step | Question |
| --- | --- |
| Requirements | What does the user expect, and which cases are easy to miss? |
| Design | Where does the data go, when is it saved and what happens if the write fails? |
| Tasks | How can I break up the change so each part can be checked separately? |

I liked the idea of a specification as an agreement between the developer and the agent about expected behaviour. **Steering** records project conventions. **Hooks** can trigger routine work such as running tests after a file changes. **Property-based testing** asks me to identify what must hold across many inputs, including combinations I might miss when writing individual examples.

The discussion of common mistakes also felt familiar. When I find myself repeatedly rewriting a prompt, I may have given the agent too much work at once. I find the result easier to check when I limit the task to one function or flow, provide examples from the existing codebase and request tests for the change.

#### From Lambda infrastructure to chatbot quality

![Firecracker slide illustrating isolated microVMs](/images/4-EventParticipated/4.1-Event1/firecracker.jpg)

*The presentation on Firecracker, resource utilisation and isolation between execution environments.*

The discussion of Lambda and Firecracker drew my attention to the time spent initialising an execution environment. When reading latency measurements, I need to distinguish invocations that include initialisation from those that reuse an existing environment. This helped me interpret Lambda measurements later in the project.

The monitoring example I remember most clearly was a chatbot called **Bruce**. Latency, errors, traffic and saturation all looked healthy, yet users did not want to talk to Bruce. A fast HTTP 200 response can still leave someone with the same problem they started with.

I added three questions to my notes for evaluating AI applications.

- **Quality.** Did the answer resolve the issue, or did the customer have to ask the same question again?
- **Safety.** Did the answer disclose anything the user was not authorised to see?
- **Cost.** How many tokens did it take to resolve one request? Could longer conversation histories drive up costs even with the same number of users?

#### Limiting what an AI agent can do

I noted three stages in the governance discussion — monitor, control and standardise. The **MCP** session helped me picture why that sequence matters. An agent that looks up policies could use a search tool connected to a document collection. Giving it permission to change customer records would introduce unnecessary risk.

The idea I took from **AWS Security Agent** was to write security requirements during design and use them to review code and pull requests. For example, a requirement that staff can only read conversations within their assigned scope leads directly to a test involving two accounts with different permissions.

### What I learned

I used to focus on whether the code an AI assistant produced would run. I now ask myself one more question before accepting a change. Without the assistant’s explanation, could I trace the data flow, explain why the code is needed and point out a case where it might fail?

### Applying what I learned after the event

After the Watch Party, I explored **spec-driven development with AI** in more depth. I first tried it on personal projects, then continued using it for university coursework and for OmniInbox during my internship.

The biggest change was how I approached a new feature. I used to describe an idea to an AI assistant, ask it to draft the code and fill in missing requirements as I read through the result. Now I start by writing down what the user needs to do, what should happen and which cases I might overlook. I then review the proposed design with the assistant and break the work into smaller tasks before implementing them one at a time.

I find this especially useful when I return to a feature a few days later. The specification reminds me why I chose a particular approach and what to check when I change the code. On group projects, it also gives my teammates and me a shared reference when we discuss what counts as finished.

### My experience at the Ho Chi Minh City Watch Party

What stayed with me most was **spec-driven development with AI**. Hearing about Techcombank’s transformation and how TCBS used Kiro reminded me of times I kept rewriting a prompt because I hadn’t quite worked out how the feature should behave. Writing the specification first helps me spot the parts I still need to think through.

I also remember the line *“Your best work is invisible.”* Later, when I deployed a Lambda function on AWS and checked latency in CloudWatch, I began to appreciate how much work goes into what feels like a simple action to a user.

![My attendee badge showing the name Nam Pham](/images/4-EventParticipated/4.1-Event1/badge.jpg)

*My event badge.*

![AWS registration approval for the Ho Chi Minh City Watch Party on 29 September 2026](/images/4-EventParticipated/4.1-Event1/confirmation.webp)

*The AWS registration confirmation with the time and address of the Ho Chi Minh City venue.*

### References

- [AWS Cloud and AI Day Hanoi · Keynote](https://aws.amazon.com/events/cloud-day-hanoi/) · [Agenda · HCMC Watch Party](https://aws.amazon.com/events/cloud-day-hanoi/agenda/)
- [AWS · AI-Driven Development Life Cycle](https://aws.amazon.com/blogs/devops/ai-driven-development-life-cycle/)
- Kiro · [Specs](https://kiro.dev/docs/specs/) · [Property-based testing](https://kiro.dev/docs/specs/correctness/) · [Steering](https://kiro.dev/docs/steering/) · [Hooks](https://kiro.dev/docs/hooks/) · [MCP](https://kiro.dev/docs/mcp/)
- [AWS Security Agent](https://docs.aws.amazon.com/securityagent/latest/userguide/what-is.html) · [CloudWatch · Generative AI observability](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/GenAI-observability.html)
- AWS Lambda · [Execution environment lifecycle](https://docs.aws.amazon.com/lambda/latest/dg/lambda-runtime-environment.html)
