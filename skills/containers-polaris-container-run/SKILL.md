---
title: "Running Containers on Polaris"
category: containers
systems:
  - polaris
tags:
  - containers
  - apptainer
  - mpi
  - polaris
  - runtime
  - bind-mounts
description: >
  How to run Apptainer containers on Polaris compute nodes with MPI, GPU access,
  and Cray MPICH ABI override. Covers bind mounts, LD_LIBRARY_PATH, CMA fix,
  and mpiexec flags. Load when executing containerized workloads on Polaris.
last_verified: "2026-04"
alcf_docs_url: "https://docs.alcf.anl.gov/polaris/containers/"
---

## Purpose

Runtime configuration for executing containerized MPI+GPU workloads on Polaris using Apptainer with Cray MPICH ABI override. The example combines the Polaris guide's launch pattern with workarounds observed for one application configuration; validate those additions for your image and current host software.

## Prerequisites

- An MPI-compatible SIF file accessible on Polaris; see `../containers-polaris-container-build/SKILL.md` for one build workflow.
- An active compute-node allocation: Polaris supports container build and execution only on compute nodes. The guide's interactive allocation example requests `singularity_fakeroot=true` for `--fakeroot`; follow the current allocation instructions for your job.

## Key Facts

Module load sequence (order matters):

```bash
module use /soft/modulefiles
module load spack-pe-base apptainer cray-mpich-abi
```

`spack-pe-base` must come first. Lmod may report a switch from `cray-mpich` to `cray-mpich-abi`.

Example `LD_LIBRARY_PATH` assembly for the bind mounts below. The PALS path is version-specific; check the current host installation. The guide's baseline omits `/host/usr/lib64`, which is an additional workaround for a missing host library:

```bash
export APPTAINERENV_LD_LIBRARY_PATH="\
$CRAY_LD_LIBRARY_PATH:\
$LD_LIBRARY_PATH:\
/opt/cray/pe/pals/1.2.12/lib:\
/host/usr/lib64"
```

CMA (Cross-Memory Attach) workaround: if collectives report "CMA does not have sufficient permission", the following setting resolved that error in the example configuration:

```bash
export APPTAINERENV_MPICH_SMP_SINGLE_COPY_MODE=NONE
```

In that configuration, `FI_CXI_DISABLE_CMA=1` and `MPICH_SHM_DISABLE_CMA=1` did not resolve the error. Test collectives for the actual workload; this workaround is not established as necessary for every container.

The host ABI override must be compatible with the MPI used to build the application. The build skill records the historical example versions; verify the active host and image combination rather than assuming those versions remain current.

Bind mount table:

| Bind Mount | Use in this example |
|------------|---------------------|
| `-B /opt` | Expose host Cray libraries; this hides the image's `/opt` |
| `-B /var/run/palsd/` | Expose the PALS daemon socket |
| `-B /usr/lib64:/host/usr/lib64` | Additional workaround when the host `libcxi.so.1` is missing in the container; add the destination to the container library path |
| `-B $HOME:$HOME` | Explicitly expose the home directory used for this example's run files |

The `/host/usr/lib64` destination avoids replacing the container's own `/usr/lib64`. Other images and workloads may not need these extra binds.

Apptainer exec flags used below:

| Flag | Use |
|------|-----|
| `--fakeroot` | Used in the guide's Polaris execution example |
| `--nv` | Expose NVIDIA GPUs and CUDA to GPU workloads |
| `--writable-tmpfs` | Optional workaround when the application must write to the container filesystem |
| `-B /opt` | Bind-mount host Cray libraries for this MPI setup |
| `--pwd $RUNDIR` | Optional choice of a clean writable working directory |

## Examples

Run this example inside an existing allocation, or adapt it into a PBS job script with the resource directives shown in the Polaris guide. It assumes `PBS_NODEFILE` is set and the SIF, application, and shared run directory exist. The proxy is only needed for internet access. Check that the PALS path exists and adjust ranks per node for the workload:

