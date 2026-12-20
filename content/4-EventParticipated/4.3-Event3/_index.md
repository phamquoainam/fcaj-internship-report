---
title: "Event 3"
date: 2026-12-12
weight: 3
chapter: false
pre: " <b> 4.3. </b> "
---

# Cloud Mastery FPT – Cloud Operations on AWS

| Event details | Information |
| --- | --- |
| Date and time | Saturday, 12 December 2026, 09:00–12:00 ICT |
| Venue | AWS office, Ho Chi Minh City |
| Format | In person |
| Role | Attendee |

![My check-in photo at Cloud Mastery FPT](/images/4-EventParticipated/4.3-Event3/check-in.jpg)

*At Cloud Mastery FPT on 12 December 2026.*

### Event objectives

The morning focused on operating applications on AWS. I had just spent a week integrating backend services, so I had two questions in mind. How can a team roll out a new version with minimal disruption? If a component fails, how can we tell whether the remaining capacity is enough to serve our users?

### Programme and speakers

| Session | Topic |
| --- | --- |
| 1 | CloudOps and safer deployments |
| 2 | Beyond Traditional CloudOps on AWS – Build, Break, Heal |
| 3 | VPC Peering & Transit Gateway – Connecting the Sky, presented by **Nguyen Van Duy Khiem** (STYL Solutions) and **Le Tan Luc** (LPC Corporation) |
| 4 | **Sập hay Sống?** (Will it stay up?), a high availability minigame hosted by **Đỗ Hoàng Hiếu** |

### Highlights

#### Session 1 · Does deploying a feature mean releasing it immediately?

I used to think of deploying code to production and making a feature available to users as a single step. The distinction between *deploy* and *release* helped me see why teams might schedule them separately. A **feature flag** lets the team deploy code first, let a small group try the feature and then decide whether to expand access.

![Slide comparing rolling, blue/green and canary deployments](/images/4-EventParticipated/4.3-Event3/deployment.jpg)

*Three deployment strategies from the CloudOps session.*

- **Rolling** replaces instances or tasks in batches. Two versions may run alongside each other during the transition, so compatibility matters.
- **Blue/green** brings up a new environment beside the current one. The team can test it before switching traffic and keep the previous environment available in case it needs to switch back.
- **Canary** sends a small share of traffic to a new version. The example went from 10% to 40% and then to 100%. Before each increase, I would want to know what error rate or latency should stop the rollout.

#### Session 2 · Build, Break, Heal

![Agenda slide for Build, Break, Heal and the panoramic view](/images/4-EventParticipated/4.3-Event3/build-break-heal.jpg)

*The three stages I noted during Beyond Traditional CloudOps on AWS.*

For **Build**, I liked the idea of creating a temporary environment for a change and removing it after testing. When two teammates test different API versions in a shared environment, even figuring out which version is running can take time.

What stood out during **Break** was the need to predict how the system should respond. For example, if one task stops, the remaining tasks should still handle the current load. Before trying this in a test environment, I would need a baseline, a set of metrics to watch and clear conditions for stopping the experiment.

For **Heal**, I wrote down four steps — detect, decide, act and verify. The last step is easy to overlook. If a process restarts successfully but the queue keeps growing, the user is still waiting.

#### Session 3 · Private connectivity between VPCs

![The speakers introducing VPC Peering and Transit Gateway](/images/4-EventParticipated/4.3-Event3/network.jpg)

*Connecting the Sky featured an example involving a mobile application and a payment service.*

The example placed the mobile application and payment service in two VPCs in separate AWS accounts. **VPC peering** allows the two sides to communicate using private IP addresses. When reading the diagram, I need to check for overlapping address ranges, routes in both directions and the rules allowing the connection.

One detail stuck with me. If A peers with B and B peers with C, A cannot use those two peering connections to reach C through B. When many VPCs need connectivity, **Transit Gateway** provides a central routing point. Separate route tables can help control which groups of networks can reach one another.

#### Session 4 · Sập hay Sống?

![Đỗ Hoàng Hiếu’s opening question about the loss of an Availability Zone](/images/4-EventParticipated/4.3-Event3/availability.jpg)

*The final session asked whether a system could keep running after losing an Availability Zone (AZ).*

When I saw two AZs on a diagram, I used to look for redundant services. Now I also want to know how much traffic each zone carries. If two zones share 300 requests per second evenly, losing one means the other must handle all 300 requests per second during recovery.

### What I learned

I noticed a connection between canary deployments and resilience testing. Both require me to define what healthy service looks like before changing anything. Knowing that instances are still running tells me little about whether to proceed or roll back unless I can also see how long users are waiting and how many requests are failing.

### Applying the lessons

I can use the verification step in my SQS and Lambda labs. After fixing an error, I would check whether Lambda is still reporting failures, track the age of the oldest queued message and confirm that the message was saved. Counting successful invocations alone could hide messages still waiting for another attempt.

### References

- [AWS · Deployment strategies](https://docs.aws.amazon.com/whitepapers/latest/overview-deployment-options/deployment-strategies.html)
- [AWS AppConfig · Feature flags](https://docs.aws.amazon.com/appconfig/latest/userguide/appconfig-creating-configuration-and-profile-feature-flags.html)
- [AWS Fault Injection Service · Stop conditions](https://docs.aws.amazon.com/fis/latest/userguide/stop-conditions.html)
- [Amazon VPC · Peering](https://docs.aws.amazon.com/vpc/latest/peering/invalid-peering-configurations.html)
- [AWS Transit Gateway · Routing](https://docs.aws.amazon.com/vpc/latest/tgw/how-transit-gateways-work.html)
- [Amazon Builders’ Library · Static stability using Availability Zones](https://aws.amazon.com/builders-library/static-stability-using-availability-zones/)

### My experience at the event

![Minigame question about four tasks sharing 300 requests per second](/images/4-EventParticipated/4.3-Event3/game.jpg)

*The payment service in this question had four tasks, each capable of handling up to 100 requests per second.*

This is the question I remember best. With an even split, each of the four tasks handled 75 requests per second. When one stopped, the remaining three could just manage all 300 requests. The service was still up, but even a small increase in traffic would have pushed it over capacity.

![TRUNGNAM in fifth place on the final leaderboard](/images/4-EventParticipated/4.3-Event3/top5.jpg)

*Trung Nam finished fifth with 18 correct answers out of 19.*

The minigame was my favourite part of the morning, even though I couldn’t get the QR code to scan and had to follow the questions on the screen. My friend Trung Nam managed to join and ended up winning a prize for finishing in the **top five**. I was happy to see his name on the leaderboard and wished I could have played alongside him.
