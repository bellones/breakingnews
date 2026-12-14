# DW Notify Setup

## Presenter guide

Thiago Belao. Leadership and engineering. Ten slides focused on completed engineering work and its connection to SRE Champion responsibilities. Suggested speaking time is 10 minutes 40 seconds. Sources and this script also appear in the PPTX speaker notes.

## 1 DW Notify Setup

Suggested timing 0:00 to 0:40.

My contribution to DW Notify connected application behavior with the infrastructure required across environments. I implemented delivery result persistence, then contributed the infrastructure and application configuration for QA, US production and Brazil production. This presentation focuses on the changes I delivered and how they relate to SRE Champion responsibilities. The service and its underlying platform were a team effort. I will distinguish my contributions from the shared architecture and use the merged code and configuration as the evidence for the results shown here.

Sources: [App #113](https://github.com/reddrummer/infrastructure.dw-notify/pull/113), [Infra #2492](https://github.com/reddrummer/sre.infrastructure/pull/2492).

## 2 Delivered results

Suggested timing 0:40 to 1:45.

The results fall into four areas. First, the Result Writer moved from a placeholder to actual database persistence, with validation and protection of notification states. Second, I configured the database and background processing stacks needed in QA, US production and Brazil production. Third, I connected the application configuration to the environment-specific database and secrets and aligned the image version across four environments. Fourth, I contributed SNS encryption controls and corrected a production deployment blocker involving cross-account ECR access. Each of these results has a traceable code or configuration change. They describe completed engineering work. The repository evidence does not establish a measured change in availability, incident volume or deployment success.

Sources: [App #113](https://github.com/reddrummer/infrastructure.dw-notify/pull/113), [Infra #2492](https://github.com/reddrummer/sre.infrastructure/pull/2492), [Infra #2538](https://github.com/reddrummer/sre.infrastructure/pull/2538), [Infra #2565](https://github.com/reddrummer/sre.infrastructure/pull/2565), [App #214](https://github.com/reddrummer/infrastructure.dw-notify/pull/214), [Infra #2503](https://github.com/reddrummer/sre.infrastructure/pull/2503), [Infra #2528](https://github.com/reddrummer/sre.infrastructure/pull/2528), [Infra #2563](https://github.com/reddrummer/sre.infrastructure/pull/2563).

## 3 My contribution timeline

Suggested timing 1:45 to 2:45.

The work has two connected chapters. I authored the Result Writer changes on May 28, and the team integrated that work on June 1. In October, the focus moved to environment readiness. I configured the QA database, delivery result topic, scheduled poller and writer, then contributed the production configurations for the US and Brazil. The final October changes addressed template version permissions and aligned the application image across four environments. Across the full infrastructure history reviewed, I have 24 merged PRs, 16 of them related to DW Notify. These counts describe the contribution record rather than operational impact. The broader infrastructure contributions appear later in this presentation and in the evidence document.

Sources: [App #113](https://github.com/reddrummer/infrastructure.dw-notify/pull/113), [Infra #2492](https://github.com/reddrummer/sre.infrastructure/pull/2492), [Infra #2565](https://github.com/reddrummer/sre.infrastructure/pull/2565), [App #214](https://github.com/reddrummer/infrastructure.dw-notify/pull/214).

## 4 The email notification path

Suggested timing 2:45 to 3:45.

A Champion needs to follow a notification across component boundaries. The API fetches and renders a template from S3 and records the notification in PostgreSQL. For an immediate notification, it publishes to SQS. Scheduled notifications wait for the poller, triggered by EventBridge on a five-minute cadence. The processor consumes the queue, calls SES or SendGrid and publishes a result to SNS. The current Result Writer receives SNS directly and records completed or failed in RDS. This current architecture includes contributions from the team. Anton adapted the writer to direct SNS in PR 122 after my persistence work. The stored completed state describes the processor-reported outcome. It does not independently prove delivery to the recipient’s inbox.

Sources: [Current README](https://github.com/reddrummer/infrastructure.dw-notify/blob/63ad6c461331fda145d36af77836f9917ce4c88c/README.md), [App #113](https://github.com/reddrummer/infrastructure.dw-notify/pull/113), [App #122](https://github.com/reddrummer/infrastructure.dw-notify/pull/122).

## 5 Delivery result persistence

Suggested timing 3:45 to 5:10.

My first major contribution closed the result persistence part of the notification lifecycle. The existing Result Writer had a placeholder, and PR 113 implemented actual database updates. I added validation for notification identifiers, status and error payloads, and restricted updates to eligible records so terminal or cancelled states would not be overwritten by this path. The code recorded completion metadata or normalized failure details. I also added structured logs with invocation and notification identifiers, and unit tests covering invalid messages and database failures. During review, the connection handling evolved to use Secrets Manager, RDS certificate validation and a constrained connection pool. This gives us concrete examples of application reliability work. The presence of tests and defensive code is evidence of the implementation, rather than proof of exactly-once processing or a measured reduction in incidents.

Sources: [App #113](https://github.com/reddrummer/infrastructure.dw-notify/pull/113).

## 6 Environment readiness and promotion

Suggested timing 5:10 to 6:25.

Environment readiness required changes in both repositories. Infrastructure defined the database, network access, delivery result topic and background functions. The application configuration then needed the corresponding database host, secret reference and compatible image. I followed that pattern through QA, US production and Brazil production, keeping regional dependencies distinct. Production RDS was configured Multi-AZ, while QA was configured Single-AZ. On October 20, I aligned the application image to version 0.0.133 in all four environments. The PRs prove that the configuration was integrated. Their test plans still leave some post-deployment checks open, so I am not using them as proof that migrations ran, pods became healthy or end-to-end notifications succeeded. Those checks belong in the operational validation evidence.

Sources: [Infra #2492](https://github.com/reddrummer/sre.infrastructure/pull/2492), [Infra #2538](https://github.com/reddrummer/sre.infrastructure/pull/2538), [Infra #2565](https://github.com/reddrummer/sre.infrastructure/pull/2565), [App #205](https://github.com/reddrummer/infrastructure.dw-notify/pull/205), [App #208](https://github.com/reddrummer/infrastructure.dw-notify/pull/208), [App #214](https://github.com/reddrummer/infrastructure.dw-notify/pull/214).

## 7 Security and deployment troubleshooting

Suggested timing 6:25 to 7:40.

The production Lambda creation error documented in infrastructure PR 2563 is a concrete example of troubleshooting across a platform dependency. The symptom was CreateFunction AccessDenied. The relevant dependency was the central ECR repository policy, which authorized development and QA but was missing production. I corrected cross-account access for the scheduled poller and Result Writer images through a traceable infrastructure change. I also configured dedicated KMS protection for the delivery result topics and added template version permissions in QA, US and Brazil. Development already had the template permission pattern. These are specific security and deployment corrections. They do not establish that every existing permission is minimal or that a subsequent deployment was validated in runtime.

Sources: [Infra #2563](https://github.com/reddrummer/sre.infrastructure/pull/2563), [Infra #2503](https://github.com/reddrummer/sre.infrastructure/pull/2503), [Infra #2528](https://github.com/reddrummer/sre.infrastructure/pull/2528), [Infra #2584](https://github.com/reddrummer/sre.infrastructure/pull/2584).

## 8 Observability and operational safeguards

Suggested timing 7:40 to 8:55.

Alongside the functional changes, I added or configured diagnostic signals and operating safeguards. The Result Writer logs carry invocation and notification identifiers so a developer can correlate events with the stored state. The database configuration adds a CPU credit alarm and includes the instances in the existing RDS fleet alarm coverage, including CPU, memory, storage and IOPS signals. The Lambda configuration defines 30-day CloudWatch log retention, and the poller has a failure DLQ with 14-day retention. The poller is scheduled every five minutes and has reserved concurrency of one in the infrastructure configuration. These are implemented controls in the reviewed changes. The record does not verify delivered alerts or measure their effectiveness, and the schedule is not an end-to-end delivery SLA.

Sources: [App #113](https://github.com/reddrummer/infrastructure.dw-notify/pull/113), [Infra #2492](https://github.com/reddrummer/sre.infrastructure/pull/2492), [Infra #2499](https://github.com/reddrummer/sre.infrastructure/pull/2499), [Infra #2502](https://github.com/reddrummer/sre.infrastructure/pull/2502), [Infra #2544](https://github.com/reddrummer/sre.infrastructure/pull/2544), [Infra #2567](https://github.com/reddrummer/sre.infrastructure/pull/2567).

## 9 Broader infrastructure contributions

Suggested timing 8:55 to 9:55.

The broader infrastructure record includes eight merged PRs outside DW Notify. It starts with bucket access and outputs for the ownership service in November 2025. In August 2026, I registered dpay-mobile and dpay-secrets through the standard repository module. November adds the filter engine monorepo registration and object-read permissions for user data export across four environments. The cache spike work adds a disposable sandbox configuration, private Secrets Manager access, Terraform tests and documentation for operating the experiment, preserving evidence and checking teardown. The final documentation records deferred teardown, so the result I can substantiate is the configuration and documentation delivered, rather than completed resource removal or an independently verified benchmark winner.

Sources: [Infra #1418](https://github.com/reddrummer/sre.infrastructure/pull/1418), [Infra #2215](https://github.com/reddrummer/sre.infrastructure/pull/2215), [Infra #2276](https://github.com/reddrummer/sre.infrastructure/pull/2276), [Infra #2639](https://github.com/reddrummer/sre.infrastructure/pull/2639), [Infra #2644](https://github.com/reddrummer/sre.infrastructure/pull/2644), [Infra #2681](https://github.com/reddrummer/sre.infrastructure/pull/2681), [Infra #2684](https://github.com/reddrummer/sre.infrastructure/pull/2684), [Infra #2685](https://github.com/reddrummer/sre.infrastructure/pull/2685).

## 10 SRE Champion responsibilities illustrated

Suggested timing 9:55 to 10:40.

The delivered work illustrates several responsibilities described in the SRE Champion model. I worked across the notification lifecycle, connecting application state to the AWS dependencies required in each environment. I made the changes reviewable through application configuration and infrastructure as code. I investigated a concrete deployment blocker at the boundary between accounts and corrected the relevant policy. I also added diagnostic context and configured safeguards that support investigation. The broader infrastructure work includes operating documentation and repository governance. These contributions show practical work aligned with the Champion responsibilities. The evidence supports the code, configuration and documentation delivered, while the platform and service remain a shared team effort.

Sources: [App #113](https://github.com/reddrummer/infrastructure.dw-notify/pull/113), [Infra #2563](https://github.com/reddrummer/sre.infrastructure/pull/2563), [App #214](https://github.com/reddrummer/infrastructure.dw-notify/pull/214), Supplied SRE Champion Model.

