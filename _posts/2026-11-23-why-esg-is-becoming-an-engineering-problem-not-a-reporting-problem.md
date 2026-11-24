---
layout: post
title: "Why ESG Is Becoming an Engineering Problem, not a Reporting Problem"
date: 2026-11-23
author: Namit Sehgal
excerpt: "For the past few years, the global operating environment has pushed short-term resilience to the top of every agenda. Energy security, supply-chain…"
hashnode_url: https://articles.namitsehgal.com/why-esg-is-becoming-an-engineering-problem-not-a-reporting-problem
---

For the past few years, the global operating environment has pushed short-term resilience to the top of every agenda. Energy security, supply-chain continuity, geopolitical friction, and the race to deploy AI capabilities now command executive attention that used to go to broad sustainability pledges.

It is easy to read that shift as a retreat from ESG. In practice, what is fading is performative sustainability — broad aspirations detached from balance sheets and physical limits. What is taking its place is an **operational, engineering-led discipline** where energy efficiency, cost control, data lineage, and AI governance are solved inside the same systems that run the business.

The stakes for getting this wrong are not abstract. IFC research tracking 656 investments between 2010 and 2015 found that companies with stronger environmental and social performance outperformed weaker peers by 210 basis points on return on equity and 110 basis points on return on assets; a follow-up IFC study linked stronger corporate governance at the time of investment to nearly 1.5 points of better average credit risk over the life of the investment. The inverse is just as instructive: BP's Deepwater Horizon spill triggered a US$53.8 billion pre-tax charge after a US commission found systemic cost-cutting had compromised safety controls; Volkswagen's emissions manipulation cost it €27.4 billion; Wirecard collapsed into insolvency over a €1.9 billion accounting hole. None of these were sustainability-narrative failures — they were control, data, and governance failures that happened to sit inside the E, S, and G buckets.

As enterprises scale data platforms and AI workloads, the real question is no longer whether sustainability matters. It is how to maintain ESG discipline without slowing delivery — and how to use AI and modern data pipelines to make reporting faster, cleaner, and audit-ready.

### **Why Sustainability Is Converging with FinOps and AI Governance**

When AI workloads, analytics pipelines, and cloud services scale across an enterprise, resource waste shows up in two places at once: **unit economics** and **environmental footprint**. Idle clusters, oversized models, duplicated datasets, and unmonitored inference do not just inflate cloud bills — they also increase electricity, cooling, and water demand.

At the same time, regulatory and assurance expectations are raising the bar on evidence. Financial-grade sustainability standards like ISSB (IFRS S1 and S2) push companies to treat material sustainability disclosures with rigor closer to financial reporting — clear boundaries, documented methodologies, and traceable source data — rather than disconnected narrative summaries. In the EU, the Taxonomy Regulation and Sustainable Finance Disclosure Regulation already require banks to classify counterparty exposures against a shared green taxonomy; in Singapore, SGX has made sustainability reporting mandatory for listed issuers since 2022, with ISSB-aligned disclosure expected by 2025 and large non-listed companies brought into climate-disclosure scope by 2030. Meanwhile, AI regulations such as the EU AI Act — with phased obligations spanning prohibited practices, general-purpose AI, transparency duties, and high-risk domains — require real governance: system inventories, data quality controls, human oversight, and audit logs, not a policy PDF.

There is also a quieter, self-referential regulatory pressure building: AI's own footprint. Training a single large model can emit on the order of hundreds of tonnes of CO2-equivalent, data center electricity demand is projected to triple between 2023 and 2030 with AI responsible for roughly 90% of that growth, and in data-center-dense markets electricity consumption from this sector alone could approach a quarter of national supply if generation doesn't keep pace. This produces a genuine Jevons paradox: AI-driven efficiency gains elsewhere in the business can be more than offset by the compute footprint of the AI itself. An ESG program that reports on the company's operations but ignores its own growing AI/data estate is measuring half the system.

