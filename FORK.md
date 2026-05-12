# Fork of vllm-project/vllm

This repo is a **soft fork** of [`vllm-project/vllm`](https://github.com/vllm-project/vllm), maintained as `cognis-brain-vllm` under the Cognis AI platform. License posture: Apache-2.0 throughout — upstream is single-license Apache-2.0, no `enterprise/`, `ee/`, `cloud/`, `pro/`, `premium/`, `commercial/`, `saas/`, or `platform/` trap directories exist, so no strip recipe is required at fork time.

`cognis-brain-vllm` is **internal infrastructure**, not a customer-facing product. It is the inference engine that backs the Cognis "brain plan" tier — per-tenant LoRA adapters served behind `vllm.cognisai.com`, addressed by Cognis platform's `llm_routing_config.brainEndpointId` and fronted by the LiteLLM gateway. End customers never see this repo; they see `llm.cognisai.com` (which routes brain-plan calls here when their org's `plan = "brain"`).

This is one of three component forks comprising Cognis Brain (Phase 6 of the Cognis platform-of-products):

| Component | Repo | Role |
| --- | --- | --- |
| Private model serving | `cognis-ai/cognis-brain-vllm` (this repo) | Apache-2.0 inference engine with dynamic LoRA |
| RAG / retrieval | `cognis-ai/cognis-brain-ragflow` | Apache-2.0 retrieval pipeline |
| Fine-tuning | `cognis-ai/cognis-brain-axolotl` | Apache-2.0 trainer for per-tenant LoRAs |

The future `cognis-ai/cognis-brain` integration repo (Phase 6, not yet created) glues these three together. This fork stays minimal — almost everything bespoke lives in `cognis-platform/apps/bridge` (LiteLLM team sync, vLLM `/v1/{load,unload}_lora_adapter` control loop, billing meters, audit log) NOT here.

## Branches

| Branch | Purpose |
|---|---|
| `vendor/upstream` | Mirror of `vllm-project/vllm:main`. NEVER edit. Rebased by the nightly bot. |
| `cognis/main` | Cognis work. Rebased onto `vendor/upstream`. Default branch. |

## Commit prefixes (grep-friendly across rebases)

- `fork:` — surgical edits to upstream files (last resort; deep edits are dangerous in a C++/CUDA/Python stack)
- `brand:` — N/A in practice (this is infra, not a UI). Reserved for slot.
- `wire:` — Cognis integration plumbing (deploy manifests, LoRA-load wrapper scripts, health-check endpoints Bridge polls)
- `ci:` — GitHub Actions, license gate, rebase bot
- `docs:` — FORK.md, CLAUDE.md, CODEOWNERS, READMEs

## License-trap status

Verified 2026-05-12 at upstream SHA `6ff7405b81317932cf2e97c7e18dcbae4db7542c`:

- LICENSE is plain Apache-2.0 (no Commons Clause rider, no addendum, no Sustainable Use overlay)
- No `enterprise/`, `ee/`, `cloud/`, `pro/`, `premium/`, `commercial/`, `saas/`, `platform/` trap directories at any depth
- vLLM is a single-tier OSS project — no managed/cloud SKU lives in this repo
- `tools/`, `vllm/`, `csrc/`, `cmake/`, `docker/`, `tests/`, `benchmarks/`, `requirements/` are all upstream-vanilla; we add `tools/check_no_proprietary.py` alongside the existing upstream tools without conflict

If upstream introduces a proprietary directory in a future rebase, the strip happens in a **separate commit** before merging — same doctrine as `cognis-support`.

## Fork-diff target

≤1% of upstream LOC — tighter than the default 3% because vLLM is performance-critical C++/CUDA/Python with deeply intertwined kernels. Edits to upstream files here carry outsized rebase risk (CUDA kernel reorgs, attention backend rewrites, scheduler refactors). **Prefer config-level customization** (engine args, environment variables, model registry entries) over patching kernels or scheduler code.

Tracked on every PR via `git diff vendor/upstream...cognis/main --stat`. Hard cap 5% — build fails above that.

## Rebase cadence

- Bot: `.github/workflows/upstream-rebase.yml`. **Schedule is intentionally disabled** at bootstrap (Phase 6 not yet active). Run via `workflow_dispatch` until Phase 6 work begins, then flip the `cron` line on.
- vLLM ships frequently (multiple releases per month). Rebase pace should match — likely weekly once Phase 6 starts, not monthly.
- Auto-merge clean rebases via Mergify (configured at platform level once first rebase lands)
- Conflicts → bot opens issue labeled `rebase-conflict`; human review
- Shared `rerere-cache` committed to `cognis-platform/infra/rerere-cache/cognis-brain-vllm/`

## Cognis-side surface

What lives on `cognis/main` (and ONLY here) at bootstrap:

- `FORK.md`, `CLAUDE.md`, `CODEOWNERS` — fork meta
- `.github/workflows/license-gate.yml` — ScanCode + trap-dir gate
- `.github/workflows/upstream-rebase.yml` — rebase bot (schedule disabled until Phase 6 active)
- `tools/check_no_proprietary.py` — license allowlist enforcement (sits alongside upstream's existing `tools/` files)

Planned (Phase 6):
- `deploy/cognis/` — Kustomize overlays for Cognis vLLM deployments (image tag pinning, `--enable-lora --max-loras N --max-lora-rank R` flags, `vllm.cognisai.com` ingress)
- Light operational scripts wrapping `POST /v1/load_lora_adapter` and `POST /v1/unload_lora_adapter` — invoked from Bridge, not embedded in vLLM core
- Health/readiness probes for the LoRA control loop reconciler

All multi-tenant logic, LoRA registry, billing-meter emission, and brain-plan provisioning lives in `cognis-platform/apps/bridge`, NOT here.

## Upstream-PR policy

Contribute back to `vllm-project/vllm` *before* merging to `cognis/main`:

- Bug fixes, perf patches (kernels, scheduler), test improvements, type fixes, refactors that shrink fork diff
- Anything Cognis engineers happen to fix while reading vLLM source — vLLM is permissively licensed and actively maintained; pay forward the maintenance burden

Keep in fork (do NOT upstream):

- `vllm.cognisai.com` deployment manifests, Kustomize overlays, brand assets
- Cognis-specific deploy automation, auth-key injection, tenant-LoRA registry plumbing
- Anything wired to Bridge / LiteLLM / Clerk / Stripe / `cognis-platform`

**Heads-up for AI-assisted PRs upstream:** vLLM's `AGENTS.md` (still present in this fork via inheritance) forbids pure-code-agent PRs and requires a human submitter who understands the change end-to-end. Respect it when contributing back.

## References

- Fork-ops doctrine: `cognis-platform/docs/specs/fork-ops.md`
- LLM gateway + vLLM control loop: `cognis-platform/docs/specs/ai-gateway.md` (sections "Brain plan", "vLLM LoRA control loop")
- Bridge integration spec: `cognis-platform/docs/specs/bridge-service.md` (Brain row in product-to-Bridge table)
- Phase 6 product brief: `cognis-platform/docs/plans/phase-1-support.md` stubs forward to Phase 6
