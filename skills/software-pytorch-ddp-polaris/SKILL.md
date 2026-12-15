---
title: "PyTorch Distributed Training on Polaris"
category: software
systems:
  - polaris
tags:
  - pytorch
  - ddp
  - distributed-training
  - nccl
  - torchrun
  - polaris
  - gpu
description: >
  How to run multi-node PyTorch DDP training on Polaris using Apptainer containers
  with NCCL over Slingshot-11. Covers an NCCL container strategy, torchrun
  launch pattern, NCCL configuration, and AWS OFI NCCL plugin setup. Load when
  setting up distributed PyTorch training on Polaris.
last_verified: "2026-04"
alcf_docs_url: "https://docs.alcf.anl.gov/polaris/data-science/frameworks/pytorch/"
---

## Purpose

Run multi-node distributed PyTorch training on Polaris using containers with NCCL communication over Slingshot-11.

## Prerequisites

- Docker locally (for building the container image).
- Polaris allocation.
- An IRI API access token if submitting via the IRI API (see `../iri-api-fundamentals/SKILL.md`).

## Key Facts

### Container Strategy (DIFFERENT from MPI container approach)

This example uses the NCCL backend and does not rely on container MPICH for distributed communication; host `mpiexec` launches one `torchrun` per node. This is one strategy, not a rule for every PyTorch workload: the Polaris guide also describes other distributed backends, including MPI.

- **Container:** PyTorch, `torchrun`, and the application's dependencies.
- **Host launcher:** `mpiexec` wraps one `torchrun` per node; each starts 4 GPU workers in this example.
- **Other MPI-based workloads:** check their separate MPI and ABI requirements.

| Component | Location | Reason |
|-----------|----------|--------|
| PyTorch + torchrun | Container | Training framework |
| Training script | Container (baked in or bind-mount) | Workload |
| mpiexec | Host | Process launcher |
| Cray MPICH ABI | Host | Module used by this launcher configuration |
| AWS OFI NCCL plugin | Host (bind-mount) | NCCL transport for Slingshot-11 |
| hwloc | Host (bind-mount) | Topology detection |

### Dockerfile

```dockerfile
FROM nvidia/cuda:12.6.3-devel-ubuntu24.04

RUN apt-get update && apt-get install -y --no-install-recommends \
    python3 python3-pip python3-dev build-essential ca-certificates git \
    && rm -rf /var/lib/apt/lists/*

RUN pip3 install --no-cache-dir torch==2.5.1 \
    --index-url https://download.pytorch.org/whl/cu124

WORKDIR /workspace
CMD ["/bin/bash"]
```

This image and PyTorch version are historical examples, not current host-driver requirements. The Polaris system update log records a CUDA 13.0 driver after the 2026-08 upgrade; check the current driver, image compatibility, and installed modules before building or running. The Polaris guide also documents a preinstalled PyTorch environment as an alternative to building this image.

### Launch Pattern — CRITICAL (get -ppn right!)

```bash
mpiexec \
    -n ${NNODES} \
    -ppn 1 \
    --hostfile ${PBS_NODEFILE} \
    --depth=${NPROC_PER_NODE} \
    --cpu-bind depth \
    apptainer exec \
        -B /opt -B /soft -B /var/run/palsd/ \
        -B /usr/lib64:/host/usr/lib64 \
        -B ${OFI_NCCL_LIB}:/ofi-nccl \
        --nv --writable-tmpfs --fakeroot \
        ${SIF} \
    torchrun \
        --nnodes=${NNODES} \
        --nproc_per_node=${NPROC_PER_NODE} \
        --rdzv_backend=c10d \
        --rdzv_endpoint=${HEAD_NODE}:29500 \
        /workspace/train_ddp.py
```

Key differences from MPI launch:

- **`-ppn 1`** — ONE torchrun process per node. Each torchrun spawns `NPROC_PER_NODE` (4) GPU workers internally.
- **`-n ${NNODES}`** — Total mpiexec ranks = number of nodes, NOT number of GPUs.
- **`--depth` and `--cpu-bind depth`** — CPU affinity for GPU workers.

### NCCL Configuration for Slingshot-11 (example)

These settings were used with the container recipe below. The Polaris NCCL guide presents the plugin settings as a performance configuration, not a universal requirement; check the current guide and validate your application's behavior.

