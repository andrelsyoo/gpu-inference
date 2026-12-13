# gke-gpu-inference

Self-hosted LLM inference platform on GKE with NVIDIA GPUs — test environment.

## Goals
1. Serve an open 7–8B instruct model with vLLM (OpenAI-compatible API) on an NVIDIA L4.
2. Observability: vLLM `/metrics` + NVIDIA DCGM exporter -> Prometheus -> Grafana dashboards.
3. Load testing (k6 or vLLM benchmark), vLLM tuning, and SLO definition/tracking (e.g. p95 TTFT).
4. Everything as code (Terraform + Helm): reproducible, cheap to tear down and rebuild.
5. Network hardening: private nodes, Cloud NAT, Private Google Access, model/image caching.

## Cost guardrails (hard requirements)
- Single **zonal** GKE Standard cluster (covered by GKE free tier). Region: `us-central1` (zone with L4 capacity).
- System node pool: 1x `e2-standard-2`, **Spot**.
- GPU node pool: `g2-standard-4` (1x L4 24GB), **Spot**, autoscaling **min 0 / max 1**.
- **No** `Service type: LoadBalancer`, Ingress, or reserved static IPs — access via `kubectl port-forward`.
- Billing budget with alerts (e.g. $10 / $25 / $50) managed in Terraform.
- `make down` = `terraform destroy`; environments are ephemeral and destroyed when not in use.
- Target: ~US$15–25/month at ~40 h of usage. Flag anything that could exceed this.

## Networking
- Variable `network_mode = "public" | "private"`.
  - `public` (default): nodes with external IPs, strict firewall, master authorized networks restricted to operator IP.
  - `private`: private nodes + Cloud NAT + Private Google Access; model weights in a same-region GCS bucket and images via an Artifact Registry remote repo to avoid NAT data-processing charges ($0.045/GiB).

## Stack
- Terraform (google provider), remote state in a GCS bucket.
- NVIDIA GPU Operator installed via Helm (GKE automatic driver installation is disabled; the operator owns the driver, toolkit, device plugin and DCGM lifecycle).
- vLLM via Helm/manifests; model weights cached (GCS or PVC) to avoid re-downloading.
- kube-prometheus-stack + dcgm-exporter; Grafana dashboards committed as JSON.
- Load tests in `loadtest/`; results and conclusions recorded in `docs/benchmarks.md`.

## Layout
```
infra/          # Terraform: project services, network, GKE, node pools, budget, GCS
k8s/            # Helm values / manifests: gpu-operator, vllm, monitoring
dashboards/     # Grafana JSON
loadtest/       # k6 scripts / benchmark configs
docs/           # architecture, runbook, benchmarks, cost notes
Makefile        # up, down, deploy, port-forward, bench
```

## Prerequisites before first `terraform apply`
- GPU quota approved in us-central1 (L4 / preemptible GPUs, plus GPUS_ALL_REGIONS >= 1).
- Billing account linked; budget alerts in place.
- Hugging Face token stored as a Kubernetes secret (never committed).

## Conventions
- Never commit secrets, tfstate, or `.tfvars` with real values (provide `terraform.tfvars.example`).
- Keep README updated with: architecture diagram, how to run, cost per hour, benchmark table.
