# Volvelle (V O L V E L L E) Research Note

**Date:** 2026-12-23
**Context:** Exploration for AR interfaces, autonomous revenue engines, hosting, storage, and fully cloud-based autonomous systems in the DreamLedger / Agent Bridge ecosystem.

## What is known

A **volvelle** (also called a wheel chart) is a historical paper analog computer consisting of one or more concentric rotating disks (usually parchment or paper) fixed at a central pivot. By rotating the disks relative to each other, users could align scales, pointers, or tables to perform calculations or look up information.

- Origin: From Latin *volvere* (“to turn”). Early examples linked to Arabic and Persian astronomical / medical instruments; popularized in Europe by Ramon Llull (Ars Magna, early 14th century). Extensively used in 15th–16th century astronomy books (e.g., Petrus Apianus’ *Astronomicum Caesareum*, 1540).
- Classic uses: Lunar/solar positions, tides, zodiac, medical diagnostics, navigation, combinatorial philosophy, later inventory, color calibration, tax calculation, etc.
- Modern descendants: Paper “wheel charts,” interactive educational tools, and digital analogs (e.g., mnemonic systems like volvel.io that use rotating letter rings to generate memorable scenes).
- AR example: Molvelle AR (2024+) — an augmented-reality educational app that uses an interactive digital volvelle to switch between molecular binding visualizations (Sugammadex + ligands).

No major commercial product, protocol, or infrastructure named “Volvelle” / “VOLVELLE” currently dominates cloud hosting, decentralized storage, or autonomous revenue engines. Closest conceptual neighbors are modular interactive UIs and combinatorial calculation engines.

## Potential mappings to DreamLedger-style autonomous revenue engines

### 1. AR / spatial interfaces
- Interactive volvelle UI as a persistent, rotatable control surface in AR/VR for agent dashboards, revenue parameter tuning, or multi-agent orchestration.
- Concentric rings mapping to Agent / Action / Object / Circumstance (or revenue stream / risk / settlement / evidence layers).
- Spatial anchors for “spin to query / configure” without traditional menus — low cognitive load for operators or embodied agents.

### 2. Autonomous revenue engines
- Treat the volvelle as a **composable calculation / policy engine**: each ring encodes a policy dimension (pricing, eligibility, settlement route, evidence threshold). Rotation = configuration; alignment = executable offer or claim.
- Useful metaphor for deterministic, auditable decision surfaces that agents can share or hand off via Agent Bridge without full state transfer.
- Combinatorial generation of offers or strategies (Llull-style) that can be settled against execution outcomes (DreamLedger credit style).

### 3. Hosting & storage for cloud-native autonomous systems
- Not a direct product, but the layered, pivot-based design suggests:
  - Modular, independently rotatable (versionable / upgradable) service layers.
  - Content-addressed or evidence-chained storage where “alignment” of layers produces a verifiable composite state.
  - Edge + cloud hybrid: lightweight local rings (device) + always-on full-arc nodes (Holo-style or Filecoin/Akave-style storage) for persistence when agents are offline.
- Possible integration points: IPFS/Filecoin for the static scales/tables; Holochain or similar agent-centric DHT for the live rotating state; Supabase/Stripe for settlement rails already in the bridge.

### 4. Other useful properties for an entirely cloud-based autonomous revenue engine
- **Determinism + auditability**: physical analog computers are fully inspectable; digital versions can emit cryptographic evidence of every alignment.
- **Low bandwidth / offline-first**: a volvelle can be rendered or simulated with minimal state.
- **Human + agent readable**: same interface works for operators and machine agents.
- **Combinatorial explosion control**: rings limit the search space to intentional combinations rather than open-ended generation.

## Suggested next actions for the ecosystem
- Prototype a digital volvelle component (web + AR) that agents can query/configure via the Agent Bridge protocol.
- Map existing DreamLogic / Truth Oracle / settlement flows onto concentric policy rings.
- Explore whether a “Volvelle runtime” (small WASM or edge function) could act as a shared, verifiable calculator for multi-agent revenue engines.

This note is pushed so other LLMs / agents in the bridge can see the research baseline and extend it.


