# Phase 6 – Present the case study and prepare for interviews

## Case study outline

1. Business problem and users.
2. Initial VJCLAB baseline.
3. Functional and non-functional requirements.
4. AWS architecture, network/data flows and ADRs.
5. Well-Architected review and remediation.
6. STRIDE threat model and peer review.
7. Kiro AI-DLC and AWS CLI implementation.
8. Test results: throughput, latency, node failure, security and restore.
9. Monitoring/alert evidence.
10. Cost, trade-offs and project limitations.
11. Lessons learned and next iteration.

## Required portfolio evidence

- GitHub project README and six-phase charter.
- Architecture and network diagrams.
- Requirements and acceptance matrix.
- ADRs and threat model.
- Well-Architected review evidence.
- Kiro specs/steering/hooks and reviewed task list.
- AWS CLI deployment scripts and resource inventory.
- Unit/integration/load/failure test reports.
- Dashboard and alarm screenshots.
- Backup/restore report with measured RPO/RTO.
- Cost summary and teardown evidence.
- Short demo recording.

Never publish AWS keys, credentials, private keys, secrets, transaction PII, account identifiers, sensitive logs or raw database files.

## Résumé bullet templates

Fill the placeholders only from completed test reports:

- Designed and deployed a three-AZ Apache Cassandra 4.1.x platform on AWS EC2 using NetworkTopologyStrategy RF=3 and LOCAL_QUORUM; validated single-node failure behavior with **[actual success rate]** and **[data validation result]**.
- Implemented role-based access, TLS, encrypted storage, backup automation and restore testing; measured **[actual RPO]** and **[actual RTO]**.
- Built monitoring for Cassandra, JVM, infrastructure and Python workloads; demonstrated **[actual alert detection time]** and documented incident runbooks.
- Used Kiro spec-driven development and AWS CLI automation to deliver tested deployment workflows, recording **[actual test evidence]**.

Do not present these templates as achieved outcomes until the AWS deployment and tests are complete.

## HR round

Prepare 60–90 second answers:
- What did you build and why?
- What was your responsibility?
- What was the most difficult issue?
- What did you learn and what would you improve?
- Which measurable outcomes can you demonstrate?

Use STAR: Situation, Task, Action, Result. Results must be supported by evidence.

## Technical round

Be ready to explain:
- Cassandra peer-to-peer architecture, rack/DC placement, RF and NetworkTopologyStrategy.
- LOCAL_QUORUM behavior during one-node/AZ failure.
- Partition design, account history and query patterns.
- Authentication versus authorization; role grants and TLS.
- CommitLog, memtable, SSTable, compaction and tombstones.
- Repair, snapshot, CommitLog archive and PITR.
- EC2, VPC/subnets, route tables, security groups, IAM, KMS, S3, Secrets Manager and Systems Manager.
- Well-Architected risks, ADRs and trade-offs.
- Kiro specs/steering/hooks and human approval of AI-generated changes.
- GenAI and Responsible AI guardrails for the operations assistant.

## Operations round

Practice incident walkthroughs:
- Cassandra node/AZ unavailable.
- High read/write latency.
- Disk nearing full.
- Pending compactions increasing.
- Authentication or permission failures.
- Backup freshness alert and restore request.
- Secrets rotation or certificate expiry.
- Unexpected AWS cost increase.
- GenAI assistant proposes an incorrect remediation.

For each: impact, evidence, safe containment, root cause, corrective action, validation, communications and follow-up.

## Exit checklist

- [ ] Case study complete.
- [ ] All metrics link to test evidence.
- [ ] Résumé bullets are truthful and quantified.
- [ ] Demo is reproducible.
- [ ] HR answers practised.
- [ ] Technical scenarios practised.
- [ ] Operations incidents practised.
- [ ] Open limitations disclosed.

## Status

Not started. No AWS build/test results are available yet.
