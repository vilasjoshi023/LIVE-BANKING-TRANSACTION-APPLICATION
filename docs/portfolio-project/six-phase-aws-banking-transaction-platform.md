# Six-Phase Portfolio Build – Secure Real-Time Banking Transactions on AWS

**Project type:** DBA / Database Engineer / Database SRE / Cloud Platform portfolio proof-of-competence  
**Foundation:** Existing Live Banking Transaction Application and VJCLAB Cassandra lab  
**Target delivery method:** AWS CLI + Amazon Kiro using a human-reviewed AI-Driven Development Lifecycle (AI-DLC) workflow  
**Data policy:** Synthetic transactions only. This is a portfolio proof of concept, not a payment processor or production banking system.

## 1. Project proposition

### Working project name

**Secure, Resilient and Observable Banking Transaction Platform on AWS**

### Problem statement

A team needs a transaction-recording service that can accept synthetic banking transactions, retrieve transaction history, remain operational through a single Cassandra-node/AZ failure, enforce separate application and DBA privileges, expose operational health, and demonstrate a tested backup/restore path.

The current VJCLAB project already demonstrates a local Cassandra cluster, a Python workload, monitoring, repair exercises and backup/restore practice. The portfolio build will turn that learning into a reviewed, reproducible AWS deployment with measurable acceptance tests, security evidence, operating procedures and an interview-ready case study.

### Scope boundary

- Store synthetic transaction records only; no real customer PII, card data, credentials or funds movement.
- Demonstrate database availability and recoverability, not regulated banking compliance or real settlement.
- Use self-managed Apache Cassandra on Amazon EC2 so that node operations, replication, repair, backup, patching and observability remain visible DBA responsibilities.
- Use AWS-managed security/operations services where appropriate.
- Add a separately isolated, optional GenAI DBA Operations Assistant for read-only alert/runbook summaries. It is not in the transaction path and cannot execute CQL or infrastructure changes.

## 2. Phase 1 – Define: problem, users and measurable goals

### Users and stakeholders

- Banking application/API consumer (synthetic workload).
- DBA / Database SRE (cluster administration, backup, recovery, performance).
- Operations engineer (monitoring, alert response and runbooks).
- Interview reviewer (architecture decisions, test evidence and trade-offs).

### Functional requirements

1. Accept a synthetic transaction with unique transaction ID, account ID, amount, currency, type, status and event timestamp.
2. Persist transactions in Cassandra and retrieve an individual transaction by a supported partition-key query.
3. Retrieve a bounded account/time history using a purpose-designed query table, not unbounded filtering.
4. Enforce authentication and least-privilege access: the application role can perform only required reads/writes; reporting role is read-only; DBA role performs administration.
5. Expose health, request latency, failures, node state, disk, JVM/GC and compaction telemetry.
6. Produce a Cassandra-aware backup and complete a restore rehearsal in an isolated target.
7. Provide a read-only operations assistant that summarizes sanitized alerts/runbooks, subject to human review.

### Proposed measurable acceptance targets

These are **initial project targets**, not existing measured outcomes. Establish a baseline on the AWS footprint, then freeze the target values before final acceptance tests. Any adjustment must be recorded as an explicit decision, not silently changed after a failed test.

| ID | Acceptance measure | Initial target |
|---|---|---|
| FR-01 | Synthetic data volume | Ingest 10,000 unique synthetic transactions in a repeatable load run |
| FR-02 | Data correctness | 100% of acknowledged transaction IDs are queryable after writes settle; zero unexplained missing or duplicate IDs |
| NFR-01 | Throughput test | Sustain 25 transaction writes/second for 10 minutes |
| NFR-02 | Latency | Initial target p95 write <= 250 ms and p95 point-read <= 150 ms under the defined test; review after baseline and document hardware/test conditions |
| NFR-03 | Single-node/AZ failure | During a 10-minute one-node outage, >= 99.5% of expected write requests succeed with the selected LOCAL_QUORUM strategy and retry policy |
| NFR-04 | Durability | Zero acknowledged writes lost after node recovery and cluster reconciliation in the defined failure test |
| NFR-05 | Recovery | Demonstrate backup restore with provisional RPO <= 15 minutes and RTO <= 60 minutes; report actual measured values |
| SEC-01 | Authentication | Unauthenticated CQL/API requests are rejected |
| SEC-02 | Authorization | 100% of positive and negative role tests match the approved permission matrix; reporting write attempts are denied |
| SEC-03 | Encryption | TLS in transit and KMS-backed encryption at rest are enabled and verified for in-scope components |
| OBS-01 | Detection | Node-down alert generated within 2 minutes of the controlled failure, subject to monitoring interval and alert evaluation |
| OPS-01 | Reproducibility | Deployment, validation and teardown procedures are documented and rerunnable |
| COST-01 | Cost governance | AWS monthly budget cap, alerts and teardown criteria are approved before provisioning; no unapproved resource spend |

