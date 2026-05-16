# Cognis Brain vLLM — repo context for Claude

This is a soft fork of `vllm-project/vllm`. **The fork is not the product — it's internal infra.** The customer-facing surface is `llm.cognisai.com` (the LiteLLM gateway in `cognis-platform`); brain-plan tenants are routed here transparently. End users never type a `vllm.cognisai.com` URL.

> Upstream's own `CLAUDE.md` `@AGENTS.md`-imports vLLM's contribution rules (no pure code-agent PRs, `uv` only, etc.). Those rules apply when **contributing to upstream**. For Cognis-side changes on `cognis/main` the rules in THIS file take precedence.

## What this fork is for

Cognis Brain (Phase 6) sells a "brain plan" — per-tenant fine-tuned LoRA adapters served from a private vLLM deployment. The wiring:

```
Cognis product (e.g. Concierge agent)
  → @cognis/llm-client
  → llm.cognisai.com  (LiteLLM, in cognis-platform)
  → vllm.cognisai.com  (this fork's deployment)  ← brain plan only
  → tenant LoRA adapter loaded at runtime via POST /v1/load_lora_adapter
```

Bridge owns the control loop: when an org's `llm_routing_config.plan` flips to `"brain"` and `brainEndpointId` is set, Bridge calls vLLM's admin API to load the tenant's LoRA. See `cognis-platform/docs/specs/ai-gateway.md` for the full lifecycle.

## Branches

- `cognis/main` — default. Cognis work.
- `vendor/upstream` — mirror of `vllm-project/vllm:main`. NEVER edit.

## Hard rules

1. **Prefer config-level customization. Avoid deep edits.** vLLM is a C++/CUDA/Python performance-critical stack — attention backends, paged-KV scheduler, custom CUDA kernels, distributed comms. Patching upstream files here is **dangerous and expensive at rebase time**. Use:
   - Engine args (`--enable-lora`, `--max-loras`, `--max-lora-rank`, model-registry entries)
   - Environment variables and config files
   - Kustomize/docker overlays in `deploy/cognis/` (when added)
   - Sidecar containers / sidecar scripts for Cognis control-plane glue
   - Bridge-side calls to vLLM's REST API (LoRA load/unload, metrics)

   If you find yourself opening a `.cu`, a kernel `.py`, or `scheduler.py` to add Cognis logic, **STOP** and put it in Bridge or a sidecar instead.

2. **No license traps to restore.** Upstream is Apache-2.0 single-tier (verified at fork time, SHA `6ff7405b...`, 2026-05-12). If upstream introduces `enterprise/`, `ee/`, `cloud/`, `pro/`, `premium/`, `commercial/`, `saas/`, or `platform/` directories in a future rebase, strip in a SEPARATE commit before merging — never restore them.

3. **Never edit upstream files casually.** If you must touch an upstream file, the PR upstream is mandatory before merging to `cognis/main`. Respect upstream's `AGENTS.md` — no pure code-agent PRs, no busywork PRs, duplicate-work checks first.

4. **Fork-diff cap: 5% of upstream LOC. Target ≤1%** (tighter than other forks because vLLM is performance-critical). Tracked per-PR.

5. **Commit prefixes only:** `fork:` / `brand:` / `wire:` / `ci:` / `docs:`. (`brand:` is a placeholder — this is infra, not UI.)

6. **All multi-tenant + billing + LoRA-registry logic goes in Bridge.** This repo holds: deploy manifests, optional sidecar control scripts, fork meta. Tenant routing is identified by `llm_routing_config.brainEndpointId` in Bridge's Postgres — vLLM itself never sees Cognis org IDs, only adapter names.

7. **Don't `pip install vllm[<premium-extra>]`.** Today no such extra exists upstream. If one appears, CI license-gate must block it before merge — but also: **do not run pip/uv/poetry install commands during bootstrap or routine fork ops.** vLLM has heavy CUDA / Torch / FlashAttention deps that take forever and aren't needed for git-topology work.

## Build & test (upstream tooling)

vLLM uses `uv` + a precompiled-wheel fast path. See upstream `AGENTS.md` / `README.md`. **Do not run these during fork bootstrap** — only when actually developing or testing inference behavior:

```bash
# (Only when needed — heavy CUDA download. Do NOT trigger during git/CI/template work.)
curl -LsSf https://astral.sh/uv/install.sh | sh
uv venv --python 3.12
source .venv/bin/activate
VLLM_USE_PRECOMPILED=1 uv pip install -e . --torch-backend=auto
.venv/bin/python -m pytest tests/path/to/test_file.py -v
```

For Cognis-side ops (deploying, configuring LoRA routes, wiring Bridge) you mostly work with Helm/Kustomize/docker-compose, not the vLLM source tree.

## Cognis platform integration touchpoints

- `cognis-platform/apps/bridge/src/features/llm-routing/` — owns `llm_routing_config` table including `brainEndpointId`
- `cognis-platform/apps/llm-gateway/config.yaml` — LiteLLM routes `cognis-smart` etc. to `hosted_vllm/{tenant_lora_name}` at `vllm.cognisai.com`
- `cognis-platform/docs/specs/ai-gateway.md` — "Brain plan" section + "vLLM LoRA control loop"
- `cognis-platform/docs/specs/bridge-service.md` — Brain row in product-to-Bridge table

## What lives here

Currently (post-bootstrap):
- `FORK.md`, `CLAUDE.md`, `CODEOWNERS` — fork meta (this file, etc.)
- `.github/workflows/license-gate.yml` — ScanCode + trap-dir gate
- `.github/workflows/upstream-rebase.yml` — rebase bot (schedule disabled at bootstrap)
- `tools/check_no_proprietary.py` — license allowlist enforcement (alongside upstream's existing `tools/` files)

Planned (Phase 6):
- `deploy/cognis/` — Kustomize overlays for the `vllm.cognisai.com` deployment
- Possibly `tools/cognis/lora_*.py` — thin operational helpers for `POST /v1/load_lora_adapter` (only if Bridge can't call vLLM's REST API directly, which it currently can)

## Cost policy

This fork inherits Cognis's managed-SaaS cost policy — see `../cognis-platform/docs/specs/cost-policy.md` for the full per-fork list and rationale. `cognis-brain-vllm` has NO Cognis-billable SaaS DSNs to gate — vLLM is pure inference infra with no SaaS telemetry hooks upstream. There's nothing to unset; the policy still applies if a future upstream rebase introduces one.

## What NOT to do

- Don't `pip install`, `uv pip install`, or `poetry install` during fork-ops or template work — vLLM's deps are heavy CUDA + Torch
- Don't add a NestJS / Bridge logic file here — Bridge lives in `cognis-platform/apps/bridge`
- Don't touch `vendor/upstream` directly — it's a mirror branch
- Don't commit credentials (HF tokens, model weights, API keys)
- Don't put tenant-specific config (LoRA adapter paths, org IDs) in this repo — those live in Bridge's Postgres
- Don't bypass `@cognis/llm-client` from downstream products — products call `llm.cognisai.com`, not `vllm.cognisai.com` directly
- Don't enable the rebase bot cron schedule until Phase 6 work is actually starting — it'll just churn PRs nobody reviews
- Don't fork an internal vLLM scheduler / kernel "for performance" without consulting fork-ops doctrine — that path leads to month-9 rebase hell
