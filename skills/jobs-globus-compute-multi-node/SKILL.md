---
title: "Globus Compute Multi-Node Fan-Out on Polaris and Crux"
name: alcf-globus-compute-multi-node
category: jobs
systems: [polaris, crux]
tags: [globus-compute, multi-node, mpiexec, place-scatter, blocks, gpu-binding, polaris, crux]
description: >
  How to spread Globus Compute workers across multiple physical nodes via
  the ALCF facility multiuser endpoint, and how blocks relate to PBS jobs
  and tasks. Covers the place=scatter requirement, MpiExecLauncher setup,
  block lifecycle (idle timeout, max_blocks), and the Polaris GPU-binding
  caveat. Load alongside alcf-globus-compute-multiuser-endpoints when the
  workload needs more than one node or you need to reason about why a job
  is queued / shut down / packed onto one host.
last_verified: "2026-06"
---

# alcf-globus-compute-multi-node — multi-node fan-out, blocks, GPU caveats

This skill builds on `alcf-globus-compute-multiuser-endpoints` (load that
first for the schema, template defaults, auth, and basic invocation). It
covers what you need to add or know once a workload outgrows a single node.

## Prerequisites

- `alcf-globus-compute-multiuser-endpoints` loaded — for endpoint UUIDs,
  schema, template, and auth (including the `alcf-tokens` login path; pass its
  `get_service_authorizer("globus-compute")` client to `Executor(client=...)`).
- Comfortable reading PBS submit scripts and `$PBS_NODEFILE`.

## Key Facts

- **`MpiExecLauncher` alone is NOT enough** to spread workers across
  distinct physical nodes — you also need `place=scatter` via
  `scheduler_options`. Without it, all workers land on one host even with
  `nodes_per_block: 2`.
- **Blocks ≠ tasks ≠ PBS jobs.** One PBS job (one Parsl block) holds
  `nodes_per_block` nodes for `walltime` and runs many `gce.submit()`
  tasks concurrently. Only the first submit after idle teardown pays
  queue wait.
- **`max_blocks: 1` (default) caps the endpoint at one queued/running PBS job.**
  Increase `max_blocks` to permit multiple blocks; `min_blocks` sets the
  minimum, not a requirement to raise for every workload. Queue limits and
  available resources still control whether jobs run concurrently.
- **Polaris GPU binding:** the ALCF guide documents
  `available_accelerators` in `user_endpoint_config`. Check the active
  endpoint's schema and template and verify worker GPU assignment; the
  older configuration recorded in this skill did not expose that option.
- **Crux has no GPUs.** GPU binding is N/A.

## Distributing workers across nodes

In the previously tested endpoint configuration, the submit script used
`select=N:ncpus=1:system=<machine>`. Those small `ncpus=1` chunks can pack onto a
single physical host, so `$PBS_NODEFILE` ends up with duplicate hostnames,
the worker pool's `sort -u $PBS_NODEFILE` collapses to one line, and
`mpiexec -n WORKERCOUNT --hostfile $HOSTFILE ...` launches every worker on
that one node.

**Symptom:** `nodes_per_block: 2` still produces a `tasks per host`
histogram with a single hostname.

**Fix:** add `-l place=scatter` as its own qsub directive via
`scheduler_options`. PBS then honors the node count regardless of the
small chunk size.

Example config (Polaris or Crux — choose the corresponding endpoint UUID):

```python
config = {
    "account":          "<project>",
    "queue":            "debug",
    "nodes_per_block":  2,
    "max_workers_per_node": 4,
    "walltime":         "0:30:00",
    "launcher_type":    "MpiExecLauncher",
    "scheduler_options": "#PBS -l filesystems=home\n#PBS -l place=scatter",
}
```

Replace `<project>` with your allocation and add any project filesystems
the workload needs. A similar configuration was previously tested with a
30-task fan-out across two nodes on both systems; check the current endpoint
and allocation before relying on that result.

Notes on the `scheduler_options` value:

- **No outer quotes.** Plain Python string. Adding `"..."` wraps it in
  YAML quotes that survive into the rendered submit script and break PBS
  parsing.
- **Embedded `\n` becomes a real newline** in the rendered submit script,
  producing two `#PBS -l ...` lines.
- **You MUST re-include `filesystems=`.** Overriding `scheduler_options`
  drops the template default; without `filesystems=` qsub rejects with
  "`Resource: filesystems is required to be set`".
- **Do NOT try `select_options: "system=<machine>:place=scatter"`** —
  `place=` is not a select chunk attribute; qsub errors with
  "`Resource invalid in 'select' specification: place`".

`overrides` and `bind_cmd` (the `MpiExecLauncher`-conditional Jinja vars)
do not need to be set — leave them at their defaults. Set them only when
you need extra mpiexec flags for the worker-pool launcher itself.