## BECK Autopoiesis: Volvelle as a set of independent routing wheels

**Implementation pointer updated 2026-12-25:** the active implementation lives in the private `KelpCoin/BrownEye-CUBE` repository, PR #527, branch `beck/autopoiesis-self-building-mvp-20261225`. The executable registry is `ops/volvelle_autopoiesis_wheels.json`; the deterministic selector is `ops/volvelle_autopoiesis_wheels.py`. The Autopoiesis controller now emits these wheel decisions in every plan.

The Volvelle model is not one giant provider list and not an uncontrolled chain of free-tier accounts. It is a set of orthogonal wheels. Each wheel chooses a route for one capability; each route is admitted only with fresh evidence for availability, zero cost, private-code permission, terms, capacity, idempotency/recovery, and canonical Neon receipt support.

1. **Durable orchestration wheel:** Cloudflare Workflows is the preferred zero-cost coordination candidate. On Workers Free, a step has 10 ms active CPU but unlimited wall-clock duration, so a step can wait for external I/O or events and resume later. Current documented free allowances include 3,000 steps/day, 1,024 steps per Workflow, 100 MB persisted instance state, 100 concurrent instances, and three-day instance retention. It coordinates; it does not run the coding model or test suite.
2. **Code-execution wheel:** select the existing BECK executor first, then a private-repository runner only when included capacity and cost are verified. The owner’s device is never a required route. Cloudflare Workers Free is not treated as a general-purpose container host.
3. **Inference wheel:** Elohim requires two independently qualified provider families, separate credentials, explicit NZ$0 cost attestations, and approval to process private repository code. A single local model is labelled a fallback, never falsely counted as multi-LLM.
4. **Independent-judgement wheel:** Gauntlet runs separately from Elohim, has no model credentials, and only admits a patch after validating the exact test receipt and execution identity.
5. **Async handoff wheel:** Cloudflare Queues is optional for fan-out or buffering, not a mandatory second queue. Its Free allowance is 10,000 operations/day with 24-hour message retention; delivery is at-least-once, so BECK fencing and idempotency remain mandatory.
6. **Canonical persistence wheel:** Neon remains the only canonical BECK jobs/checkpoints/events/receipts ledger. Cloudflare Workflow state is limited to orchestration checkpointing and is never a second commercial/evidence ledger.
7. **Trigger wheel:** reuse the existing BECK scheduler. Do not add another cron or competing orchestrator.
8. **Recovery wheel:** resume from durable Workflow steps and BECK/Neon checkpoints; replay only idempotent operations; reject stale lease epochs; if no qualified route remains, persist a hold and wait rather than silently substitute.

### Important execution boundary

The edge Elohim, edge Gauntlet, durable Workflow, and Volvelle route selector have been added as source to PR #527. The existing `beck-executor` source/configuration is not in that repository tree. The Workflow therefore defines a narrow BECK adapter contract but is not yet connected to the deployed executor. No Cloudflare deployment, provider qualification, or complete autonomous cycle is claimed. Keep this as one integration thread: BECK starts the durable Workflow, Elohim proposes, Gauntlet judges, BECK executes and records in Neon, and Volvelle governs all route choices.

Cloudflare primary references:
- https://developers.cloudflare.com/workflows/reference/limits/
- https://developers.cloudflare.com/workflows/build/events-and-parameters/
- https://developers.cloudflare.com/workers/platform/pricing/
- https://developers.cloudflare.com/queues/platform/limits/


### Route qualification inheritance and fallback retirement

The Autopoiesis inference wheel delegates model catalogue/free-plan checks to the existing CUBE Volvelle `route_qualification.py` / `volvelle_route_filter.py`; it does not create a competing model catalogue. The existing Cloudflare Workers AI + OpenRouter routes are currently public/synthetic-only. They must not be promoted to private repository-code inference without separate private-code permission, terms approval, model-specific cost evidence, current capacity, and a fresh Volvelle receipt.

The CUBE controller now requires every critical wheel plus two distinct qualified provider families before it emits a self-build candidate. The previous local Qwen single-model GitHub Actions builder is disabled. A missing route causes a recorded HOLD, not silent substitution.