### Non-functional requirements

Security, reliability, performance, operations, cost and sustainability are review dimensions. Targets must be tested with recorded instance sizes, region, dataset, consistency level, client concurrency and test duration.

**Phase 1 exit criteria:** approved problem statement, stakeholder list, scope/non-scope, acceptance criteria, risk assumptions and AWS budget ceiling.

## 3. Phase 2 – Design: requirements and first architecture

### Proposed AWS architecture

Use a single AWS Region with three Availability Zones for the Cassandra data plane. Each Cassandra EC2 instance is placed in a separate private database subnet/AZ and a separate Cassandra rack label within the same logical datacenter. Configure NetworkTopologyStrategy with RF=3 for the single DC. Do not reuse the local lab's same-rack placement for the cloud design.

```mermaid
flowchart TB
    U[Portfolio user / synthetic client] --> ALB[Public Application Load Balancer]
    ALB --> APP[Private application tier\nPython API / workers across 2 AZs]
    APP --> DB1[Cassandra EC2 node A\nPrivate DB subnet / AZ-a / rack-a]
    APP --> DB2[Cassandra EC2 node B\nPrivate DB subnet / AZ-b / rack-b]
    APP --> DB3[Cassandra EC2 node C\nPrivate DB subnet / AZ-c / rack-c]
    DB1 <-->|Cassandra internode traffic| DB2
    DB2 <-->|Cassandra internode traffic| DB3
    DB1 <-->|Cassandra internode traffic| DB3
    DB1 --> S3[S3 backup bucket\nVersioning + lifecycle + KMS]
    DB2 --> S3
    DB3 --> S3
    APP --> SEC[Secrets Manager / IAM role]
    DB1 --> KMS[KMS encryption keys]
    DB2 --> KMS
    DB3 --> KMS
    APP --> CW[CloudWatch logs, metrics, alarms]
    DB1 --> CW
    DB2 --> CW
    DB3 --> CW
    CW --> AI[Optional read-only GenAI DBA assistant\nSanitized telemetry + approved runbooks]
    AI --> HUMAN[Human review / operator]
```

### Component responsibilities

| Layer | Proposed AWS component | Purpose |
|---|---|---|
| Network | VPC, three AZs, public and private subnets, route tables | Isolate public ingress, application and database tiers |
| Ingress | Application Load Balancer | HTTPS entry point for the synthetic transaction API |
| Application | Python API/workers on EC2 Auto Scaling or ECS (decision to be recorded) | Long-lived Cassandra driver sessions and transaction API |
| Database | Three Cassandra 4.1.x EC2 nodes across three AZs | Self-managed Cassandra DBA operations, RF3 |
| Identity | IAM roles, Systems Manager Session Manager | No permanent access keys on instances; no public SSH requirement |
| Secrets | AWS Secrets Manager | Store database credentials and rotate under a tested process |
| Encryption | AWS KMS and encrypted EBS/S3 | Protect storage and backups at rest |
| Backup | Cassandra snapshots/CommitLog archive process to S3 | Database-aware backup and restore |
| Monitoring | CloudWatch metrics/logs/alarms; optional Prometheus/Grafana | Host, JVM, Cassandra and application observability |
| AI assistant | Amazon Bedrock-based read-only summarizer/RAG (optional) | Summarize sanitized alerts and approved runbooks; no operational write access |

### Cassandra topology decisions

- One logical datacenter, for example `dc1`, with rack labels mapped to the three Availability Zones.
- NetworkTopologyStrategy with `dc1: 3`.
- Seed nodes selected across failure domains; seeds are contact points for cluster discovery, not masters.
- Client CQL access permitted only from the application security group to the database security group.
- Internode communication permitted only between Cassandra nodes.
- JMX and node administration are not exposed publicly; use restricted management access.
- Confirm supported Cassandra/JDK combination and security configuration before AMI creation.