Three architectural habits keep ESG practical under this pressure:

* **Federated Ownership Over Silos:** Sustainability and risk data span finance, operations, procurement, HR, and platform engineering. A purely central team becomes a bottleneck; pure decentralization creates conflicting spreadsheets. Central standards and shared platform guardrails paired with clear domain ownership keep data consistent and actionable.
* **Shift-Left Guardrails in Provisioning:** Waiting until an annual report or quarterly audit to discover missing tags, unapproved regions, or sprawling compute is too late. Enforcing ownership metadata, residency rules, and right-sized defaults when environments are provisioned prevents waste before it compounds.
* **Explicit Human Accountability:** AI can accelerate analysis and drafting, but accountability for high-stakes decisions, disclosures, and compliance sign-offs must stay with named human owners supported by verifiable records. This isn't a hypothetical risk — Amazon scrapped an internal AI resume-screening tool after it learned to systematically downgrade candidates from women's colleges, and IBM retired its general-purpose facial recognition product over the same category of concern. ESG-adjacent AI (screening investments, scoring suppliers, flagging "high-risk" sectors) is exactly as exposed to this failure mode, including the specific risk of unfairly penalizing hard-to-abate sectors like energy and manufacturing that are already investing in transition, simply because an algorithm reads their baseline numbers at face value.

### **Where AI Actually Helps with Faster, More Reliable ESG Reporting**

AI is not a magic wand that invents missing sustainability data. Its highest value in ESG comes from compressing the slow, error-prone plumbing between raw operational records and auditable disclosures:

1. **Automated Ingestion and Normalization:** ESG inputs routinely arrive as messy utility invoices, facility logs, supplier spreadsheets, and system exports with inconsistent units and naming. Automated pipelines and document-extraction workflows can standardize formats, attach source metadata, and cut manual spreadsheet stitching.
2. **Continuous Anomaly and Completeness Checks:** Catching missing meters, duplicate entries, or sudden jumps weeks before a reporting deadline creates fire drills. Automated quality rules can flag anomalies as data lands so domain owners investigate early.
3. **Faster Operational Signal Detection:** Efficiency gains are strongest when telemetry helps teams spot anomalies — such as unusual energy draw, cooling drift, or process bottlenecks — and route them to the engineers or operators who can act.
4. **Evidence-Linked Drafting:** Generative AI can help structure summaries and map verified figures to reporting frameworks, provided every claim links back to governed source records and passes human review.
5. **Regulatory-Metric Automation at Scale:** The clearest illustration is a bank calculating its Green Asset Ratio under the EU Taxonomy. Because a bank's own scope 1/2 emissions are usually small relative to its financed emissions (scope 3), the GAR — taxonomy-aligned exposures divided by total eligible exposures — depends on reading sustainability disclosures from potentially tens of thousands of counterparties. Done manually, that is a multi-week document-mining exercise repeated every reporting cycle. A pipeline that extracts and structures counterparty disclosures before a human reviews and validates the output is the same "automated ingestion + evidence-linked drafting" pattern above, applied at regulatory scale.

### **Turning the Ideas into Working Code**

