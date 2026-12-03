# Phase 3 – AWS Well-Architected Review

## Review scope

Create a workload in AWS Well-Architected Tool and review the complete banking workload against all six pillars:
1. Operational excellence.
2. Security.
3. Reliability.
4. Performance efficiency.
5. Cost optimization.
6. Sustainability.

For the optional GenAI DBA Operations Assistant, add and review:
- AWS Well-Architected Generative AI Lens.
- AWS Well-Architected Responsible AI Lens.

The GenAI and Responsible AI lenses apply to the AI assistant component, not as if the Cassandra transaction engine were itself a foundation-model workload.

## Review evidence

For each review question, record:
- Answer and evidence link.
- Current implementation state.
- Risk identified.
- Recommended remediation.
- Owner and priority.
- Target date.
- Verification criteria.

## Review focus by pillar

| Pillar | Review questions for this project |
|---|---|
| Operational excellence | Are deployment, patching, runbooks, change approval, monitoring and incident learning repeatable? |
| Security | Are IAM, secrets, role grants, TLS, encryption, network isolation, audit and log redaction implemented? |
| Reliability | Are three AZs used correctly, retries/idempotency defined, backups restored, and failure tests repeatable? |
| Performance efficiency | Are partition sizes, workload, instance sizing, p95 latency and resource utilization measured? |
| Cost optimization | Are EC2/EBS, NAT/endpoints, ALB, CloudWatch, KMS, S3 and Bedrock costed and governed? |
| Sustainability | Are resources right-sized, stopped or deleted when idle, and compute/storage usage measured? |

## Generative AI Lens – assistant-specific review

- Scope the assistant narrowly to alert and runbook summarization.
- Evaluate retrieval relevance and answer correctness against a curated test set.
- Restrict input to approved runbooks and sanitized telemetry.
- Protect endpoints, prompts, retrieved content and output handling.
- Monitor quality, latency, token usage and cost.
- Add traceability, versioning and an incident/rollback plan.

## Responsible AI Lens – assistant-specific review

- Explain that recommendations are AI-generated and may be wrong.
- Keep a human operator responsible for all remediation decisions.
- Prevent automated CQL, shell, IAM or AWS changes.
- Test hallucinations, unsafe suggestions, prompt injection and data leakage.
- Define evaluation, escalation, retention and feedback procedures.

## Outputs

- Well-Architected workload record and saved milestone.
- Answers and notes for the six pillars.
- GenAI Lens and Responsible AI Lens review results where assistant is in scope.
- Risk register / improvement plan.
- Evidence of risk closure or documented acceptance.

## Exit checklist

- [ ] AWS workload created.
- [ ] Six pillars reviewed.
- [ ] Generative AI Lens completed for assistant, if included.
- [ ] Responsible AI Lens completed for assistant, if included.
- [ ] High-risk issues prioritized.
- [ ] Improvement plan assigned and peer reviewed.
- [ ] Milestone saved.

## Status

Not started. This is a planned self-review, not an AWS certification.
