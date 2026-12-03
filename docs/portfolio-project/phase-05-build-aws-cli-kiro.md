# Phase 5 – Build with AWS CLI and Kiro AI-DLC

## AI-DLC / Kiro working model

Kiro is used as a spec-driven engineering assistant. The engineer owns decisions and approvals.

### Inception
- Provide the approved project charter, repository history, requirements and architecture.
- Ask Kiro to clarify gaps, propose acceptance criteria and create the spec.
- Review requirements and scope before generation proceeds.

### Construction
- Generate design and discrete tasks from approved specs.
- Build one small unit at a time.
- Add tests before deployment.
- Human-review infrastructure, security, IAM and data-model changes.

### Operations
- Generate runbooks and monitoring checks.
- Use actual test/runtime evidence to create improvement tasks.
- Document rollback, incident response and recovery.

## Kiro repository setup

Recommended workspace artefacts:
- `.kiro/steering/product.md`: project goals, non-goals and users.
- `.kiro/steering/architecture.md`: approved AWS/Cassandra architecture and version constraints.
- `.kiro/steering/security.md`: data classification, IAM, secrets, TLS, RBAC and no-credential-in-source policy.
- `.kiro/steering/testing.md`: unit/integration/load/failure/restore test commands and pass criteria.
- Kiro specs for transaction API, Cassandra access, monitoring, backup/restore and optional DBA assistant.
- Hooks for formatting, unit tests, linting and secret scanning.

Hooks may automate safe quality checks. They must not silently run destructive AWS CLI operations or production-impacting Cassandra commands.

## AWS CLI build sequence

### 0. Preflight and cost guardrails
- Confirm AWS account and Region.
- Use `aws sts get-caller-identity` to validate the active identity.
- Check CLI version and selected profile.
- Approve AWS Budget, alarm recipients, monthly cap, expiration date and teardown owner.
- Do not create resources before approval.

### 1. IAM and operations access
- Create least-privilege roles/policies for deployment and EC2 workloads.
- Use Systems Manager Session Manager for administration.
- Avoid permanent access keys on EC2 and avoid publicly exposed SSH.

### 2. Networking
- Create a VPC across three AZs.
- Create public ALB subnets and private app/database subnets.
- Define route, egress and VPC endpoint strategy.
- Create dedicated ALB, app and Cassandra security groups with documented ports and sources.

### 3. Encryption and secrets
- Create KMS key policy and encrypted EBS/S3 settings.
- Create Secrets Manager secret placeholders and resource policies.
- Generate credentials locally and never include values in terminal transcripts, Kiro prompts or GitHub.

### 4. Cassandra data plane
- Launch three EC2 nodes in private subnets across AZs.
- Configure one datacenter with AZ-mapped racks and NetworkTopologyStrategy RF=3.
- Configure authentication, authorizer, TLS and audit logging using a tested staged rollout.
- Validate schema agreement, nodetool status, replication, role grants and connection behavior.

### 5. Application plane
- Deploy Python API/workers behind HTTPS ALB.
- Configure contact points, local DC, driver authentication, connection timeout/retry and LOCAL_QUORUM.
- Add request validation, idempotency handling and bounded query patterns.

### 6. Backup and monitoring
- Archive Cassandra-aware snapshots and CommitLog segments to encrypted S3.
- Test restore to an isolated target before declaring DR ready.
- Install CloudWatch agent/log collection and configure alerts for API, Cassandra, JVM, disk, backup freshness and node failure.
- Optionally add Prometheus/Grafana after cost and operational review.

### 7. Optional GenAI DBA assistant
- Retrieve only curated runbooks and sanitized metrics.
- Use read-only permissions and no CQL/shell/AWS write actions.
- Add evidence links, human approval, evaluation and cost monitoring.

### 8. Test gates
- Unit and integration tests.
- Authentication and authorization positive/negative tests.
- TLS and encryption verification.
- Load test and percentile report.
- Single-node/AZ failure and recovery.
- Backup restore with measured RPO/RTO.
- Alert detection test.
- Secret scanning and infrastructure policy checks.

### 9. Teardown
- Run teardown script only after reviewing the resource inventory.
- Delete resources in dependency order.
- Verify EC2, EBS, ALB, NAT/endpoints, snapshots, logs, keys and S3 retention choices.
- Keep only explicitly approved evidence artifacts.

## Exit checklist

- [ ] AWS preflight and budget approved.
- [ ] Kiro specs/steering/tasks committed.
- [ ] AWS CLI infrastructure scripts reviewed.
- [ ] Deployment reproducible.
- [ ] Automated tests and reports available.
- [ ] Monitoring and alert tests validated.
- [ ] Backup/restore drill completed.
- [ ] Teardown verified.

## Status

Not started on AWS. Kiro workspace and account deployment have not been executed from this repository.
