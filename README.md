# Rapid ADLC Build & Verify Loop (`rapid-adlc-loop`)

[![License](https://img.shields.io/badge/license-Apache--2.0-blue.svg)](./orchestrator.json)
[![Version](https://img.shields.io/badge/version-v1.0.0-green.svg)](./CHANGELOG.md)
[![Type](https://img.shields.io/badge/type-orchestrations-purple.svg)](https://marketplace.ostrojs.com/orchestrations/rapid-adlc-loop)
[![Category](https://img.shields.io/badge/category-agile--adlc-orange.svg)](https://marketplace.ostrojs.com/orchestrations/rapid-adlc-loop)
[![Marketplace](https://img.shields.io/badge/Marketplace-orchestrations%2Frapid--adlc--loop-0ea5e9.svg)](https://marketplace.ostrojs.com/orchestrations/rapid-adlc-loop)
[![Team](https://img.shields.io/badge/team-%40OstroCowork%2Forchestrations-181717.svg)](https://github.com/OstroCowork)

> Fast 2-stage developer workflow pairing Full-Stack Implementation directly with Automated QA Verification.

- **Marketplace**: [https://marketplace.ostrojs.com/orchestrations/rapid-adlc-loop](https://marketplace.ostrojs.com/orchestrations/rapid-adlc-loop)
- **Maintainer Team**: `@OstroCowork/orchestrations`

## Governance & Execution Mode

| Field | Value |
| :--- | :--- |
| **Execution Mode** | `pipeline` (`entryStageId: "implement"`, 2 stages) |
| **Audience** | `system_only` |
| **Publisher Tier** | `official_optional` |
| **Removable** | `true` |

## Pipeline Stages

| Stage | Name | Role / Agent | Responsibilities / Gate | Parallel / Retry Settings |
| :--- | :--- | :--- | :--- | :--- |
| `implement` | 1. Scout & Implement | `senior-fullstack-engineer`<br>Skill: `solid-typescript-architect` | Locate target files and implement the requested change with minimal token overhead and clean SOLID code. Next: `verify` | `kind: sequential` · `enabled: true` · `maxAgents: 1` · no retry override configured |
| `verify` | 2. Test & Type-Check | `qa-verification-engineer`<br>Skill: `automated-vitest-verification` | Verify the change compiles cleanly and passes relevant tests. Next: *(terminal)* | `kind: sequential` · `enabled: true` · `maxAgents: 1` · no retry override configured |

## Package Files

| File | Purpose |
| :--- | :--- |
| `orchestrator.json` | Orchestration manifest, 2-stage pipeline definition, and repository metadata |
| `README.md` | Package documentation |
| `CHANGELOG.md` | Version release history |

## Install

```text
ostro-cowork://install?type=orchestrations&slug=rapid-adlc-loop&repo=https://github.com/OstroCowork/rapid-adlc-loop
```

---

© 2026 Amar Kumar Singh (OstroJS / Ostro Cowork) — Apache-2.0
