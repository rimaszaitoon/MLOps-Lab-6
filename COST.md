# COST.md · AI381 MLOps Labs

Approximate list prices in USD for teaching purposes. Prices may change, so verify cloud pricing before making real deployment decisions.

## Lab 3 and 4: Azure Container Apps (consumption plan, scale to zero)

| Item | Usage in a teaching week | Cost |
|---|---|---|
| churn-api, 0.5 vCPU / 1 GiB, about 5 active hours per week | about 9,000 vCPU-seconds and 18,000 GiB-seconds | inside the monthly free grant (180,000 vCPU-s, 360,000 GiB-s, 2M requests) |
| Log Analytics, 30-day retention | under 0.5 GB per month | about $1 |
| Storage account for Terraform state | a few KB | under $0.10 |
| **Total per month** | | **about $1** |

## Lab 5: the same deployment on AKS (estimate only: students do not create AKS)

| Item | Choice | Approximate monthly cost |
|---|---|---|
| Control plane | AKS Free tier (no uptime SLA) | $0 |
| Nodes | 2 × Standard_B2s (2 vCPU, 4 GiB), always on, 730 h | about $60–70 |
| Managed disks | 2 × 32 GB Standard SSD (OS) | about $5 |
| Load balancer + public IP | Standard | about $20 |
| Monitoring | Managed Prometheus + Grafana, small | about $10–20 |
| **Total per month** | | **about $95–115** |

## What this tells us

- A small, spiky API costs about 100 times less on Container Apps with scale to zero than on an always-on AKS cluster.
- AKS starts to pay off with many services, steady traffic, or needs that Container Apps cannot meet (custom operators, GPUs, service mesh).
- The biggest saving on AKS would be the cluster autoscaler plus spot nodes for non-critical work.

## Lab 6: the LLM (Qwen 2.5 3B on Ollama)

### Benchmark environment

- Model: qwen2.5:3b
- Laptop: CPU, 8 GB RAM.
- Cloud-size simulation: local Docker container limited to 2 vCPU and 4 GiB RAM.
- Endpoint: http://localhost:8003
- Image: ghcr.io/rimaszaitoon/mlops-lab-6-llm:c7c79a1
- Indicative hourly price used for cost calculation: $0.216.

### Benchmark results

| Where | Concurrency | TTFT median (s) | TTFT worst (s) | Total tokens/s | Cost while running | $ per 1M tokens |
|---|---:|---:|---:|---:|---|---:|
| Laptop (CPU, 8 GB RAM) | 1 | 0.12 | 0.14 | 9.5 | Electricity only | n/a |
| Laptop (CPU, 8 GB RAM) | 4 | 16.73 | 19.66 | 11.4 | Electricity only | approximately 0 |
| Cloud-size simulation (2 vCPU / 4 GiB) | 1 | 0.65 | 0.80 | 1.8 | $0.216/hour | $34.11 |
| Cloud-size simulation (2 vCPU / 4 GiB) | 4 | 96.25 | 99.68 | 2.1 | $0.216/hour | $28.95 |

Note: The cloud-size benchmark was performed locally using Docker resource limits. The $0.216/hour rate is an indicative Azure Container Apps price used for comparison; this was not an actual Azure deployment or cloud bill.

### Cost calculation

Cost per million tokens:

`Hourly price / (tokens per second × 3600) × 1,000,000`

For concurrency 4:

`0.216 / (2.1 × 3600) × 1,000,000 ≈ $28.57`

The benchmark script reported $28.95 per million tokens. The reported benchmark value is retained in the table.

### Cold start and reflection

The LLM image includes the qwen2.5:3b model during the Docker build process. This avoids downloading the model every time the container starts.

The CPU-only cloud-size simulation was considerably slower than the laptop benchmark. At concurrency 4, throughput decreased from 11.4 tokens/s on the laptop to 2.1 tokens/s with the 2 vCPU and 4 GiB limits.

This demonstrates the importance of CPU and memory allocation when serving LLMs. More limited resources reduce throughput and increase response latency, especially when multiple requests arrive together.

The cloud-size results represent a local resource-limited simulation rather than a real cloud deployment. The first request also requires the model to load into memory; a separate cold-start duration was not recorded.

## Hosted API comparison

A hosted LLM API may be more cost-effective for occasional usage because users pay per token instead of keeping a dedicated server running. However, the actual break-even point depends on the provider's token prices, request volume, and model choice.
