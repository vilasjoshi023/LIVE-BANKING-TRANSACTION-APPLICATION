# Phase 4 – Refine risks, threat model and peer review

## Trust boundaries

1. Internet client to public ALB.
2. ALB to private application.
3. Application to Cassandra native transport.
4. Cassandra node-to-node internode traffic.
5. Workloads to AWS control plane and secrets.
6. Cassandra nodes to S3 backup path.
7. CI/CD and Kiro-generated code to deployment environment.
8. Optional GenAI assistant to retrieval/model services and human operator.

## STRIDE threat model

| STRIDE | Example threat | Initial control |
|---|---|---|
| Spoofing | Stolen DB or application credentials | Secrets Manager, TLS, least privilege and rotation |
| Tampering | Unauthorized transaction/backup modification | Input validation, authorization, versioned backups and integrity checks |
| Repudiation | DBA changes cannot be attributed | CloudTrail, Cassandra audit plan and application audit events |
| Information disclosure | Public CQL/JMX/metrics or secrets in logs | Private subnets, SG allowlists, encryption and redaction |
| Denial of service | API flood or expensive CQL | Rate limits, bounded queries, capacity controls and alarms |
| Elevation of privilege | Application role becomes superuser; AI executes admin tools | RBAC, negative tests, no AI write tools, human approval |

## GenAI-specific threats

- Prompt injection in retrieved runbooks/log messages.
- Hallucinated diagnosis or unsafe remediation.
- Leakage of transaction/customer data or secrets.
- Over-trust or automation bias.
- Model/service failure or unexpected cost.

Controls:
- Use curated runbooks and sanitized telemetry only.
- Treat retrieved content as untrusted data.
- Do not expose CQL mutation, shell or AWS write tools to the assistant.
- Require citations/evidence and explicit uncertainty.
- Human operator approves every remediation.
- Evaluate on known-safe and adversarial test cases.

## Remediation backlog

For each risk record: ID, asset, threat, likelihood, impact, severity, control, test, owner, due date, status and closure evidence.

## Peer review

Request review of data model, topology, security groups, IAM, credentials, TLS, restore plan, WAF findings, threat model, GenAI boundaries and cost. Record reviewer name/role, date, feedback and disposition. If no external peer participates, label the review self-review.

## Exit checklist

- [ ] Threat model covers all trust boundaries.
- [ ] High-risk threats have controls and tests.
- [ ] Kiro-generated changes are reviewed.
- [ ] Peer review completed or self-review clearly identified.
- [ ] Remediation changes reflected in design and backlog.
- [ ] Open risks have explicit acceptance/deferral rationale.

## Status

Not started.
