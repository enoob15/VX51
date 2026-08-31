# Remote Worker Patterns for AI Video Systems

This document defines practical, production-minded patterns for running distributed ComfyUI and AI video workloads.

## Pattern 1: Single-Machine Baseline

### Description
All processing runs on one machine.

### When to use
- Initial development
- Workflow debugging
- Low volume rendering
- Tight iteration loops

### Pros
- simplest setup
- no network issues
- easiest to debug

### Cons
- limited by single GPU
- no horizontal scaling

---

## Pattern 2: LAN Workers (Local Network)

### Description
Multiple machines on the same network act as workers.

### Topology
Controller → LAN → Worker Nodes

### When to use
- multiple GPUs available locally
- stable home/lab network
- consistent hardware environment

### Key practices
- identical ComfyUI versions
- identical custom node installs
- shared or mirrored model directories
- static IP or stable hostnames

### Risks
- path mismatches
- version drift
- silent node incompatibilities

---

## Pattern 3: VPN / Overlay Workers (e.g. Tailscale)

### Description
Workers connect over a secure overlay network.

### Topology
Controller → VPN → Remote Workers

### When to use
- geographically distributed machines
- private infrastructure
- secure remote access

### Key practices
- avoid exposing ComfyUI publicly
- ensure consistent latency expectations
- use hostname-based routing

### Risks
- latency bottlenecks
- unstable connections
- bandwidth constraints for model transfer

---

## Pattern 4: Cloud VM Workers

### Description
Dedicated GPU instances (AWS, GCP, etc.) as workers.

### When to use
- predictable workloads
- need for persistent scaling
- production pipelines

### Key practices
- pre-bake machine images with models
- pin all versions
- use startup scripts for validation
- centralize logging

### Risks
- cost creep
- environment drift
- over-provisioning

---

## Pattern 5: Kaggle Ephemeral Workers

### Description
Short-lived GPU notebooks used as disposable workers.

### When to use
- burst rendering
- experimentation
- overflow capacity
- cost-sensitive workloads

### Core concept
These are NOT workers in the traditional sense.

They are:
- stateless job executors
- short-lived compute nodes
- disposable environments

### Topology
Controller → Job Payload → Kaggle Notebook → Output Storage

### Key practices
- bootstrap environment every run
- download only required models
- use stateless job definitions
- export outputs immediately
- keep runtime short and predictable

### Strong recommendations
- prefer headless inference
- avoid long-running services
- avoid complex ComfyUI installs unless required
- design for failure and restart

### Risks
- session timeout
- disk reset
- long model download times
- GPU variability

---

## Pattern 6: Hybrid System (Recommended Advanced Setup)

### Description
Combines persistent workers with ephemeral burst capacity.

### Topology
Controller
├── Local Workers (fast iteration)
├── Cloud Workers (stable throughput)
└── Kaggle Workers (burst overflow)

### When to use
- scaling toward production
- mixed workload profiles
- cost optimization

### Strategy
- run baseline jobs locally
- route heavy jobs to cloud
- offload overflow to Kaggle

### Key insight
Do NOT treat all workers equally.

Instead:
- assign jobs intentionally
- match workload to worker type

---

## Universal Remote Worker Rules

1. Version consistency is critical
2. Model availability must be identical or mapped
3. Paths must be predictable
4. Jobs must be retryable
5. Logging must be centralized or recoverable
6. Failures must be expected and handled
7. Throughput is limited by the slowest stage, not the number of GPUs

---

## Common Failure Modes

- model not found on worker
- mismatched custom nodes
- incompatible ComfyUI versions
- network timeouts
- GPU OOM on specific nodes
- silent partial outputs
- inconsistent results across workers

---

## Final Principle

A distributed system is only as strong as:
- its reproducibility
- its weakest worker
- its ability to recover from failure
