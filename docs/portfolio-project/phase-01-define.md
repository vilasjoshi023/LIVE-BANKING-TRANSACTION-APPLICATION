# Phase 1 – Define the portfolio project

## Project problem

Build a secure, resilient and observable synthetic banking transaction service on AWS, using a self-managed Apache Cassandra cluster. Prove database availability, access control, observability and recovery through repeatable tests.

## User groups

- Synthetic banking API/client.
- DBA / Database SRE.
- Operations engineer.
- Portfolio/interview reviewer.

## Scope

In scope: synthetic transaction ingestion and bounded reads, Cassandra 3-AZ cluster, Python application tier, role-based access, TLS, encrypted storage, backup/restore, monitoring and optional read-only GenAI operations summarizer.

Out of scope: real money movement, settlement, real customer records, regulatory certification, production SLA claims and autonomous AI remediation.

## Proposed acceptance targets

| ID | Metric | Initial proposed target |
|---|---|---|
| FR-01 | Synthetic transactions | 10,000 unique records |
| NFR-01 | Load | 25 writes/second for 10 minutes |
| NFR-02 | p95 latency | Write <=250 ms; point-read <=150 ms, to be baselined and frozen before final test |
| NFR-03 | One-node failure | >=99.5% successful expected writes during a 10-minute one-node outage at selected LOCAL_QUORUM |
| NFR-04 | Durability | Zero acknowledged writes lost after recovery/reconciliation |
| NFR-05 | Restore | Provisional RPO <=15 minutes; RTO <=60 minutes |
| SEC-01 | Role tests | All approved positive/negative tests pass; read-only writes denied |
| OBS-01 | Detection | Node-down alert within 2 minutes |
| COST-01 | Spend | User-approved monthly AWS budget cap before provisioning |

Targets are proposed and must be measured on the final AWS footprint. Record any adjustment before the acceptance run.

## Requirements backlog

- API accepts synthetic transaction fields with validation and idempotency behavior.
- Cassandra schema supports transaction-ID and account/time access patterns.
- Python driver uses secure credentials and TLS.
- App role is non-superuser and least-privileged.
- Reporting role is SELECT-only.
- DBA role is separate from application identities.
- Monitoring captures application, Cassandra, JVM and infrastructure metrics.
- Cassandra-aware backup and isolated restore are demonstrated.
- Optional GenAI component uses sanitized operational context and is read-only.

## Decisions needed

- AWS account and Region.
- Monthly budget cap, alert thresholds and expiry date.
- Load-test target confirmation after baseline.
- EC2 application tier versus ECS.
- Optional Bedrock assistant inclusion and model budget.

## Exit checklist

- [ ] Problem statement and scope approved.
- [ ] Stakeholder/user roles confirmed.
- [ ] Functional requirements reviewed.
- [ ] Measurable targets frozen.
- [ ] AWS Region/budget/teardown guardrails approved.
- [ ] Phase 1 sign-off recorded.

## Status

Draft proposed. No AWS deployment or final target approval has been recorded.