### Design decisions to record (ADRs)

1. Self-managed Cassandra on EC2 versus Amazon Keyspaces: this portfolio selects EC2 to demonstrate Cassandra DBA duties; document service-operation trade-offs.
2. EC2 application tier versus ECS: choose based on complexity, persistent driver connections, cost and repeatability.
3. One Region / three AZ topology; document regional DR as out of scope for the first POC.
4. Replication and consistency: RF=3 / LOCAL_QUORUM with explicit retry/idempotency behavior.
5. Backup strategy, retention, encryption, restore target and RPO/RTO.
6. Observability stack and alert thresholds.
7. GenAI assistant boundary, model choice, retrieval source and human approvals.
8. AWS Region and monthly spend cap.

**Phase 2 exit criteria:** requirements, context/container architecture, deployment diagram, data model, sequence flows, network flows, ADRs, RPO/RTO and cost assumptions.

## 4. Phase 3 – Review: AWS Well-Architected and AI lenses

Use AWS Well-Architected Tool to define the workload and review the six pillars:
- Operational excellence
- Security
- Reliability
- Performance efficiency
- Cost optimization
- Sustainability

For the optional GenAI DBA Operations Assistant, include:
- **Generative AI Lens:** model/use-case scope, data retrieval, model/endpoint security, quality, latency, cost, observability, deployment and continuous improvement.
- **Responsible AI Lens:** narrow use case, transparency, human oversight, privacy, harmful output controls, evaluation and responsible operation.

Do not apply the GenAI lens as if Cassandra transaction processing itself were a foundation-model workload. It applies to the optional AI assistant component. The ordinary six-pillar review applies to the complete workload.

### Review outputs

- AWS Well-Architected workload record and milestone.
- Answered review questions with evidence links.
- High-risk and medium-risk issues.
- Improvement plan with owner, priority, due date and verification criteria.
- Lens findings for the optional GenAI component.
- Documented accepted risks and deferred scope.

**Phase 3 exit criteria:** peer-reviewed Well-Architected findings and a prioritized remediation backlog. Do not claim a Well-Architected certification; this is a self-review unless AWS or an authorized reviewer formally conducts it.

## 5. Phase 4 – Refine: remediations, threat model and peer review

### Threat model scope

Trust boundaries: internet to ALB; ALB to app; app to Cassandra; Cassandra node-to-node; instances to AWS control-plane services; backup/restore path; Kiro-generated code and deployment pipeline; optional assistant to retrieval/model services.

### Starter STRIDE register

| Threat | Example | Control / test |
|---|---|---|
| Spoofing | Stolen app or DBA credentials | Secrets Manager, TLS, least privilege, tested rotation, no static keys |
| Tampering | Unauthorized transaction or backup modification | Authorization, request validation, immutable/versioned backups, integrity checks |
| Repudiation | Cannot reconstruct who changed a role or deployment | CloudTrail, Cassandra audit plan, application audit events, change records |
| Information disclosure | Public CQL/JMX/metrics or secret leakage in logs | Private subnets, security-group allowlists, encryption, log redaction, no public database ports |
| Denial of service | API flood, expensive CQL, resource exhaustion | Rate limits, bounded queries, capacity limits, alarms, load tests |
| Elevation of privilege | App role gains DBA permissions or agent executes commands | Separate roles, negative permission tests, no agent write tools, human approval |

### GenAI and Responsible AI threat controls

- The assistant may use only approved runbooks and sanitized operational metrics.
- Do not send transaction descriptions, customer identifiers, credentials, password hashes, secrets, or raw database contents to the model.
- Treat retrieved text and logs as untrusted input; defend against prompt injection.
- The assistant is read-only: no CQL mutations, no shell, no IAM or AWS infrastructure actions.
- Every recommendation must cite the runbook/metric evidence used; label uncertainty.
- Human operator approves every remediation.
- Evaluate hallucinations, unsafe recommendations, privacy leakage, bias where applicable, and refusal behavior with a documented test set.
- Log prompts/outputs only under an approved retention and redaction policy.

### Peer review package

Ask a DBA/SRE/cloud peer to review:
- Data model and partition sizing.
- Cassandra topology, RF and consistency decisions.
- Security groups, IAM, secrets and TLS.
- Backup/restore and recovery plan.
- Well-Architected risk register.
- Threat model and AI boundaries.
- Cost estimate and teardown plan.

