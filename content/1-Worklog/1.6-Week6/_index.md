---
title: "Week 6 Worklog"
date: 2026-11-02
weight: 6
chapter: false
pre: " <b> 1.6. </b> "
---

### Week 6 Objectives

- Distinguish data protection, service permissions and user authentication.
- Learn to trace resource changes to the responsible AWS identity.
- Check each feature from the perspectives of both an authorised user and someone who should be denied.

### Tasks to be carried out this week

| Day | Task | Start Date | Completion Date | Reference Material |
| :---: | --- | :---: | :---: | --- |
| Mon | - Review Module 9 on security and shared responsibility.<br>&emsp;+ Distinguish TLS from KMS-backed encryption of stored S3 data.<br>&emsp;+ Review layered controls and data protection principles. | 02/11/2026 | 02/11/2026 | [AWS Skill Builder](https://skillbuilder.aws/learn/94T2BEN85A/aws-cloud-practitioner-essentials)<br>[FCAJ · KMS](https://000033.awsfcaj.com/)<br>[Video · KMS key](https://www.youtube.com/watch?v=XdUKBuwEEr8&list=PLahN4TLWtox2a3vElknwzU_urND8hLn1i&index=193)<br>[Security Pillar](https://docs.aws.amazon.com/wellarchitected/latest/security-pillar/design-principles.html) |
| Tue | - Compare Systems Manager Parameter Store and Secrets Manager.<br>&emsp;+ Classify settings, API keys, passwords and tokens.<br>&emsp;+ Review how to scope secret access to one role and respond to credential exposure. | 03/11/2026 | 03/11/2026 | [Parameter Store](https://docs.aws.amazon.com/systems-manager/latest/userguide/systems-manager-parameter-store.html)<br>[SecureString & KMS](https://docs.aws.amazon.com/systems-manager/latest/userguide/secure-string-parameter-kms-encryption.html)<br>[Secrets Manager](https://docs.aws.amazon.com/secretsmanager/latest/userguide/intro.html)<br>[Secrets Manager practices](https://docs.aws.amazon.com/secretsmanager/latest/userguide/best-practices.html)<br>[AWS access keys](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_access-keys.html) |
| Wed | - Study Cognito user pools, app clients and identity pools.<br>&emsp;+ Distinguish application users from workforce identities.<br>&emsp;+ Review how to identify resources shared outside a trust boundary. | 04/11/2026 | 04/11/2026 | [FCAJ · Cognito](https://000141.awsfcaj.com/)<br>[Cognito user pools](https://docs.aws.amazon.com/cognito/latest/developerguide/cognito-user-pools.html)<br>[Video · Cognito](https://www.youtube.com/watch?v=pZ2fgEFK3Vs&list=PLahN4TLWtox2a3vElknwzU_urND8hLn1i&index=152)<br>[IAM Access Analyzer](https://docs.aws.amazon.com/IAM/latest/UserGuide/what-is-access-analyzer.html) |
| Thu | - Compare Cognito token types and API Gateway authorisation.<br>&emsp;+ Examine a request for another customer’s order.<br>&emsp;+ Identify permissions needed by each backend function.<br>&emsp;+ Explore controls for sensitive information in model inputs and responses. | 05/11/2026 | 05/11/2026 | [Cognito tokens](https://docs.aws.amazon.com/cognito/latest/developerguide/amazon-cognito-user-pools-using-tokens-with-identity-providers.html)<br>[Cognito Authorizer](https://docs.aws.amazon.com/apigateway/latest/developerguide/apigateway-enable-cognito-user-pool.html)<br>[JWT verification](https://docs.aws.amazon.com/cognito/latest/developerguide/amazon-cognito-user-pools-using-tokens-verifying-a-jwt.html)<br>[IAM · Least Privilege](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html)<br>[Bedrock Guardrails](https://docs.aws.amazon.com/bedrock/latest/userguide/guardrails.html)<br>[Sensitive information](https://docs.aws.amazon.com/bedrock/latest/userguide/guardrails-sensitive-filters.html) |
| Fri | - Review CloudTrail Event History by time, identity and API action.<br>&emsp;+ Relate security findings to configuration history.<br>&emsp;+ Explore governance across multiple AWS accounts. | 06/11/2026 | 06/11/2026 | [CloudTrail](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-user-guide.html)<br>[Event history](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/view-cloudtrail-events.html)<br>[Video · CloudTrail](https://www.youtube.com/watch?v=3G6RW9gpwM4&list=PLahN4TLWtox2a3vElknwzU_urND8hLn1i&index=196)<br>[Video · Security Hub](https://www.youtube.com/watch?v=YnLo4MgOXyA&list=PLahN4TLWtox2a3vElknwzU_urND8hLn1i&index=158)<br>[AWS Control Tower](https://docs.aws.amazon.com/controltower/latest/userguide/what-is-control-tower.html) |

### Week 6 Achievements

- The clearest example of **authentication and authorisation** for me is two customers who both sign in successfully but should only see their own orders.

    - The API must validate the signature, issuer, expiry and token type. Depending on the token, it also needs the expected client or audience and required scopes. The backend uses the verified identity to check record ownership.
    - With test data, I would compare three requests. The owner can read their order. Another customer with a valid token cannot view it. A request without a token is rejected on the protected route. I would retain the response status and request ID while redacting sensitive data.
    - For staff accessing several accounts, I would consider IAM Identity Center. **IAM Access Analyzer** can identify supported resources shared outside the trust boundary and validate policies before permissions are granted.

- I distinguished user pools for application sign-in from identity pools that can supply temporary AWS credentials through roles.

- I could explain how an application maintains a session.

    - An ID token carries identity claims, an access token represents granted access and a refresh token obtains new tokens.
    - I distinguished the header, payload and signature of a JWT. Decoding the payload alone does not verify a token.

- I could classify application settings before placing them in **Parameter Store**.

    | Parameter type | Example | Consideration |
    | --- | --- | --- |
    | String | Environment name | Suitable for ordinary text configuration. |
    | StringList | Several setting values | Elements are separated by commas. |
    | SecureString | Source verification secret | Restrict read and decrypt permissions. Consider Secrets Manager for managed rotation. |

- I distinguished encryption in transit from encryption at rest.

    - TLS protects data in transit. For an S3 object, I check the encryption method and access to the relevant key.
    - If an application can read an object but cannot decrypt it, I would inspect the KMS key policy and role permissions.

- A conversation might include an email address and phone number even though the summary only needs the issue and response. I would remove unnecessary identifiers before inference. **Amazon Bedrock Guardrails** can block or mask configured sensitive information types. The application still needs to authorise conversation access before retrieval and keep private content out of logs.

- For an unexpected bucket access change, I would follow three questions.

    - **Who changed it?** CloudTrail can identify the management API call, its time and caller. Object-level S3 activity requires appropriate data event logging.
    - **What changed?** AWS Config can show the recorded resource’s configuration history and rule evaluations.
    - **What else deserves investigation?** GuardDuty detects suspicious activity. Inspector assesses vulnerabilities on supported resources. Macie helps locate sensitive data in S3. Security Hub brings findings together for prioritisation.
