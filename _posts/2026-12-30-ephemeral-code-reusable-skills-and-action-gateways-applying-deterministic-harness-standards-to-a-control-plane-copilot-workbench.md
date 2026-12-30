---
layout: post
title: "Ephemeral Code, Reusable Skills, and Action Gateways: Applying Deterministic Harness Standards to a Control-Plane Copilot Workbench"
date: 2026-12-30
author: Namit Sehgal
excerpt: "Enterprise AI breaches rarely start because a team lacked a per-user sandbox; they start at identity, over-scoped tools, unmediated egress, and unapproved…"
hashnode_url: https://articles.namitsehgal.com/ephemeral-code-reusable-skills-and-action-gateways-applying-deterministic-harness-standards-to-a-control-plane-copilot-workbench
---

Enterprise AI breaches rarely start because a team lacked a per-user sandbox; they start at identity, over-scoped tools, unmediated egress, and unapproved writes. To frontline workers, the product is just another copilot inside existing apps: *flag policy exceptions in this renewal pack, verify the numbers, and draft the client note—without exposing email, calendar, or core systems.*

**Short answer: no—this does not require a sandbox for each user.** The real security boundary is the **control-plane harness**, not a sandbox. Identity, RBAC/ACL trimming, brokered credentials, egress/output DLP checks, idempotency, HITL approvals, and audit receipts do the breach-prevention work. Ephemeral execution—scoped per task or session, never per user—is at most a **subordinate compute-containment layer** where LLM-generated scripts run, and optional whenever deterministic tools suffice.

On `articles.namitsehgal.com`, the standard across production agent work has never been "provision a permanent VM per employee." It has been **deterministic execution harnesses, progressive context disclosure, System 1 / System 2 routing, fail-closed policy gates, and P&L readiness checks**. Applied to a **control-plane-governed copilot workbench**, that standard yields a **split architecture**:

1. **Skills as portable, versioned workflow bundles** (instructions, scripts, templates, and trigger metadata) shaped by frontline prompts and observed corrections, compiled and registered by the platform, and loaded via progressive disclosure rather than prompt-stuffing.
2. **Control-plane-owned action gateways and brokers** that own identity, ACL-trimmed retrieval, brokered credentials, circuit breakers, human approvals, and immutable audit trails.
3. **Subordinate ephemeral execution containers** (System 2 / exception compute) that boot automatically per task or session—with optional warm pooling under bursty load—to execute LLM-generated scripts for that specific run, transform files, and tear down immediately.

## How Real Copilot Products Frame This

Products like Microsoft 365 Copilot and Anthropic's Claude show why a per-user sandbox is not the primary security architecture:

* **Tenant control planes first:** Microsoft 365 Copilot operates within the Microsoft 365 service boundary, relying on real-time security trimming, Microsoft Purview sensitivity labels and DLP, retention/eDiscovery, and audit logging rather than a personal VM for every prompt. Separate execution containment (such as Microsoft Execution Containers) is layered in for agent runtimes rather than replacing tenant governance.
* **Layered containment, not one box:** Agent harnesses separate control/proxy enforcement from runtime isolation (containers, VMs, or OS sandboxes) so credentials stay outside the guest—yet real-world security findings on shared mounts, kernel bugs, and MCP/connector trust show that runtime isolation alone does not prevent data leaks or over-scoped actions.

## What Frontline Teams Actually Need (Beyond Standard Copilots)

Standard enterprise suites are great at prose: summarizing a meeting, drafting a reply, or finding a document inside a familiar tenant. Where they stall is **high-friction, low-standardization operational work**:

* Flagging policy exceptions in a renewal pack, reconciling messy exports, and drafting the client follow-up note.
* Applying a personal checklist or multi-step transformation that no central IT backlog will prioritize this quarter.
* Packaging that workflow into a **reusable internal skill**—and sharing it with teammates—without filing a six-month ticket.

If you force all of that through rigid, pre-built chat actions, users fall back to shadow spreadsheets and manual copy-paste. If you hand every employee unrestricted shell access with live corporate tokens, security shuts the program down.

## Control-Plane vs. Sandbox Threat Matrix

