---
title: "Building Containers for Polaris"
category: containers
systems:
  - polaris
tags:
  - containers
  - apptainer
  - docker
  - mpich
  - polaris
  - build
description: >
  How to build Docker containers targeting Polaris hardware (NVIDIA A100, Cray MPICH ABI).
  Covers Dockerfile requirements, MPICH version matching, glibc constraints, and container
  pull with Apptainer. Load when building a container for Polaris compute nodes.
last_verified: "2026-04"
alcf_docs_url: "https://docs.alcf.anl.gov/polaris/containers/"
---

## Purpose

Guide for building Docker containers for a Polaris Cray MPICH ABI hybrid-mode configuration. This example builds locally with Docker, pushes to a registry, then converts the image to SIF on Polaris with Apptainer. The Polaris guide also describes building from an Apptainer recipe on a compute node and links to prebuilt images; Docker and a registry account are not required for those alternatives.

## Prerequisites

- For the example workflow: Docker installed locally and access to a container registry.
- A Polaris compute-node allocation for Apptainer conversion; container build and execution are only supported on Polaris compute nodes.
- For an interactive allocation, the Polaris guide requests `singularity_fakeroot=true`; see its allocation example before using `--fakeroot`.

## Key Facts

The following choices apply to the previously tested configuration below, not every Polaris container. Host software and ABI requirements can change; verify the active host modules and libraries on a compute node before building or diagnosing compatibility.

| Choice | Reason in this configuration |
|--------|------------------------------|
| Ubuntu 24.04 base image | Supplied a sufficiently recent glibc for the then-used Cray libfabric 2.2.0rc1 |
| Install to `/usr/local` | The runtime's `-B /opt` bind hides the container's `/opt` |
| MPICH 4.1.2 from source | Used with Cray MPICH 9.0.1, reported at the time as based on ANL MPICH 4.1.2; verify ABI compatibility with the current host |
| `--with-device=ch4:ofi` | Used for the example's Slingshot configuration; other MPI builds and runtime arrangements need their own validation |
| Avoid installing `libfabric-dev` | The example used MPICH's embedded OFI and encountered provider linker errors with that package |
| `-fno-lto` for the application | A workaround for an LTO/CUDA fatbinData symbol collision if encountered |

The following historical path can probe that particular MPICH installation on a compute node; it may no longer exist or be the active module. Check the current module and its installation path first:

```bash
/opt/cray/pe/mpich/9.0.1/ofi/cray/20.0/bin/mpichversion
```

## Examples

Dockerfile for the configuration above. It installs MPICH and a diagnostic; add the application build separately:

```dockerfile
FROM nvidia/cuda:12.6.3-devel-ubuntu24.04

ENV DEBIAN_FRONTEND=noninteractive

RUN apt-get update && apt-get install -y --no-install-recommends \
    build-essential cmake git wget ca-certificates \
    pkg-config python3 python3-dev libjson-c-dev gfortran \
    && rm -rf /var/lib/apt/lists/*

# Build MPICH 4.1.2 from source with ch4:ofi
WORKDIR /build/mpich
RUN wget -q https://www.mpich.org/static/downloads/4.1.2/mpich-4.1.2.tar.gz \
    && tar xzf mpich-4.1.2.tar.gz \
    && cd mpich-4.1.2 \
    && ./configure \
        --prefix=/usr/local \
        --with-device=ch4:ofi \
        --disable-wrapper-rpath \
        --enable-shared \
        FFLAGS='-O3 -fallow-argument-mismatch' \
        FCFLAGS='-O3 -fallow-argument-mismatch' \
        CFLAGS='-O3' CXXFLAGS='-O3' \
    && make -j$(nproc) && make install && ldconfig \
    && cd / && rm -rf /build/mpich

# Build your application to /usr/local (NOT /opt)
# If needed for the LTO/CUDA symbol collision, build the app with -fno-lto

# Add MPI diagnostic binary
RUN printf '#include <stdio.h>\n#include <mpi.h>\n#include <limits.h>\n#include <unistd.h>\nint main(int argc, char** argv) {\n    MPI_Init(&argc, &argv);\n    int rank, size;\n    MPI_Comm_rank(MPI_COMM_WORLD, &rank);\n    MPI_Comm_size(MPI_COMM_WORLD, &size);\n    char host[HOST_NAME_MAX];\n    gethostname(host, HOST_NAME_MAX);\n    printf("MPI rank %%d of %%d on %%s\\n", rank, size, host);\n    MPI_Finalize();\n    return 0;\n}\n' > /tmp/mpi_hello.c \
    && mpicc -o /usr/local/bin/mpi_hello /tmp/mpi_hello.c \
    && rm /tmp/mpi_hello.c

WORKDIR /work
```

After publishing the image, pull and convert it inside a Polaris compute-node allocation (replace the image and output names):

```bash
module use /soft/modulefiles
module load spack-pe-base apptainer

# Set proxy for internet access
export HTTP_PROXY=http://proxy.alcf.anl.gov:3128
export HTTPS_PROXY=http://proxy.alcf.anl.gov:3128
export http_proxy=http://proxy.alcf.anl.gov:3128
export https_proxy=http://proxy.alcf.anl.gov:3128

# Use local NVMe for Apptainer scratch
export APPTAINER_TMPDIR=/local/scratch/apptainer-tmpdir
export APPTAINER_CACHEDIR=/local/scratch/apptainer-cachedir
mkdir -p $APPTAINER_TMPDIR $APPTAINER_CACHEDIR

# Pull and convert to SIF (use versioned filename!)
apptainer pull /home/$USER/my-app-v4.sif docker://docker.io/myuser/my-app:v4
```

## Common Pitfalls

- A glibc-related abort with host libraries: check the actual host-library requirements and image glibc. Ubuntu 22.04's glibc 2.35 was too old for the libfabric version used in the example.
- Provider linker errors after installing `libfabric-dev`: check how MPICH was configured and which libfabric it links; the example used embedded OFI.
- Single-node success but cross-node MPI failure: check the container MPI build, host ABI compatibility, fabric, and launch configuration; do not assume all packaged MPI builds use the same device.
- Installing to `/opt`: hidden by the example runtime's `-B /opt` bind mount. Use `/usr/local` or adjust the bind strategy.
- Docker tag caching: after pushing `:latest`, an old image may be cached. Prefer versioned image tags and SIF filenames.
- Suspected MPI mismatch: check the active host and container versions and ABI compatibility; a successful `mpi_hello` alone does not validate collectives.

## See Also

- `../containers-polaris-container-run/SKILL.md` — Running containers on Polaris
- `../iri-job-submission/SKILL.md` — Submitting container jobs via IRI
- https://docs.alcf.anl.gov/polaris/containers/ — Official container docs