Record reviewer, date, comments, decision, action owner and closure evidence. If no external peer is available, perform a self-review and mark it explicitly as self-review, not peer approval.

**Phase 4 exit criteria:** high-risk items remediated or formally accepted, threat model reviewed, and design changes incorporated.

## 6. Phase 5 – Build: AI-DLC, Kiro, AWS CLI and tested operations

### Kiro / AI-DLC workflow

Use Kiro to support structured development rather than blindly accepting generated output:
1. **Inception:** give Kiro the approved problem statement, existing repository, requirements and architecture context. Review clarifying questions and acceptance criteria.
2. **Construction:** generate or refine specs, design, tasks, code, tests, deployment scripts and documentation in small units. Human-review each unit before execution.
3. **Operations:** create runbooks, observability checks, incident procedures and improvement tasks based on test and runtime evidence.

Use Kiro features deliberately:
- Specs for requirements, design and tasks.
- Steering files for project architecture, security boundaries, coding standards and test commands.
- Hooks for safe repeatable quality checks such as formatting, unit tests and secret scanning.
- Keep AWS resource creation, destructive operations, IAM policy changes, security-group changes and database restarts behind explicit human review.

Kiro is an agentic coding service that supports specs, steering, hooks, tests and documentation; it does not replace the engineer's responsibility to validate generated code or AWS changes.

### Build sequence using AWS CLI

1. **Account and spend guardrails:** identify account/region, verify caller identity, create budget/alerts and tag policy; do not proceed if spend cap is not approved.
2. **Identity:** create narrowly scoped deployment and instance roles; use SSM for management; avoid long-lived access keys.
3. **Network:** create VPC, three AZ subnet layout, route tables, endpoints/egress design and security groups.
4. **Encryption/secrets:** create KMS keys and secret placeholders/policies; do not hardcode passwords.
5. **Database:** provision three private EC2 instances, encrypted EBS volumes, Cassandra configuration, rack mapping, seed configuration, authentication, authorization and TLS.
6. **Application:** deploy the Python API/workload tier and configure authenticated driver connections.
7. **Data model:** create tables for the approved transaction and account/time queries; avoid ALLOW FILTERING in application paths.
8. **Backup:** automate Cassandra-aware snapshots and CommitLog archive to encrypted S3; test restore into an isolated target.
9. **Monitoring:** configure CloudWatch logs/metrics/alarms for API latency, failed writes, node health, JVM/GC, disk, compaction, dropped messages and backup freshness.
10. **Optional AI assistant:** build a read-only retrieval/summarization feature only after data boundaries, evaluation set and approval workflow are validated.
11. **Test gates:** unit, integration, API contract, authentication, authorization positive/negative, load, one-node failure, restore, monitoring alert and secret scanning.
12. **Teardown:** remove POC resources and verify no billable components remain, except explicitly approved retained artifacts.

### Required build artefacts

- Version-controlled AWS CLI scripts (parameterized; no secrets).
- Kiro specs, steering files, hooks and task checklist.
- Configuration templates with placeholders only.
- Automated test suite and test reports.
- Deployment and teardown runbooks.
- CloudWatch dashboards/alarms and screenshots.
- Backup/restore test report and measured RPO/RTO.
- Cost report and AWS resource inventory.

**Phase 5 exit criteria:** reproducible deployment, all required tests passed or exceptions documented, monitoring/restore evidence captured, and teardown validated.

## 7. Phase 6 – Present: case study and interview readiness

### Case study structure

1. Executive summary and business problem.
2. Initial VJCLAB baseline and why a cloud proof was needed.
3. Requirements and acceptance targets.
4. Architecture diagram and ADRs.
5. Well-Architected review results and risk remediation.
6. Threat model and security controls.
7. Build workflow (Kiro AI-DLC + AWS CLI) and test strategy.
8. Results: actual throughput/latency, failure-test outcomes, restore RPO/RTO, security and monitoring evidence.
9. Cost and operational trade-offs.
10. Lessons learned, limitations and next iteration.

### Evidence portfolio

- Sanitized GitHub repository with architecture, requirements, ADRs and scripts.
- Architecture and network diagrams.
- Well-Architected review/milestone export or screenshots.
- Threat model and peer-review record.
- CI/test reports, load-test results and failure-test evidence.
- Dashboard/alert screenshots.
- Backup/restore validation report.
- Short demo recording and teardown evidence.
- No secrets, raw transaction PII, AWS keys, account credentials or internal IP/host secrets.