## Blocks, jobs, and tasks

There are four distinct units of work, and none of them are 1-to-1:

- **Task** — one `gce.submit(fn, ...)` call. Pickled, shipped, run on one
  worker. Cheap; tens to thousands per block is normal.
- **Worker** — a process on a compute node that pulls one task off the
  endpoint's queue, runs it, pulls the next. `max_workers_per_node`
  controls how many per node.
- **Block** — Parsl's name for one PBS job. Holds `nodes_per_block` nodes
  for `walltime`. Bounded by `min_blocks`, `max_blocks` (defaults 0, 1).
- **PBS job** — what `qsub` submits. Exactly one per block. The rendered
  submit script lives at
  `~/.globus_compute/uep.<endpoint-uuid>.<uep-uuid>/submit_scripts/<jobname>`.

Runtime flow:

With the documented defaults (`min_blocks: 0`, `max_blocks: 1`):

1. A `gce.submit()` when no block is available can trigger a PBS submit and
   incur queue wait.
2. Workers register and pull tasks. The configured per-block worker limit
   is `nodes_per_block × max_workers_per_node`; actual concurrency also
   depends on placement, resources, and pending tasks.
3. Submits can reuse a live block. Idle blocks may shut down after
   `max_idletime` (default 240s), so later work may require a new PBS job.
4. Increasing the block limits or maintaining a nonzero minimum changes
   this lifecycle; inspect the active endpoint configuration.

Practical consequences:

- **Tasks can share a PBS job.** A 30-task fan-out can run in one block
  while it stays alive; additional blocks, shutdowns, or retries can result
  in more PBS submissions.
- **`max_blocks: 1` (default) limits the endpoint to one block at a time.**
  Increase it to allow multiple queued/running blocks; choose `min_blocks`
  separately when a nonzero minimum is desired. This does not guarantee
  concurrent execution or assign different resources to different tasks.
- **`max_idletime` is a knob, not a cost.** Lower for spiky workloads,
  raise for chatty interactive sessions where queue wait dominates.
- **A "stuck" `gce.submit()` is almost always queue wait for the first
  block.** Bump `future.result(timeout=...)` to ≥600s for any cold start.

## GPU binding caveats

- **Polaris (NVIDIA A100):** the [ALCF guide](https://docs.alcf.anl.gov/services/globus-compute/#using-gpus)
  documents setting `available_accelerators` to `4` and
  `max_workers_per_node` to `4` for one GPU per worker. Add those options to
  the Polaris `user_endpoint_config`; do not use them for Crux.
- **Check the active endpoint:** an older tested template did not forward
  `--available-accelerators` to the worker pool. Inspect its current schema
  and template; accepting the key alone does not establish that it is used.
  Before a production run, submit enough concurrent diagnostic tasks to
  inspect each worker's hostname and `CUDA_VISIBLE_DEVICES`, and confirm
  distinct GPU assignment on each node. If the option is not passed through
  or assignments overlap, do not assume isolation; consult ALCF support or
  use a separately validated binding method.
- **Crux (CPU-only AMD EPYC Rome):** no GPUs. GPU binding is N/A.

## Common Pitfalls

- **All tasks land on one host despite `nodes_per_block: 2`:** missing
  `place=scatter`. See "Distributing workers across nodes" above.
- **qsub: "Resource: filesystems is required to be set":** your
  `scheduler_options` override dropped the default `filesystems=` line.
  Re-include it.
- **qsub: "Resource invalid in 'select' specification: place":** you put
  `place=scatter` inside `select_options`. Move it to `scheduler_options`.
- **mpiexec: "unrecognized option '--ppn 1 --depth=64'":** you passed
  `overrides` with outer quotes and the whole blob arrived as one argv.
  Either drop the outer quotes or, simpler, omit `overrides` entirely —
  the template default works.
- **mpiexec: "Cannot place all ranks on node list":** you set `--ppn` to
  a value incompatible with `nodes × max_workers_per_node`. Drop `--ppn`;
  mpiexec will distribute ranks itself.
- **Job re-queues on every submit:** you're calling `Executor(...)` and
  exiting the `with` block per task. The `__exit__` tears down the
  block. Keep a single `Executor` open for the whole fan-out.

## See Also

- `alcf-globus-compute-multiuser-endpoints` — schema, template, auth,
  basic invocation, single-task examples
- `../systems-polaris-overview/SKILL.md` / `../systems-crux-overview/SKILL.md`
- https://globus-compute.readthedocs.io/en/latest/sdk/executor_user_guide.html
- https://parsl.readthedocs.io/en/stable/userguide/execution.html#blocks
