# Changelog

All notable changes to this project will be documented in this file.
The format is based on [Keep a Changelog](https://keepachangelog.com/), and this project adheres to [Semantic Versioning](https://semver.org/).

## [0.1.0] - 2026-11-29

First tagged release (M0 -> M1).

### Added

- M0: AI-native ERP vertical slice — iron rule **the LLM never writes the ledger directly**; all writes (human/AI/ISV/MCP) converge on one deterministic 11-step Action pipeline; safe expression engine; tax-rate rule packs with effective dates; invariant assertion service.
- M0.1: business-facing workbench + approval center.
- M1: auth + four roles; order create/confirm/cancel-red-ink -> outbound -> voucher -> e-invoice (sandbox) -> four-eyes payment -> semantic Q&A; deterministic agent orchestrator with tool allowlist + scope intersection, L1 action cards / L2 conditional auto, decision lineage.
- Self-evolution alpha: case mining -> candidate generation -> sandbox golden-set zero-regression gate -> evolution order (human approval) -> tenant canary -> full rollout/rollback; weekly quota + 72h cooldown; only speech assets evolve.
- Extension packages: metadata overlay (official fields immutable) + generic processors + mandatory eval sets; example `trade_priority`.
- Observability: audit / outbox / lineage / cost metering / ledger health check. Degradation chain (cloud -> private -> rule template -> human); idempotency; Decimal; injection defense; composite-key multi-tenancy.
- 44 tests + 17 golden evals (CI gate, deterministic zero-tolerance); EvalPipe bridge injection points.
- Open-core governance: LGPL-3.0-or-later + LICENSING boundary, DCO contributing guide, issue/PR templates, CoC, security policy, design docs in-repo, demo guide, roadmap.
- AI-native boundary system: AGENTS.md (hard limits / risk tiers / Ask-first) + ADR sediment; `docs/specs/` requirement template; `docs/badcases/` backflow entry.
- Bilingual README (简体中文 / English).