### Résumé bullet template – populate only after tests are complete

- Designed and deployed a three-AZ Apache Cassandra 4.1.x platform on AWS EC2 using NetworkTopologyStrategy RF=3 and LOCAL_QUORUM; validated single-node failure behavior with **[actual success rate]** and **[actual data validation result]**.
- Implemented role-based access, TLS, encrypted storage, backup automation and restore testing; measured **[actual RPO]** and **[actual RTO]**.
- Built operational monitoring for Cassandra, JVM, infrastructure and Python workloads; demonstrated **[actual alert detection time]** and documented incident runbooks.
- Used Kiro spec-driven development and AWS CLI automation to deliver tested deployment workflows, recording **[actual test coverage / deployment evidence]**.

Do not use these bullets as achieved outcomes until real AWS deployment and evidence exist.

### Interview preparation

**HR / project ownership**
- What real problem did the project solve?
- What did you personally design, build, test and operate?
- What trade-offs or setbacks did you face?
- What measurable outcomes can you prove?

**Technical / architecture**
- Why self-managed Cassandra on EC2 rather than a managed compatible service?
- Why one DC across three AZs, NetworkTopologyStrategy and RF=3?
- How does LOCAL_QUORUM behave when one node is unavailable?
- How did you design partition keys and account history access?
- How are credentials, TLS, IAM and role grants managed?
- What was the Well-Architected review finding and remediation?
- How was the optional GenAI assistant bounded and evaluated?

**Operations / DBA SRE**
- What happens during a node/AZ outage?
- How do you diagnose high read/write latency, compaction backlog, tombstones and GC pauses?
- How do you restore from backup and prove RPO/RTO?
- How do alerts route to runbooks?
- How do you rotate credentials, patch nodes and recover safely?
- How do you control AWS spend and tear down a POC?

**Phase 6 exit criteria:** complete case study, evidence-based résumé bullets, short technical demo, and practiced HR/technical/operations narratives.

## 8. Delivery control and current status

| Phase | Status | Exit evidence |
|---|---|---|
| 1. Define | Draft proposed | Stakeholder, target, budget and success metric approval |
| 2. Design | Proposed architecture | Requirements, diagrams, ADRs and data model |
| 3. Review | Not started | AWS WA Tool review, GenAI/Responsible AI lens outcomes |
| 4. Refine | Not started | Threat model, remediation and peer review |
| 5. Build | Not started on AWS | AWS resources, Kiro artefacts, tests and runbooks |
| 6. Present | Not started | Case study, evidence pack, résumé and mock interviews |

Existing local VJCLAB work is a foundation only; it is not evidence that the AWS phases have been completed.

## 9. AWS cost and change-control gate

Before provisioning:
- Select AWS account and Region.
- Agree a monthly budget cap and alert thresholds.
- Estimate EC2, EBS, load balancer, NAT/VPC endpoints, KMS, Secrets Manager, CloudWatch, S3 and optional Bedrock costs.
- Define start/stop schedule and expiry/teardown date.
- Confirm access to the AWS account and the permissions available.
- Keep the AWS build in a separate environment and never expose the local lab credentials.

No AWS resources are created by this document. The first implementation step is requirements approval and cost estimation.

## 10. External references

- [AWS Well-Architected documentation](https://docs.aws.amazon.com/wellarchitected/)
- [AWS Well-Architected Cloud Workloads and six pillars](https://docs.aws.amazon.com/wellarchitected/latest/framework/workloads.html)
- [AWS Well-Architected Tool](https://docs.aws.amazon.com/wellarchitected/latest/userguide/tool.html)
- [Generative AI Lens](https://docs.aws.amazon.com/wellarchitected/latest/generative-ai-lens/)
- [Responsible AI Lens](https://docs.aws.amazon.com/wellarchitected/latest/responsible-ai-lens/)
- [Kiro documentation](https://kiro.dev/docs/)
- [Kiro first project: specs, steering and hooks](https://kiro.dev/docs/getting-started/first-project/)
- [AWS AI-DLC and Kiro workflow example](https://aws.amazon.com/blogs/architecture/how-dynata-scaled-ai-across-the-development-lifecycle-with-ai-dlc-and-kiro-ide/)

AWS reference scope checked for this plan on 3 December 2026. The exact console availability, service pricing and selected model/region must be confirmed in the target AWS account before build.
