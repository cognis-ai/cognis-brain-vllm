# Cognis Brain — vLLM serving

The inference substrate for Cognis Brain. Customers don't run this; Cognis runs ONE instance behind `llm.cognisai.com` (the LiteLLM proxy) and every Cognis product flips a config switch to use it instead of Moonshot when a tenant upgrades to the brain plan.

## What this repo is

A soft fork of `vllm-project/vllm` (Apache-2.0). **Zero source edits.** vLLM upstream already ships multi-LoRA serving + runtime adapter load/unload, which is everything Cognis needs:

- `POST /v1/load_lora_adapter` — Bridge calls this when a tenant's fine-tune completes.
- `POST /v1/unload_lora_adapter` — Bridge calls this on Brain plan downgrade.
- `POST /v1/chat/completions` — LiteLLM proxies tenant requests here, picking the right LoRA via the `model` field convention `hosted_vllm/<adapterName>`.

The Cognis customization lives entirely in:

- `Dockerfile.cognis` — runtime flags (`--enable-lora --max-loras 16 --max-lora-rank 32 --enable-prefix-caching`), Cognis env defaults, telemetry off.
- `cognis-brain-assets/README.md` — placeholder for future Cognis branding (vLLM has no customer-facing UI).

## Production runtime

Pick one GPU provider, point Bridge at it:

| Provider | Hardware | Cost (H100 80GB) | When |
|---|---|---|---|
| **Modal** | Serverless | $2-2.50/hr active, $0 idle (per-second billing) | First 3 months, uncertain ramp |
| **Runpod** | Pinned | ~$1,500-1,800/mo continuous | Steady traffic, predictable bill |
| **Lambda Cloud** | Pinned | ~$1,800-2,500/mo continuous | Production stability premium |

Build + push the image:

```bash
docker build -t ghcr.io/cognis-ai/brain-vllm:latest -f Dockerfile.cognis .
docker push ghcr.io/cognis-ai/brain-vllm:latest
```

Run on Runpod (pinned H100):

```bash
runpodctl create pod \
  --name cognis-brain-vllm-prod \
  --imageName ghcr.io/cognis-ai/brain-vllm:latest \
  --gpuType "NVIDIA H100 80GB HBM3" \
  --gpuCount 1 \
  --ports "8000/http" \
  --env VLLM_API_KEY=<set the same string as VLLM_SHARED_KEY in Bridge env>
```

Bridge env you flip on the cognis-platform deploy:

```bash
VLLM_ADMIN_BASE_URL=https://your-runpod-pod-id.runpod.net
VLLM_SHARED_KEY=<your-strong-key>
BRAIN_S3_BUCKET=cognis-brain-adapters
BRAIN_GPU_PROVIDER=runpod
```

That's the whole production deploy. The dev stack works in stub mode (Bridge log-only when `VLLM_ADMIN_BASE_URL` is unset) so you can run the entire Cognis platform locally without a GPU.

## License

Apache-2.0 (upstream vLLM). The Cognis layer (`Dockerfile.cognis`, `COGNIS-README.md`) is Apache-2.0 as well, copyright Cognis AI.

## Support

- **Portal**: <https://app.cognisai.com/dashboard/brain>
- **Docs**: <https://cognisai.com/docs/brain>
- **Support**: <support@cognisai.com>
