# Installation Playbooks for AI Video Systems Expert

This document provides step-by-step, real-world setup playbooks for common AI video system configurations.

Each playbook is designed to be:
- repeatable
- practical
- minimally fragile
- extensible later

Always favor:
- pinned versions
- predictable paths
- reproducible installs
- minimal assumptions

---

## Playbook 1: Single-Machine ComfyUI Workstation

### Goal
Create a stable local environment for AI video workflows.

### Best for
- initial development
- workflow design
- testing
- preview rendering

### Requirements
- GPU machine (NVIDIA recommended)
- Python 3.10–3.11
- Git

### Steps
1. Create project directory
   - ~/ai-video/
   - ~/ai-video/ComfyUI/
2. Clone ComfyUI
   - git clone https://github.com/comfyanonymous/ComfyUI.git
3. Enter directory
   - cd ComfyUI
4. Install dependencies
   - pip install -r requirements.txt
5. Create standard folders
   - models/checkpoints
   - models/loras
   - models/controlnet
   - input
   - output
6. Download 1–2 known-good models
7. Launch ComfyUI
   - python main.py
8. Validate
   - load simple workflow
   - generate one image/video sequence

### Key practices
- keep model paths consistent
- avoid installing random custom nodes initially
- document working setups

### Common failure points
- missing CUDA
- wrong Python version
- model path errors

### Upgrade path
- add remote worker
- add workflow templates

---

## Playbook 2: Workstation + Remote Worker (LAN)

### Goal
Offload heavy rendering to a second machine.

### Topology
Controller (Main PC) → LAN → Worker PC

### Requirements
- 2 GPU machines
- same OS preferred
- same Python version
- same ComfyUI version

### Steps

#### On BOTH machines:
1. Install identical ComfyUI versions
2. Install identical dependencies
3. Install identical custom nodes (if any)
4. Mirror directory structure

#### Model strategy (choose one):
Option A: Mirror models
- copy models to both machines

Option B: Shared storage
- mount shared drive (NAS)

#### Network setup
- assign static IPs or hostnames
- verify connectivity (ping)

#### Worker setup
- run ComfyUI on worker in headless or API mode
- ensure controller can reach worker

#### Controller setup
- configure workflow to route jobs to worker
- validate small test job

### Key practices
- strict version matching
- identical node sets
- consistent file paths

### Failure points
- missing model on worker
- path mismatch
- version drift

### Upgrade path
- add more workers
- move to VPN-based system

---

## Playbook 3: VPN / Overlay Worker (Tailscale-style)

### Goal
Connect remote machines securely without exposing services publicly.

### Requirements
- VPN overlay such as Tailscale

### Steps
1. Install VPN client on all machines
2. Authenticate all nodes to same network
3. Verify connectivity via VPN IPs
4. Use VPN hostnames instead of local IPs
5. Run ComfyUI workers normally
6. Route jobs through VPN addresses

### Key practices
- never expose ComfyUI publicly
- use VPN hostnames
- monitor latency

### Failure points
- unstable connection
- bandwidth limits
- large model transfers over VPN

### Upgrade path
- hybrid system with cloud workers

---

## Playbook 4: Cloud VM Worker

### Goal
Add persistent, scalable GPU compute.

### Requirements
- cloud provider (AWS/GCP/etc.)
- GPU instance

### Steps
1. Launch GPU VM
2. Install system packages
3. install Python + Git
4. clone ComfyUI
5. install dependencies
6. pull models (or pre-bake image)
7. open required ports securely OR use VPN
8. test generation locally on VM
9. connect to controller

### Key practices
- pre-bake images when possible
- pin versions
- minimize startup work

### Failure points
- cost creep
- misconfigured networking
- missing drivers

### Upgrade path
- add autoscaling
- introduce job queue

---

## Playbook 5: Kaggle Burst Worker

### Goal
Use ephemeral GPU sessions as temporary workers.

### Best for
- burst rendering
- experiments
- overflow jobs

### Requirements
- Kaggle account
- GPU-enabled notebook

### Steps
1. Create new notebook
2. Enable GPU
3. Add setup cell
   - install dependencies
   - create working directories
4. Add model download cell
   - pull from Hugging Face
   - store in /kaggle/working/models
5. Add inference cell
   - run single job
   - log progress
6. Add export cell
   - upload to storage or download manually

### Key practices
- keep environment minimal
- use stateless jobs
- export outputs immediately

### Failure points
- session timeout
- model download time
- storage reset

### Strong rule
Kaggle is NOT your system.
It is a disposable worker.

### Upgrade path
- move stable jobs to cloud VM
- use Kaggle only for overflow

---

## Playbook 6: Hybrid System (Recommended Advanced Setup)

### Goal
Combine multiple worker types intelligently.

### Topology
Controller
├── Local GPU
├── Remote LAN Worker
├── Cloud VM Worker
└── Kaggle Burst Worker

### Steps
1. Build stable local workflow
2. Add 1 remote worker
3. Validate distributed execution
4. Add cloud worker (optional)
5. Define routing rules
6. Add Kaggle as overflow

### Routing example
- previews → local
- heavy jobs → remote worker
- batch jobs → cloud
- overflow → Kaggle

### Key practices
- do not treat workers equally
- assign jobs intentionally
- monitor performance

### Failure points
- routing confusion
- asset mismatch
- version drift

### Upgrade path
- queue system
- orchestration layer
- production pipeline

---

## Playbook 7: Production-Oriented Setup

### Goal
Create a reliable, repeatable system.

### Components
- controller
- worker pool
- job queue
- storage system
- logging system

### Steps
1. lock workflows
2. pin versions
3. define job format
4. deploy workers
5. implement queue
6. add retry logic
7. centralize logs
8. validate end-to-end runs

### Key practices
- separate experimental vs production
- log everything
- enforce version control

### Failure points
- silent failures
- inconsistent outputs
- untracked changes

### Upgrade path
- autoscaling
- monitoring dashboards
- API layer

---

## Universal Installation Principles

1. Always pin versions
2. Always validate with a small job first
3. Never assume environment consistency
4. Keep paths predictable
5. Prefer reproducible scripts over manual setup
6. Separate experimentation from production
7. Treat remote workers as unreliable by default

---

## Final Principle

A system is only "installed" when:
- it works twice
- it works on another machine
- it survives a restart