```bash
#!/bin/bash -l
set -e

module use /soft/modulefiles
module load spack-pe-base apptainer cray-mpich-abi

export APPTAINER_TMPDIR=/local/scratch/apptainer-tmpdir
export APPTAINER_CACHEDIR=/local/scratch/apptainer-cachedir
mkdir -p $APPTAINER_TMPDIR $APPTAINER_CACHEDIR

export HTTP_PROXY=http://proxy.alcf.anl.gov:3128
export HTTPS_PROXY=http://proxy.alcf.anl.gov:3128
export http_proxy=http://proxy.alcf.anl.gov:3128
export https_proxy=http://proxy.alcf.anl.gov:3128

export APPTAINERENV_LD_LIBRARY_PATH="$CRAY_LD_LIBRARY_PATH:$LD_LIBRARY_PATH:/opt/cray/pe/pals/1.2.12/lib:/host/usr/lib64"
export APPTAINERENV_MPICH_SMP_SINGLE_COPY_MODE=NONE

SIF=$HOME/my-app/my-app-v4.sif
RUNDIR=$HOME/my-app/run
mkdir -p $RUNDIR

NODES=$(cat $PBS_NODEFILE | wc -l)
RANKS_PER_NODE=4
RANKS=$((NODES * RANKS_PER_NODE))

mpiexec -n $RANKS -ppn $RANKS_PER_NODE --hostfile $PBS_NODEFILE \
    apptainer exec --fakeroot --nv --writable-tmpfs \
    -B /opt -B /var/run/palsd/ \
    -B /usr/lib64:/host/usr/lib64 \
    -B $HOME:$HOME \
    --pwd $RUNDIR \
    "$SIF" \
    my-app --my-args
```

Verification with `mpi_hello` from the build example: run this in the same shell or job script after the variables above have been set. It can replace the application launch for a diagnostic run:

```bash
echo "=== mpi_hello verification ==="
mpiexec -n $RANKS -ppn $RANKS_PER_NODE --hostfile $PBS_NODEFILE \
    apptainer exec --fakeroot --nv --writable-tmpfs \
    -B /opt -B /var/run/palsd/ \
    -B /usr/lib64:/host/usr/lib64 \
    "$SIF" mpi_hello
```

Expected output (2 nodes, 4 ranks/node = 8 total):

```
MPI rank 0 of 8 on x3210c0s25b0n0
MPI rank 1 of 8 on x3210c0s25b0n0
...
MPI rank 4 of 8 on x3210c0s37b1n0
...
```

Two distinct hostnames show that ranks ran on different nodes; they do not prove which fabric was used or that collectives work. If only one hostname appears when multiple nodes were expected, first check the allocation, hostfile, and rank placement.

A successful `mpi_hello` does not test collectives. Also run a representative multi-rank `MPI_Reduce` test, including same-node ranks, to check whether the CMA workaround addresses the observed error.

## Common Pitfalls

- `module: command not found`: script not running as login shell. Use `#!/bin/bash -l`.
- `executable not found in $PATH`: container `/opt` was bind-overwritten. Install to `/usr/local`.
- `libcuda.so.1: cannot open`: add `--nv` flag.
- `libcxi.so.1: cannot open`: add `-B /usr/lib64:/host/usr/lib64` and `/host/usr/lib64` to LD_LIBRARY_PATH.
- `read-only file system`: check the write location; use a writable bind or consider `--writable-tmpfs` if the application needs container filesystem writes.
- `CMA does not have sufficient permission`: try `APPTAINERENV_MPICH_SMP_SINGLE_COPY_MODE=NONE` and verify with a collective test.
- MPI collective crash (`MPI_Reduce`): investigate the error, rank placement, CMA settings, and MPI ABI compatibility before rebuilding; a version mismatch is only one possible cause.

## See Also

- `../containers-polaris-container-build/SKILL.md` — Building containers for Polaris
- `../software-pytorch-ddp-polaris/SKILL.md` — PyTorch DDP (uses different container strategy)
- `../iri-job-submission/SKILL.md` — Submitting jobs via IRI API