Rather than leave these patterns on slides, I built them: [**esg-ai-control-plane**](https://github.com/sehgalnamit/esg-ai-control-plane) is a runnable, fully test-covered repository structured around **lineage, policy checks, FinOps/GreenOps telemetry, and grounded reporting** — 94 passing tests, lint-clean, with a FastAPI demo surface, Docker, CI, and reference Azure/GCP deployment IaC

```
esg-ai-control-plane/
├── README.md
├── app/
│   └── main.py                              # FastAPI surface wiring every module together
├── data/
│   ├── utility_events.csv
│   └── ai_workload_metrics.csv
├── pipeline/
│   ├── ingest_and_normalize.py               # Standardizes units & preserves lineage IDs
│   └── quality_checks.py                     # Flags missing owners, outliers & unmapped regions
├── finops_greenops/
│   └── efficiency_metrics.py                 # Carbon-per-dollar & carbon-per-compute-unit
├── materiality/
│   └── double_materiality_scorer.py          # GRI/ISSB double-materiality quadrant ranking
├── taxonomy/
│   └── gar_eu_taxonomy_calculator.py         # EU Taxonomy Green Asset Ratio
├── governance/
│   ├── ai_act_system_registry.py             # EU AI Act risk-tier inventory
│   ├── bias_fairness_harness.py              # Disparate-impact / demographic-parity checks
│   └── audit_chain.py                        # Hash-chained, tamper-evident audit log
├── claims/
│   └── greenwashing_claim_verifier.py        # Jev + jury confidence-gated claim verification
├── evaluator/
│   ├── jev_gate.py                           # Real TypeSafe Jev client + offline stand-in
│   ├── jury.py                               # Deterministic jury panel w/ rationale
│   └── cascade.py                            # Confidence-gated routing between the two
├── supply_chain/
│   └── supplier_esg_graph.py                 # Supplier trust graph with Ebbinghaus-style decay
├── federation/
│   └── subsidiary_query_layer.py             # Zero-copy DuckDB ATTACH across subsidiaries
├── scheduling/
│   └── carbon_aware_scheduler.py             # Lowest-carbon feasible region/time-window picker
├── reporting/
│   ├── build_audit_packet.py                 # Lineage-backed, hash-chained export artifact
│   └── okr_tracker.py                        # ESG objectives → measurable key results
├── deployment/
│   ├── azure/main.bicep                      # Container Apps, Key Vault, Log Analytics
│   └── gcp/main.tf                           # Cloud Run v2, Secret Manager
├── docs/
│   ├── AZURE_DEPLOYMENT.md
│   └── GCP_DEPLOYMENT.md
├── tests/                                    # 15 files, 94 tests, fully offline/deterministic
├── docker-compose.yml
├── Dockerfile
└── .github/workflows/ci.yml                  # ruff + pytest on every push
```

#### Example: Preserving Lineage & Quality Flags During Ingestion

The real ingestion module also normalizes mixed units (kWh/MWh/Wh) before applying the same never-silently-drop philosophy:

```
from __future__ import annotations

import json
import math
from dataclasses import asdict, dataclass, field
from datetime import datetime, timezone
from typing import Any, Dict, Iterable, List, Optional, Tuple


DEFAULT_GRID_FACTORS_KG_PER_KWH: Dict[str, float] = {
    "SG": 0.408,
    "US-WEST": 0.250,
    "US-EAST": 0.370,
    "EU-CENTRAL": 0.310,
    "AP-SOUTH": 0.710,
}

DEFAULT_TARIFF_USD_PER_KWH: Dict[str, float] = {
    "SG": 0.21,
    "US-WEST": 0.16,
    "US-EAST": 0.15,
    "EU-CENTRAL": 0.24,
    "AP-SOUTH": 0.12,
}

UNIT_TO_KWH: Dict[str, float] = {
    "kwh": 1.0,
    "wh": 0.001,
    "mwh": 1000.0,
    "gj": 277.7778,
}


@dataclass
class GovernedTelemetryRecord:
    record_id: str
    timestamp_utc: str
    region: str
    domain: str
    owner: str
    workload_type: str
    model_or_service: str
    kwh: float
    estimated_kg_co2e: float
    estimated_cost_usd: float
    tokens_or_units: float
    kg_co2e_per_1k_units: float
    cost_per_1k_units: float
    data_residency_ok: bool
    lineage_ref: str
    status: str
    flags: List[str] = field(default_factory=list)


def to_kwh(value: float, unit: str = "kwh") -> Tuple[float, bool]:
    normalized_unit = unit.strip().lower()
    multiplier = UNIT_TO_KWH.get(normalized_unit)
    if multiplier is None:
        return float(value), False
    return float(value) * multiplier, True


def detect_outliers(values: List[float], z_threshold: float = 2.5) -> List[bool]:
    if len(values) < 3:
        return [False] * len(values)
    mean = sum(values) / len(values)
    variance = sum((v - mean) ** 2 for v in values) / len(values)
    std_dev = math.sqrt(variance)
    if std_dev == 0:
        return [False] * len(values)
    return [abs((v - mean) / std_dev) > z_threshold for v in values]


def normalize_events(
    raw_events: Iterable[Dict[str, Any]],
    allowed_regions: Optional[List[str]] = None,
    grid_factors: Dict[str, float] = DEFAULT_GRID_FACTORS_KG_PER_KWH,
    tariffs: Dict[str, float] = DEFAULT_TARIFF_USD_PER_KWH,
) -> List[GovernedTelemetryRecord]:
    events_list = list(raw_events)
    allowed_set = {r.upper() for r in allowed_regions} if allowed_regions else None

    raw_kwh_list: List[float] = []
    for ev in events_list:
        val, ok = to_kwh(float(ev.get("energy_value", ev.get("kwh", 0.0))), ev.get("unit", "kwh"))
        raw_kwh_list.append(max(val, 0.0) if ok else 0.0)

    outlier_flags = detect_outliers(raw_kwh_list)
    records: List[GovernedTelemetryRecord] = []

    for idx, ev in enumerate(events_list):
        flags: List[str] = []
        record_id = str(ev.get("record_id") or f"rec-{idx + 1}")
        owner = str(ev.get("owner") or "").strip()
        domain = str(ev.get("domain") or "general").strip()
        workload_type = str(ev.get("workload_type") or "unspecified").strip()
        model_or_service = str(ev.get("model_or_service") or "unspecified").strip()
        region = str(ev.get("region") or "UNKNOWN").strip().upper()
        lineage_ref = str(ev.get("lineage_ref") or "").strip()
        timestamp_utc = str(ev.get("timestamp_utc") or datetime.now(timezone.utc).isoformat())

        raw_val = float(ev.get("energy_value", ev.get("kwh", 0.0)))
        unit = str(ev.get("unit") or "kwh")
        kwh, unit_valid = to_kwh(raw_val, unit)

        if not owner:
            flags.append("MISSING_OWNER")
        if not lineage_ref:
            flags.append("MISSING_LINEAGE_REF")
        if not unit_valid:
            flags.append(f"UNKNOWN_UNIT:{unit}")
        if raw_val < 0:
            flags.append("NEGATIVE_ENERGY")
            kwh = 0.0
        elif kwh == 0.0:
            flags.append("ZERO_ENERGY")

        residency_ok = True if allowed_set is None else (region in allowed_set)
        if not residency_ok:
            flags.append("RESIDENCY_POLICY_VIOLATION")

        if outlier_flags[idx]:
            flags.append("STATISTICAL_OUTLIER")

        factor = grid_factors.get(region)
        if factor is None:
            flags.append("MISSING_GRID_FACTOR")
            factor = 0.45

        rate = tariffs.get(region, 0.18)
        co2e = round(kwh * factor, 4)
        cost = round(kwh * rate, 4)

        units_processed = max(float(ev.get("units_processed", 1000.0)), 1.0)
        co2e_per_1k = round((co2e / units_processed) * 1000.0, 6)
        cost_per_1k = round((cost / units_processed) * 1000.0, 6)

        status = "VERIFIED" if not flags else "REVIEW_REQUIRED"

        records.append(
            GovernedTelemetryRecord(
                record_id=record_id,
                timestamp_utc=timestamp_utc,
                region=region,
                domain=domain,
                owner=owner or "UNASSIGNED",
                workload_type=workload_type,
                model_or_service=model_or_service,
                kwh=round(kwh, 4),
                estimated_kg_co2e=co2e,
                estimated_cost_usd=cost,
                tokens_or_units=units_processed,
                kg_co2e_per_1k_units=co2e_per_1k,
                cost_per_1k_units=cost_per_1k,
                data_residency_ok=residency_ok,
                lineage_ref=lineage_ref or "UNTRACKED",
                status=status,
                flags=flags,
            )
        )

    return records


def build_reporting_summary(records: List[GovernedTelemetryRecord]) -> Dict[str, Any]:
    total_kwh = round(sum(r.kwh for r in records), 4)
    total_co2e = round(sum(r.estimated_kg_co2e for r in records), 4)
    total_cost = round(sum(r.estimated_cost_usd for r in records), 4)

    verified_count = sum(1 for r in records if r.status == "VERIFIED")
    lineage_coverage_pct = (
        round((verified_count / len(records)) * 100.0, 2) if records else 0.0
    )

    by_domain: Dict[str, Dict[str, float]] = {}
    for r in records:
        bucket = by_domain.setdefault(r.domain, {"kwh": 0.0, "kg_co2e": 0.0, "cost_usd": 0.0})
        bucket["kwh"] = round(bucket["kwh"] + r.kwh, 4)
        bucket["kg_co2e"] = round(bucket["kg_co2e"] + r.estimated_kg_co2e, 4)
        bucket["cost_usd"] = round(bucket["cost_usd"] + r.estimated_cost_usd, 4)

    return {
        "total_records": len(records),
        "verified_records": verified_count,
        "audit_lineage_readiness_pct": lineage_coverage_pct,
        "totals": {
            "kwh": total_kwh,
            "estimated_kg_co2e": total_co2e,
            "estimated_cost_usd": total_cost,
        },
        "by_domain": by_domain,
        "flagged_records": [asdict(r) for r in records if r.status != "VERIFIED"],
    }


if __name__ == "__main__":
    sample_events = [
        {
            "record_id": "evt-001",
            "timestamp_utc": "2026-11-23T01:00:00Z",
            "region": "SG",
            "domain": "ai-inference",
            "owner": "platform-ai-team",
            "workload_type": "batch-embeddings",
            "model_or_service": "compact-embed-v2",
            "energy_value": 120.0,
            "unit": "kwh",
            "units_processed": 500_000,
            "lineage_ref": "s3://telemetry/2026/11/23/batch_001.parquet",
        },
        {
            "record_id": "evt-002",
            "timestamp_utc": "2026-11-23T02:00:00Z",
            "region": "US-WEST",
            "domain": "esg-reporting",
            "owner": "sustainability-data-eng",
            "workload_type": "scope2-pipeline",
            "model_or_service": "invoice-extractor-v1",
            "energy_value": 45.0,
            "unit": "kwh",
            "units_processed": 12_000,
            "lineage_ref": "gs://esg-ingest/2026/11/invoices_nov.jsonl",
        },
        {
            "record_id": "evt-003",
            "timestamp_utc": "2026-11-23T03:00:00Z",
            "region": "EU-CENTRAL",
            "domain": "ai-training",
            "owner": "",
            "workload_type": "fine-tune",
            "model_or_service": "large-reasoner-70b",
            "energy_value": 4.5,
            "unit": "mwh",
            "units_processed": 50_000,
            "lineage_ref": "",
        },
    ]

    governed = normalize_events(sample_events, allowed_regions=["SG", "US-WEST", "EU-CENTRAL"])
    report = build_reporting_summary(governed)
    print(json.dumps(report, indent=2))
```

#### Run it yourself:

```
git clone https://github.com/sehgalnamit/esg-ai-control-plane.git
cd esg-ai-control-plane
pip install -r requirements.txt -r requirements-dev.txt
pytest -q                     # 94 passed
uvicorn app.main:app --reload # http://localhost:8000/docs
```

#### The Modules, and What Each One Actually Does

Every module below maps to a specific gap called out earlier — and all of them are implemented, tested, and wired into one FastAPI app, not left as a to-do list:

**Double-materiality scorer** (materiality/double\_materiality\_scorer.py) — scores each ESG topic on "impact on world" vs. "impact on financials" (GRI/ISSB's double-materiality lens, 1-5 scale), buckets into a quadrant, and ranks which topics clear a configurable materiality threshold.

**EU Taxonomy / Green Asset Ratio calculator** (taxonomy/gar\_eu\_taxonomy\_calculator.py) — computes GAR = taxonomy-aligned exposure ÷ total eligible exposure across counterparty exposures, with per-counterparty traceability back to the source document via source\_ref.

**AI Act system registr**y (governance/ai\_act\_system\_registry.py) — a structured inventory of AI systems tagged by EU AI Act risk tier (prohibited / high\_risk / limited\_risk / minimal\_risk / gpai), required controls, and last human-oversight sign-off date — and flags any high-risk system whose sign-off has lapsed.

**Bias/fairness harness** (governance/bias\_fairness\_harness.py) — computes disparate-impact ratios and demographic-parity differences across labeled groups (the US EEOC "four-fifths rule" convention, generalized to ESG screening). The shipped test case models a naive ESG score that ranks counterparties by absolute emissions alone — and proves the harness catches it systematically penalizing hard-to-abate sectors like steel and cement.

**Greenwashing / claim-to-evidence verifier** (claims/greenwashing\_claim\_verifier.py) — checks a drafted sustainability-report sentence against governed source records using a real confidence-gated Jev + jury cascade: TypeSafe AI's Jev model answers a fast, typed "is this claim supported?" question first; only when its confidence is ambiguous does the claim escalate to a jury panel for a slower, rationale-bearing verdict. Every verdict — supported, unsupported, or needs-human-review — is appended to the hash-chained audit log.

**Supplier ESG knowledge graph with decay** (supply\_chain/supplier\_esg\_graph.py) — models scope 3 supply-chain risk as a graph (supplier → facility → emissions/labor signals) where self-attestation edges carry a trust score that decays exponentially since last re-verification — the same spaced-repetition-style memory decay I use elsewhere for RAG retrieval, applied here to supply-chain trust instead.

**Zero-copy multi-subsidiary ESG federation** (federation/subsidiary\_query\_layer.py) — lets a central query ask cross-subsidiary questions (e.g. total scope-2 emissions group-wide) across subsidiaries that each keep their own DuckDB file, via query pushdown — no subsidiary's raw rows are ever copied into a shared table, only aggregates cross the boundary.

**Carbon-aware job scheduler** (scheduling/carbon\_aware\_scheduler.py) — given a job, a deadline, and a grid carbon-intensity forecast by region/hour, picks the lowest-carbon feasible window — turning the Jevons-paradox problem (AI's own footprint swamping its efficiency gains) into something actionable rather than just reported.

**Hash-chained audit log** (governance/audit\_chain.py) — an append-only, tamper-evident log where every entry's hash commits to the full prior chain; a verify\_chain() walk detects any retroactive edit. This one mechanism satisfies both ISSB's "traceable methodology" expectation and the AI Act's audit-log requirement, and backs both the claim verifier and the audit-packet builder.

**OKR tracker** (reporting/okr\_tracker.py) — turns qualitative ESG objectives into 3-5 measurable key results, with status automatically rolled up from the metrics already flowing through the pipeline (GAR, carbon-per-dollar, fairness gaps, overdue sign-offs).

#### Conclusion

Geopolitical tension, energy security, and the race for AI will continue to shape executive priorities — and rightly so, because survival and resilience are preconditions for any long-term strategy. Yet the organizations that win over the next several years will not treat resilience and sustainability as competing agendas. By anchoring ESG inside federated data ownership, shift-left infrastructure and FinOps/GreenOps guardrails, and verifiable AI-assisted reporting backed by clear human accountability, leaders can protect margins, strengthen compliance and resilience, and turn sustainability from a backward-looking report into an everyday engineering advantage. The full working implementation is at [github.com/sehgalnamit/esg-ai-control-plane](http://github.com/sehgalnamit/esg-ai-control-plane).
