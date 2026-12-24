---
layout: post
title: "How I architect long-horizon multi-agent AI systems using a deterministic execution harness — orchestration, RBAC, policy gates, and audit trails."
date: 2026-12-24
author: Namit Sehgal
excerpt: "If 2025 was the year of shipping single-prompt demos and 2026 proved that autonomous agents can easily outrun weak guardrails, harness engineering is the…"
hashnode_url: https://articles.namitsehgal.com/how-i-architect-long-horizon-multi-agent-ai-systems-using-a-deterministic-execution-harness-orchestration-rbac-policy-gates-and-audit-trails
---

![](https://cdn.hashnode.com/uploads/covers/6a157ef2da253d50d4a02fc4/f7a59ea1-26e7-4ef2-aa6c-0930ba5d999e.png)

If 2025 was the year of shipping single-prompt demos and 2026 proved that autonomous agents can easily outrun weak guardrails, **harness engineering** is the discipline that separates production-grade enterprise AI from fragile experiments.

Single-turn LLM applications fail loudly and locally. Long-horizon multi-agent systems fail **quietly and cumulatively**. When multiple agents share memory, invoke tools, pass state to one another, and execute across extended workflows, a minor hallucination or permission leak in Step 2 can cascade into an unauthorized state mutation by Step 15.

System prompts cannot solve a systems-engineering problem. In my implementations, securing long-horizon agents means wrapping probabilistic models inside a **deterministic execution harness**—where reasoning is strictly separated from state-mutating actions, and neuro-symbolic rules sit in front of every side effect.

## Reference Harness Architecture

When I build these systems, I place a central orchestrator and bounded agent mesh inside six explicit control boundaries: **Central Orchestrator & Bounded Autonomy, Identity & RBAC, Governed Data Plane, Deterministic Policy Shield, Observability & Telemetry, and a Closed-Loop Feedback Engine.**

The diagram below shows Reference Harness Architecture — six control boundaries wrapping the agent mesh.

![](https://cdn.hashnode.com/uploads/covers/6a157ef2da253d50d4a02fc4/85d7fffc-ceea-4ecc-ad80-b50d7c706a37.png)

### Central Orchestrator & Bounded Autonomy

* **What it is:** The deterministic state machine that controls task decomposition, agent handoffs, token/cost budgets, and termination conditions.
* **How I implement it:** I never let agents freely delegate to one another in an unbounded loop. Every handoff goes through the orchestrator with hard `max_steps`, `max_cost_usd`, and `timeout_seconds` circuit breakers so runaway loops trip before they hit production SLAs or P&L.

```
import threading
from dataclasses import dataclass, field
from typing import Dict, Any, Callable

@dataclass
class ExecutionBudget:
    max_steps: int = 10
    max_cost_usd: float = 0.50
    steps_used: int = 0
    cost_used: float = 0.0
    reserved_usd: float = 0.0
    _lock: threading.Lock = field(default_factory=threading.Lock, repr=False)

    def reserve(self, est_cost: float) -> None:
        # Pre-flight gate: reserve an upper bound BEFORE the call executes,
        # so concurrent branches can't all pass a stale budget check.
        with self._lock:
            self.steps_used += 1
            if self.steps_used > self.max_steps:
                raise RuntimeError("Circuit breaker tripped: step budget exceeded.")
            if self.cost_used + self.reserved_usd + est_cost > self.max_cost_usd:
                raise RuntimeError("Circuit breaker tripped: FinOps budget exceeded.")
            self.reserved_usd += est_cost

    def reconcile(self, est_cost: float, actual_cost: float) -> None:
        # Called after the tool/model call returns, replacing the estimate
        # with the provider's real token/usage cost.
        with self._lock:
            self.reserved_usd -= est_cost
            self.cost_used += actual_cost
            if self.cost_used > self.max_cost_usd:
                raise RuntimeError("Circuit breaker tripped: FinOps budget exceeded after reconciliation.")

class HarnessOrchestrator:
    def __init__(self, budget: ExecutionBudget):
        self.budget = budget
        self.agents: Dict[str, Callable[[Dict[str, Any]], Dict[str, Any]]] = {}

    def register(self, name: str, handler: Callable[[Dict[str, Any]], Dict[str, Any]]):
        self.agents[name] = handler

    def step(self, agent_name: str, state: Dict[str, Any], est_cost: float) -> Dict[str, Any]:
        self.budget.reserve(est_cost)
        if agent_name not in self.agents:
            raise ValueError(f"Unregistered agent node: {agent_name}")
        result = self.agents[agent_name](state)
        actual_cost = result.get("_actual_cost_usd", est_cost)
        self.budget.reconcile(est_cost, actual_cost)
        return result
```

### Identity & Role-Based Access Control (RBAC)

* **What it is:** A distinct cryptographic identity and least-privilege permission set assigned to every human operator and every agent node. This covers two distinct steps: authenticating that a message truly came from the claimed agent (signed identity), and authorizing what that verified agent is allowed to do (scoped permissions)
* **How I implement it:** I avoid sharing a single service account across an agent fleet. Each agent receives scoped capability tokens per task so a *Retriever* can query approved knowledge products without holding write permissions to mutate records or trigger payouts. Every agent response is signed with its own key material and independently verified before any authorization check runs — a stolen or spoofed `principal_id` alone is never enough to act.

```
import hmac
import hashlib
from dataclasses import dataclass
from typing import Optional, Set

@dataclass(frozen=True)
class Principal:
    principal_id: str
    role: str
    allowed_scopes: Set[str]
    signing_key: bytes  # each principal holds its own key material, never shared in plaintext

def sign_response(principal: Principal, message: bytes) -> str:
    # H_A: the agent signs its own output before handing it back to the orchestrator
    return hmac.new(principal.signing_key, message, hashlib.sha256).hexdigest()

def verify_response(expected_signing_key: bytes, message: bytes, claimed_signature: str) -> bool:
    # H_B: the verifier independently recomputes the signature over the same message
    recomputed = hmac.new(expected_signing_key, message, hashlib.sha256).hexdigest()
    # compare_digest avoids timing-attack leakage; a plain == would not
    return hmac.compare_digest(recomputed, claimed_signature)

def authorize_tool_call(
    agent_principal: Principal,
    required_scope: str,
    caller_principal: Optional[Principal] = None,
) -> bool:
    # Guard against the "confused deputy" problem: a low-privilege human
    # cannot gain extra access just by invoking a higher-privilege agent.
    effective_scopes = agent_principal.allowed_scopes
    if caller_principal is not None:
        effective_scopes = effective_scopes & caller_principal.allowed_scopes
    return required_scope in effective_scopes

# Example: Least-privilege separation with signed, verified identity
retriever_agent = Principal(
    principal_id="agent-retriever-01",
    role="read_only_analyst",
    allowed_scopes={"kb:read", "ontology:query"},
    signing_key=b"per-agent-secret-material-rotated-regularly",
)

# A human caller without "erp:write_order" in their own scopes cannot use
# a higher-privilege agent node to get it, even if the agent has it.
human_caller = Principal(
    principal_id="user-jane-doe",
    role="support_agent",
    allowed_scopes={"kb:read"},
    signing_key=b"per-user-session-key",
)

# 1. Authenticate: the agent signs its response before returning it
response_payload = b'{"result": "3 matching knowledge_base records"}'
signature = sign_response(retriever_agent, response_payload)

# 2. Verify: the orchestrator independently recomputes H_B and checks it against H_A
is_authentic = verify_response(retriever_agent.signing_key, response_payload, signature)

# 3. Authorize: only after identity is verified does the scope check run
can_mutate = is_authentic and authorize_tool_call(
    retriever_agent, "erp:write_order", caller_principal=human_caller
)
```

Note that this example uses HMAC for simplicity, but a real multi-tenant deployment should use asymmetric signing (e.g., Ed25519) so verifiers only ever hold public keys — HMAC's shared secret means anyone who can verify a signature could also have forged it.

### Governed Data Plane (Scoped Memory & Ontologies)

* **What it is:** Structured, versioned data products, semantic ontologies, and selective-forgetting memory layers sitting behind governed APIs.
* **How I implement it:** I do not dump raw conversation transcripts or unrestricted database schemas into every agent's context window. I enforce tenant and clearance filters before retrieval, and apply selective forgetting between stages to prevent context bloat and cross-task leakage.

```
import time
from typing import List, Dict

def retrieve_scoped_context(
    records: List[Dict],
    tenant_id: str,
    user_clearance: int,
    top_k: int = 5
) -> List[Dict]:
    authorized = [
        r for r in records
        if r["tenant_id"] == tenant_id and r["clearance_level"] <= user_clearance
    ]
    return sorted(authorized, key=lambda x: x["score"], reverse=True)[:top_k]

def apply_selective_forgetting(
    context_window: List[Dict],
    stage_boundary_ts: float = None,
    max_age_seconds: float = 300.0,
) -> List[Dict]:
    # Default to "now" if no explicit stage boundary is supplied
    if stage_boundary_ts is None:
        stage_boundary_ts = time.time()
    cutoff = stage_boundary_ts - max_age_seconds
    return [r for r in context_window if r.get("ts", 0) >= cutoff]
```

### Deterministic Policy & Security Shield

* **What it is:** A non-LLM rule engine (symbolic/policy gate) that inspects every proposed tool call before it executes against external systems.
* **How I implement it:** I treat LLM output strictly as an *untrusted proposal*. Every state-mutating call passes through deterministic schema and domain-rule checks first, with high-risk or irreversible actions routed to a Human-in-the-Loop (HITL) approval queue.

The diagram below shows The Deterministic Policy & Security Shield in action.

![](https://cdn.hashnode.com/uploads/covers/6a157ef2da253d50d4a02fc4/18a413c4-21f6-410a-ad7f-761d1078e3c3.png)

```
from decimal import Decimal
from enum import Enum
from typing import Dict, Any, Tuple

class PolicyDecision(str, Enum):
    ALLOW = "ALLOW"
    BLOCK = "BLOCK"
    ESCALATE_HITL = "ESCALATE_HITL"

def policy_action_gate(
    action: Dict[str, Any],
    max_auto_refund: Decimal = Decimal("500.00")
) -> Tuple[PolicyDecision, str]:
    action_type = action.get("type")
    # Use Decimal, not float, for money comparisons to avoid rounding errors
    amount = Decimal(str(action.get("amount", "0.00")))

    if action_type == "DELETE_RECORD":
        return (PolicyDecision.BLOCK, "Hard policy block: agents cannot delete records.")

    if action_type == "ISSUE_REFUND":
        if amount <= 0:
            return (PolicyDecision.BLOCK, "Invalid refund amount.")
        if amount > max_auto_refund:
            return (PolicyDecision.ESCALATE_HITL, f"Amount ${amount:.2f} exceeds auto-approval cap.")
        return (PolicyDecision.ALLOW, "Within deterministic threshold.")

    return (PolicyDecision.BLOCK, f"Unrecognized action type: {action_type}")
```

### Observability & Immutable Audit Ledger

* **What it is:** Structured telemetry capturing every prompt hash, model version, tool payload, policy decision, latency metric, and token cost in an append-only log.
* **How I implement it:** I mint a single `trace_id` at workflow entry and propagate it across every agent hop and tool boundary. That turns black-box behavior into replayable, auditable evidence—making root-cause isolation (retrieval vs. reasoning vs. execution) deterministic.

```
import json
import time
import hashlib
from typing import Dict, Any, Tuple

def emit_audit_event(
    trace_id: str,
    agent_id: str,
    event_type: str,
    payload: Dict[str, Any],
    decision: str,
    prev_hash: str = "",
) -> Tuple[str, str]:
    record = {
        "ts": time.time(),
        "trace_id": trace_id,
        "agent_id": agent_id,
        "event_type": event_type,
        "decision": decision,
        "prev_hash": prev_hash,  # chains this record to the one before it
        "payload_hash": hashlib.sha256(
            json.dumps(payload, sort_keys=True).encode("utf-8")
        ).hexdigest(),
    }

    # Hash the ENTIRE record (including decision and prev_hash), not just the
    # payload — otherwise decision/agent_id/trace_id are never tamper-evident.
    record_json = json.dumps(record, sort_keys=True)
    record_hash = hashlib.sha256(record_json.encode("utf-8")).hexdigest()

    # In production: persist (record_json, record_hash) to an append-only
    # ledger (e.g., Kafka / immutable storage), then pass record_hash as the
    # next call's prev_hash to actually form the chain. Periodically anchor
    # the latest record_hash externally (e.g., a separate signing authority
    # or WORM store) — chaining proves order only once every record_hash is
    # verified against the next record's prev_hash; anchoring is what stops
    # a privileged writer from rewriting the whole chain undetected.
    return record_json, record_hash
```

### Continuous Feedback Loop (Evals & Regression Suites)

* **What it is:** The closed-loop mechanism that converts real production traces, policy blocks, and human overrides into automated evaluation datasets and updated guardrails.
* **How I implement it:** Whenever a human overrides an agent or a policy gate blocks a call, I promote that trace into a regression suite. Model upgrades, routing tweaks, and rule changes must clear those gates before promotion.

The diagram below shows The Continuous Feedback Loop closing the system.

![](https://cdn.hashnode.com/uploads/covers/6a157ef2da253d50d4a02fc4/d0bd6a46-af32-471b-856e-940cd231ce4f.png)

```
from enum import Enum
from typing import Dict, Any, List

class PolicyDecision(str, Enum):
    ALLOW = "ALLOW"
    BLOCK = "BLOCK"
    ESCALATE_HITL = "ESCALATE_HITL"

def promote_to_regression_suite(
    trace_id: str,
    override_reason: str,
    action: Dict[str, Any],
    suite: List[Dict[str, Any]],
) -> None:
    # Store the original action payload alongside the trace — without it,
    # there is nothing to actually re-submit to the policy engine later.
    suite.append({"trace_id": trace_id, "reason": override_reason, "action": action})

def run_regression_suite(
    suite: List[Dict[str, Any]],
    policy_fn,
) -> List[str]:
    # Re-run every promoted case's original action against the current
    # policy/rule version; any case that now auto-ALLOWs is a regression.
    failures = []
    for case in suite:
        result, _ = policy_fn(case["action"])
        if result != PolicyDecision.ESCALATE_HITL and result != PolicyDecision.BLOCK:
            failures.append(case["trace_id"])
    return failures
```

## Why This Matters for Enterprise Leaders

In my CTAIO (Chief Technology & AI Officer) and architecture work, harness engineering is where **security, governance, and unit economics converge**:

* **Auditability & Liability:** When regulators or boards ask *why* an agent executed a decision, "the model chose to" is not an answer. Versioned rules, immutable logs, and explicit ownership boundaries establish real accountability.
* **FinOps & Cost Discipline:** Unbounded agent loops burn tokens and latency fast. Step caps, routing tiers, and retry ceilings protect unit economics before they erode margins.
* **Operational Trust:** Business teams adopt AI when it behaves predictably inside real workflows. Wrapping probabilistic models in deterministic harnesses is how you earn the trust required for lasting change management.

Foundation models will keep getting smarter and cheaper. Your competitive advantage—and your risk posture—will be defined by the **harness** you engineer around them.
