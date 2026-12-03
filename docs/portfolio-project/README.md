# AWS Banking Transaction Portfolio Project

This folder contains the six-phase build plan for turning the existing Live Banking Transaction Application and Cassandra DBA lab into an evidence-backed AWS portfolio project.

## Primary blueprint

- [Six-phase AWS Banking Transaction Platform blueprint](six-phase-aws-banking-transaction-platform.md)

## Phase playbooks

1. [Define – problem and measurable requirements](phase-01-define.md)
2. [Design – requirements and architecture](phase-02-design.md)
3. [Review – AWS Well-Architected and AI lenses](phase-03-well-architected-review.md)
4. [Refine – threat model and peer review](phase-04-threat-model-peer-review.md)
5. [Build – Kiro AI-DLC and AWS CLI](phase-05-build-aws-cli-kiro.md)
6. [Present – case study, résumé and interviews](phase-06-present-interviews.md)

## Current delivery status

| Phase | Status |
|---|---|
| Define | Draft proposed; budget and target approval pending |
| Design | Proposed; architecture decisions pending |
| Review | Not started |
| Refine | Not started |
| Build | Not started on AWS |
| Present | Not started |

The VJCLAB local environment is a foundation, not a claim of AWS deployment. No AWS resources have been provisioned by this documentation update.

## Project guardrails

- Synthetic data only.
- No real banking transactions, customer PII or payment processing.
- No AWS provisioning before account, Region, budget cap and teardown window are approved.
- No credentials or secrets in Kiro prompts, GitHub or command transcripts.
- AI assistant is optional, read-only and subject to human review.