```bash
export APPTAINERENV_LD_PRELOAD="/ofi-nccl/libnccl-net.so"
export APPTAINERENV_NCCL_NET="AWS Libfabric"
export APPTAINERENV_NCCL_NET_GDR_LEVEL=PHB
export APPTAINERENV_NCCL_CROSS_NIC=1
export APPTAINERENV_NCCL_COLLNET_ENABLE=1
export APPTAINERENV_FI_CXI_DISABLE_HOST_REGISTER=1
export APPTAINERENV_FI_MR_CACHE_MONITOR=userfaultfd
export APPTAINERENV_FI_CXI_DEFAULT_CQ_SIZE=131072
```

This container recipe preloads the plugin because that was needed in its tested setup; do not assume preload is required for every NCCL installation. The Polaris NCCL guide instead lists a library-path setup. It also warns that the AWS plugin can hang or time out for some applications, such as Megatron-DeepSpeed. If that occurs, follow the guide's advice to unset its NCCL settings and disable this recipe's explicit preload before retrying. In this Apptainer recipe, remove both the `APPTAINERENV_` assignments and any corresponding host variables, and check the image's own environment:

```bash
unset APPTAINERENV_LD_PRELOAD APPTAINERENV_NCCL_NET_GDR_LEVEL APPTAINERENV_NCCL_CROSS_NIC APPTAINERENV_NCCL_COLLNET_ENABLE APPTAINERENV_NCCL_NET
unset NCCL_NET_GDR_LEVEL NCCL_CROSS_NIC NCCL_COLLNET_ENABLE NCCL_NET
```

Remove those assignments from the job script as well, or it will restore them. Verify the transport selected by the application; the library path alone does not establish that the plugin is disabled.

### LD_LIBRARY_PATH for this recipe

```bash
export APPTAINERENV_LD_LIBRARY_PATH="${CRAY_LD_LIBRARY_PATH}:${LD_LIBRARY_PATH}:/opt/cray/pe/pals/1.2.12/lib:/host/usr/lib64:/ofi-nccl:/soft/libraries/hwloc/lib"
```

### OFI NCCL Plugin Location

The Polaris NCCL guide lists `/soft/libraries/aws-ofi-nccl/v1.9.1-aws/lib` for its example. Check that the path is available and appropriate for the active host software:

Set this as:
```bash
OFI_NCCL_LIB=/soft/libraries/aws-ofi-nccl/v1.9.1-aws/lib
```

### Bind Mounts (additional vs MPI containers)

In addition to the binds used by the MPI container example (`/opt`, `/var/run/palsd/`, `/usr/lib64:/host/usr/lib64`), this recipe uses:

- `-B /soft` — ALCF software stack including hwloc
- `-B ${OFI_NCCL_LIB}:/ofi-nccl` — AWS OFI NCCL plugin for Slingshot

### Module Load Sequence

Same as MPI containers:

```bash
module use /soft/modulefiles
module load spack-pe-base apptainer cray-mpich-abi
```

## Examples

### DDP Training Script Outline (`train_ddp.py`)

This outline is not standalone: supply `MyModel`, `MyDataset`, and the training step before using it.

```python
import os, time, socket, torch, torch.distributed as dist
from torch.nn.parallel import DistributedDataParallel as DDP
from torch.utils.data import DataLoader, DistributedSampler

def setup():
    dist.init_process_group(backend="nccl")
    torch.cuda.set_device(int(os.environ["LOCAL_RANK"]))

def train():
    setup()
    rank = dist.get_rank()
    local_rank = int(os.environ["LOCAL_RANK"])
    device = torch.device(f"cuda:{local_rank}")

    # Model + DDP
    model = MyModel().to(device)
    model = DDP(model, device_ids=[local_rank])

    # Training loop with DistributedSampler
    dataset = MyDataset()
    sampler = DistributedSampler(dataset, shuffle=True)
    loader = DataLoader(dataset, batch_size=8, sampler=sampler)

    for batch in loader:
        # forward, backward, step...
        pass

    dist.destroy_process_group()

if __name__ == "__main__":
    train()
```

### PBS Job Script Template

Provide a real application at `/workspace/train_ddp.py`, replace the project and image paths, and verify the host library paths and CPU binding before submission. The container guide's multi-node example uses `place=scatter`.

