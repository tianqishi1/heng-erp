# HengERP — AI-native Open-source ERP · M1

[![ci](https://github.com/tianqishi1/heng-erp/actions/workflows/ci.yml/badge.svg)](https://github.com/tianqishi1/heng-erp/actions/workflows/ci.yml)

[简体中文](README.md) | English

> **Ecosystem**: foundation [agent-base](https://github.com/tianqishi1/agent-base) · evaluation [eval-pipeline](https://github.com/tianqishi1/eval-pipeline) · skills [marketing-skills-cn](https://github.com/tianqishi1/marketing-skills-cn)

**Highlights: 44 tests + 17 golden-eval CI gate · the LLM never writes the ledger directly · four-eyes payment confirmation · zero-regression self-evolution gate.**

> Iron rule: **the LLM never writes the ledger directly.** Every write — human, AI, ISV, or MCP — converges on the same deterministic Action pipeline.
> Design docs: docs/AI原生ERP产品设计方案.md / docs/AI原生ERP技术实现方案.md (Chinese); capabilities & risks: docs/能力与风险清单.md.

## Quickstart

```powershell
cd heng-erp
uv venv .venv --python 3.12
uv pip install -e ".[dev]" --python .venv\Scripts\python.exe
.venv\Scripts\python.exe -m pytest                      # 44 tests
.venv\Scripts\python.exe -m heng_eval run evals         # 17 golden evals (CI gate)
.venv\Scripts\python.exe scripts\demo.py                # business closed-loop demo
.venv\Scripts\python.exe -m uvicorn heng_api.main:app --port 8765
.venv\Scripts\python.exe scripts\smoke_api.py           # M1 smoke against the running service
```

Open http://localhost:8765. Demo accounts: `chen/boss123` (boss) · `wang/fin123` (finance) · `au_a, au_b/approve123` (approvers, four-eyes payment).

## What M1 ships

| Goal | Implementation |
|---|---|
| Deterministic kernel | 11-step Action pipeline; safe expression engine; tax-rate rule packs with effective dates; invariant assertions |
| Business closed loop | Order create/confirm/cancel-red-ink -> outbound -> voucher -> e-invoice (sandbox) -> four-eyes payment -> semantic Q&A |
| Auth & roles | Sessions + four roles; approver = logged-in account; evolution approval / extension install restricted to boss |
| Agent | Deterministic orchestrator; tool allowlist + scope intersection; L1 action cards / L2 conditional auto; decision lineage |
| Self-evolution alpha | Case mining -> candidates -> sandbox golden-set zero-regression gate -> evolution order (human review) -> tenant canary -> rollout/rollback; weekly quota + 72h cooldown; speech assets only |
| Extension packages | Metadata overlay (official fields immutable) + generic processors + mandatory eval sets; example trade_priority |
| Observability | Audit / outbox / lineage / cost metering / ledger health check |
| Evaluability | Sandbox factory + scenario DSL + 17 golden cases (incl. evolution gate and extension cases) |
| Robustness | Degradation chain (cloud -> private -> rule template -> human); idempotency; Decimal; injection defense; composite-key multi-tenancy |

## Self-evolution demo (3 minutes)

1. In the workbench say: "Order 50 B200 for Mr. Wang at 1200 each" -> the assistant does not understand, escalates (a case is recorded automatically).
2. Evolution center -> mine optimization points -> generate candidates (sandbox runs 17/17 evals) -> approve and canary.
3. Say it again in the workbench -> the order is created normally; roll out fully or roll back with one click.

## Production-path substitutions (M0/M1 -> production)

SQLite <-> PG+RLS (deploy/pg_rls.sql) · in-process bus <-> NATS · sync orchestration <-> Temporal · rule templates <-> vLLM/cloud models (HENG_LLM_BASE_URL/KEY) · sandbox invoice <-> licensed provider · demo workbench <-> React+AntD metadata renderer · SHA256 <-> Argon2/SSO.

## Next (M2)

PG+RLS with dialect CI · Temporal month-end long tasks · MCP server · LLM judge calibration + rotating holdout · knowledge/routing/memory evolution · ISV marketplace with signed review · React metadata UI · real e-invoice channel. See [docs/ROADMAP.md](docs/ROADMAP.md).

## Evaluation methodology (sibling project)

[eval-pipeline](https://github.com/tianqishi1/eval-pipeline) (EvalPipe): attribution / backflow / gate / dashboard / M2 hooks; model-side badcases can be exported as HengERP evolution-center cases (source=eval_backflow).

## License & contributing

- License: **LGPL-3.0-or-later** (open-core boundary in [LICENSING.md](LICENSING.md); enterprise/ reserved).
- Contributing: [CONTRIBUTING.md](CONTRIBUTING.md) (DCO sign-off + dual gates) · [Code of Conduct](CODE_OF_CONDUCT.md) · [Security policy](SECURITY.md).
- Docs index: [Product design](docs/AI原生ERP产品设计方案.md) · [Technical design](docs/AI原生ERP技术实现方案.md) · [Demo guide](docs/DEMO_GUIDE.md) · [Roadmap](docs/ROADMAP.md) · [Capabilities & risks](docs/能力与风险清单.md).
