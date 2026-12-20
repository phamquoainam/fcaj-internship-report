---
title: "Week 3 Worklog"
date: 2026-10-12
weight: 3
chapter: false
pre: " <b> 1.3. </b> "
---

### Week 3 Objectives

- Select a Region, divide a VPC into subnets and trace network traffic.
- Explore the AWS CLI in CloudShell and apply the concepts in Cloud Quest.
- Separate routing, permission and application issues when diagnosing connectivity.

### Tasks to be carried out this week

| Day | Task | Start Date | Completion Date | Reference Material |
| :---: | --- | :---: | :---: | --- |
| Mon | - Study Module 4 · Going Global.<br>&emsp;+ Regions, Availability Zones and edge locations.<br>&emsp;+ Criteria for placing an application close to users.<br>&emsp;+ Separate DNS resolution from content delivery.<br>&emsp;+ Check Bedrock model availability by Region. | 12/10/2026 | 12/10/2026 | [AWS Skill Builder](https://skillbuilder.aws/learn/94T2BEN85A/aws-cloud-practitioner-essentials)<br>[Video · Global infrastructure](https://www.youtube.com/watch?v=pjr5a-HYAjI&list=PLahN4TLWtox2a3vElknwzU_urND8hLn1i&index=7)<br>[Route 53 Resolver](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/resolver.html)<br>[Foundation models](https://docs.aws.amazon.com/bedrock/latest/userguide/models-supported.html) |
| Tue | - Study Module 5 on VPCs, CIDR, subnets, route tables, internet gateways and NAT gateways.<br>&emsp;+ Compare gateway and interface endpoints for access to AWS services.<br>&emsp;+ Trace a private connection to Bedrock Runtime. | 13/10/2026 | 13/10/2026 | [AWS Skill Builder](https://skillbuilder.aws/learn/94T2BEN85A/aws-cloud-practitioner-essentials)<br>[Video · VPC](https://www.youtube.com/watch?v=O9Ac_vGHquM&list=PLahN4TLWtox2a3vElknwzU_urND8hLn1i&index=25)<br>[Video · Subnets](https://www.youtube.com/watch?v=DHYgA94SefE&list=PLahN4TLWtox2a3vElknwzU_urND8hLn1i&index=29)<br>[Gateway endpoints](https://docs.aws.amazon.com/vpc/latest/privatelink/gateway-endpoints.html)<br>[PrivateLink](https://docs.aws.amazon.com/vpc/latest/privatelink/what-is-privatelink.html)<br>[Bedrock PrivateLink](https://docs.aws.amazon.com/bedrock/latest/userguide/vpc-interface-endpoints.html) |
| Wed | - Create a VPC and subnets, attach an internet gateway and associate route tables.<br>&emsp;+ Check EC2 access and the return path across a peering connection.<br>&emsp;+ Review how to read path analysis results. | 14/10/2026 | 14/10/2026 | [FCAJ · VPC](https://000003.awsfcaj.com/)<br>[Video · Create VPC](https://www.youtube.com/watch?v=I-5gTPDCOI8&list=PLahN4TLWtox2a3vElknwzU_urND8hLn1i&index=36)<br>[Video · Routes](https://www.youtube.com/watch?v=_6t-LnZndb0&list=PLahN4TLWtox2a3vElknwzU_urND8hLn1i&index=39)<br>[Video · VPC peering](https://www.youtube.com/watch?v=drKX_FnW9r8&list=PLahN4TLWtox2a3vElknwzU_urND8hLn1i&index=61)<br>[Reachability Analyzer](https://docs.aws.amazon.com/vpc/latest/reachability/what-is-reachability-analyzer.html) |
| Thu | - Compare security groups and network ACLs in both directions.<br>&emsp;+ Interpret ACCEPT and REJECT records in VPC Flow Logs.<br>- Compare VPN, Direct Connect, VPC peering and Transit Gateway. | 15/10/2026 | 15/10/2026 | [Video · VPC security](https://www.youtube.com/watch?v=BPuD1l2hEQ4&list=PLahN4TLWtox2a3vElknwzU_urND8hLn1i&index=26)<br>[Video · Network ACL](https://www.youtube.com/watch?v=GVDsDu9dOFY&list=PLahN4TLWtox2a3vElknwzU_urND8hLn1i&index=34)<br>[Video · Connectivity](https://www.youtube.com/watch?v=CXU8D3kyxIc&list=PLahN4TLWtox2a3vElknwzU_urND8hLn1i&index=27)<br>[Video · Transit Gateway](https://www.youtube.com/watch?v=ybLa49z7FFg&list=PLahN4TLWtox2a3vElknwzU_urND8hLn1i&index=65)<br>[VPC Flow Logs](https://docs.aws.amazon.com/vpc/latest/userguide/flow-logs.html) |
| Fri | - Explore the AWS CLI in CloudShell.<br>&emsp;+ Check the current identity and list EC2 instances and S3 buckets.<br>- Review scenario questions from the training. | 16/10/2026 | 16/10/2026 | [FCAJ · AWS CLI](https://000011.awsfcaj.com/)<br>[CloudShell](https://docs.aws.amazon.com/cloudshell/latest/userguide/welcome.html)<br>[AWS CLI · identity](https://docs.aws.amazon.com/cli/latest/reference/sts/get-caller-identity.html)<br>[AWS SDKs](https://docs.aws.amazon.com/sdkref/latest/guide/overview.html) |
| Sun | - Finish the 12-assignment AWS Cloud Quest – Cloud Practitioner path. | 18/10/2026 | 18/10/2026 | [Cloud Quest · Cloud Practitioner](https://skillbuilder.aws/learn/FU5WCYVGKY/aws-cloud-quest-cloud-practitioner/JF9TKU68GT)<br>[Credly · Nam Pham](https://www.credly.com/badges/11f7037c-3fe5-45c2-9129-d1726ea5aeb0/public_url) |

### Week 3 Achievements

- The VPC lab made me keep track of both the address range and route table for each subnet. I used this **10.20.0.0/16** example to check four ranges across two Availability Zones.

    | Location | Public subnet | Private subnet |
    | --- | --- | --- |
    | First AZ | 10.20.1.0/24 | 10.20.11.0/24 |
    | Second AZ | 10.20.2.0/24 | 10.20.12.0/24 |

- I could explain why a running instance might be unreachable.

    - For direct public IPv4 access, I check the public address, route to an internet gateway and network rules.
    - A stateful security group allows return traffic automatically. A network ACL evaluates each direction separately.
    - A private instance can use a NAT gateway to fetch updates without accepting direct inbound internet connections.

- The question “Why does the connection still fail after opening the port?” taught me to check one layer at a time.

    - **Reachability Analyzer** models the configuration between supported endpoints. **VPC Flow Logs** record traffic at network interfaces. An `ACCEPT` record alone cannot confirm a successful application response.
    - If the intended service returns HTTP 403, I would investigate identity, policies and resource permissions. Opening more ports would leave that authorisation problem unresolved.

- I considered **an application server in a private subnet**. For same-Region S3 and DynamoDB traffic, I would check gateway endpoints and route tables before adding a NAT gateway. For services supporting AWS PrivateLink interface endpoints, I also need to consider private IPs, DNS, endpoint security groups and hourly charges.

- I learned to check the active identity with `aws sts get-caller-identity`. I use the Console to inspect settings, the CLI for repeated commands and an AWS SDK for application calls. If the CLI and Console list different EC2 instances, I first check the account and Region.

- **On 18 October I completed AWS Cloud Quest – Cloud Practitioner.** Of the 12 assignments, the ocean wave information site stood out. S3 could store and serve its static files. The exercise on replacing a failed instance raised two more questions about detecting failures and routing traffic to a healthy instance.

    [My AWS Cloud Quest – Cloud Practitioner badge on Credly (Nam Pham)](https://www.credly.com/badges/11f7037c-3fe5-45c2-9129-d1726ea5aeb0/public_url)

- The training assessment helped me recognise when cost, uptime or operational effort should drive the answer.

![AWS Cloud Quest – Cloud Practitioner illustration](/images/1-Worklog/CloudQuest.webp)
