# Phase 2 – Design requirements and architecture

## Target architecture

Design a single-region AWS environment spanning three Availability Zones:
- Public subnets host the HTTPS Application Load Balancer.
- Private application subnets host Python API/workers across at least two AZs.
- Three private Cassandra subnets host one EC2 node per AZ.
- Cassandra uses one logical DC (dc1), three rack labels mapped to the AZs, NetworkTopologyStrategy and RF=3.
- Application nodes connect to native transport only through an application-to-database security-group rule.
- Cassandra internode traffic is limited to the Cassandra security group.
- Systems Manager provides host management; no public SSH exposure.
- Encrypted EBS, KMS, Secrets Manager, S3 backups, CloudWatch metrics/logs/alarms.
- Optional read-only Bedrock-based DBA operations summarizer is out-of-band.

## Architecture diagram

```mermaid
flowchart TB
    USER[Synthetic API client] --> ALB[HTTPS ALB]
    ALB --> APP[Python API / workers in private subnets]
    APP --> C1[Cassandra EC2 / AZ-a / rack-a]
    APP --> C2[Cassandra EC2 / AZ-b / rack-b]
    APP --> C3[Cassandra EC2 / AZ-c / rack-c]
    C1 <--> C2
    C2 <--> C3
    C1 <--> C3
    C1 --> S3[S3 encrypted backup bucket]
    C2 --> S3
    C3 --> S3
    APP --> SM[Secrets Manager]
    APP --> CW[CloudWatch]
    C1 --> CW
    C2 --> CW
    C3 --> CW
    CW --> AI[Optional read-only GenAI assistant]
```

## Cassandra design requirements

- Validate Cassandra 4.1.x and JDK support before image creation.
- Use NetworkTopologyStrategy with dc1 RF=3.
- Map rack names to AZ failure domains.
- Define seeds across AZs; seeds do not act as masters.
- Keep 9042 private to app security group and 7000/7001 (as configured) private to Cassandra nodes.
- Keep JMX and exporter endpoints restricted to management/monitoring paths.
- Use TLS and role-based access for client connections.
- Use table designs based on supported query patterns; no unbounded ALLOW FILTERING in the application.

## Architecture decision records (ADRs)

Create an ADR for each:
1. Self-managed Cassandra on EC2 versus Amazon Keyspaces.
2. EC2 versus ECS application deployment.
3. Three-AZ / single-region topology.
4. RF=3 and LOCAL_QUORUM behavior.
5. Data model and idempotency.
6. Backup/restore and RPO/RTO.
7. Monitoring choices.
8. Optional GenAI assistant boundaries.
9. Region and cost controls.

## Diagrams and specifications required

- Context diagram.
- AWS deployment diagram.
- Network/port flow diagram.
- Transaction sequence diagram.
- Cassandra replica/write/read path diagram.
- Backup and recovery sequence.
- GenAI data-flow and trust boundary diagram (only if assistant included).

## Exit checklist

- [ ] Requirements trace to components.
- [ ] Data model and query patterns reviewed.
- [ ] AZ/rack and RF design reviewed.
- [ ] Network flows and security groups defined.
- [ ] ADRs written and reviewed.
- [ ] RPO/RTO and cost estimates documented.
- [ ] No unsupported Cassandra 5.x feature is included in the 4.1.x design.

## Status

Proposed architecture only; not provisioned.
