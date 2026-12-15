---
title: "Polaris System Overview"
category: systems
systems:
  - polaris
tags:
  - polaris
  - hardware
  - architecture
  - slingshot
  - nvidia-gpu
  - a100
description: >
  Covers Polaris node architecture (560 nodes, 4x A100 GPUs), Slingshot-11
  interconnect, storage mounts, login nodes, and queue definitions. Load before
  any Polaris-specific task.
last_verified: "2026-04"
alcf_docs_url: "https://docs.alcf.anl.gov/polaris/getting-started/"
---

## Purpose

System overview for agents planning work on Polaris. Provides hardware specs, queue limits, storage paths, and operational constraints.

## Prerequisites

- ALCF account with active Polaris allocation.
- SSH access via `polaris.alcf.anl.gov`.

## Key Facts

- 560 HPE Apollo Gen10+ compute nodes across 40 racks.
- Per node: 1x AMD EPYC Milan 7543P (32 cores / 64 threads), 4x NVIDIA A100 40GB GPUs (connected via NVLink, 600 GB/s per pair), 512 GiB DDR4.
- Local NVMe SSD: 2x 1.6 TB (RAID0 = 3.2 TB at `/local/scratch`) — wiped between jobs.
- 2x HPE Slingshot-11 NICs per node (200 Gbps each).
- 4 login nodes: `polaris-login-{01..04}.hsn.cm.polaris.alcf.anl.gov` — NO GPUs on login nodes.
- Storage mounts:
  - `/home` or `/lus/agile/home` — 50 GB quota, backed up.
  - `/eagle` or `/lus/eagle/projects` — project storage, NOT backed up, user responsible for archival.
  - `/local/scratch` — local NVMe, per-job only, wiped between jobs.
- Proxy (required on compute nodes): `http://proxy.alcf.anl.gov:3128`.
- Module system: `module use /soft/modulefiles` to access additional software.
- Queue definitions from the [Polaris running-jobs guide](https://docs.alcf.anl.gov/polaris/running-jobs/). Queue policies can change; check `qstat -Qf <queue>` before submitting.

| Queue | Nodes | Walltime | Notes |
|-------|-------|----------|-------|
| debug | 1-2 | 5min-1hr | Up to 24 nodes used by this queue, including 8 exclusive nodes |
| debug-scaling | 1-10 | 5min-1hr | Max 1 job running/accruing/queued per user |
| prod (routing) | 10-496 | 5min-24hr | Routes to small, medium, large and corresponding backfill queues; execution-queue walltime limits differ |
| preemptable | 1-10 | 5min-72hr | Can be killed without warning by demand jobs; max 20 jobs running/accruing/queued per project; use `-r y` for rerunnable jobs |
| demand | 1-56 | 5min-1hr | By request only; max 100 jobs running/accruing/queued per project |
| capacity | 1-4 | 5min-7d | Max 32 nodes across all jobs; max 2 queued or running and 1 running per user |

- Production execution queues have per-project limits of 10 jobs running/accruing and 100 queued; other queues have their own limits.
- The guide's recommendation to request at most 476-486 nodes dates to January 2023; check current availability rather than treating it as a fixed limit.
- Run GPU workloads on compute nodes; login nodes have no GPUs.

## Examples

```bash
# SSH login
ssh username@polaris.alcf.anl.gov

# Interactive session with GPU
qsub -I -l select=1 -l filesystems=home:eagle -l walltime=1:00:00 -q debug -A myproject

# Basic job submission
qsub -A myproject -q debug -l select=2 -l walltime=00:30:00 -l filesystems=home:eagle job.sh

# Check queue
qstat -u $USER

# Module commands
module use /soft/modulefiles
module avail
module load conda
```

## Common Pitfalls

- No GPUs on login nodes — run and test GPU workloads in a compute allocation.
- Eagle filesystem is NOT backed up — archive critical data yourself.
- Preemptable queue jobs can be killed instantly without warning.
- Large jobs can wait for enough available nodes; check current availability rather than relying on an old maximum-job-size recommendation.
- Login nodes are shared — no compute-intensive preprocessing.
- `/local/scratch` is wiped between jobs — do not rely on it for persistence.

## See Also

- `../containers-polaris-container-build/SKILL.md` — Building containers for Polaris
- `../containers-polaris-container-run/SKILL.md` — Running containers on Polaris
- `../software-pytorch-ddp-polaris/SKILL.md` — PyTorch DDP training
- https://docs.alcf.anl.gov/polaris/getting-started/ — Official Polaris documentation