```bash
#!/bin/bash -l
#PBS -l select=2:system=polaris
#PBS -l place=scatter
#PBS -l walltime=00:30:00
#PBS -l filesystems=home:eagle
#PBS -q debug
#PBS -A <your_project>
set -e

# --- Modules ---
module use /soft/modulefiles
module load spack-pe-base apptainer cray-mpich-abi

# --- Apptainer env ---
export APPTAINER_TMPDIR=/local/scratch/apptainer-tmpdir
export APPTAINER_CACHEDIR=/local/scratch/apptainer-cachedir
mkdir -p $APPTAINER_TMPDIR $APPTAINER_CACHEDIR

# --- Proxy (needed for internet access from compute nodes) ---
export HTTP_PROXY=http://proxy.alcf.anl.gov:3128
export HTTPS_PROXY=http://proxy.alcf.anl.gov:3128
export http_proxy=http://proxy.alcf.anl.gov:3128
export https_proxy=http://proxy.alcf.anl.gov:3128

# --- Node topology ---
NNODES=$(cat $PBS_NODEFILE | wc -l)
NPROC_PER_NODE=4
HEAD_NODE=$(head -1 $PBS_NODEFILE)

# --- Container ---
SIF=$HOME/pytorch-ddp/pytorch-ddp.sif
OFI_NCCL_LIB=/soft/libraries/aws-ofi-nccl/v1.9.1-aws/lib

# --- NCCL configuration for Slingshot-11 ---
export APPTAINERENV_LD_PRELOAD="/ofi-nccl/libnccl-net.so"
export APPTAINERENV_NCCL_NET="AWS Libfabric"
export APPTAINERENV_NCCL_NET_GDR_LEVEL=PHB
export APPTAINERENV_NCCL_CROSS_NIC=1
export APPTAINERENV_NCCL_COLLNET_ENABLE=1
export APPTAINERENV_FI_CXI_DISABLE_HOST_REGISTER=1
export APPTAINERENV_FI_MR_CACHE_MONITOR=userfaultfd
export APPTAINERENV_FI_CXI_DEFAULT_CQ_SIZE=131072

# --- LD_LIBRARY_PATH (must include hwloc!) ---
export APPTAINERENV_LD_LIBRARY_PATH="${CRAY_LD_LIBRARY_PATH}:${LD_LIBRARY_PATH}:/opt/cray/pe/pals/1.2.12/lib:/host/usr/lib64:/ofi-nccl:/soft/libraries/hwloc/lib"

# --- Launch: one torchrun per node, each spawning 4 GPU workers ---
mpiexec \
    -n ${NNODES} \
    -ppn 1 \
    --hostfile ${PBS_NODEFILE} \
    --depth=${NPROC_PER_NODE} \
    --cpu-bind depth \
    apptainer exec \
        -B /opt -B /soft -B /var/run/palsd/ \
        -B /usr/lib64:/host/usr/lib64 \
        -B ${OFI_NCCL_LIB}:/ofi-nccl \
        --nv --writable-tmpfs --fakeroot \
        ${SIF} \
    torchrun \
        --nnodes=${NNODES} \
        --nproc_per_node=${NPROC_PER_NODE} \
        --rdzv_backend=c10d \
        --rdzv_endpoint=${HEAD_NODE}:29500 \
        /workspace/train_ddp.py
```

### Verification

For the two-node example, check that the completed application reports eight workers across two hosts and one GPU per worker. Output and performance depend on the training application; the outline above does not produce a benchmark.

## Common Pitfalls

- **`NCCL WARN Error: network AWS Libfabric not found`** — check the selected network, plugin bind and library paths. This recipe used a preload; check plugin discovery for your installation rather than assuming a single cause.
- **`libhwloc.so.0: cannot open`** — Missing `-B /soft` bind mount and `/soft/libraries/hwloc/lib` in `LD_LIBRARY_PATH`.
- **Rank mismatch / duplicate ranks** — Using `-ppn 4` with mpiexec (WRONG). Use `-ppn 1` — one torchrun per node spawns 4 workers internally. `-n 8 -ppn 4` creates 8x4=32 ranks!
- **Hangs at `init_process_group`** — NCCL cannot communicate. Check `NCCL_DEBUG=INFO`, verify `-B /opt`.
- **`duration` is seconds in IRI API** (not minutes).
- **Debug queue submission rejected:** check the current per-user and queue limits with `qstat -Qf debug` and inspect existing jobs before retrying.

## See Also

- `../containers-polaris-container-run/SKILL.md` — MPI container runtime (different approach)
- `../containers-polaris-container-build/SKILL.md` — Container building basics
- `../iri-job-submission/SKILL.md` — Submitting via IRI API
- `../systems-polaris-overview/SKILL.md` — Polaris system overview
- https://docs.alcf.anl.gov/polaris/data-science/frameworks/pytorch/
