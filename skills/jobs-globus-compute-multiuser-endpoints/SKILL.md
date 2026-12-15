---
title: "ALCF Facility Multiuser Globus Compute Endpoints"
name: alcf-globus-compute-multiuser-endpoints
category: jobs
systems: [polaris, crux]
tags: [globus-compute, multiuser-endpoint, polaris, crux, pbs, user-endpoint-config]
description: >
  Reference for the facility-supported multiuser Globus Compute endpoints on
  Polaris and Crux. Covers endpoint UUIDs, the user_endpoint_config schema,
  the Jinja config template, auth, and how to drive the endpoints from a
  Python SDK client for single-task and small fan-out workloads. Load when
  configuring or invoking a facility multiuser endpoint. For multi-node
  fan-out (place=scatter), block lifecycle, and GPU caveats, also load
  alcf-globus-compute-multi-node.
last_verified: "2026-09"
globus_docs_url: "https://globus-compute.readthedocs.io/en/latest/endpoints/multi_user.html"
---

# alcf-globus-compute-multiuser-endpoints — Facility multiuser endpoints on Polaris and Crux

## Purpose

Use this skill to execute Python functions on the facility-supported
multiuser endpoints (MEPs) on Polaris and Crux. The facility endpoint
validates `user_endpoint_config` against its schema and renders its Jinja
template to create a per-user endpoint that submits PBS jobs under your
account. There is no local endpoint to configure.

## Prerequisites

- An ALCF account with an active project allocation on the target system.
- `globus-compute-sdk>=4.0` in the client environment, as specified by the
  [ALCF Globus Compute guide](https://docs.alcf.anl.gov/services/globus-compute/).
- Globus authentication via the SDK or [`alcf-tokens`](../software-alcf-tokens/SKILL.md).
  On the first SDK run, follow the URL shown in the terminal, choose
  **Argonne LCF**, authenticate with your ALCF credentials, and paste the
  authorization code back into the prompt.

## Key Facts

The endpoint pages linked below expose the current schema, template, and
status. Use the supported keys from the [ALCF configuration tables](https://docs.alcf.anl.gov/services/globus-compute/#configuration-options);
validation passing does not prove that the template uses a key.

| System | Facility endpoint UUID from the ALCF guide |
|---|---|
| Polaris | [`9a947ba5-f537-4681-acf3-cc66485aadec`](https://app.globus.org/compute/endpoints/9a947ba5-f537-4681-acf3-cc66485aadec) |
| Crux | [`fd8b54bb-9452-411d-8e3a-09408156a886`](https://app.globus.org/compute/endpoints/fd8b54bb-9452-411d-8e3a-09408156a886) |

| `user_endpoint_config` key | Default or requirement |
|---|---|
| `queue`, `account` | Required: PBS queue and project account |
| `walltime` | `"1:00:00"` (string in `HH:MM:SS` format) |
| `nodes_per_block` | `1` |
| `max_workers_per_node` | `100` |
| `max_idletime` | `240` seconds |
| `init_blocks` / `min_blocks` / `max_blocks` | `0` / `0` / `1` |
| `launcher_type` | `SimpleLauncher`; see the [multi-node skill](../jobs-globus-compute-multi-node/SKILL.md) for multi-node work |
| `worker_init` | The endpoint appends its default `TMPDIR` and agent-venv `PATH` exports to any custom commands |
| `scheduler_options` | `#PBS -l filesystems=home`; a custom value replaces the default, so include `filesystems=` in the replacement |
| `select_options` | `system=polaris` or `system=crux`, depending on the endpoint |

## Examples

### Submit one function with the SDK

Replace `<project>` with your allocation. The default SDK auth is used if
you do not pass an explicit client.

```python
from globus_compute_sdk import Executor
from globus_compute_sdk.serialize import AllCodeStrategies, ComputeSerializer

endpoint_id = "9a947ba5-f537-4681-acf3-cc66485aadec"  # Polaris; use the table for Crux.


def hello():
    import socket
    return f"hello from {socket.gethostname()}"


with Executor(
    endpoint_id=endpoint_id,
    user_endpoint_config={"account": "<project>", "queue": "debug"},
    serializer=ComputeSerializer(strategy_code=AllCodeStrategies()),
) as executor:
    future = executor.submit(hello)
    try:
        print(future.result(timeout=900))
    except TimeoutError:
        if future.task_id is not None:
            print(f"Compute task ID: {future.task_id}")
        raise
```

Allow for PBS queue time, especially when starting from an idle endpoint.

### Use `alcf-tokens` for authentication

Install `alcf-tokens` in the same client environment and run
`alcf-tokens login globus-compute`. Add these lines before the `Executor`
block above and pass `client=client` to the executor:

```python
from globus_compute_sdk import Client
from alcf_tokens.auth import get_service_authorizer

client = Client(authorizer=get_service_authorizer("globus-compute"))
```

See the [token skill](../software-alcf-tokens/SKILL.md) for token checks and
refresh. If the explicit import or authorizer fails, fix that setup or
omit `client=` to use the SDK login.

### Activate a custom worker environment

Set `worker_init` in `user_endpoint_config` to your activation commands,
for example `source /path/to/venv/bin/activate`. The MEP appends
`export TMPDIR=/tmp` and `export PATH=$PATH:/opt/globus-compute-agent/venv-py313/bin/`.
Follow the [ALCF worker environment instructions](https://docs.alcf.anl.gov/services/globus-compute/#setting-your-own-environment-with-worker_init):
install `globus-compute-endpoint` in the target environment and match the
MEP's exact Parsl version (the guide lists `2026.02.23`). If the environment
is on a project filesystem, ensure PBS mounts it via `scheduler_options`.

## Common Pitfalls

- **First call prompts for auth:** complete the SDK login interactively
  before running headless, or pass the `alcf-tokens` client above.
- **`qsub` reports that `filesystems` is required:** re-include the
  `#PBS -l filesystems=...` directive in your `scheduler_options` override.
- **`ManagerLost` or a serialization error:** try `AllCodeStrategies` as
  in the example and match client and worker Python versions if needed.
  For a worker manager version mismatch, also check the Parsl pin.
- **PBS jobs repeatedly start and fail:** inspect PBS scripts and output
  under `~/.globus_compute/<endpoint>/submit_scripts` on the target
  system. Follow the [ALCF runaway-job procedure](https://docs.alcf.anl.gov/services/globus-compute/#runaway-job-submission)
  to stop the submission loop before resubmitting with a corrected environment.
- **The local result wait timed out:** the timeout does not cancel the
  submitted task. Use its task ID to check or reconnect before resubmitting.

## See Also

- [ALCF Globus Compute guide](https://docs.alcf.anl.gov/services/globus-compute/) — per-system options, troubleshooting, and single-user endpoints (including Aurora)
- [Multi-node skill](../jobs-globus-compute-multi-node/SKILL.md) — PBS placement, block lifecycle, and GPU binding
- [Remote bash skill](../jobs-alcf-remote-bash/SKILL.md) — run shell commands through these endpoints
- [IRI job submission](../iri-job-submission/SKILL.md) — separate REST API for PBS jobs; its resource IDs and authentication are distinct from Globus Compute endpoints
- [Globus SDK Executor guide](https://globus-compute.readthedocs.io/en/latest/sdk/executor_user_guide.html)