| Breach / Risk Vector | Sandbox Alone | Control-Plane Harness (Real Defense) |
| --- | --- | --- |
| Wrong recipient / unauthorized write | No | Action Gateway RBAC, allowlists, idempotency, HITL |
| Token theft / lateral movement | Partial (if secretless) | Brokered short-TTL credentials outside guest |
| Exfiltration via allowed reads | No (with egress) | Scoped retrieval, egress proxies, output DLP/schema scan |
| Kernel escape from generated code | **Yes** (containment) | Pinned runtime, non-root, short TTL, teardown |
| Silent policy or model drift | No | Versioned registry, replay gates, redaction, auto-demotion |

To close the remaining runtime blind spots:

* **Egress + output inspection:** Default-deny network egress is paired with **staged artifact inspection** (DLP, schema, and secret scanning on outputs before they leave the container).
* **MCP/hook privilege parity:** MCP servers and hooks attached to the workbench run **outside** the guest with the caller's scoped identity—never as ambient root daemons.

## Reference Architecture: Control Plane First, Ephemeral Compute Second

![](https://cdn.hashnode.com/uploads/covers/6a157ef2da253d50d4a02fc4/b6dd1c3d-b716-4c43-b0c9-9be060ea8321.png)

## System 1 / System 2 Routing, Warm Pools & Fallback Math

Unbounded reasoning on every renewal check destroys unit economics long before a security audit ever starts:

* **System 1 (Fast, Deterministic Path):** Cached lookups, schema checks, read-only KB retrieval, and pre-compiled templates. Zero container spin-up, minimal token budget, strict p95 latency.
* **System 2 (Ephemeral Exception Path):** LLM-generated scripts, multi-sheet reconciliations, PDF/table extraction, or layout transformations. Boots a short-TTL container from a warm pool (for bursty load) or cold image, with zero standing credentials.
* **Fail-Closed Circuit Breakers:** Cap retries, context reloads, and per-run spend. When confidence drops or contracts fail, route to a staged diff or HITL queue.

$$E[\text{Cost}{\text{skill}}] = C{\text{sys1}} + p\_{\text{sys2}} \cdot C\_{\text{container}} + p\_{\text{hitl}} \cdot C\_{\text{review}} + p\_{\text{fail}} \cdot C\_{\text{rework}}$$

A skill clears the P&L gate only when **Expected Cost per Skill + Amortized Governance Overhead is less than Baseline Cost** (`E[Cost_skill] + Gov_Overhead < C_baseline`) and error/override rates stay inside SLA. **Auto-demotion rule:** if HITL override/rejection rates spike, approval fatigue rises, or p95/cost breaches budget for two consecutive windows, the platform automatically demotes a Team Shared skill back to draft-only.

## Worked Example: Frontline Advisory Renewal Pack

Picture an advisor opening a Q1 renewal pack in the company portal:

1. **System 1 check:** The copilot verifies entitled policy records and flags two missing endorsement clauses—no container needed.
2. **System 2 task:** The advisor prompts, *"Reconcile the broker's CSV against our renewal schedule, highlight rate deltas over 10%, and draft the client note."* The platform spins up a 300-second container with an LLM-generated reconciliation script, produces a staged workbook + diff, and runs output DLP/schema checks.
3. **Gateway & HITL:** The staged diff passes schema validation, and the Action Gateway holds `mail.send_external` for advisor approval.
4. **Monitored learning:** The advisor edits one wording line in the draft note and approves. The telemetry miner redacts PII/policy IDs, separates **data drift** (stale broker CSV) from **skill drift** (ambiguous phrasing), and proposes a candidate `SKILL.md` patch for peer replay—never widening recipient ACLs automatically.

## Four Platform Constraints & Skill Graduation

* **Golden images & artifact-first outputs:** Pinned runtimes; scripts emit staged artifacts and manifests rather than direct mutations.
* **Scoped ingress & egress mediation:** Caller-bound retrieval entitlements; no full-drive mounts; proxy-mediated external calls.
* **Redacted learning loop:** Strip PII/identifiers before mining edits; treat repeated guardrail overrides as a policy-review flag, not a silent permission upgrade.

![](https://cdn.hashnode.com/uploads/covers/6a157ef2da253d50d4a02fc4/ac909ab0-d482-4fe4-9f6d-e0cfdf6e675f.png)

| Tier | Scope & Compute | Promotion Bar |
| --- | --- | --- |
| **Personal Lab** | Author only; per-task container; no auto-sends | Works on fixtures/inputs without leaks |
| **Team Shared** | Named peers; pinned version; draft bias | Peer review, schema stability, DLP pass |
| **Governed Org Skill** | Broader cohort; approved connectors; HITL writes | Verified ROI, error budget, kill-switch drill |

## Automated CI/CD & Regression-Gate Checklist

1. **Static & Manifest Hygiene** *(Every commit or skill edit)* — Validate schema, confirm `secrets` is empty inside the container spec, enforce `networkMode: default-deny`, and block wildcard/admin tool grants (`admin_*`, `delete_*`).
2. **Golden-Image & Prompt-Injection Scan** *(Before Team Shared)* — Pin container digests and libraries; reject unvetted installs; scan fixtures and `SKILL.md` for hidden instructions or exfiltration cues.
3. **Fixture & Schema Replay** *(Blocks merge on drift)* — Run against synthetic and redacted real packs; verify output contracts, citation grounding, diff completeness, and idempotency keys.
4. **Gateway & HITL Simulation** *(Fail-closed verification)* — Test blocked domains, stale snapshots, missing approvals, and connector timeouts to confirm clean halts and receipt logging.
5. **Shadow Telemetry & Demotion Drill** *(Before Governed Org Skill)* — Verify p95 latency, System 1/2 split, \(E[\text{Cost}\_{\text{skill}}]\), and auto-demotion triggers with a live kill-switch drill.

## Skill Manifest, Action-Gateway Contract & Reference Repo

```
apiVersion: workbench.internal/v1alpha1
kind: SkillManifest
metadata:
  name: renewal-pack-reconciler
  version: 1.4.0
  tier: team-shared
  owner: persona:advisor-ops
spec:
  progressiveDisclosure:
    summary: "Flags renewal exceptions, reconciles exports, and stages client drafts."
    entryPoint: SKILL.md
  learning:
    monitorDiffEdits: true
    monitorHitlOverrides: true
    redactBeforeMining: true
    autoPromotePolicy: false
    demotionRule:
      consecutiveBreaches: 2
      targetTier: personal-lab-draft-only
  execution:
    runtime: platform-ephemeral-container
    scope: per-task
    poolMode: warm-pooled-ephemeral
    codeOrigin: llm-synthesized-ephemeral
    image: registry.internal/golden/python-excel:2026.12
    ttlSeconds: 300
    networkMode: default-deny
    outputInspection: [dlp, schema, secret-scan]
    secrets: []
  gatewayContract:
    protocol: mcp+a2a
    allowedTools: [kb.search_entitled, artifacts.stage_workbook, mail.draft_reply]
    deniedTools: ["admin_*", "delete_*"]
    mutationPolicy:
      failClosed: true
      requireHitlApprovalFor: [mail.send_external, calendar.book_external, crm.update_policy_state]
      idempotencyHeader: X-Idempotency-Key
      auditSink: receipts-ledger
```

Reference manifests, JSON Schema validation, and CI/CD demotion scripts are published in [sehgalnamit/copilot-skill-workbench-harness](https://github.com/sehgalnamit/copilot-skill-workbench-harness).

## Incident & Rollback Playbook + Buy/Partner/Build

If a bad skill or poisoned patch slips through: **1. Freeze** the skill version and demote to draft-only; **2. Revoke** connector/token scopes at the gateway; **3. Replay** the failing fixture plus data-drift checks to separate model/script faults from upstream rot; **4. Publish** the incident diff and receipt trace.

* **Buy** baseline suite copilots for routine prose and search.
* **Partner** for hardened runtimes and document specialists with exportable telemetry and identity hooks.
* **Build** the governance spine: registry, RBAC/entitlements, Action Gateway/HITL policies, DLP/receipt ledgers, and unit-economics telemetry.

## Appendix: One-Page CTAIO Board-Review Memo

Frontline users treat the workbench as just another copilot—working via prompts and feedback while agents monitor and learn. The control plane owns identity, ACL trimming, brokered credentials, DLP/schema scans, HITL approvals, and receipts; ephemeral execution is a subordinate, optional per-task containment layer with automated demotion and rollback gates. Reference repo: [sehgalnamit/copilot-skill-workbench-harness](https://github.com/sehgalnamit/copilot-skill-workbench-harness).
