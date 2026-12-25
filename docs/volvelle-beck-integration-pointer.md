# Volvelle + BECK Integration — Ecosystem Pointer

**Updated:** 2026-12-25

Canonical BECK integration and economic-policy design:
https://github.com/KelpCoin/BrownEye-CUBE/blob/main/docs/VOLVELLE-BECK-INTEGRATION-DESIGN-20261223.md

Current bounded self-building implementation:
https://github.com/KelpCoin/BrownEye-CUBE/pull/527

Current Volvelle Autopoiesis wheel registry and selector (private CUBE repository):
- `ops/volvelle_autopoiesis_wheels.json`
- `ops/volvelle_autopoiesis_wheels.py`
- `ops/test_volvelle_autopoiesis_wheels.py`

Current edge and durable execution implementation:
- `cloud/edge/autopoiesis/elohim.ts`
- `cloud/edge/autopoiesis/gauntlet.ts`
- `cloud/edge/autopoiesis/workflow.ts`
- `cloud/edge/autopoiesis/README.md`

The wheels are orthogonal policy dimensions, not a list of interchangeable vendors:
1. Durable orchestration (Cloudflare Workflows candidate).
2. Code execution (existing BECK executor first; private runner only with verified included capacity).
3. Inference (two independent, qualified NZ$0 provider families).
4. Independent judgement (separate Gauntlet).
5. Optional asynchronous handoff (Queues only when needed).
6. Canonical persistence (Neon only).
7. Trigger (existing BECK scheduler only).
8. Recovery (fencing, idempotency, checkpoints, replay, safe pause).

A route is not usable merely because a provider advertises a free tier. Volvelle must require current evidence of deployment, zero cost, capacity, private-code permission, terms, recovery, and Neon receipt support. Unknowns remain WAITING; no silent substitution, paid fallback, owner-device dependency, new scheduler, or second ledger.

The durable Workflow uses Cloudflare's 10 ms Free CPU budget for short steps while waiting on network I/O or external runner events. Workflow steps can wait for unlimited wall-clock time and resume; the Workflow coordinates but does not run the coding model or test suite. Neon remains the canonical evidence ledger.

Important state: PR #527 contains source and tests only. The existing deployed `beck-executor` Worker source/configuration is not in the CUBE repository tree, so its adapter routes and Service Bindings are still a required integration boundary. No Cloudflare deployment, provider qualification, or complete autonomous cycle is claimed yet.


## External compute capacity audit (2026-12-25)

Connected-account read-only checks found no DigitalOcean Droplets or MicroVMs and no registered Render Workflows. The existing Render `cube-economic-heartbeat` Cron Job is suspended by billing; it is not a code-build/test host and was not resumed. The CUBE private GitHub Actions jobs also fail before runner steps are allocated. Therefore no external NZ$0 private-code executor is currently verified. Keep Volvelle's execution wheel in WAITING; do not provision a paid resource or substitute an owner device.
